# Re-Authentication for Sensitive Changes

A signed-in session is a bearer token. Anyone holding it — someone who walks up
to an unlocked workstation, or who has a stolen session cookie — can do
whatever the account can do, without ever knowing the password.

Three changes make that permanent:

* **Changing the password.** It locks the account holder out of their own
  account.
* **Editing a user account.** Resetting somebody's password, moving them into a
  more privileged group, or re-enabling a disabled account.
* **Changing the system settings.** Password policy, session timeout and single
  sign-on all live there. Weakening them weakens every other defence at once.

OCM asks for the current password again before any of those takes effect. It is
on by default and there is no setting to turn it off.

## What the user sees

They fill in the form and submit it as usual. Instead of the change going
through, a page titled **Confirm your identity** appears, asking for the current
password. If the account has multi-factor authentication turned on, it asks for
the six-digit code as well.

Everything they had filled in is carried over behind the scenes, so nothing is
retyped — with one exception, below. A correct answer completes the original
change straight away.

A wrong answer says so and asks again. Repeated wrong answers lock the challenge
for a few minutes, the same way repeated failures at the login page do.

## The password page is slightly different

The **Change Password** page cannot carry a password field across the challenge:
putting one in the page as a hidden field would write it into the markup. So on
that page only, a correct answer returns the user to the password form with a
green *Identity verified* confirmation, and they enter the new password there.

## How long it lasts

Five minutes, per action. Confirming your identity to edit a user account lets
you edit several accounts in a row without being asked again, but it does not
let you change the system settings — that asks separately.

The window is deliberately short. It is long enough to finish a normal
multi-step edit and too short for someone at a borrowed desk to chain changes
together.

## Accounts that sign in through single sign-on

An [[Single Sign-On|SSO]] account has no password stored in OCM, so there is
nothing to ask for. Those users are sent back to their identity provider
instead, with a request to sign in again rather than reuse the session already
open there. Whatever conditional access and MFA policy the tenant enforces runs
on that sign-in, which is a stronger check than a password prompt.

Coming back from the provider is a fresh page load, so anything typed into the
form beforehand is gone and has to be entered again. That is the one rough edge
in this feature.

If single sign-on has been switched off since the account was linked, the page
says so rather than offering a button that leads nowhere. An administrator has
to switch SSO back on, or move the account back to password sign-in.

## What is recorded

Every challenge writes an audit row:

| Action | Meaning |
| --- | --- |
| `reauth.granted` | The identity check passed. The details say which action and for how long. |
| `reauth.denied` | The identity check failed. |
| `reauth.locked` | Too many failures; the challenge is locked for a few minutes. |

A run of `reauth.denied` rows for one account is worth looking at. Either
somebody is guessing, or a legitimate user is confused about which password the
page wants.

## Requirements

The `reauth_grants` table, created by `cms/app/sql/upgrades/add_reauth_grants.sql`.
The Docker image applies it on start; a hand-installed site applies it with the
other upgrade files, in the order given in
`cms/app/sql/upgrades/APPLY_IN_ORDER`. See
[[Installation without Docker]].
