# Checking Passwords Against Known Breaches

Billions of passwords from past data breaches are published and indexed.
An attacker guessing at a login tries those first. A password that meets
every strength rule you have set is still a bad password if it is already
on that list.

OCM can check a new password against
[Have I Been Pwned](https://haveibeenpwned.com/Passwords) when a user
changes their own password. It is off until you turn it on.

## What is sent

Not the password. Not the whole hash either.

OCM hashes the password with SHA-1 and sends **the first five characters
of that hash** to the service. The service answers with every hash suffix
it holds that starts with those five characters — usually several hundred
of them — and OCM does the comparison here, on your server.

Five hex characters match about one in a million of the index. The service
cannot tell which of those the user chose, and the password itself never
leaves the machine. This is the method Have I Been Pwned publishes for
exactly this purpose.

## Turning it on

**System, Settings**, in the password column, **Check New Passwords
Against Known Breaches**:

| Setting | What happens |
|---|---|
| **Off** | The default. Nothing is sent anywhere. |
| **Warn, but allow the password** | The user is told the password has been breached. The change goes through. |
| **Refuse the password** | The password is rejected. The old one stays. |

Start on **Warn**. It tells you how often your users pick a breached
password before you make it a hard rule, and it gives them the message
once before it starts costing them a sign-in.

## Where it applies

The **Change Password** page, which is where a user sets their own
password. A password an administrator sets on **System, Users** is not
checked at the moment it is typed — but with
[[Forced Password Change]] in place, the account holder has to replace it
at their next sign-in, and that replacement goes through this check.

The check runs last, after the length, strength and match rules. A
password those rules have already refused never costs a network call.

## If the service cannot be reached

The password change goes through.

An install behind a firewall, a service outage, a DNS problem, a slow
network — none of those should stop everybody in the office from changing
their password. OCM waits about four seconds, gives up, writes an audit
row, and applies the rest of the rules as normal.

This means the check is a filter, not a guarantee. Somebody changing a
password at the moment the service is down can set a breached one. Your
length and strength rules are what hold in that case, so keep them set.

## What gets recorded

Two actions in the audit log:

| Action | When |
|---|---|
| `password.breach_check_hit` | A breached password was offered. Records how many times it appears in the index, the policy in force, and whether the change was blocked. |
| `password.breach_check_unreachable` | The service could not be reached. |

Neither row records the password.

## Outbound access

The server needs to reach `https://api.pwnedpasswords.com` over HTTPS. If
your firewall blocks outbound traffic, either allow that host or leave
this setting off. There is no benefit to turning it on where the call
cannot get out — every password change would just pay the timeout.

The service is free and needs no account or API key for this endpoint.

## Upgrading

Run `cms/app/sql/upgrades/add_password_breach_policy.sql`. It seeds the
setting at **Off**, so an existing install behaves exactly as it did
before until somebody changes it. A Docker install applies it on the next
container start.
