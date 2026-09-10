# Installation without Docker

Installing OCM directly onto a server. If you have no strong reason to avoid
containers, [Installation with Docker](Installation-with-Docker) is quicker and
harder to get wrong.

These instructions are for Debian 12 and Ubuntu 22.04 or 24.04. The equivalents
for Rocky, Alma and RHEL 9 are noted where they differ. The older pages on this
wiki that describe CentOS 5, mapped `P:` drives and `structure.sql` describe a
release that no longer exists; ignore them.

## Requirements

| Component | Version | Notes |
|---|---|---|
| PHP | 8.0 – 8.3 | 8.2 is what the project tests against. |
| MariaDB | 10.6 or newer | MySQL 8.0 also works. |
| Apache | 2.4 | With `mod_rewrite` and `mod_headers`. |

PHP extensions: `mysqli`, `mbstring`, `zip`. Also `curl`, `dom`, `simplexml`,
`json` and `openssl`, which almost every distribution's PHP package includes
already.

That list is shorter than the old documentation's, and the difference is not an
omission. `gd` and `soap` are not used anywhere in this codebase, and neither is
Ghostscript — the two `ps2ascii` calls that needed it are commented out.

Command-line tools, each for one feature:

| Tool | Package | Used for |
|---|---|---|
| `pdftotext` | `poppler-utils` | indexing the text of uploaded PDFs |
| `htmldoc` | `htmldoc` | rendering reports to PDF |
| `strings` | `binutils` | indexing WordPerfect documents |

On Ubuntu, `htmldoc` is in the universe repository; run
`sudo add-apt-repository universe` if apt cannot find it.

Leave one out and that one feature fails quietly: the upload still succeeds, but
its text is never indexed, so document search will not find it.

## 1. Install the packages

Debian and Ubuntu:

```
sudo apt update
sudo apt install apache2 mariadb-server \
    php php-mysql php-mbstring php-zip php-curl php-xml \
    libapache2-mod-php \
    poppler-utils htmldoc binutils
sudo a2enmod rewrite headers
```

Rocky, Alma and RHEL 9:

```
sudo dnf install httpd mariadb-server \
    php php-mysqlnd php-mbstring php-zip \
    poppler-utils htmldoc binutils
sudo systemctl enable --now httpd mariadb
```

Check what you got:

```
php -v
php -m | grep -E '^(mysqli|mbstring|zip|curl|dom|simplexml|json|openssl)$'
```

That grep should print eight lines. If `mysqli` is missing, you installed a PDO
package instead — OCM uses `mysqli` directly.

## 2. Create the database

```
sudo mysql -e "CREATE DATABASE cms CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
sudo mysql -e "CREATE USER 'ocm'@'localhost' IDENTIFIED BY 'a-strong-password';"
sudo mysql -e "GRANT ALL PRIVILEGES ON cms.* TO 'ocm'@'localhost';"
```

`utf8mb4_general_ci` is not an arbitrary choice. The shipped schema was written
against it, and installing under a different collation gives you `Illegal mix of
collations` errors on joins later, in places that are tedious to find.

### One MariaDB setting

The schema predates strict mode, and some inserts write an empty string into a
column that MariaDB 10.6 will not accept one for. Relax it:

```
sudo tee /etc/mysql/mariadb.conf.d/60-ocm.cnf >/dev/null <<'CNF'
[mysqld]
sql_mode = NO_ENGINE_SUBSTITUTION
character-set-server = utf8mb4
collation-server = utf8mb4_general_ci
CNF
sudo systemctl restart mariadb
```

On RHEL-family systems the file goes in `/etc/my.cnf.d/` instead.

Skip this and the installation will appear to work, then reject the first case
you try to save.

## 3. Install the files

```
sudo git clone https://github.com/amsclark/ocm.git /opt/ocm
sudo cp -r /opt/ocm/cms        /var/www/html/cms
sudo cp -r /opt/ocm/cms-custom /var/www/html/cms-custom
```

Two directories, and the split matters. `cms` is the application, replaced
wholesale on upgrade. `cms-custom` is yours — configuration, templates,
letterhead — and is never overwritten.

Load the schema, then the upgrades:

```
cd /var/www/html/cms/app/sql
mysql -uocm -p cms < install/new_install.sql

sed -e 's/#.*$//' -e '/^[[:space:]]*$/d' upgrades/APPLY_IN_ORDER \
    | sed -e 's|^|source upgrades/|' \
    | mysql -uocm -p cms
```

`new_install.sql` is one file. The old documentation lists five
(`structure.sql`, `default-user.sql`, and so on); they were combined years ago.

The second step is not optional, and skipping it is not a small mistake. The
base schema is the 2019 one. Everything added since then — the audit log, the
CSRF token store, two-factor authentication, single sign-on, the peer transfer
settings — arrives as a file in `upgrades/`, and `APPLY_IN_ORDER` lists the ones
that are safe to run in the order to run them in. Without them the application
does start, and then refuses every form submission, because the token check
fails closed when its table is missing. The Docker entrypoint reads the same
file, so an install done by hand ends up with the same schema as a container
one.

Do not run the `pika<version>.sql` files in that directory. Those step one
release to the next, they are not safe to re-run, and replaying an old one over
a current schema will damage it. `APPLY_IN_ORDER` deliberately does not list
them.

Ownership. The web server needs to write uploads and temporary files, and needs
to read everything else without being able to write it:

```
sudo mkdir -p /var/www/html/cms/uploads /var/www/html/cms/tmp
sudo chown -R root:www-data /var/www/html/cms
sudo chown -R www-data:www-data /var/www/html/cms/uploads /var/www/html/cms/tmp
sudo chmod -R o-rwx /var/www/html/cms /var/www/html/cms-custom
```

On RHEL-family systems the user is `apache`, not `www-data`.

## 4. Configure

```
sudo cp /var/www/html/cms-custom/config/settings.php.example \
        /var/www/html/cms-custom/config/settings.php
sudo nano /var/www/html/cms-custom/config/settings.php
```

Seven keys, and almost nothing else lives in this file:

```php
<?php
$plSettings = array(
'db_type'        => "mysql",
'db_host'        => "localhost",
'db_name'        => "cms",
'db_user'        => "ocm",
'db_password'    => 'a-strong-password',
'base_url'       => "/cms",
'base_directory' => "/var/www/html/cms"
);
```

`base_directory` must be the filesystem path to the `cms` directory, with no
trailing slash. Getting it wrong produces this, which names `settings.php` and
looks like a syntax error but is not:

```
Cannot modify header information - headers already sent by
(output started at /var/www/html/cms-custom/config/settings.php)
```

Then lock the file down. It holds the database password:

```
sudo chown root:www-data /var/www/html/cms-custom/config/settings.php
sudo chmod 640 /var/www/html/cms-custom/config/settings.php
```

One more key belongs here if anybody will use two-factor authentication: the
value that encrypts their authenticator secrets. It is kept out of the database
on purpose, so a stolen database dump does not hand over everybody's second
factor. Add it now, while you are in the file:

```php
'totp_encryption_key' => 'BASE64-OF-32-RANDOM-BYTES',
```

Generate the value on the server:

```
php -r 'echo base64_encode(random_bytes(32)), "\n";'
```

Back it up with the database and separately from it. See
[Multi-Factor Authentication](Multi-Factor-Authentication).

Everything else — timezone, session timeout, password rules, the organization
name — is in the database and is edited in the application under System
Settings. That includes the sign-in options:
[Multi-Factor Authentication](Multi-Factor-Authentication) and
[Single Sign-On](Single-Sign-On). Transferring a case to another OCM
installation has its own page too: [Peer Case Transfer](Peer-Case-Transfer).

## 5. Configure Apache

```
sudo tee /etc/apache2/conf-available/ocm.conf >/dev/null <<'CONF'
# The application tells OCM where its configuration lives. Without this the
# application cannot find settings.php and every page fails.
SetEnv custom_directory /var/www/html/cms-custom

<Directory /var/www/html/cms>
    Require all granted
    AllowOverride None
    Options -Indexes
</Directory>

# Not reachable over the web, at all. This directory holds settings.php, and
# therefore the database password. The reason to deny the directory rather than
# the one file is that editors leave copies behind: settings.php~ and
# settings.php.bak do not end in .php, so Apache would serve them as plain
# text to anyone who guessed the name.
<Directory /var/www/html/cms-custom>
    Require all denied
</Directory>
CONF
sudo a2enconf ocm
sudo systemctl reload apache2
```

On RHEL-family systems, put the same content in
`/etc/httpd/conf.d/ocm.conf` and reload `httpd`.

The repository ships this same configuration, with more of it, as
`httpd-config/ocm.conf`. Using that file instead of the block above is the
better option — it also denies `cms/app` and `cms/uploads`, sets a few response
headers, and carries the upload limits:

```
sudo cp /opt/ocm/httpd-config/ocm.conf /etc/apache2/conf-available/ocm.conf
sudo a2enconf ocm
sudo apache2ctl configtest && sudo systemctl reload apache2
```

Run `configtest` before reloading, every time. Apache will not start on a
configuration it cannot parse, so a mistake here takes the whole server down,
not just this site.

### SELinux

On RHEL, Rocky and Alma, SELinux blocks Apache from writing uploads and from
connecting to the database until told otherwise:

```
sudo setsebool -P httpd_can_network_connect_db on
sudo semanage fcontext -a -t httpd_sys_rw_content_t \
    '/var/www/html/cms/(uploads|tmp)(/.*)?'
sudo restorecon -Rv /var/www/html/cms
```

Skipping this gives you a working login page and a "could not connect to
database" error on every other page.

## 6. Create your login

The schema ships one account, `pikasupport`, with an empty password, which
cannot be logged in with. Give yourself a real one.

Generate a hash with the same PHP the application runs:

```
php -r 'echo password_hash("your-password", PASSWORD_DEFAULT), "\n";'
```

Then:

```
mysql -uocm -p cms -e "UPDATE users SET username='admin',
    password='PASTE_THE_HASH_HERE', group_id='system', enabled=1
    WHERE user_id=1"
```

Do not use `MD5()` for this, whatever the older pages say. OCM verifies with
`password_verify()`. It does still accept an md5 value and rewrite it to bcrypt
on the next successful login, so an md5 hash works — but it leaves the password
stored in a format that is trivially reversible until that first login happens,
and there is no reason to pass through that state.

## 7. TLS

Do this before anyone logs in. OCM handles names, addresses, immigration status
and case details, and the login form sends a password.

```
sudo apt install certbot python3-certbot-apache
sudo certbot --apache
```

Then turn on the redirect inside the application: log in, go to System
Settings, and tick **Allow Only Secure (HTTPS) Logins**.

Understand what that setting does, because the label oversells it. It sends a
redirect to the `https://` address of the same page. It does not mark the
session cookie `secure`, and it does not stop the page body being sent, so a
client that ignores the redirect still receives the content. The real control is
Apache: redirect port 80 to 443 there, and set `Header always set
Strict-Transport-Security "max-age=31536000"` on the TLS virtual host.

## 8. Check it

Open `https://your-server/cms/` and log in.

The repository ships a smoke test. It is written against the Docker stack, but
it only needs a URL:

```
OCM_URL=https://your-server/cms OCM_USER=admin OCM_PASSWORD=your-password \
    /opt/ocm/tests/smoke.sh
```

It logs in, checks that a wrong password is refused, loads the main pages, and
checks that the configuration directory is not reachable over the web. Expect
`86 passed, 0 failed`. A further 175 checks need to run a query against the
database, and they report as skipped here: they reach it through the `db`
container of a Docker install, which an install done this way does not have. A
Docker install reports `261 passed, 0 failed`.

That last check is worth running on any install you did by hand. A missing
`Require all denied` is the single easiest way to publish your database
password, and it produces no error, no warning, and no sign at all in normal
use.

## Upgrading

```
cd /opt/ocm && sudo git pull
sudo rsync -a --delete /opt/ocm/cms/ /var/www/html/cms/
```

`--delete` is on purpose: it removes files dropped in the new release. Because
it deletes, take a backup first, and note that `uploads` and `tmp` live inside
`cms` — either exclude them or restore them afterwards:

```
sudo rsync -a --delete \
    --exclude uploads --exclude tmp \
    /opt/ocm/cms/ /var/www/html/cms/
```

`cms-custom` is never touched by an upgrade.

Then re-run the upgrade list. Every file in it is safe to run again, so running
the whole list is the normal way to upgrade the schema — there is nothing to
work out about which ones are new:

```
cd /var/www/html/cms/app/sql
sed -e 's/#.*$//' -e '/^[[:space:]]*$/d' upgrades/APPLY_IN_ORDER \
    | sed -e 's|^|source upgrades/|' \
    | mysql -uocm -p cms
```

Then run `tests/smoke.sh` from the checkout in `/opt/ocm`.

## When it does not work

**Blank page, no error.** A PHP fatal error. In this codebase that returns HTTP
200 with a nearly empty body, so nothing in the browser or in an uptime check
will tell you. Look in the log:

```
sudo tail -50 /var/log/apache2/error.log
```

**"System settings were not found".** Apache is not passing
`custom_directory`, or the path is wrong, or `settings.php` is not readable by
the web server user. Check all three in that order.

**Everything is slow.** Turn on the PHP opcache; it is the single largest
difference on this codebase:

```
sudo tee /etc/php/8.2/apache2/conf.d/99-opcache.ini >/dev/null <<'INI'
opcache.enable=1
opcache.memory_consumption=128
opcache.max_accelerated_files=10000
INI
sudo systemctl reload apache2
```

**Uploads fail over a few megabytes.** PHP's defaults are smaller than the
files people attach to cases:

```
sudo tee /etc/php/8.2/apache2/conf.d/99-ocm.ini >/dev/null <<'INI'
upload_max_filesize = 32M
post_max_size = 34M
memory_limit = 256M
max_execution_time = 300
display_errors = Off
log_errors = On
session.cookie_httponly = 1
session.use_strict_mode = 1
INI
sudo systemctl reload apache2
```

`post_max_size` has to exceed `upload_max_filesize`, or the upload is discarded
before PHP checks its size — and PHP reports that as an empty `$_FILES` array
rather than as an error.

---

[Installation with Docker](Installation-with-Docker) |
[Admin Manual - Configuration](Admin-Manual---Configuration)

[OCM Admin Manual](OCM-Admin-Manual)
