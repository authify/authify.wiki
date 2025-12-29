# Management API

The Management API provides programmatic access to all Authify functionality using OAuth2 client credentials or Personal Access Tokens.

## Architecture

- **Header-based versioning** - Uses `Accept: application/vnd.authify.v1+json` or defaults to `application/json` for latest version
- **HATEOAS/JSON:API compliance** - Responses include structured data, links, and metadata following JSON:API patterns
- **Pipeline**: Routes use `:management_api` pipeline with `ApiVersionNegotiation` and `APIAuth` plugs
- **Base controller**: All API controllers inherit from `AuthifyWeb.API.BaseController` for consistent formatting

## Getting Started

### 1. Create a Management API Application

In your organization settings:

1. Navigate to `/<org-slug>/settings`
2. Click "Manage API Access"
3. Click "Create API Application"
4. Give your application a name
5. Select the scopes you need (e.g., `users:read`, `applications:write`)
6. Save the `client_id` and `client_secret` (the secret is only shown once!)

### 2. Get an Access Token

Management API apps use the **OAuth2 Client Credentials** grant type:

```bash
# Exchange client credentials for an access token
curl -X POST https://auth.yourcompany.com/your-org/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "scope=users:read applications:write"  # Optional: omit to use all granted scopes

# Response:
# {
#   "access_token": "eyJhbGc...",
#   "token_type": "Bearer",
#   "expires_in": 3600,
#   "scope": "users:read applications:write"
# }
```

**Note:** The `scope` parameter is optional. If omitted, the token will have all scopes granted to your Management API app. Include `scope` to request a subset for least privilege.

### 3. Make API Requests

```bash
# List users
curl -H "Accept: application/vnd.authify.v1+json" \
     -H "Authorization: Bearer eyJhbGc..." \
     https://auth.yourcompany.com/your-org/api/users

# Create OAuth application
curl -X POST https://auth.yourcompany.com/your-org/api/applications \
  -H "Accept: application/vnd.authify.v1+json" \
  -H "Authorization: Bearer eyJhbGc..." \
  -H "Content-Type: application/json" \
  -d '{
    "application": {
      "name": "My App",
      "redirect_uris": "https://myapp.com/callback",
      "scopes": "openid profile email"
    }
  }'

# Invite a user
curl -X POST https://auth.yourcompany.com/your-org/api/invitations \
  -H "Accept: application/vnd.authify.v1+json" \
  -H "Authorization: Bearer eyJhbGc..." \
  -H "Content-Type: application/json" \
  -d '{
    "invitation": {
      "email": "user@example.com",
      "role": "user"
    }
  }'
```

## Response Structure

### Success Response

```json
{
  "data": {
    "id": "...",
    "type": "...",
    "attributes": {...},
    "links": {...}
  },
  "links": {
    "self": "..."
  },
  "meta": {
    "page": 1,
    "per_page": 25,
    "total": 100
  }
}
```

### Error Response

```json
{
  "error": {
    "type": "...",
    "message": "...",
    "details": {...}
  },
  "links": {
    "documentation": "/developers/errors"
  }
}
```

## Available Scopes

Management API scopes control what actions your application can perform:

| Scope | Description |
|-------|-------------|
| `users:read` | Read user information |
| `users:write` | Create, update, delete users |
| `invitations:read` | Read invitations |
| `invitations:write` | Create, update, delete invitations |
| `applications:read` | Read OAuth applications |
| `applications:write` | Create, update, delete OAuth applications |
| `groups:read` | Read groups and memberships |
| `groups:write` | Manage groups, users, and application assignments |
| `saml:read` | Read SAML service providers |
| `saml:write` | Manage SAML service providers |
| `certificates:read` | Read IdP certificates |
| `certificates:write` | Manage IdP certificates |
| `organizations:read` | Read organization settings |
| `organizations:write` | Update organization settings |
| `management_app:read` | Read Management API apps |
| `management_app:write` | Manage Management API apps |

## Personal Access Tokens

Users can create Personal Access Tokens from their profile for development and automation:

```bash
# Use a PAT instead of client credentials
curl -H "Authorization: Bearer authify_pat_..." \
     -H "Accept: application/json" \
     https://auth.yourcompany.com/your-org/api/users
```

**PATs are useful for:**
- Development and testing
- User-specific automation scripts
- CI/CD pipelines with user context

**Creating a PAT:**
1. Navigate to your user profile
2. Go to "Personal Access Tokens"
3. Click "Generate New Token"
4. Select scopes and set an expiration
5. Save the token (only shown once!)

## API Documentation

### Interactive Documentation (Scalar UI)

Browse the API interactively with a modern, searchable interface:

```
Development:  http://localhost:4000/docs/api
Production:   https://auth.yourcompany.com/docs/api
Live Demo:    https://api.authify.pw/docs/api
```

The live demo site provides a read-only view of the full API documentation with examples.

Features:
- Try-it-out functionality to test endpoints
- Code examples in multiple languages
- Search and filtering
- Beautiful, modern UI

### OpenAPI Specification

The Management API is fully documented with an OpenAPI 3.1.1 specification:

```bash
# Development
curl http://localhost:4000/docs/openapi.json

# Production
curl https://auth.yourcompany.com/docs/openapi.json
```

**Source Code**: The specification is generated by `lib/authify_web/controllers/api/docs_controller.ex`

## Best Practices

### Security
- Store client credentials securely (environment variables, secret managers)
- Use the minimum required scopes for your use case
- Rotate credentials periodically
- Monitor token usage and revoke unused tokens

### Performance
- Cache access tokens until they expire
- Use pagination for large result sets
- Implement exponential backoff for rate limit errors

### Error Handling
- Check HTTP status codes before parsing responses
- Handle 401 (unauthorized) by refreshing tokens
- Handle 429 (rate limited) with retry logic
- Parse error responses for detailed messages

## Rate Limiting

Management API endpoints are subject to per-organization rate limits:

- **Scope**: `api` (configurable per organization)
- **Default quota**: Set by super admins
- **Org-specific limits**: Can be configured by organization admins
- **Response**: HTTP 429 when rate limit exceeded

See [Architecture](Architecture#rate-limiting) for more details on rate limiting configuration.

## Next Steps

- **[Getting Started](Getting-Started)** - Set up your development environment
- **[Architecture](Architecture)** - Understand the system design
- **[Operations](Operations)** - Deploy to production
- **[Security](Security)** - Security best practices
