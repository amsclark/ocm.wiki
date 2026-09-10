# Single Sign-On

OCM can hand sign-in over to your identity provider using OpenID Connect. A
user who signs in this way has no password in OCM at all: they click a button on
the sign-in page, authenticate at Google, Microsoft, or whatever you run, and
come back signed in.

Three providers are supported:

* **Google Workspace**
* **Microsoft Entra ID** (formerly Azure AD)
* **Any other OpenID Connect provider** — Keycloak, Okta, Authentik, Auth0,
  Ping, and so on

SSO is off until you configure it. While it is off, the button does not appear
and the sign-in endpoints answer 404, so a deployment that does not use it looks
from the outside like a build without the feature.

## What it does and does not do

It **replaces** the password for the accounts you switch over. It does not add a
second step to a password. For a second step on top of a password, see
[Multi-Factor Authentication](Multi-Factor-Authentication) — and note that MFA
inside OCM is skipped for an SSO account, because the provider is what decides
how strongly that person authenticated.

It **never creates an account.** Somebody who can sign in at your provider but
has no account in OCM is refused. Provisioning stays a deliberate act by an
administrator.

Accounts are matched one at a time, or in bulk by email domain — see *Automatic
binding* below.

## Before you start

You need HTTPS. The flow carries a client secret and decides which signing key
to trust over the same connection, so both are readable and rewritable over
plain HTTP. OCM refuses to run the flow against an `http://` provider.

You also need OCM to know its own address, because it has to tell the provider
where to send the user back. It works this out from the request, which is wrong
when a reverse proxy is in front. Set the `canonical_url` setting to fix it:

```sql
INSERT INTO settings (label, value)
  VALUES ('canonical_url', 'https://ocm.example.org')
  ON DUPLICATE KEY UPDATE value = 'https://ocm.example.org';
```

No scheme other than `https` is accepted there. Restart nothing; it is read per
request.

## Step 1 — find your redirect URI

Open **System > Settings**, go to the **Single Sign-On** section, and copy the
read-only **Redirect URI to register at the provider** field. It looks like:

```
https://ocm.example.org/cms/services/sso/callback.php
```

Register that exact string at the provider. A mismatch of one character —
including a trailing slash — is refused by the provider, and correctly so.

If the field shows the wrong host or the wrong port, set `canonical_url` as
above and reload the page.

## Step 2 — register the application at the provider

### Google Workspace

1. In the Google Cloud console, **APIs & Services > Credentials > Create
   credentials > OAuth client ID**.
2. Application type **Web application**.
3. Add your redirect URI under *Authorised redirect URIs*.
4. Copy the **Client ID** and **Client secret**.

You do not need to enter an issuer; OCM pins it to
`https://accounts.google.com`.

Optionally set **Google Workspace Domain** in OCM to your Workspace domain. That
adds Google's `hd` parameter, which stops a personal Google account from even
reaching the consent screen. It is a hint Google honours, not something OCM can
verify, so it is not a substitute for the checks below — but it makes the
experience clearer for users.

### Microsoft Entra ID

1. **Entra admin centre > App registrations > New registration**.
2. Redirect URI: platform **Web**, then your redirect URI.
3. Copy the **Application (client) ID** and the **Directory (tenant) ID**.
4. **Certificates & secrets > New client secret**. Copy the value now; Entra
   does not show it again.
5. Under **API permissions**, the delegated `openid`, `profile` and `email`
   scopes are enough. No admin consent is needed for those.

Put the tenant ID in OCM's **Microsoft Entra ID Directory (Tenant) ID** field.
OCM builds the v2.0 issuer from it:
`https://login.microsoftonline.com/<tenant>/v2.0`. The v1.0 endpoint is not
supported, on purpose — it issues tokens with a different issuer and different
claim shapes, and pinning the version means the verifier never has to guess
which one it is looking at.

### Any other OpenID Connect provider

1. Register a **confidential** client that uses the authorization-code flow.
2. Set its redirect URI to yours.
3. Copy the client ID and secret.
4. Find the issuer. It is the value the provider publishes as `issuer` in its
   discovery document — for Keycloak, `https://sso.example.org/realms/staff`.

Put the issuer in OCM's **Issuer URL** field.

OCM finds everything else at `<issuer>/.well-known/openid-configuration`. If
your provider publishes it somewhere else, put the full URL in **Discovery
URL**. Leave that field blank otherwise.

## Step 3 — fill in the settings

**System > Settings**, the **Single Sign-On** section:

| Field | Notes |
|---|---|
| Offer Single Sign-On on the Login Page | The switch. Leave it off until the rest is filled in. |
| Identity Provider | Google Workspace, Microsoft Entra ID, or Other. |
| Client ID | From the provider. |
| Client Secret | Write-only. See below. |
| Directory (Tenant) ID | Entra only. |
| Google Workspace Domain | Google only. |
| Issuer URL | Other providers only. |
| Discovery URL | Only when the provider does not use the standard path. |
| Bind an Account Automatically on First Sign-In | Off by default. See below. |
| Email Domains Allowed to Bind | Required for automatic binding. |

The **client secret field is write-only.** It renders empty every time, and
saving the page without retyping it leaves the stored secret alone. The line
under it says whether one is stored. That is deliberate: a form that can blank a
credential by being submitted is a form that blanks credentials by accident.

To clear it on purpose, turn SSO off, or use SQL.

The line at the top of the section tells you where you stand. Until everything
needed is present it says why not:

| Reason | What is missing |
|---|---|
| `sso_disabled` | the switch is off |
| `bad_provider` | no provider chosen |
| `missing_tenant_id` | Entra with no tenant ID |
| `missing_issuer` | no issuer, or no discovery URL |
| `missing_client_credentials` | no client ID, or no client secret |
| `insecure_issuer` | the issuer or discovery URL is not `https` |
| `sso_schema_missing` | the database upgrade has not run |

Save, then reload the sign-in page in a private window. The button should be
there.

## Step 4 — switch an account over

**Do not switch your own administrator account over first.** If something is
wrong with the configuration you will have locked yourself out. Use a test
account, confirm it signs in, and only then move the rest.

For each account:

1. **System > Users**, open it.
2. In the **Security Level** cell, set **Sign-in Method** to *Single sign-on*.
3. Fill in **Identity Provider Subject** with the provider's stable identifier
   for that person — the `sub` claim. In Entra it is the object ID as seen by
   your application; in Google it is a long number. It is not the email address.
4. Save.

Saving with the method set to *Single sign-on* clears that account's password
and its password-expiry date, so there is no second way in to forget about.

The line under the fields tells you what OCM will do with what you entered.

Two accounts may not carry the same subject. The form refuses the second one and
records `user.sso_subject_rejected` in the audit log, rather than leaving you
with two accounts one identity can open, whichever comes back first.

Finding every user's subject by hand does not scale. That is what automatic
binding is for.

## Automatic binding

With **Bind an Account Automatically on First Sign-In** on, a user whose subject
OCM has never seen is matched to an existing account by the **verified** email
address in the token. On a match, OCM stores the subject, sets the method to
single sign-on, and clears the password — the same thing you would have done by
hand.

It is refused unless all of these hold:

* The provider marked the address verified. An unverified address is a claim
  the provider is not standing behind.
* The address's domain is in **Email Domains Allowed to Bind** (space or comma
  separated).
* Exactly one **enabled** account has that address and does not already carry a
  subject of its own.

**A blank domain list refuses every bind.** Reading blank as "any domain" would
mean an administrator who turned the switch on and left the next field alone had
accepted every address their provider is willing to assert — which for a
multi-tenant provider is every address in the world.

The usual way to roll this out:

1. Turn automatic binding on and list your own email domains.
2. Tell staff to use the new button.
3. When the list of accounts still on passwords is short enough, turn automatic
   binding back off.

Every bind is in the audit log as `sso.autobind`.

## What OCM checks on the way back

Every one of these has to pass before a session is created:

* the state value matches the one stored for this browser, and is used once
* the ID token's signature verifies against a key from the provider's JWKS,
  found by `kid`
* the algorithm is `RS256`, compared as a constant — an allowlist of length
  one. An `HS256` token, the classic way to make a token verify against a
  public value, is refused, and so is a key the JWKS does not mark as a signing
  key. Providers that only offer ES256 or PS256 are not supported.
* the issuer matches exactly, and the discovery document's own issuer matches
  the configured one
* the audience is this client ID, and any `azp` claim is too
* the token has not expired
* the nonce matches the one stored for this redirect
* PKCE: the authorization code is exchanged with the verifier held server-side,
  so an intercepted code alone is not enough
* the subject resolves to exactly one enabled account whose method is single
  sign-on

The state, nonce and verifier live in the `pika_sso_oidc_state` table, keyed on
the session id, and are deleted the moment the callback reads them. That is what
makes a replayed authorization code fail. Abandoned rows expire after ten
minutes.

Whatever fails, the user sees one message and no detail. The reason goes to the
audit log and the PHP error log. Being specific in the browser would answer
questions for anybody who can reach the callback: whether an address is a user
here, whether an account is disabled, whether it has been moved to SSO.

## Signing out

By default the button signs the user out of OCM only. The provider still holds
a live session, so clicking sign-in again returns them straight to OCM without
a prompt. On a shared machine that means the next person at the keyboard gets
the previous person's account.

Turn on **End the Provider Session on Sign-Out** in the Single Sign-On section
of **System > Settings** to also send the browser to the provider to sign out
there.

**Register the return address at the provider first.** The provider will only
send the user back to a URL it has been told about in advance. If you skip this
step, the user sees the provider's error page instead of the OCM login page.

* **Microsoft Entra ID.** App registration > **Authentication** > **Front-channel
  logout URL** and the **Redirect URIs** list. Add your OCM address with a
  trailing slash, for example `https://ocm.example.org/cms/`.
* **Any other provider.** Add the same address to whatever the provider calls
  its post-logout redirect URI list.

What it does:

* Only accounts whose `auth_method` is `sso` are sent to the provider. A
  password account signs out exactly as before.
* The endpoint is read from `end_session_endpoint` in the provider's discovery
  document. **Google publishes none**, so a Google Workspace deployment ignores
  this setting and signs out locally. Google's own sign-out URL would sign the
  user out of Gmail, Drive and everything else, which is not what a case
  management system should do to somebody's whole account.
* The return address is built from the `canonical_url` setting, not from the
  browser's `Host` header, so it always matches the value you registered.
* If the provider is unreachable, or publishes no end-session endpoint, sign-out
  falls back to the local one. Nothing stops somebody signing out.

Each redirect is recorded in the audit log as `sso.logout.redirect`.

Leave this off if the same provider signs people in to other applications and
you do not want an OCM sign-out to sign them out of those too.

## When it does not work

Read the audit log first: **System > Audit Log**, action `sso.login.failure`.
The `reason` field says what happened.

| Reason | Cause |
|---|---|
| `provider_error` | the provider refused before coming back; its own message is in the details |
| `missing_code_or_state` | something reached the callback that was not a real redirect |
| `no_handshake_state` | the handshake expired, or the code was already used |
| `state_mismatch` | the redirect belongs to a different session |
| `discovery_incomplete`, `discovery_issuer_mismatch`, `jwks_unavailable` | the discovery URL is wrong, the document is incomplete, or its issuer does not match the configured one |
| `insecure_endpoint` | the discovery document points at an `http://` endpoint |
| `token_endpoint_refused` | the provider rejected the code exchange — usually a wrong client secret or an unregistered redirect URI |
| `no_id_token` | the client is not configured for OpenID Connect, only OAuth |
| `malformed_token`, `bad_json` | what came back was not a JWT |
| `unknown_signing_key`, `bad_signing_key`, `key_not_for_signing`, `bad_signature`, `bad_algorithm` | the token did not verify |
| `bad_issuer`, `bad_audience`, `bad_authorized_party`, `bad_nonce`, `missing_sub_claim` | a claim did not match |
| `expired_token`, `missing_expiry`, `token_not_yet_valid`, `token_issued_in_future` | the token's timestamps did not hold |
| `http_failed`, `http_status` | OCM could not reach the provider |
| `no_matching_user` | no account carries that subject, and binding did not apply |
| `autobind_domain_not_allowed`, `autobind_no_match`, `autobind_ambiguous`, `autobind_no_verified_email` | binding was refused, and why |
| `account_disabled` | the account exists but is disabled |
| `auth_method_not_sso` | the account carries the subject but its method is still Password |
| `duplicate_sso_subject` | two accounts carry that subject |

A `login.failure` with reason `auth_method_sso` is the other direction: somebody
tried the password form for an account that has moved to single sign-on. That is
refused, with the same message a wrong password gets.

The sign-in endpoints answering **404** means `pl_sso_ready()` says no. Reload
**System > Settings** and read the status line at the top of the Single Sign-On
section.

## Recovering an administrator who is locked out

If the provider is down, or the configuration is broken, and every
administrator account has moved to SSO, put one back on a password with SQL:

```sql
UPDATE users
   SET auth_method = 'password',
       password = '$2y$...',
       password_expire = 0
 WHERE username = 'admin';
```

Generate the hash on the server, not anywhere else:

```
php -r 'echo password_hash("a long passphrase you just made up", PASSWORD_DEFAULT), "\n";'
```

Then sign in with the password form and fix the configuration.

## Settings reference

These are rows in the `settings` table. All of them except the last have a field
on the Single Sign-On section of **System > Settings**.

| Setting | Meaning |
|---|---|
| `sso_enabled` | `1` or `0` |
| `sso_provider` | `google`, `entra`, `generic`, or blank |
| `sso_client_id` | |
| `sso_client_secret` | |
| `sso_tenant_id` | Entra |
| `sso_hosted_domain` | Google |
| `sso_issuer_url` | generic |
| `sso_discovery_url` | optional override |
| `sso_autobind_by_email` | `1` or `0` |
| `sso_autobind_domains` | space or comma separated |
| `sso_single_logout` | `1` or `0`. Sign out at the provider as well. See [Signing out](#signing-out). |
| `sso_allow_insecure_transport` | **no field, and do not set it.** It allows an `http://` provider, and exists so an automated test can stand up a local one. |

---

See also: [Multi-Factor Authentication](Multi-Factor-Authentication),
[Admin Manual - Authorization](Admin-Manual---Authorization).

[OCM Admin Manual](OCM-Admin-Manual)
