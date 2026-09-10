# Multi-Factor Authentication

OCM supports time-based one-time passwords (TOTP): the six-digit code that apps
like Google Authenticator, Microsoft Authenticator, Aegis, FreeOTP and 1Password
produce. A user with MFA turned on needs their password **and** a current code.

There is no SMS option and no email option. Both are weaker than an
authenticator app, and neither is worth the cost of running it.

MFA is off for every account until an administrator turns it on. There is no
global switch that turns it on for everybody at once; it is a per-account
setting, so you can pilot it with a few staff first.

## Turning it on for a user

1. Go to **System > Users** and open the account.
2. In the **Security Level** cell, set **Multi-Factor Authentication** to
   **Yes**.
3. Save.

The line under the menu tells you where the account stands: *Off*, *On. An
authenticator is enrolled*, or *On. The next sign-in asks this user to enrol an
authenticator*.

Nothing is stored yet. The account has no device and no secret; it only has the
requirement.

The next time that user signs in with their password, they land on an
enrollment page instead of the application. They cannot skip it: every other
page redirects back to it until enrollment finishes.

## What the user does

The enrollment page shows a secret key and asks for a code.

1. Open the authenticator app.
2. Add an account by typing the key in. (There is no QR code. Generating one
   needs a barcode library, and the public build has no third-party
   dependencies on purpose.)
3. Type the six-digit code the app shows into the page and submit.

The code is checked before anything is stored. A wrong code stores nothing and
the page asks again. A right code finishes enrollment, and the user is signed
in.

From then on the login page asks for the code alongside the password.

## Resetting a lost device

A user who has lost their phone cannot sign in and cannot fix it themselves.
An administrator does it:

1. **System > Users**, open the account.
2. Set **Multi-Factor Authentication** to **Reset**.
3. Save.

That drops the stored secret and keeps the requirement, so the user enrolls a
new device on their next sign-in. It does not let them in without one.

**Reset** is only offered once a device is enrolled; before that there is
nothing to reset.

To remove the requirement entirely, set the field back to **No**. That also
drops the device.

Both actions are recorded in the audit log (`user.mfa_reset`,
`user.mfa_disabled`), with the administrator who did it.

## The encryption key

Enrolled secrets are encrypted before they go in the database, so a stolen
database dump does not hand over everybody's second factor.

The key is **not** in the `settings` table and **not** in the database. It
lives in `cms-custom/config/settings.php`, as `totp_encryption_key`, which is
mode 600 and not served over HTTP.

With Docker, the entrypoint generates a key on first start and keeps it in the
`cms-custom` volume at `config/totp_encryption_key`. You do not have to do
anything.

Set `TOTP_ENCRYPTION_KEY` in `.env` yourself only if:

* you keep secrets in your own store, or
* you run more than one app container against one database — they must all use
  the same key.

The format is base64 of 32 random bytes:

```
docker compose exec app php -r 'echo base64_encode(random_bytes(32)), "\n";'
```

**Back the key up with the database, and separately from it.** A restore with
the wrong key cannot decrypt any enrolled secret, and every user with MFA has
to enroll again. Changing the key has the same effect.

Without Docker, add the key to `cms-custom/config/settings.php` by hand:

```php
'totp_encryption_key' => 'BASE64-OF-32-RANDOM-BYTES',
```

Generate it with `php -r 'echo base64_encode(random_bytes(32)), "\n";'`.

## Failed sign-ins and lockout

Repeated failures are counted and then refused, in two ways at once:

* **Per account** — 10 failures inside 5 minutes locks that account for 5
  minutes. Fixed, not configurable.
* **Per address** — the same, counted by source IP address whatever username
  was tried, which catches an attacker rotating usernames from one place.

The per-address counter is the one that can lock a whole office out, because a
NAT presents every member of staff as one address. Its threshold is the
`auth_ip_lockout_threshold` setting. Raise it for a large office, or set it to
`0` to switch that counter off without touching the per-account one. Blank or
absent means 10.

There is no field for it on any admin screen. Set it with SQL:

```sql
INSERT INTO settings (label, value) VALUES ('auth_ip_lockout_threshold', '40')
  ON DUPLICATE KEY UPDATE value = '40';
```

The counters are files in the system temp directory, not database rows: a
lockout has to work when the database is what is under attack. They fail open.
If there is nowhere writable, counting is skipped and login behaves as it did
before. This is defence in depth, not an authorization gate, and it must never
be the reason nobody can log in.

A refusal never says which part was wrong — password, code, or a lockout. It is
one message either way, so it answers no questions for whoever is guessing.

## What is in the audit log

| Action | When |
|---|---|
| `user.mfa_enabled` | an administrator made MFA required |
| `user.mfa_disabled` | an administrator removed the requirement |
| `user.mfa_reset` | an administrator dropped the enrolled device |
| `user.totp_self_enrolled` | a user finished enrollment |
| `login.failure` | any refused sign-in, with a reason |

Read it under **System > Audit Log**.

---

See also: [Single Sign-On](Single-Sign-On) — the other way to sign in, which
replaces the password instead of adding to it.

[OCM Admin Manual](OCM-Admin-Manual)
