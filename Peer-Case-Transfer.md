# Peer case transfer

Two OCM installations can hand a case to each other. One organisation pushes a
case, its contacts and its notes to the other, and the original case is marked
transferred. Legal aid programs use it when a client moves, or when a matter
belongs to a partner program's service area.

This page is for the administrator at each end. If you do not transfer cases to
another OCM installation, you do not need to configure any of it, and the
default settings refuse every incoming transfer.

## What changed, and what you have to do

The receiving endpoint used to read the incoming case with PHP's
`unserialize()`. That is a hole: a serialized string names the classes the
server builds, and building them runs whatever those classes run. A peer
password proved which account sent the request, not that its body was safe to
read.

So the wire format is now signed JSON, and the old format is refused unless you
turn it back on.

**If you already transfer cases between two installations, transfers will stop
working after you upgrade until you set the same shared secret on both.** That
is the whole of the migration. There is no data change and nothing to
re-transfer.

## Setting it up

Under **System Settings**, on both installations, find the **Peer Case
Transfer** section and set:

| Field | Value |
|---|---|
| Shared Secret | The same long random string on both ends. |
| Accept the Old Unsigned Transfer Format | Off. Leave it off. |

The Shared Secret field is write-only. It renders empty every time, and the
line under it tells you whether one is stored. Saving the page with the field
left blank keeps the stored secret; it does not erase it. To change the secret,
type the new one. To remove it, use SQL:

```
UPDATE settings SET value='' WHERE label='peer_transfer_shared_secret';
```

Generate the secret with something that is not a password you thought of:

```
openssl rand -base64 48
```

Send it to the other organisation over a channel that is not the same email
thread as the account password, and store it the way you store a password.
Anybody who holds it can sign a case, a contact or an activity of their
choosing into your installation.

The application never renders this value back to a browser, and a
`%%[peer_transfer_shared_secret]%%` tag typed into any form field resolves to
nothing. That is the same treatment the SSO client secret gets.

Then set up the peer itself, under **Transfer Options**:

| Field | Value |
|---|---|
| Label | What staff will see in the transfer menu. |
| URL | `https://theirsite.example.org/cms/services/transfer_case.php` |
| User, Password | An account the other organisation created for you. |

Use `https`. The account password travels in an `Authorization: Basic` header,
which is base64, not encryption.

## What the signature does

Each packet carries the action, the body, a timestamp, and an HMAC-SHA256 of
all three together, keyed on the shared secret. The receiver recomputes it and
compares.

Because all three fields are inside the signature, a captured packet cannot be
edited: not the body, not the action it performs, and not the timestamp. And
because the receiver refuses a timestamp more than 300 seconds from its own
clock, a captured packet stops being replayable after five minutes.

That last part means **both servers need a correct clock**. If transfers start
failing with nothing else changed, check NTP on both ends before anything else.

## The old format

**Accept the Old Unsigned Transfer Format** exists for one situation: you have
upgraded the receiving installation, and a partner program running an older
version still has transfers queued to send you. Switch it on, let them drain,
switch it off again.

Even switched on, the body is decoded with `allowed_classes => false`, so no
object of any class can be built from it. A packet that tries is refused and
audited. But leaving it on means accepting a format with no signature at all,
where the only thing between a stranger and your case list is one password.
Turn it off again.

## Checking it worked

Every request to the endpoint leaves a row in the audit log, whether it was
accepted or refused, with the reason and the peer's account name. Look under
**Audit Log** for `peer_transfer.accepted` and `peer_transfer.rejected`.

The reasons you will see:

| Reason | What it means |
|---|---|
| `shared_secret_not_configured` | The receiving side has no secret set. |
| `bad_signature` | The two secrets do not match. Re-copy it. |
| `ts_out_of_window` | The clocks are more than 300 seconds apart. |
| `legacy_unserialize_disabled` | The sender has no secret set, so it fell back to the old format, and this side refuses it. Set the secret on the sending side. |
| `bad_json_payload` | The body was not JSON. Usually a proxy rewriting the request. |

The repository's smoke test covers all of this. From your checkout:

```
tests/smoke.sh
```

Section 27 is the peer transfer section.

## The other endpoint

`cms/services/transfer_case_lsxml.php` accepts a case as an LSXML document
instead, which is what some other case management systems export. It is
authenticated the same way, with an account under Transfer Options.

Two things to know. It refuses any document carrying a `<!DOCTYPE`
declaration, because a document type declaration can tell an XML parser to go
and read a file or a URL of the sender's choosing. A case export has no
legitimate reason to have one. And its reply is now just the new case number in
brackets — it used to send the whole case row back, including columns the
sending organisation never provided.

---

[OCM Admin Manual](OCM-Admin-Manual)
