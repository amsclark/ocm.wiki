# Installation with Docker

This is the fastest way to get OCM running, and the way to try it before
committing to a server build. Two commands and you have a working site.

It suits evaluation, development, and small self-hosted production
installations. Read [Going to production](#going-to-production) at the bottom
before you put real client data in it — there are three things the compose file
deliberately leaves to you.

## What you need

* Docker Engine 20.10 or newer, with the Compose plugin (`docker compose`, not
  the older `docker-compose`). Docker Desktop on macOS and Windows includes it.
* About 2 GB of disk for the image and database.
* Nothing else. No PHP, no MySQL, no Apache on the host.

## Install

```
git clone https://github.com/amsclark/ocm.git
cd ocm
cp .env.example .env
```

Open `.env` and set `DB_PASSWORD`. There is no default, on purpose — the stack
will refuse to start without one rather than come up with a password someone
could guess from reading this page.

```
docker compose up -d
```

The first run builds the image and loads the database schema, which takes a few
minutes. Watch it:

```
docker compose logs -f app
```

When you see `entrypoint: schema loaded`, it is ready. If you left
`ADMIN_PASSWORD` blank, the log also prints a generated one:

```
entrypoint: =================================================
entrypoint: generated admin login
entrypoint:   username: admin
entrypoint:   password: k3Qm9xLpR2vTnW8bYc4d
entrypoint: Set ADMIN_PASSWORD in .env to choose your own.
entrypoint: =================================================
```

Copy that password somewhere safe. Then open:

**http://127.0.0.1:8080/cms/**

Log in and change the password under Preferences.

## Checking it worked

The repository ships a smoke test. It logs in, loads the main pages, and checks
that the configuration directory is not reachable over the web:

```
tests/smoke.sh
```

It should end with `261 passed, 0 failed` and no skipped sections. It finds the
admin password and the database password by itself: the password from the app
log, and the database credentials from the `.env` file you just wrote. If it
cannot find the admin password, pass it in:

```
OCM_PASSWORD='the password from the log' tests/smoke.sh
```

Run this after any change to the container setup. It catches a class of failure
that is easy to miss by eye: a PHP fatal error in this codebase returns HTTP 200
with a nearly empty body, so a page can look "up" in a browser tab and in a
monitoring check while actually being blank. The smoke test checks the size and
content of each response, not just its status code.

## What the stack contains

Two containers:

| Service | Image | Role |
|---|---|---|
| `app` | built from `Dockerfile` | Apache and PHP 8.2 |
| `db` | `mariadb:lts` | the `cms` database |

Three volumes:

| Volume | Holds | Backup? |
|---|---|---|
| `db_data` | the database | **Yes** |
| `uploads` | uploaded client documents | **Yes** |
| `cms_custom` | your `settings.php`, templates, letterhead | **Yes** |

The `cms` directory is bind-mounted from your checkout rather than copied into
the running container, so editing a PHP file on the host takes effect on the
next request with no rebuild. That also means `git pull` updates the running
application directly.

## Configuration

Everything is set through `.env`. The full list is in `.env.example`; these are
the ones that matter.

| Variable | Default | Notes |
|---|---|---|
| `DB_PASSWORD` | *(none)* | Required. The stack will not start without it. |
| `ADMIN_USER` | `admin` | The login created on first start. |
| `ADMIN_PASSWORD` | *(generated)* | Set it to choose your own. |
| `HTTP_PORT` | `8080` | Host port. |
| `HTTP_BIND` | `127.0.0.1` | Loopback only. See below. |
| `FORCE_HTTPS` | `0` | Set to `1` once TLS is in front. See below. |
| `DB_NAME` | `cms` | Set before the first start or not at all. |
| `DB_USER` | `ocm` | Same. |
| `BASE_URL` | `/cms` | The URL path the site is served under. |
| `TOTP_ENCRYPTION_KEY` | *(generated)* | Encrypts staff two-factor secrets. Leave it blank unless you run more than one app container. See [Multi-Factor Authentication](Multi-Factor-Authentication). |

`HTTP_BIND` defaults to `127.0.0.1`, so the site is reachable only from the
machine running Docker. That is deliberate. Changing it to `0.0.0.0` publishes
the site on your network over unencrypted HTTP; put a TLS proxy in front first.

`DB_NAME` and `DB_USER` are read only when the database volume is first
created. Changing them later has no effect, because MariaDB initialises the
database and its user once. To change them, you have to discard `db_data` and
restore from a dump.

Every other setting — timezone, session timeout, password rules, the
organization name — lives in the `settings` table and is edited in the
application, under System Settings. See
[Admin Manual - Configuration](Admin-Manual---Configuration).

Sign-in options are in the `settings` table too, and each has its own page:
[Multi-Factor Authentication](Multi-Factor-Authentication) and
[Single Sign-On](Single-Sign-On). So is transferring a case to another OCM
installation: see [Peer Case Transfer](Peer-Case-Transfer).

## Day-to-day commands

```
docker compose ps                     # what is running
docker compose logs -f app            # application log, including PHP errors
docker compose restart app            # after an Apache or PHP config change
docker compose down                   # stop, keep the data
docker compose up -d --build          # rebuild after changing the Dockerfile
```

A database shell:

```
docker compose exec db mariadb -uocm -p cms
```

### Backups

Everything that matters is the database plus the two volumes.

```
docker compose exec -T db mariadb-dump -uroot -p"$DB_ROOT_PASSWORD" \
    --single-transaction cms > ocm-$(date +%F).sql
```

If you never set `DB_ROOT_PASSWORD`, it is the same as `DB_PASSWORD`.

`--single-transaction` matters. Without it, a dump taken while the site is in
use can capture a case row without its related activity rows.

For the uploaded documents:

```
docker run --rm -v ocm_uploads:/data -v "$PWD":/backup alpine \
    tar czf /backup/uploads-$(date +%F).tar.gz -C /data .
```

Test a restore before you rely on either of them.

### Upgrading

```
git pull
docker compose up -d --build
tests/smoke.sh
```

The entrypoint will not touch a database that already has a schema, so an
upgrade never re-runs the installer over your data. Back up first anyway.

## When it does not work

**`docker compose up` exits immediately.** Almost always a missing
`DB_PASSWORD` in `.env`. Check `docker compose logs app`.

**The page is blank, or very short, with no error.** A PHP fatal error. The
browser will show nothing useful because errors are written to the log, not the
page — that is the correct setting for a server holding client data. Look here:

```
docker compose logs app | tail -50
```

**"System settings were not found".** The application could not read
`cms-custom/config/settings.php`. The entrypoint writes that file on every
start, so this usually means the `cms_custom` volume is in a strange state.
Recreate it:

```
docker compose down
docker volume rm ocm_cms_custom
docker compose up -d
```

This does not touch the database, but it does discard customizations kept in
that volume.

**Port 8080 is already in use.** Set `HTTP_PORT` in `.env` to something free,
then `docker compose up -d`.

**Login says the password is wrong, and you never saw one in the log.** The
password is only printed on the run that created the account. Set a new one
directly:

```
docker compose exec app php -r \
  'echo password_hash("newpassword", PASSWORD_DEFAULT), "\n";'
docker compose exec db mariadb -uroot -p cms \
  -e "UPDATE users SET password='PASTE_THE_HASH' WHERE username='admin'"
```

## Going to production

The compose file is a good starting point, not a finished production
deployment. Three things are left to you on purpose, because each depends on
your environment:

1. **TLS.** Nothing in the stack terminates HTTPS. Put nginx, Caddy, or a load
   balancer in front and set `FORCE_HTTPS=1`.

   Be clear about what that setting does, because the name oversells it. It
   makes the application send a redirect to the `https://` address of the same
   page. It does not mark the session cookie `secure`, and it does not stop the
   response body being sent, so a client that ignores the redirect still gets
   the page. Treat it as a convenience for users who type the wrong scheme, not
   as a control. The control is the proxy: terminate TLS there, and do not let
   plain HTTP reach the container at all.
2. **Backups.** The commands above are manual. Schedule them, send the output
   off the machine, and restore one to confirm it works. If anybody uses
   two-factor authentication, back the key in the `cms-custom` volume up as
   well, and separately from the database — a restore without it makes every
   enrolled secret undecryptable. See
   [Multi-Factor Authentication](Multi-Factor-Authentication).
3. **Updates.** `docker compose pull && docker compose up -d --build` picks up
   base-image security patches. Nothing does this for you.

Also read [SECURITY.md](https://github.com/amsclark/ocm/blob/master/SECURITY.md)
first. It sets out what this repository is and is not, and how to report a
vulnerability.

---

Prefer to install on a server directly? See
[Installation without Docker](Installation-without-Docker).

[OCM Admin Manual](OCM-Admin-Manual)
