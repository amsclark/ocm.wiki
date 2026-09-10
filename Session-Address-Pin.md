# Tying a Session to Its Address

When somebody signs in, OCM records two things about the browser: the network
address the request came from, and the user agent string the browser sends.
Every later request in that session has to match both. If either one changes,
the session ends and the user is sent back to the sign-in page.

The point is to make a stolen session cookie less useful. A cookie copied off a
machine, out of a log, or off the wire is a bearer token: whoever holds it is
signed in as that user, without ever knowing the password. Requiring the request
to also come from the same network narrows that to an attacker who is already on
it.

The user agent half is not a real defence on its own. A browser sends that
string to every site it visits and it is a single header to set, so anyone with
the cookie can copy it. It stays in place because it costs nothing and it does
catch a cookie pasted into a different tool. The address is the part an attacker
outside the network cannot supply.

## What counts as the same address

The check compares networks, not exact addresses:

* IPv4 — the first three parts of the address (a /24).
* IPv6 — the first 64 bits (a /64).

So a laptop that picks up a new address from DHCP mid-afternoon, or a phone that
switches between two addresses in the same carrier pool, stays signed in. A
request from a different network does not.

An address that OCM cannot read as a valid address never matches. That is
deliberate: a request whose origin cannot be established is not treated as the
same origin.

### Sessions that predate a proxy change

If a session was pinned to a private address (10.x, 192.168.x, 172.16-31.x) and
the same user now arrives with a public one, OCM lets it through and re-pins on
the next sign-in. That happens when an administrator turns on forwarded-address
handling in the web server in front of OCM. Without this allowance, making that
change would sign out every user at the same moment.

## When to turn the address check off

Some offices reach the internet through a connection whose public address does
not hold still:

* a firewall balancing traffic across two carriers,
* a carrier-grade NAT that re-homes the office every few minutes,
* a satellite or cellular uplink.

Staff there are returned to the sign-in page whenever the address moves, which
looks like a broken idle timeout and has no obvious cause. For those
installations, **System Settings, Keep a Session on the Address it Started
From** can be set to *Do not check the address*. The user agent pin, the idle
timeout and the absolute session timeout all still apply.

Leave it on *Same network as sign-in* everywhere else. That is the default.

## Upgrading

Run `cms/app/sql/upgrades/add_session_ip_pin.sql`. It does two things:

* Widens `user_sessions.ip_address` from 15 characters to 45. Fifteen holds the
  longest IPv4 address and nothing else, so on a server reachable over IPv6 the
  stored address was cut short. The next request then compared a fragment
  against a whole address, never matched, and signed the user out immediately
  after they signed in.
* Adds the `session_ip_pin` setting with the default value `network`.

A fresh install already has both.
