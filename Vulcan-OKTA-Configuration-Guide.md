# Okta OIDC Setup Guide for Vulcan

## Working Environment Variables Configuration

Based on a proven working setup, here's the complete configuration for Okta authentication:

```bash
# Core OIDC Settings
VULCAN_ENABLE_LDAP=false
VULCAN_ENABLE_OIDC=true
VULCAN_OIDC_PROVIDER_TITLE=OKTA

# Okta Domain and URLs
VULCAN_OIDC_HOST=your-domain.okta.com
VULCAN_APP_URL=https://your-vulcan-app.com

# Okta OAuth2 Endpoints (using default authorization server)
VULCAN_OIDC_ISSUER_URL=https://your-domain.okta.com/oauth2/default
VULCAN_OIDC_AUTHORIZATION_URL=https://your-domain.okta.com/oauth2/default/v1/authorize
VULCAN_OIDC_TOKEN_URL=https://your-domain.okta.com/oauth2/default/v1/token
VULCAN_OIDC_USERINFO_URL=https://your-domain.okta.com/oauth2/default/v1/userinfo
VULCAN_OIDC_JWKS_URI=https://your-domain.okta.com/oauth2/default/v1/keys

# Client Configuration
VULCAN_OIDC_CLIENT_ID=your-okta-client-id
VULCAN_OIDC_CLIENT_SECRET=your-okta-client-secret
VULCAN_OIDC_REDIRECT_URI=https://your-vulcan-app.com/users/auth/oidc/callback

# Optional: Force re-authentication with 2FA
# Add this to vulcan.yml under oidc.args section:
# prompt: 'login'
```

## Kubernetes ConfigMap Example

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: vulcan-oidc-config
data:
  VULCAN_ENABLE_LDAP: "false"
  VULCAN_ENABLE_OIDC: "true"
  VULCAN_OIDC_PROVIDER_TITLE: "OKTA"
  VULCAN_OIDC_HOST: "your-domain.okta.com"
  VULCAN_APP_URL: "https://your-vulcan-app.com"
  VULCAN_OIDC_ISSUER_URL: "https://your-domain.okta.com/oauth2/default"
  VULCAN_OIDC_AUTHORIZATION_URL: "https://your-domain.okta.com/oauth2/default/v1/authorize"
  VULCAN_OIDC_USERINFO_URL: "https://your-domain.okta.com/oauth2/default/v1/userinfo"
  VULCAN_OIDC_TOKEN_URL: "https://your-domain.okta.com/oauth2/default/v1/token"
  VULCAN_OIDC_REDIRECT_URI: "https://your-vulcan-app.com/users/auth/oidc/callback"
  VULCAN_OIDC_JWKS_URI: "https://your-domain.okta.com/oauth2/default/v1/keys"
```

## Okta Application Setup

1. **Create Application in Okta Admin Console**:
   - Application type: `Web`
   - Grant type: `Authorization Code`
   - Sign-in redirect URIs: `https://your-vulcan-app.com/users/auth/oidc/callback`
   - Sign-out redirect URIs: `https://your-vulcan-app.com/`
   - Controlled access: Configure based on your organization's needs

2. **Important Notes**:
   - Using `/oauth2/default` authorization server is recommended
   - Ensure your Okta app has the correct redirect URI that matches exactly
   - The redirect URI must use HTTPS in production

## Fixing 2FA Re-authentication Issues

If users are not being prompted for 2FA on subsequent logins, add a custom `vulcan.yml`:

```yaml
defaults: &defaults
  oidc:
    enabled: true
    strategy: :openid_connect
    title: "OKTA"
    args:
      name: :oidc
      scope:
      - :openid
      - :email
      - :profile
      uid_field: 'sub'
      response_type: :code
      # Force re-authentication with 2FA
      prompt: 'login'
      issuer: <%= ENV['VULCAN_OIDC_ISSUER_URL'] %>
      client_auth_method: :secret
      client_signing_alg: :RS256
      nonce: <%= proc { SecureRandom.hex(32) } %>
      client_options:
        port: 443
        scheme: https
        host: <%= ENV['VULCAN_OIDC_HOST'] %>
        identifier: <%= ENV['VULCAN_OIDC_CLIENT_ID'] %>
        secret: <%= ENV['VULCAN_OIDC_CLIENT_SECRET'] %>
        redirect_uri: <%= ENV['VULCAN_OIDC_REDIRECT_URI'] %>
        authorization_endpoint: <%= ENV['VULCAN_OIDC_AUTHORIZATION_URL'] %>
        token_endpoint: <%= ENV['VULCAN_OIDC_TOKEN_URL'] %>
        userinfo_endpoint: <%= ENV['VULCAN_OIDC_USERINFO_URL'] %>
        jwks_uri: <%= ENV['VULCAN_OIDC_JWKS_URI'] %>
        # For proper logout (optional)
        end_session_endpoint: https://your-domain.okta.com/oauth2/default/v1/logout
        post_logout_redirect_uri: <%= ENV['VULCAN_APP_URL'] %>

development:
  <<: *defaults

production:
  <<: *defaults
```

## Troubleshooting

### Users not prompted for 2FA
- Add `prompt: 'login'` to force re-authentication
- Clear browser cookies for the Okta domain
- Ensure Okta policies require 2FA for the application

### Login redirect issues
- Verify the redirect URI matches exactly (including trailing slashes)
- Check that VULCAN_APP_URL is set correctly
- Ensure HTTPS is used in production

### Session timeout issues
- Check `Settings.local_login.session_timeout` configuration
- Verify Devise `:timeoutable` is configured properly
- Consider Okta session lifetime settings