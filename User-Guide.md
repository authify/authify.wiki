# User’s Guide

For everyday Authify users: how to sign in, keep your account safe, and launch your apps.

## Find your sign-in page
- Use your organization’s address: `https://{org-slug}.{your-domain}` (e.g., `acme.authify.example.com`).
- If you see a chooser, pick or type your organization name/slug first.

## Sign in
1. Go to your organization’s address.
2. Enter your email and password.
3. If asked, complete the second step (see “Extra verification”).
4. You’ll land on your dashboard with the apps you’re allowed to use.

> TODO: add a screenshot of the login page.

## Extra verification (MFA)
Your org may ask for a second step. You can set up either (or both):

- **Passkey or security key** (Touch ID/Face ID/Windows Hello, or a hardware key like YubiKey).
- **Authenticator app codes** (6-digit codes from an app like 1Password, Google Authenticator, Authy).

### Add a passkey or security key
- Go to **Profile → Security → Security keys**.
*- Click **Add** and follow the browser prompt (use your device or a hardware key).
- Name it so you recognize it later.
- To remove it, use the list on the same page.

### Add authenticator app codes
- Go to **Profile → Security → Authenticator app** (or MFA).
- Scan the QR code with your app, then enter the 6-digit code to confirm.
- Save the backup codes shown after you finish.
- To turn it off, use the same page.

### Tips
- Keep two methods if you can (e.g., a passkey and app codes) so you have a backup.
- If you lose all methods, ask an org admin to help you regain access.

## Your dashboard (launch apps)
- Go to **User Dashboard** (link in the header) to see apps you can use.
- Click an app to launch; access is based on the groups your admin put you in.
> TODO: add a screenshot of the dashboard.

## Manage your account
- **Profile**: View your name and primary email; resend email verification if needed.
- **Edit profile**: Update your name or primary email.
- **Change password**: Requires your current password.
- **Emails**: Add another email, resend verification, set a verified email as primary, or remove non-primary emails.
- **Personal access tokens** (if enabled): Create a token, copy it once (shown only at creation), delete when not needed.

## Forgot your password?
- Click **Forgot your password?** on the login page.
- Enter your email; if an account exists, you’ll get a reset link.
- Use the link to set a new password, then sign in.

## Sign out
- Use **Sign out** in the menu. This ends your session (and will attempt to log you out of connected SSO apps when possible).

## Troubleshooting
- **Wrong org / can’t find sign-in page:** Make sure you’re on your org’s address (the right subdomain). Ask your admin if unsure.
- **My passkey isn’t offered:** Use the same browser/profile and ensure the key or device is present; try your password plus app code, then re-add the passkey.
- **My 6-digit codes fail:** Check your phone’s time is correct and that you’re using the code for this account. Use a backup code or contact an admin if locked out.
- **I keep being asked for the code:** The “remember this device” trust may have expired or been revoked; complete the code once and recheck “remember” if offered.
- **An app is missing:** Ask your admin to add you to the right group or assign the app.

For more help, contact your organization administrator. If you suspect a product bug, report it through your admin or the main project issue tracker.
