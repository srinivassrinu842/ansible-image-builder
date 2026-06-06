# Role: redhat.insights_image_builder.auth

This role manages authentication against the Red Hat Single Sign-On (SSO) Portal. It parses authentication credentials (offline portal token or service account client credentials) and registers the active OAuth token.

## Role Variables
* **`insights_offline_token`**: Portal offline access token.
* **`insights_client_id`**: Service Account Client ID.
* **`insights_client_secret`**: Service Account Client Secret.

## Outputs
* **`insights_access_token`**: Registered OAuth2 token used by all other roles to authorize API requests.
