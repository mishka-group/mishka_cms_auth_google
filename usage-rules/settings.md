# Settings

Each is per site, on the Security tab, in the "Sign-in methods" table.

| Key | Type | Default | What it changes |
|---|---|---|---|
| `auth.providers.google.enabled` | boolean (the core's) | `false` | offers Google on the site |
| `auth.providers.google.client_id` | string | empty | the client ID of the site's OAuth client |
| `auth.providers.google.client_secret` | secret | empty | its client secret, stored sealed and never shown again |

The OAuth client is made in the Google Cloud console (APIs & Services, Credentials, OAuth client ID, type **Web application**), with the redirect address `<site address>/api/auth/user/provider/callback`.
