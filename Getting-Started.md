# Getting Started

This guide walks you through installing Authify, configuring your first organization, and testing both OAuth2/OIDC and SAML 2.0 flows.

## Prerequisites

- **Erlang/OTP** 27.3.4.2+
- **Elixir** 1.18.4-otp-27+
- **Phoenix** ~> 1.8.1
- **MySQL** 8.0+ (or compatible MariaDB)
- **Node.js** 18+ (for frontend assets)

> **Tip:** Use [asdf](https://asdf-vm.com/) to manage Elixir and Erlang versions. The repository includes a `.tool-versions` file for automatic version management.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/authify/authify.git
cd authify
```

### 2. Install dependencies

```bash
mix deps.get
npm install --prefix assets
```

### 3. Configure database

```bash
# Copy and edit the configuration
cp config/dev.exs.example config/dev.exs

# Create and migrate database
mix ecto.setup
```

### 4. Install Git Pre-commit Hooks (Recommended)

```bash
./.git-hooks/install.sh
```

This installs a pre-commit hook that runs fast quality checks (formatting, compilation, credo, sobelow) before each commit, catching issues early without the overhead of running the full test suite.

### 5. Start the development server

```bash
mix phx.server
```

### 6. Complete initial setup

Visit [http://localhost:4000/setup](http://localhost:4000/setup) to create the first organization and admin user.

## First Organization Setup

After running the setup wizard, you'll have:

- **Organization** - Your first tenant with a unique slug (e.g., `acme-corp`)
- **Admin User** - An administrator account with full permissions
- **Dashboard Access** - Available at `http://localhost:4000/<org-slug>`

## Quick Configuration

### Access Your Organization Dashboard

Navigate to `http://localhost:4000/<your-org-slug>` and log in with your admin credentials.

### Configure Email (Optional for Development)

In **development mode**, emails are captured locally:
- View emails at `http://localhost:4000/dev/mailbox`
- No SMTP configuration required

For **production**, configure SMTP per organization:
1. Go to `/<org-slug>/settings/configuration`
2. Scroll to "Email Settings"
3. Configure SMTP server, credentials, and from address

## Testing OAuth 2.0/OIDC

### Create an OAuth Application

1. Navigate to `/<org-slug>/oauth/applications`
2. Click "New Application"
3. Configure:
   - **Name**: Test App
   - **Redirect URIs**: `http://localhost:3000/callback`
   - **Scopes**: `openid profile email`
   - **Grant Types**: Authorization Code

4. Save and note your `client_id` and `client_secret`

### Test the Authorization Flow

```bash
# 1. Get the discovery document
curl http://localhost:4000/<org-slug>/.well-known/openid_configuration

# 2. Visit the authorization endpoint in your browser
http://localhost:4000/<org-slug>/oauth/authorize?client_id=YOUR_CLIENT_ID&response_type=code&scope=openid+profile+email&redirect_uri=http://localhost:3000/callback

# 3. After authorizing, exchange the code for tokens
curl -X POST http://localhost:4000/<org-slug>/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code" \
  -d "code=YOUR_AUTH_CODE" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "redirect_uri=http://localhost:3000/callback"
```

## Testing SAML 2.0

### Create a SAML Service Provider

1. Navigate to `/<org-slug>/saml/service_providers`
2. Click "New Service Provider"
3. Configure:
   - **Name**: Test SP
   - **Entity ID**: `https://test-sp.example.com`
   - **ACS URL**: `https://test-sp.example.com/saml/acs`
   - **Attributes**: Map user attributes (email, name, etc.)

### Get IdP Metadata

```bash
# Download your IdP metadata
curl http://localhost:4000/<org-slug>/saml/metadata > idp-metadata.xml
```

### Test SSO Flow

1. Configure your Service Provider with the IdP metadata
2. Initiate login from your SP
3. You'll be redirected to Authify's SSO endpoint
4. After authentication, you'll receive a signed SAML assertion

## Testing the Management API

### Create a Management API Application

1. Navigate to `/<org-slug>/oauth/applications`
2. Click "New Application"
3. Select **"Management API Application"** as the type
4. Select required scopes (e.g., `users:read`, `applications:write`)
5. Save the `client_id` and `client_secret`

### Get an Access Token

```bash
# Exchange credentials for an access token
curl -X POST http://localhost:4000/<org-slug>/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET"
```

### Make API Requests

```bash
# List users in your organization
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
     -H "Accept: application/json" \
     http://localhost:4000/<org-slug>/api/users

# Create a new OAuth application
curl -X POST http://localhost:4000/<org-slug>/api/applications \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "application": {
      "name": "My App",
      "redirect_uris": "https://myapp.com/callback",
      "scopes": "openid profile email"
    }
  }'
```

## Next Steps

- **[Architecture](Architecture)** - Understand the multi-tenant model and request flows
- **[Management API](Management-API)** - Explore the full API reference and authentication
- **[Operations](Operations)** - Deploy to production environments (Docker, Kubernetes)
- **[Security](Security)** - Harden your deployment with best practices
- **Interactive API Docs** - Visit `http://localhost:4000/docs` for Scalar UI with interactive examples

## Troubleshooting

### Database Connection Issues

```bash
# Verify MySQL is running
mysql -u root -p -e "SHOW DATABASES;"

# Check config/dev.exs database settings
# Ensure hostname, username, password, and database name are correct
```

### Asset Compilation Errors

```bash
# Reinstall node dependencies
cd assets && npm install && cd ..

# Rebuild assets
mix assets.build
```

### Port Already in Use

```bash
# Change the port in config/dev.exs
config :authify, AuthifyWeb.Endpoint,
  http: [port: 4001]  # Change from 4000 to another port
```

### Session/Login Issues

- Clear your browser cookies for localhost
- Verify `SECRET_KEY_BASE` is set correctly
- Check that the database migrations have run: `mix ecto.migrate`

### Test Failures

```bash
# Run the full test suite
mix test

# Run specific test files
mix test test/authify_web/controllers/api/

# Run previously failed tests
mix test --failed
```

For more help, see [Security](Security#troubleshooting) or [open an issue](https://github.com/authify/authify/issues).
