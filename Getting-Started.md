# Getting Started

This guide walks you through setting up and using Authify for the first time. It assumes you have already deployed Authify (if not, see the **[Operations Guide](Operations)** for deployment instructions).

## Prerequisites

- Authify instance running and accessible
- Database configured and migrations applied
- Access to the setup URL (e.g., `https://auth.yourcompany.com/setup`)

## Initial System Setup

When you first access your Authify instance, you'll need to complete the initial setup process. This only happens once and creates the foundation for your identity provider.

### Step 1: Access the Setup Page

Navigate to `/setup` on your Authify instance:

```
https://auth.yourcompany.com/setup
```

<!-- TODO: add a screenshot of the initial setup form -->

### Step 2: Configure System Settings

You'll see a setup form with two main sections: **System Configuration** and **Administrator Account**.

#### System Configuration

**Tenant Base Domain** (required):
- This is the base domain for organization subdomains
- Example: `authify.example.com`
- Organizations will be accessible at `{org-slug}.authify.example.com`

**Authify Domain** (optional):
- Custom domain for the global admin area
- Example: `admin.example.com`
- If not provided, the global admin area will be accessible at `authify-global.{tenant-base-domain}`
- You'll need to configure a CNAME record pointing to your Authify instance if you use a custom domain (in this case, `admin.example.com` → `authify-global.{tenant-base-domain}`)

#### Administrator Account

Create your global administrator account:
- **First Name** and **Last Name** - Your full name
- **Email Address** - This will be your login email (must be valid)
- **Password** - Must meet complexity requirements:
  - Minimum 8 characters
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one number
  - At least one special character

### Step 3: Complete Setup

Click **"Create Global Admin Account"** to complete the setup. You'll be redirected to the login page where you can sign in with your new credentials.

## Understanding the authify-global Organization

After setup, you'll have access to the **authify-global** organization. This is a special organization with unique capabilities:

### What is authify-global?

The `authify-global` organization is:
- **System-level management hub** - Controls instance-wide settings
- **Organization management** - Create and manage tenant organizations
- **Super admin home** - Only super admins have access
- **Not a tenant** - It doesn't function as a regular organization for OAuth/SAML

### Super Admin Capabilities

As a super admin in the authify-global organization, you can:

1. **Manage Organizations**
   - Create new tenant organizations
   - View all organizations and their statistics
   - Edit organization details (name, slug)
   - Delete organizations (with caution!)

2. **Configure Global Settings**
   - Toggle organization self-registration
   - Set site name and support email
   - Configure rate limit quotas (upper bounds for all organizations)
   - Manage the tenant base domain and email link domain

3. **View System Analytics**
   - Total users across all organizations
   - OAuth and SAML usage statistics
   - System-wide metrics and activity

4. **Manage Super Admins**
   - Invite additional super admin users
   - Manage global admin accounts

<!-- TODO: add a screenshot of the authify-global dashboard -->

### Accessing authify-global

**Via subdomain:**
```
https://authify-global.{your-tenant-base-domain}/
```

**Via custom domain (if configured):**
```
https://{your-authify-domain}/
```

**Via path:**
```
https://{your-domain}/authify-global/
```

## Creating Your First Organization

Organizations are isolated tenants that can each have their own users, OAuth applications, and SAML service providers.

### Step 1: Navigate to Organizations

From the authify-global dashboard:
1. Click **"Organizations"** in the sidebar
2. Click **"New Organization"** button

<!-- TODO: add a screenshot of the new organization form -->

### Step 2: Fill in Organization Details

**Name** (required):
- Display name for the organization
- Example: "Acme Corporation"
- Can be changed later

**Slug** (required):
- URL-friendly identifier
- Example: "acme-corp"
- Used in subdomains: `acme-corp.authify.example.com`
- Must be unique across all organizations
- **Cannot be changed after creation**

**Description** (optional):
- Internal notes about the organization
- Not visible to organization members

### Step 3: Configure Initial Organization Settings

After creating the organization, navigate to its settings:

1. Go to the organization's dashboard: `/{org-slug}/dashboard`
2. Click **"Settings"** in the sidebar
3. Click **"Configuration"** tab

Key settings to configure:

**Feature Toggles:**
- Enable/disable OAuth/OIDC
- Enable/disable SAML
- Enable/disable user invitations

**Email Settings** (required for invitations and password resets):
- SMTP server and port
- SMTP credentials (encrypted at rest)
- From email address and name
- Email link domain (for links in emails)

**Rate Limiting:**
- Configure per-scope limits (auth, oauth, saml, api)
- Limits cannot exceed super admin quotas
- Helps prevent abuse and resource exhaustion

<!-- TODO: add a screenshot of organization configuration page -->

## Adding Users to an Organization

There are two ways to add users to an organization:

### Method 1: User Invitations (Recommended)

Invitations send an email with a secure link that allows users to set their password and verify their email automatically.

1. Navigate to the organization dashboard: `/{org-slug}/dashboard`
2. Click **"Users"** in the sidebar
3. Click **"Invite User"** button
4. Enter the user's email address
5. Select their role:
   - **Admin** - Can manage users, applications, and organization settings
   - **User** - Can view assigned applications and manage their own profile
6. Click **"Send Invitation"**

<!-- TODO: add a screenshot of the invite user form -->

**Requirements:**
- Organization must have SMTP configured
- User invitations must be enabled in organization settings
- Invitation links expire after 24 hours

### Method 2: Direct User Creation

Creates users directly without sending an invitation email. Users will need to verify their email separately.

1. Navigate to `/{org-slug}/users`
2. Click **"New User"** button
3. Fill in user details (first name, last name, email, password)
4. Select their role
5. Click **"Create User"**

**Note:** Users created this way will need to verify their email via a verification link sent separately.

### An Important Note about Users
- Users are scoped to a **single organization**
  - This means that the same email can exist in multiple tenant organizations (or even be a super admin for `authify-global), each as separate accounts
- Users must log in to the correct organization URL (e.g., `acme-corp.authify.example.com`) or they must specify the org slug in the login form

## Creating OAuth Applications

OAuth applications allow your services to authenticate users via OAuth 2.0/OpenID Connect.

### Step 1: Navigate to Applications

From the organization dashboard:
1. Click **"OAuth Applications"** in the sidebar
2. Click **"New Application"** button

<!-- TODO: add a screenshot of new OAuth application form -->

### Step 2: Configure the Application

**Basic Information:**
- **Name** - Display name for your application (e.g., "My Web App")
- **Description** (optional) - Internal notes

**OAuth Configuration:**
- **Redirect URIs** - Whitelist of allowed redirect URIs (one per line)
  - This is where Authify will send users after authentication
  - Example: `https://myapp.com/auth/callback`
  - Must match exactly during OAuth flow
- **Grant Types** - Select which OAuth flows to enable:
  - Authorization Code (recommended for web apps)
  - Client Credentials (for machine-to-machine)
  - Refresh Token (for long-lived sessions)
- **Scopes** - Space-separated list of allowed scopes
  - Example: `openid profile email`
  - Common scopes: `openid`, `profile`, `email`

**Application Type:**
- **Standard Application** - Regular OAuth app for user authentication
- **Management API Application** - For programmatic API access (see [Management API](Management-API))

### Step 3: Save and Retrieve Credentials

After creating the application:
1. **Client ID** - Public identifier (safe to embed in client-side code)
2. **Client Secret** - Secret key (shown only once, store securely!)

<!-- TODO: add a screenshot of the application credentials page -->

### Testing Your OAuth Application

Use the discovery endpoint to get configuration:

```bash
curl https://{org-slug}.authify.example.com/.well-known/openid_configuration
```

See the [Architecture](Architecture) guide for detailed OAuth flow information.

## Creating SAML Service Providers

SAML service providers allow enterprise SSO integration for SAML 2.0 compatible applications.

### Step 1: Navigate to SAML Providers

From the organization dashboard:
1. Click **"SAML Providers"** in the sidebar
2. Click **"New Service Provider"** button

<!-- TODO: add a screenshot of new SAML provider form -->

### Step 2: Configure the Service Provider

**Basic Information:**
- **Name** - Display name (e.g., "GitLab Enterprise")
- **Description** (optional) - Internal notes

**SAML Configuration:**
- **Entity ID** - Unique identifier for the SP
  - Example: `https://gitlab.example.com/saml`
  - Must match the EntityID in the SP's metadata
- **ACS URL** - Assertion Consumer Service URL
  - This is an endpoint on **your** application that receives SAML responses
  - Example: `https://gitlab.example.com/users/auth/saml/callback`
  - Authify sends SAML responses to this URL after authentication
- **SLO URL** (optional) - Single Logout URL for coordinated logout
  - Also an endpoint on **your** application
  - Example: `https://gitlab.example.com/users/auth/saml/slo`
  - If provided, Authify will send logout requests here when users log out

**Attribute Mapping:**
- Map user attributes to SAML assertion attributes
- Common mappings:
  - `email` → user email address
  - `first_name` → user's first name
  - `last_name` → user's last name
  - `name` → full name

### Step 3: Get IdP Metadata

After creating the service provider, you'll need to provide your IdP metadata to the service provider:

**Metadata URL:**
```
https://{org-slug}.authify.example.com/saml/metadata
```

Download and provide this XML metadata to your service provider (e.g., GitLab, Grafana, etc.).

### Step 4: Configure Certificate (Optional)

Authify automatically generates a self-signed certificate for SAML signing. To use a custom certificate:

1. Navigate to `/{org-slug}/settings`
2. Click **"Certificates"**
3. Click **"Generate New Certificate"** or upload your own
4. Click **"Activate"** to make it the active signing certificate
5. Update your service providers with the new IdP metadata

<!-- TODO: add a screenshot of certificate management page -->

## Managing Groups

Groups serve two purposes in Authify:
1. **Organize users** - Group users by team, department, or project
2. **Control application access** - Manage which users can see and access specific OAuth applications on their dashboard

### Creating a Group

1. Navigate to `/{org-slug}/groups`
2. Click **"New Group"**
3. Enter a name (e.g., "Engineering Team")
4. Add a description (optional)
5. Click **"Create Group"**

After creating the group, you can:
- Add users to the group
- Add OAuth applications to the group (users in the group will see these apps on their dashboard)

<!-- TODO: add a screenshot of groups page -->

**Benefits:**
- Users only see applications they're allowed to access
- Organize users by team, department, or project
- Simplify the user experience for large organizations
- Manage group memberships via the UI or Management API

## User Self-Service Features

Regular users (non-admins) have access to self-service features:

### User Dashboard

Users can access their dashboard at:
```
https://{org-slug}.authify.example.com/user/dashboard
```

Features:
- View assigned applications (based on groups)
- Launch applications via single sign-on
- Manage profile information
- Change password
- Generate Personal Access Tokens

<!-- TODO: add a screenshot of user dashboard -->

### Profile Management

Users can update their own profile:
1. Click their name in the top-right corner
2. Select **"Profile"**
3. Edit first name, last name, or email
4. Click **"Update Profile"**

### Password Management

Users can change their password:
1. Navigate to their profile
2. Click **"Change Password"** tab
3. Enter current password
4. Enter new password (must meet complexity requirements)
5. Confirm new password
6. Click **"Update Password"**

### Password Reset

If users forget their password:
1. Visit the login page
2. Click **"Forgot your password?"**
3. Enter their email address
4. Click **"Send reset instructions"**
5. Check email for reset link (valid for 24 hours)
6. Follow the link and set a new password

**Requirements:**
- Organization must have SMTP configured
- Email link domain must be set in organization settings

## Next Steps

Now that you've set up your first organization and configured applications, explore these resources:

- **[Management API](Management-API)** - Automate organization and user management
- **[Architecture](Architecture)** - Understand the multi-tenant model and protocols
- **[Operations](Operations)** - Production deployment, scaling, and troubleshooting
- **[Security](Security)** - Harden your deployment and manage certificates
- **[Roadmap](Roadmap)** - See what features are planned

## Common Tasks

### Adding a Super Admin

1. Log in to authify-global as a super admin
2. Navigate to `Users`
3. Click **"Invite User"**
4. Select role: **"Super Admin"**
5. Send invitation

### Disabling Organization Self-Registration

By default, organization self-registration is disabled. To change this:

1. Log in to authify-global as a super admin
2. Navigate to `Settings` → `Configuration`
3. Toggle **"Allow Organization Registration"**
4. Click **"Update Configuration"**

### Configuring Rate Limits

**Global Quotas (Super Admin):**
1. Log in to authify-global
2. Navigate to `Settings` → `Configuration` → `Rate Limits`
3. Set quotas for each scope (auth, oauth, saml, api)
4. These act as upper bounds for all organizations

**Organization Limits (Org Admin):**
1. Navigate to `/{org-slug}/settings/configuration`
2. Scroll to **"Rate Limits"**
3. Set limits for each scope (cannot exceed global quotas)
4. Click **"Update Configuration"**

### Viewing Analytics

**System-wide (Super Admin):**
1. Log in to authify-global
2. Navigate to `Analytics`
3. View total users, organizations, OAuth/SAML usage

**Organization-specific (Org Admin):**
1. Navigate to `/{org-slug}/analytics`
2. View organization-specific metrics

## Troubleshooting

### Can't Access /setup

**Problem:** Redirected to login when accessing `/setup`

**Solution:** The system has already been set up. Log in with your admin credentials at `/login?org_slug=authify-global`

### SMTP Errors

**Problem:** Invitations or password resets fail to send

**Solution:**
1. Verify SMTP settings in organization configuration
2. Test SMTP credentials with your email provider
3. Check that firewall allows outbound SMTP traffic
4. Review application logs for detailed error messages

### Users Can't Log In

**Problem:** Users receive "invalid credentials" error

**Solution:**
1. Verify they're logging in to the correct organization URL
2. Check that their account exists in that organization
3. If they were invited, ensure they completed the invitation flow
4. Try password reset if they may have forgotten their password

### Application Not Showing Up

**Problem:** Users can't see an OAuth application on their dashboard

**Solution:**
1. Verify the application is assigned to a Group
2. Confirm the user is a member of that Group
3. Check that OAuth is enabled in organization settings

For more troubleshooting help, see the [Operations Guide](Operations#troubleshooting) or [open an issue](https://github.com/authify/authify/issues).