# Security

This page covers security features, best practices, hardening procedures, and vulnerability reporting for Authify.

## Reporting Security Issues

**IMPORTANT**: If you find a critical security vulnerability that could be actively exploited, please report it privately using GitHub's Security Advisories feature instead of creating a public issue:

1. Go to the [Security tab](https://github.com/authify/authify/security)
2. Click "Report a vulnerability"
3. Follow the private disclosure process

We take security seriously and will respond promptly to legitimate reports.

## Built-in Security Features

### Authentication & Authorization
- **Password Security** - Bcrypt hashing with complexity requirements
- **Token Security** - Secure JWT generation and validation with RS256 signing
- **Session Security** - Secure session management with proper cleanup
- **Role-based Access Control** - Admin and user roles with proper authorization
- **Multi-tenant Isolation** - Strict data scoping prevents cross-org access

### Application Security
- **Input Validation** - Comprehensive input validation via Ecto changesets
- **CSRF Protection** - Phoenix built-in CSRF token validation
- **Security Headers** - Configured via Phoenix endpoint
- **Secrets Encryption** - SMTP credentials and sensitive data encrypted at rest
- **SQL Injection Protection** - Parameterized queries via Ecto

### Rate Limiting
- **Per-organization rate limits** - Prevent abuse and brute force attacks
- **Hierarchical quotas** - Super admin quotas with org-specific overrides
- **Multiple scopes** - Separate limits for auth, OAuth, SAML, and API
- **429 responses** - Graceful rate limit exceeded handling

See [Architecture](Architecture#rate-limiting) for rate limiting configuration.

## Security Hardening Checklist

| Category | Recommendation | Status |
|----------|---------------|--------|
| **TLS** | Terminate HTTPS at ingress/LB; enable HSTS (force_ssl) | ⚠️ Required |
| **Secrets** | Store `SECRET_KEY_BASE` & `ENCRYPTION_PASSWORD` in secret manager | ⚠️ Required |
| **Database** | Enforce least privilege DB user; enable backups & binlogs | ⚠️ Required |
| **Metrics** | Restrict `/metrics` endpoint to internal network/scrape targets | ⚠️ Recommended |
| **Headers** | Validate CSP / strict transport / X-Frame-Options via endpoint config | ✅ Configured |
| **SAML** | Rotate signing certs periodically (procedure documented below) | ⏳ Manual |
| **OAuth** | Monitor token issuance volume & anomalous scope escalation | ⏳ Manual |
| **Sessions** | Set secure cookies behind TLS; review idle/absolute timeout policies | ✅ Configured |
| **Rate Limits** | Tune quotas for production traffic profile | ✅ Configurable |
| **Logging** | Add structured audit logging before broad external use | ⏳ Roadmap |

## TLS Configuration

### Ingress-level TLS

For Kubernetes deployments, configure TLS at the ingress:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: authify
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - auth.example.com
    secretName: authify-tls
  rules:
  - host: auth.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: authify
            port:
              number: 4000
```

### Force SSL

Enable HSTS and force SSL in production config:

```elixir
# config/prod.exs
config :authify, AuthifyWeb.Endpoint,
  force_ssl: [rewrite_on: [:x_forwarded_proto]],
  https: [
    port: 443,
    cipher_suite: :strong,
    keyfile: System.get_env("SSL_KEY_PATH"),
    certfile: System.get_env("SSL_CERT_PATH")
  ]
```

## Secrets Management

### Environment Variables

Never commit secrets to version control. Use environment variables or secret managers:

**Kubernetes Secrets:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: authify-secrets
type: Opaque
stringData:
  SECRET_KEY_BASE: "generate-with-mix-phx-gen-secret"
  ENCRYPTION_PASSWORD: "generate-with-mix-phx-gen-secret"
  DATABASE_URL: "ecto://user:password@mysql:3306/authify"
```

**Docker Environment File:**
```bash
# .env.production (never commit!)
SECRET_KEY_BASE=<generate-with-mix-phx-gen-secret>
ENCRYPTION_PASSWORD=<generate-with-mix-phx-gen-secret>
DATABASE_URL=ecto://user:password@mysql:3306/authify
```

### Generating Secrets

```bash
# Generate a new secret key
mix phx.gen.secret

# Use different values for SECRET_KEY_BASE and ENCRYPTION_PASSWORD
SECRET_KEY_BASE=$(mix phx.gen.secret)
ENCRYPTION_PASSWORD=$(mix phx.gen.secret)
```

**Important**:
- Never reuse the same value for both variables
- Store secrets in a secure secret manager (HashiCorp Vault, AWS Secrets Manager, etc.)
- Rotate secrets periodically (document any required restart procedures)

## Database Security

### Least Privilege User

Create a dedicated database user with minimal permissions:

```sql
CREATE USER 'authify'@'%' IDENTIFIED BY 'strong-password';
GRANT SELECT, INSERT, UPDATE, DELETE ON authify.* TO 'authify'@'%';
FLUSH PRIVILEGES;
```

**Do not grant:**
- `CREATE`, `DROP`, `ALTER` in production (use migration user separately)
- `SUPER`, `FILE`, or admin privileges
- Access to other databases

### Backups & Binary Logs

Enable binary logging for point-in-time recovery:

```ini
# my.cnf
[mysqld]
log_bin = /var/log/mysql/mysql-bin.log
binlog_expire_logs_seconds = 604800  # 7 days
```

See [Operations](Operations#backup--recovery) for backup procedures.

## Certificate Management (SAML)

### Generate Certificates

Via Web UI:
1. Navigate to `/<org-slug>/settings`
2. Click "Certificates"
3. Click "Generate New Certificate"
4. Configure subject, key size, and validity period
5. Click "Activate" to make it the active signing certificate

Via API:
```bash
curl -X POST -H "Authorization: Bearer TOKEN" \
  https://auth.example.com/org-slug/api/certificates \
  -H "Content-Type: application/json" \
  -d '{
    "certificate": {
      "bits": 2048,
      "subject": "CN=auth.example.com"
    }
  }'
```

### Certificate Rotation

1. **Generate new certificate** (via UI or API)
2. **Activate the new certificate** (via UI or API)
3. **Update SP metadata** - Service Providers need the new IdP metadata
4. **Monitor for errors** - Some SPs may cache old metadata
5. **Delete old certificate** after confirming all SPs updated

**Recommended rotation schedule**: Every 12-24 months

## Metrics Endpoint Security

The `/metrics` endpoint exposes Prometheus-compatible metrics on port 9568.

### Restrict Access

**Kubernetes Network Policy:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: authify-metrics
spec:
  podSelector:
    matchLabels:
      app: authify
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: prometheus
    ports:
    - protocol: TCP
      port: 9568
```

**Firewall Rules:**
- Only allow Prometheus scraper IPs
- Block external access to port 9568
- Use authentication if exposing publicly

## Password Policies

Authify enforces password complexity requirements:

- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character

Users are required to meet these criteria during:
- Initial account creation
- Password changes
- Password resets

## Session Management

- Sessions use Phoenix's built-in signed cookies
- Cookies are `httpOnly` and `secure` (when force_ssl enabled)
- Session data stored server-side with secure tokens
- Sessions invalidated on logout

**Future enhancements** (see [Roadmap](Roadmap)):
- Configurable session idle timeout
- Absolute session lifetime
- Concurrent session limits

## OAuth & OIDC Security

- **Authorization codes** are single-use and expire quickly
- **Client secrets** are required for confidential clients
- **Redirect URIs** are validated exactly (no wildcards)
- **Scopes** are validated and enforced
- **PKCE** support planned for public clients (roadmap)

## SAML Security

- **Assertions signed** with RSA-SHA256
- **XMLDSig** compliant signatures
- **Certificate management** with activation workflow
- **Clock skew tolerance** for timing validation
- **Encryption** planned for sensitive attributes (roadmap)

## Monitoring & Alerting

Set up alerts for security-relevant events:

- High authentication failure rate (potential brute force)
- Unusual token issuance patterns
- Rate limit breaches by organization
- Certificate expiration warnings
- Failed database connection attempts
- 5xx error rate spikes

See [Operations](Operations#metrics--observability) for metrics details.

## Known Limitations

Current security gaps (see [Roadmap](Roadmap) for planned improvements):

- **No audit logging** - Authentication and authorization events not logged to immutable store
- **No MFA** - Multi-factor authentication not yet implemented
- **SAML encryption** - Only signing currently supported (encryption planned)
- **No PKCE** - OAuth PKCE flow not yet supported for public clients
- **Session limits** - No concurrent session or absolute timeout controls

## Security Roadmap

Planned security enhancements:

**Near-term:**
1. Structured audit logging with immutable event stream
2. MFA Phase 1 (TOTP app-based)
3. SAML assertion/response encryption
4. Enhanced rate limiting (burst + sustained windows)

**Mid-term:**
5. WebAuthn / FIDO2 support
6. PKCE for OAuth public clients
7. Session management enhancements (idle timeout, absolute lifetime)
8. JWT key rotation automation

See [Roadmap](Roadmap) for full details and timelines.

## Security Best Practices

### For Operators

- Keep Authify updated to the latest version
- Subscribe to security advisories
- Enable and monitor audit logs (when available)
- Use managed database services with automated backups
- Implement defense in depth (WAF, DDoS protection, etc.)
- Regular security assessments and penetration testing

### For Developers

- Follow [Contributing](Contributing) guidelines
- Never commit secrets or credentials
- Use parameterized queries (Ecto handles this)
- Validate all user input
- Implement proper error handling
- Review security implications of changes

### For Users

- Use strong, unique passwords
- Enable MFA when available
- Rotate Personal Access Tokens regularly
- Review OAuth application permissions
- Report suspicious activity

## Compliance Considerations

Authify is designed with security best practices, but compliance is deployment-specific:

- **GDPR** - Supports data deletion, encryption at rest (via MySQL), per-tenant isolation
- **SOC 2** - Logging, rate limiting, and access controls support audit requirements
- **HIPAA** - Additional encryption and audit controls may be required
- **PCI-DSS** - Not recommended for storing payment card data

Consult your compliance team for specific requirements.

## Next Steps

- **[Operations](Operations)** - Deploy securely to production
- **[Architecture](Architecture)** - Understand multi-tenant isolation
- **[Roadmap](Roadmap)** - See planned security features
- **[Contributing](Contributing)** - Security-focused contribution guidelines
