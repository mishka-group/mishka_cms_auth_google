# Mishka CMS Auth Google usage rules

For who builds on Mishka CMS Auth Google inside a Mishka CMS: a host, a plugin or another extension.

The package adds Sign in with Google to every site. It is one `mishka_installer` plugin on `auth:providers`, started by its
application; a host adds the dependency and nothing else. Each site switches it on and sets its own keys. It has no
resource, table, route or page: the core signs the person in and keeps the account.

## Rules

- Do not call the plugin to sign somebody in: the core does, at `/api/auth/user/provider/google/request`.
- A site offers Google only with `auth.providers.google.enabled` on and both keys set. On the master site a master alone sets them.
- Only an email Google says is verified signs in. A master is never made by a first sign-in.
- Whether a first sign-in makes an account is the core's `auth.social.register` and the site's registration rules.
- The client secret is a `:secret` setting: never read it into a log, an event or a job.

## More

- [usage-rules/events.md](usage-rules/events.md): the events.
- [usage-rules/settings.md](usage-rules/settings.md): the settings.
