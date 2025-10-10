# Operations

This guide covers production deployment, scaling, observability, and operational procedures for Authify.

## Deployment Options

### Using Pre-built Images

Authify automatically builds and publishes container images to GitHub Container Registry for every release.

**Available images:**
- Latest stable: `ghcr.io/authify/authify:latest`
- Specific version: `ghcr.io/authify/authify:v0.1.2`
- Browse all versions: https://github.com/authify/authify/pkgs/container/authify

### 1. Docker (Production)

Run Authify using pre-built images:

```bash
docker run --rm -p 4000:4000 -p 9568:9568 \
  -e DATABASE_URL="ecto://user:pass@host/authify" \
  -e SECRET_KEY_BASE="$(mix phx.gen.secret)" \
  -e ENCRYPTION_PASSWORD="$(mix phx.gen.secret)" \
  -e PHX_HOST=auth.example.com \
  ghcr.io/authify/authify:latest
```

**Note:** You can also build locally if needed:
```bash
docker build -t authify:local .
```

### 2. Docker Compose (App + MySQL + Optional Metrics)

The provided `docker-compose.yml` uses pre-built images and includes MySQL plus optional Prometheus/Grafana profiles:

```bash
docker compose up -d db
docker compose up -d authify
# (optional) docker compose --profile monitoring up -d prometheus grafana
```

First-time run executes migrations automatically. Visit `http://localhost:4000/setup`.

### 3. Kubernetes (Reference Manifests)

Reference manifests under `k8s/` (deployment, service, ingress, HPA, service monitor, namespace). Apply in order:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml        # contains DB creds, SECRET_KEY_BASE, ENCRYPTION_PASSWORD
kubectl apply -f k8s/mysql-statefulset.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/ingress.yaml
kubectl apply -f k8s/hpa.yaml
kubectl apply -f k8s/servicemonitor.yaml   # if using Prometheus Operator
```

The Kubernetes manifests use `ghcr.io/authify/authify:latest` by default. Update the image tag in `k8s/deployment.yaml` to pin to a specific version.

**Key production considerations:**
- Set strong `SECRET_KEY_BASE` and `ENCRYPTION_PASSWORD` (do not reuse) in secrets
- Externalize MySQL (managed offering) for HA & automated backups
- Configure TLS at ingress (Let's Encrypt or managed certs)
- Restrict `/metrics` exposure (network policies / auth when needed)
- Tune DB `POOL_SIZE` based on replica count (`POOL_SIZE * replicas <= DB max_connections * safety_margin`)
- Configure organization domain + base tenant domain after bootstrap (global settings)

## Environment Variables

### Core Configuration

| Variable | Required | Description | Default |
|----------|----------|-------------|---------|
| `DATABASE_URL` | Yes (prod) | Ecto MySQL connection string | (dev config file) |
| `SECRET_KEY_BASE` | Yes (prod) | Cryptographic signing/encryption base | Generated in dev |
| `ENCRYPTION_PASSWORD` | Recommended | Encrypts stored sensitive fields | Falls back to `SECRET_KEY_BASE` |
| `PHX_HOST` | Yes (prod) | External hostname used in URLs | `localhost` |
| `PORT` | No | HTTP port | `4000` |
| `POOL_SIZE` | No | DB connection pool size | `10` |

### Metrics & Observability

| Variable | Required | Description | Default |
|----------|----------|-------------|---------|
| `ENABLE_METRICS` | No | Enable Prometheus metrics (port 9568) | `true` |

### Clustering (Optional)

| Variable | Required | Description | Default |
|----------|----------|-------------|---------|
| `RELEASE_NAME` | No | Enables k8s DNS clustering | unset |
| `RELEASE_NAMESPACE` | No | Namespace for clustering | unset |
| `DNS_CLUSTER_QUERY` | No | Custom DNS SRV name | unset |

## Zero-Downtime Upgrades

1. **Choose a version** from https://github.com/authify/authify/pkgs/container/authify
2. **Apply migrations** out-of-band (Kubernetes job or one-off task):
   ```bash
   kubectl run migrate --image=ghcr.io/authify/authify:v0.1.2 --restart=OnFailure \
     --env-from=secret/authify-secrets -- bin/authify eval 'Authify.Release.migrate'
   ```
3. **Update deployment** to use the new image:
   ```bash
   kubectl set image deployment/authify authify=ghcr.io/authify/authify:v0.1.2
   ```

For Docker Compose:
```bash
# Update docker-compose.yml with new image tag
docker compose pull
docker compose up -d
```

## Scaling Guidelines

| Layer | Strategy |
|-------|----------|
| **Web Nodes** | Horizontal (stateless) |
| **Database** | Increase IOPS / CPU; connection pool tuning |
| **Rate Limits** | ETS local with PubSub invalidation (add nodes freely) |
| **Metrics** | Externalize Prometheus + long-term storage (e.g. Thanos) |

### Connection Pool Sizing

Calculate your database connection pool requirements:

```
Total Connections = POOL_SIZE × Number of Replicas
```

Ensure this stays below your database's `max_connections` with a safety margin:

```
POOL_SIZE × Replicas ≤ DB max_connections × 0.8
```

Example for 3 replicas with a database that supports 100 connections:
```
POOL_SIZE = 25
Total = 25 × 3 = 75 connections (within the 80-connection safe limit)
```

## Metrics & Observability

Authify exposes Prometheus-compatible metrics on port **9568** at `/metrics` by default.

### Available Metrics

- **HTTP Request Metrics** - Request counts, latency histograms, and error rates (tagged by organization, route, method, status)
- **Database Metrics** - Query performance, connection pool stats
- **VM Metrics** - Memory usage, process counts, scheduler info
- **Business Metrics** - OAuth flows, SAML authentications, user logins

### Example Prometheus Queries

```promql
# Request rate per organization
rate(phoenix_endpoint_stop_duration_count{organization="acme-corp"}[5m])

# 95th percentile latency per organization
histogram_quantile(0.95, rate(phoenix_endpoint_stop_duration_bucket[5m]))

# Error rate by status code
rate(phoenix_endpoint_stop_duration_count{status=~"5.."}[5m])
```

### Accessing Metrics

```bash
# Fetch all metrics
curl http://localhost:9568/metrics

# In Kubernetes (via port-forward)
kubectl port-forward deployment/authify 9568:9568
curl http://localhost:9568/metrics
```

### Disabling Metrics

To save resources when observability isn't needed:

```bash
ENABLE_METRICS=false
```

Metrics are always disabled during test runs.

### Recommended Alerts

Set up alerts for:
- p95 latency > target SLO
- 5xx error rate spike
- Authentication failure spike
- Rate limit hit frequency
- Database connection pool exhaustion

## Health Checks

Authify includes a basic health check endpoint:

```bash
# Health check (returns 200 OK)
curl http://localhost:4000/status
```

For more sophisticated health checks in Kubernetes:

```yaml
livenessProbe:
  httpGet:
    path: /status
    port: 4000
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /status
    port: 4000
  initialDelaySeconds: 5
  periodSeconds: 5
```

## Configuration Management

### Global Settings (Super Admin)

Access global settings via the `authify-global` organization:

- **UI**: Navigate to `/authify-global/settings/configuration`
- **API**: `GET/PUT /authify-global/api/organization/configuration`

**Available settings:**
- Organization self-registration control (default: disabled)
- Site name customization
- Support email configuration
- Rate limit quotas (upper bounds for all orgs)

### Organization Settings

Each organization can configure:

- Feature toggles (OAuth, SAML, Invitations)
- SMTP settings (encrypted credentials)
- Rate limits (within quota bounds)
- Email link domain
- Custom branding (via UI)

**Access:**
- **UI**: `/<org-slug>/settings/configuration`
- **API**: `GET/PUT /<org-slug>/api/organization/configuration`

## Backup & Recovery

Until automated tooling lands:

### Database Backups

```bash
# Daily logical dumps
mysqldump --single-transaction authify > backup-$(date +%Y%m%d).sql

# Restore from backup
mysql authify < backup-20250101.sql
```

### Configuration Exports

```bash
# Export organization configuration via API
curl -H "Authorization: Bearer TOKEN" \
  https://auth.example.com/org-slug/api/organization/configuration > org-config.json

# Export SAML certificates
curl -H "Authorization: Bearer TOKEN" \
  https://auth.example.com/org-slug/api/certificates > certificates.json
```

### Backup Strategy

- Run daily logical dumps with `mysqldump`
- Retain SAML certificates & configuration exports separately
- Test restore procedures quarterly
- Store backups in secure, encrypted storage
- Keep backups for at least 30 days

## Troubleshooting

### Common Issues

| Symptom | Possible Cause | Action |
|---------|----------------|--------|
| 401 on token exchange | Invalid client secret or scope not granted | Verify app config & scopes |
| 400 invalid_redirect_uri | Redirect URI mismatch | Add exact redirect URI to app config |
| SAML "Unknown service provider" | EntityID mismatch | Confirm SP metadata entityID matches configured value |
| SAML clock skew errors | Host time drift | Sync NTP / confirm system clock |
| Frequent 429 errors | Too low rate limit | Adjust org limit or increase quota (super admin) |
| Metrics missing | ENABLE_METRICS=false or blocked network | Check env var and network policy |
| Login redirect loop | Cookies blocked / secret mismatch | Verify domain, `SECRET_KEY_BASE`, cookie settings |

### Debug Mode

Enable verbose logging for troubleshooting:

```elixir
# config/prod.exs
config :logger, level: :debug
```

### Database Connection Issues

```bash
# Check connection from application pod
kubectl exec -it deployment/authify -- mysql -h mysql-host -u authify -p

# Verify connection pool is not exhausted
# Look for "connection timeout" errors in logs
```

### Certificate Issues (SAML)

```bash
# Verify certificate is active
curl https://auth.example.com/org-slug/saml/metadata

# Check certificate expiration
openssl x509 -in certificate.pem -noout -dates

# Generate new certificate via API
curl -X POST -H "Authorization: Bearer TOKEN" \
  https://auth.example.com/org-slug/api/certificates \
  -d '{"certificate": {"bits": 2048, "subject": "CN=auth.example.com"}}'
```

## Performance Tuning

### Database Optimization

- Add indexes on frequently queried columns (already included in migrations)
- Monitor slow query log
- Tune `max_connections` based on replica count
- Consider read replicas for reporting queries

### Application Optimization

- Increase `POOL_SIZE` if seeing connection timeouts
- Scale horizontally by adding more replicas
- Use HPA (Horizontal Pod Autoscaler) in Kubernetes
- Cache configuration reads (already implemented via ETS)

### Rate Limit Tuning

- Start with conservative quotas
- Monitor 429 error rates
- Adjust org-specific limits based on usage patterns
- See [Architecture](Architecture#rate-limiting) for configuration details

## Security Operations

See the [Security](Security) page for:
- Security hardening checklist
- TLS configuration
- Secrets management
- Audit logging (planned)
- Certificate rotation procedures

## Next Steps

- **[Security](Security)** - Harden your deployment
- **[Architecture](Architecture)** - Understand the system design
- **[Management API](Management-API)** - Automate operations via API
- **[Getting Started](Getting-Started)** - Development environment setup