# Forcing a Password Change

A password somebody else chose is not the account holder's password. Two
people know it, and only one of them is accountable for what is done with the
account. OCM marks those accounts and makes the holder replace the password
before they can do anything else.

Two things set the mark:

* **The first password in a Docker install.** If you did not set
  `ADMIN_PASSWORD` in `.env`, the container generates one and prints it to the
  container log. Logs get copied, shipped to support and left on disk. That
  password is good for one sign-in.
* **An administrator setting somebody's password** on **System, Users**. This
  covers a new account and a reset for a user who is locked out.

A password the operator chose in `.env` is not marked. It was never printed
anywhere, and forcing a change on it would break a scripted deployment.

## What the user sees

They sign in as usual and arrive on the **Change Password** page with a notice
saying they must set a new password. Every other page sends them back to it.
They enter the password they were given as the old password, choose a new one,
and the account works normally from then on.

The only other pages they can reach are the multi-factor enrollment page, if
their account also owes an enrollment, and Log Out. Enrollment comes first.

Requests from the parts of the interface that fetch data in the background get
a refusal instead of a redirect, so a marked account cannot skip the change by
driving the application from a page it already has open.

## Accounts that sign in through single sign-on

An [[Single Sign-On|SSO]] account has no password in OCM to change, so the mark
is ignored for them, and moving an account to single sign-on clears it. This
matters for an account that used to sign in with a password: without it, the
account would be sent to a form that cannot help it.

## Clearing the mark by hand

If somebody is stuck — an account marked while it was being moved to single
sign-on, say — clear it in the database:

```sql
UPDATE users SET must_change_password = 0 WHERE username = 'someone';
```

Setting it to 1 forces the change on the next request.

## Upgrading

Run `cms/app/sql/upgrades/add_must_change_password.sql`. It adds one column,
defaulting to 0, so nobody already signed in is affected. A Docker install
applies it on the next container start.
