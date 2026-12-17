# RFC: Webmail-Federation Protocol

- **Name:** Webmail-Federation
- **Version:** 0.3 (draft); protocol version `0.2` on the wire (§10)
- **Status:** Draft. The Basic tier is implemented in `webmail-server`; the
  Registrar extension is not.
- **Date:** 2026-10-21
- **Editor:** Maurits van der Schee

## Abstract

This document specifies Webmail-Federation, an HTTPS-based protocol for
exchanging messages between independently operated Webmail Domains. A Webmail
Domain is the authoritative host for mailboxes under exactly one DNS domain; a
single physical Server may host one or more Domains, each appearing to its peers
as an independent participant. Webmail-Federation is a narrower alternative to
SMTP between cooperating Webmail Domains — it does not replace SMTP on the open
internet. The protocol covers peer discovery, envelope format, cryptographic
authentication, idempotent delivery, attachment transfer, and error semantics.
It does not cover user authentication, end-to-end encryption of content, or spam
filtering; those concerns are addressed elsewhere.

## Status of this memo

This is a working draft. It is intended to become the reference protocol
specification for the `webmail-federation` project. Until version 1.0 is
published, the wire format and endpoint paths are subject to incompatible
change.

## 1. Conventions and terminology

### 1.1 Requirement levels

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**,
**SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this
document are to be interpreted as described in RFC 2119 and RFC 8174 when, and
only when, they appear in all capitals.

The name "Webmail-Federation" is used consistently throughout. Implementations
are free to refer to it as they like; the wire protocol does not carry the name.

### 1.2 Deployment hierarchy

Webmail-Federation participants form a four-level hierarchy. Only the Domain and
User levels are observable on the wire; Server and Customer are implementation
details of a given deployment and are not negotiated, advertised, or transmitted
by this protocol.

```
Server      (physical deployment; process + database)
  └── Customer    (tenant / billing / admin boundary; internal only)
        └── Domain      (DNS domain; federation participant on the wire)
              └── User        (mailbox holder; identified by sender_email)
```

### 1.3 Term definitions

- **DNS domain** — The bare internet domain a Domain is authoritative for (e.g.
  `example.com`).
- **Federation hostname** — The fixed hostname `webmail.{domain}` under which
  every endpoint defined by this document is served. All protocol URLs are
  rooted at `https://webmail.{domain}`. No other subdomain is permitted (see
  §4.1 and §9.2).
- **Domain** — The logical Webmail-Federation participant. A Domain is
  authoritative for exactly one DNS domain and for the mailboxes local to it.
  All wire-protocol rules apply per-Domain.
- **Server** — A physical deployment of the Webmail backend (process +
  database). A Server hosts one or more Customers; each Customer owns one or
  more Domains.
- **Customer** — A Server-internal tenant entity that owns one or more Domains
  and the Users within them. The Customer concept is not transmitted on the
  wire; peers **MUST NOT** be given any way to infer whether two Domains share a
  Customer.
- **User** — An individual account within a Customer. A User belongs to exactly
  one Customer and may hold addresses (aliases) in any Domain owned by that
  Customer. On the wire, a User is identified only by the `sender_email` on
  outbound envelopes (§5.2).
- **Local recipient** — An account whose address ends in the receiving Domain's
  own DNS domain.
- **Remote recipient** — An account whose address ends in any other DNS domain.
- **Origin Domain** — The Domain whose user composes a new message.
- **Destination Domain** — The Domain authoritative for a Remote recipient.
- **Envelope** — The JSON document transferred between Domains for one message
  (§5).
- **Peer descriptor** — The JSON document published at the Federation hostname
  describing a Domain to its peers (§4.2).
- **Federation-enabled DNS domain** (or "federated domain") — A DNS domain for
  which the observing Domain holds a cached, successfully validated peer
  descriptor (§4.3). Federation status is observer-relative: `example.com` may
  be federated from the point of view of `103mail.com` but not from `acme.io`'s
  if `acme.io` has never successfully discovered it.
- **Registrar** — A Domain whose peer descriptor advertises `"registrar": true`
  (§4.2). Registrars accept envelopes addressed to External addresses and expose
  the endpoints in §8.3–§8.5. Non-Registrar is the default.
- **Default Registrar** — The one Registrar Domain to which a non-Registrar
  Domain sends envelopes for External addresses (§8.2). Every non-Registrar
  Domain has one; a Registrar is its own.
- **External address** — A mail address whose domain is neither the
  Destination's own DNS domain nor a Federation-enabled DNS domain from the
  Destination's point of view (e.g. `alice@gmail.com` to any Destination that
  does not federate with `gmail.com`).

## 2. Goals and non-goals

### 2.1 Goals

- Permit a user at domain `A` to send a message to a user at domain `B` when `A`
  and `B` are served by separate Webmail Domains.
- Preserve the no-SMTP property: no message body is delivered to a host that is
  not a Webmail Domain.
- Authenticate every inter-Domain request so that a Domain cannot spoof messages
  purporting to originate at a third domain.
- Be idempotent under retry.
- Permit the Origin to accept and durably persist a user's compose action even
  when the Destination is unreachable, and to retry delivery asynchronously.
- Permit Domains that advertise the Registrar role (§8) to resolve External
  addresses to Federation-enabled canonicals and route envelopes accordingly,
  without requiring a global registry.
- Permit Domains that advertise chat (§14) to hold a chat between users on
  different Domains, under the same authentication and the same no-SMTP
  property as mail.
- Permit Domains that advertise calendar (§15) to invite users on other
  Domains to a meeting and to carry their answers, under the same rules, as
  envelopes between Domains rather than as invitations sent by mail.

### 2.2 Non-goals

- Transparent relay through untrusted intermediaries: envelopes flow Origin →
  Destination directly, or Origin → Registrar → Destination for
  External-addressed envelopes. No opaque relay chains.
- Backwards compatibility with SMTP, IMAP, JMAP, or any existing internet mail
  protocol.
- End-to-end encryption or signing of message content for end-user verification.
  Signatures in this protocol authenticate Domain-to-Domain transport only.
- Carrying typing indicators, presence, or edits to sent messages between
  Domains (§14.6).
- Exchanging meetings with calendars that are not Webmail Domains, through
  iCalendar, iTIP, iMIP, CalDAV or any other calendar protocol (§15).
- Cross-Domain address portability (a User at `alice@example.com` cannot retain
  that address when moving to `acme.io`). Note: Registrar "forwarder" aliases
  (§8.5) route External addresses to federated canonicals and preserve
  sender-visible labels; this is a routing indirection inside the Registrar, not
  address portability across Domains.

## 3. Protocol overview

A Webmail-Federation exchange for a single message proceeds as follows:

```
Origin Domain                                    Destination Domain
      |                                                      |
      |  1. GET /.well-known/webmail-federation              |
      |     (one-time; cached up to 24h; §4.3)               |
      |----------------------------------------------------->|
      |<-----------------------------------------------------|
      |         peer descriptor                              |
      |                                                      |
      |  2. POST /api/v1/federation/inbound (signed env; §6) |
      |----------------------------------------------------->|
      |<-----------------------------------------------------|
      |                 202 Accepted                         |
```

Step 1 is cacheable and idempotent. Step 2 is the normative transfer event and
carries the message body and all attachment bytes in a single request; there is
no separate fetch step.

### 3.1 Reliability model

Every inter-Domain request runs over HTTPS against a remote peer whose
availability the Origin does not control. Implementations **MUST** design for
unreliable transport.

- **User-facing actions MUST NOT block on remote peers.** When a User composes a
  message, accepts a claim, or performs any action whose scope includes a remote
  Domain, the Origin **MUST** durably persist the user's intent locally before
  returning success to the user. The remote HTTP call is performed by a
  background worker after the user has been acknowledged.
- **Mutating requests are retried with idempotency.** Every mutating outbound
  request — inbound envelope (§6), `claim-by-real-email` (§8.5) — carries a
  UUIDv7 identifier (`envelope_id`, `claim_id`) chosen before the first attempt
  and reused on every retry. The Destination **MUST** deduplicate on
  `(X-Federation-Sender, identifier)` and return the original terminal response
  on replay without re-applying side effects. See §6.4 for the retry schedule.
- **Read requests MAY be synchronous but MUST be bounded.** Peer discovery
  (§4.1), registrar lookup (§8.3), and pending-shadows queries (§8.4) are GETs
  (or POSTs with no state mutation, in the case of §8.3 — see that section).
  Callers **MAY** block on the result. Every such request **MUST** carry a
  finite connect and read timeout. On timeout or transport failure,
  implementations **MUST** have a fallback behavior specified by the calling
  flow (e.g. re-queue, use cached value, proceed with fallback target).
- **No synchronous fan-out.** If a single user action would contact multiple
  remote Domains, the Origin **MUST** dispatch each Destination independently.
  One peer's slowness or failure **MUST NOT** block delivery to the others.
- **Permanent failure has a user-visible consequence.** When the retry budget is
  exhausted or a terminal `4xx` (other than `408`, `425`, `429`) is received,
  the Origin **MUST** produce a local bounce per §6.5. An exhausted retry that
  silently disappears is not conformant.

## 4. Peer discovery

### 4.1 Well-known endpoint

Each Domain **MUST** publish its peer descriptor at:

```
https://webmail.{domain}/.well-known/webmail-federation
```

Publication at the apex (`https://{domain}/...`) and at any subdomain other than
`webmail.` is not defined by this protocol. Peers **MUST NOT** probe, accept, or
cache peer descriptors served from any hostname other than `webmail.{domain}`.
This is consistent with RFC 8615 §3, which delegates the hostname-scope choice
to the application specification.

The endpoint:

- **MUST** be served exclusively over HTTPS (see §9.2 for TLS requirements).
- **MUST** respond with `Content-Type: application/json; charset=utf-8`.
- **MUST NOT** require client authentication (the descriptor itself is public).
- **MUST NOT** redirect. A peer that receives a `3xx` response from the
  well-known URL **MUST** abort the fetch and treat discovery as failed.
- **MUST NOT** return a response body larger than 65536 bytes. A peer **MUST**
  cap its read at that size and abort if exceeded.

A Server hosting multiple Domains **MUST** serve a distinct peer descriptor at
each Domain's Federation hostname; descriptors **MUST NOT** be shared across DNS
domains. Each co-hosted Domain **MUST** carry its own `public_key`.

### 4.1.1 Subdomain Domains

A Domain's DNS domain **MAY** be a subdomain (e.g. `mail.example.com`,
`eu.acme.io`). The `webmail.` label is always prepended to the Domain's full DNS
domain — it is not hoisted to the registrable parent. The Federation hostname is
therefore exactly one DNS label deeper than the Domain's DNS domain, regardless
of depth:

| Domain DNS domain        | Federation hostname (required)   | Not acceptable                            |
| ------------------------ | -------------------------------- | ----------------------------------------- |
| `example.com`            | `webmail.example.com`            | —                                         |
| `mail.example.com`       | `webmail.mail.example.com`       | `webmail.example.com`                     |
| `eu.tenant.corp.example` | `webmail.eu.tenant.corp.example` | `webmail.corp.example`, `webmail.example` |

Consequences:

- The peer descriptor for a subdomain Domain **MUST** be served at
  `https://webmail.{subdomain}/.well-known/webmail-federation` where
  `{subdomain}` is the Domain's full DNS domain. Peers **MUST NOT** probe,
  accept, or cache a descriptor fetched from the registrable parent's Federation
  hostname as authoritative for a subdomain.
- The TLS certificate presented at the Federation hostname **MUST** be valid for
  that exact hostname (§9.2). A certificate valid only for `webmail.{parent}` is
  insufficient; a wildcard covering `*.{parent}` does not cover
  `webmail.sub.{parent}` (RFC 6125 §6.4.3 wildcards match a single label).
- A parent Domain and a subdomain Domain are independent Webmail-Federation
  participants. `webmail.example.com` asserts nothing about
  `webmail.mail.example.com`, and vice versa; their descriptors, public keys,
  Registrar status, and address spaces **MUST NOT** be conflated. A peer that
  federates with `example.com` does not thereby federate with
  `mail.example.com`; a separate discovery (§4.3) is required.
- `envelope.origin_domain` and the domain part of `message.sender_email`
  **MUST** be byte-equal to the Domain's DNS domain. Parent/child DNS
  relationships confer no substitution (this reiterates §8.5 step 2 for the
  general case).

### 4.2 Peer descriptor

The descriptor is a JSON object (RFC 8259) with the following members:

| Field                  | Type    | Required | Description                                                                                                                                                                 |
| ---------------------- | ------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `domain`               | string  | yes      | The DNS domain the Domain is authoritative for. **MUST** match the host suffix `webmail.{domain}` from which the descriptor was fetched.                                    |
| `public_key`           | string  | yes      | Current Ed25519 signing public key, encoded as `ed25519:{b64}` where `{b64}` is RFC 4648 §4 base64 (with padding) of the 32 raw public-key bytes.                           |
| `previous_public_keys` | array   | no       | Ed25519 public keys in the same encoding, accepted by this Domain's peers during a rotation window (§9.5). Absent or `[]` if no rotation is in progress. Maximum 4 entries. |
| `versions`             | array   | yes      | Non-empty array of protocol version strings this Domain understands, e.g. `["0.2"]`.                                                                                        |
| `registrar`            | boolean | no       | `true` if this Domain is a Registrar (§8). Defaults to `false`.                                                                                                             |
| `chat`                 | boolean | no       | `true` if this Domain implements the chat extension (§14), in which case `versions` includes `"0.3"`. Defaults to `false`.                                                 |
| `calendar`             | boolean | no       | `true` if this Domain implements the calendar extension (§15), in which case `versions` includes `"0.3"`. Defaults to `false`.                                             |
| `tasks`                | boolean | no       | `true` if this Domain implements the tasks extension (§16), in which case `versions` includes `"0.3"`. Defaults to `false`.                                               |
| `max_envelope_bytes`   | integer | no       | Advertised inbound envelope-body size cap in bytes. Default when absent: `10485760` (10 MiB).                                                                               |
| `max_attachment_bytes` | integer | no       | Advertised per-attachment decoded size cap in bytes. Default when absent: `26214400` (25 MiB).                                                                              |

Endpoint paths are fixed by this specification — they are not advertised in the
descriptor. For version `0.2`, every Webmail-Federation Domain serves its
endpoints at:

| Endpoint              | Fixed URL                                                                          |
| --------------------- | ---------------------------------------------------------------------------------- |
| Peer descriptor       | `https://webmail.{domain}/.well-known/webmail-federation`                          |
| Inbound envelope      | `https://webmail.{domain}/api/v1/federation/inbound`                               |
| Claim by real email   | `https://webmail.{domain}/api/v1/federation/claim-by-real-email` (Registrars only) |
| Registrar lookup      | `https://webmail.{domain}/api/v1/registrar/lookup` (Registrars only)               |
| Pending-shadows query | `https://webmail.{domain}/api/v1/registrar/pending-shadows` (Registrars only)      |

A peer **MUST** derive these URLs from the fetched descriptor's `domain` field;
a peer **MUST NOT** accept a descriptor that attempts to override any endpoint
path (descriptor fields such as `inbound_path`, `backend`, or `inbound` are not
defined in this version; if present, they **MUST** be ignored per the
unknown-field rule below).

Unknown fields in the descriptor **MUST** be ignored by the fetching peer.

Example:

```json
{
  "domain": "example.com",
  "public_key": "ed25519:MTIzNDU2Nzg5MDEyMzQ1Njc4OTAxMjM0NTY3ODkwMTI=",
  "previous_public_keys": [],
  "versions": ["0.2"],
  "registrar": false,
  "max_envelope_bytes": 10485760,
  "max_attachment_bytes": 26214400
}
```

A fetching peer **MUST** reject a descriptor that:

- fails JSON parsing,
- is missing any required field,
- carries a `domain` not matching the Federation hostname from which it was
  fetched,
- carries a `public_key` that does not decode to exactly 32 bytes,
- carries `previous_public_keys` with more than 4 entries or any entry that does
  not decode to exactly 32 bytes,
- carries an empty `versions` array.

### 4.3 Trust-on-first-use and caching

A Domain **MUST** cache the peer descriptor keyed by DNS domain. On first
successful fetch, it pins the `public_key` (trust on first use) and uses it to
verify subsequent signatures from that DNS domain.

Refresh policy:

- A Domain **MUST NOT** refresh a cached descriptor more often than once every
  24 hours, except as required below.
- A Domain **MUST** refresh if an inbound signature fails verification against
  the currently cached keyset (current `public_key` plus any non-expired
  `previous_public_keys` entries).
- A Domain **MAY** refresh when it is notified by operational means (log, admin
  action) that a peer has rotated its key.
- A Domain that has failed discovery (404, TLS failure, JSON error) **MUST NOT**
  re-probe that peer more often than once per hour per failure (negative-cache
  floor).

A Domain **MAY** expose an operator-controlled allowlist of peer domains;
envelopes from peers not on the allowlist **MUST** be rejected with
`403 Forbidden` (§6.3, §9.7).

## 5. Envelope format

### 5.1 Content type and encoding

Envelopes are JSON objects per RFC 8259, transferred with:

```
Content-Type: application/json; charset=utf-8
```

Requests **MUST NOT** carry `Content-Encoding: gzip` or any other compression on
the request body, because the signature (§6.2) is computed over the transmitted
body bytes and compression middleware would invalidate it. Responses **MAY** be
compressed.

`Transfer-Encoding: chunked` is permitted; the signed bytes are the reassembled
body, not the wire chunks.

### 5.2 Envelope schema

```json
{
  "version": "0.2",
  "envelope_id": "018f4d2b-9f21-7890-abcd-ef0123456789",
  "origin_domain": "103mail.com",
  "origin_sent_at": "2026-04-23T10:15:00.000Z",
  "thread": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef0123456790",
    "subject": "Hello from 103mail",
    "in_reply_to": null,
    "members": [
      "1234567@103mail.com",
      "bob@example.com",
      "carol@example.com",
      "erin@mail.acme.io"
    ]
  },
  "message": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef0123456791",
    "sender_email": "1234567@103mail.com",
    "sender_name": "Alice",
    "body": "plain text body",
    "body_html": "<p>optional html body</p>",
    "sent_at": "2026-04-23T10:15:00.000Z"
  },
  "attachments": [
    {
      "federation_id": "018f4d2b-9f21-7890-abcd-ef0123456792",
      "file_name": "report.pdf",
      "mime_type": "application/pdf",
      "file_size": 138241,
      "hash_sha256_hex": "3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b",
      "data": "JVBERi0xLjQK..."
    }
  ],
  "recipients": [
    "bob@example.com",
    "carol@example.com"
  ]
}
```

### 5.3 Field rules

Lengths below are maximum decoded byte lengths of the UTF-8 string. Receivers
**MUST** reject envelopes that violate these bounds with `400 Bad Request` and
`error = "schema_violation"`.

| Field                   | Type   | Required | Constraint                                                                                                                                                                                                                                                          |
| ----------------------- | ------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version`               | string | yes      | **MUST** appear in the Destination's advertised `versions`. Otherwise `400 unsupported_version`.                                                                                                                                                                    |
| `envelope_id`           | string | yes      | UUIDv7 per RFC 9562, canonical hyphenated lowercase form.                                                                                                                                                                                                           |
| `origin_domain`         | string | yes      | Lowercased DNS name. **MUST** equal `X-Federation-Sender` (§6.1) and **MUST** equal the domain part of every `message.sender_email`.                                                                                                                                |
| `origin_sent_at`        | string | yes      | RFC 3339 UTC timestamp with trailing `Z`. Millisecond precision permitted; higher precision **MUST NOT** be used.                                                                                                                                                   |
| `thread.federation_id`  | string | yes      | UUIDv7.                                                                                                                                                                                                                                                             |
| `thread.subject`        | string | yes      | May be empty string. Max 998 bytes.                                                                                                                                                                                                                                 |
| `thread.in_reply_to`    | string | no       | If non-null, a UUIDv7 that is the `federation_id` of a thread the Origin has previously sent to or received from the Destination. The Destination **MAY** accept an envelope whose `in_reply_to` it has not seen and **SHOULD** create a fresh thread in that case. |
| `thread.members`        | array  | no       | 1–1000 entries. Each entry is an addr-spec. Everyone subscribed to the thread at the Origin when the message was sent, on any Domain, including `message.sender_email` (unless it is `mailer-daemon`, §6.5, or in `thread.left`, §5.6) and every entry of `recipients`. Absent means `message.sender_email` plus `recipients`.                     |
| `thread.refused`        | array  | no       | 0–100 entries. Each entry is an addr-spec on the Origin's own DNS domain that the Origin refused as unknown (§6.5). None of them may appear in `thread.members`.                                                                                                                 |
| `thread.left`           | array  | no       | 0–100 entries. Each entry is an addr-spec on the Origin's own DNS domain of a member who left the thread (§5.6). None of them may appear in `thread.members`.                                                                                                                 |
| `message.federation_id` | string | yes      | UUIDv7.                                                                                                                                                                                                                                                             |
| `message.sender_email`  | string | yes      | RFC 5321 / 5322 addr-spec. Lowercased domain part. Max 320 bytes.                                                                                                                                                                                                   |
| `message.sender_name`   | string | no       | If present, max 255 bytes.                                                                                                                                                                                                                                          |
| `message.body`          | string | yes      | Plain-text body. May be empty. Max 1048576 bytes (1 MiB).                                                                                                                                                                                                           |
| `message.body_html`     | string | no       | HTML body. Max 4194304 bytes (4 MiB).                                                                                                                                                                                                                               |
| `message.sent_at`       | string | yes      | Same rules as `origin_sent_at`. Orders the thread (§5.5).                                                                                                                                                                                                                                                                |
| `attachments`           | array  | yes      | 0–64 entries. See §7 for attachment field rules.                                                                                                                                                                                                                    |
| `recipients`            | array  | yes      | 1–100 entries. Each entry is an addr-spec. **MUST** either all share the Destination's DNS domain, or the Destination **MUST** be a Registrar (§8.2).                                                                                                               |

**Recipients and members.** `recipients` is who this envelope is delivered to;
`thread.members` is who the thread belongs to. A thread with members on several
Domains reaches each of them through its own envelope, each listing only that
Destination's addresses in `recipients`, while all of them carry the same
`thread.members`. The Destination delivers only to `recipients`, and records
`thread.members` as the thread's membership, so that a reply written there is
sent to every member on every Domain. It adds members it did not know of and
removes none on the strength of an envelope, with two exceptions. It does not
record an address on its own DNS domain that has no account there: that
address is refused (§6.3), not a member. And it stops treating an address in
`thread.refused` or `thread.left` as a member, but only an address on the
Origin's own DNS domain. A Domain speaks only for its own addresses, so it ignores any other
entry, and no Domain can remove people who live elsewhere. An envelope whose `recipients` are
not all on the Destination's DNS domain is rejected with `400 not_registrar`,
unless the Destination is a Registrar (§8.2).

Unknown fields in the envelope **MUST** be ignored by the Destination. No
unknown field may carry side effects.

### 5.4 Idempotency and retention

A Destination **MUST** deduplicate envelopes by
`(X-Federation-Sender, envelope_id)`. Re-delivery of the same key **MUST**
produce the same terminal response (typically `202 Accepted`) without
re-inserting messages into mailboxes.

Destinations **MUST** retain the `(sender, envelope_id)` dedup record for at
least 96 hours from first acceptance. This exceeds the §6.4 retry budget by 24
hours to cover clock skew and re-queue edge cases. Origins **MUST NOT** issue
retries after the 72-hour budget has elapsed.

### 5.5 Message order

The messages of a thread have one order, the same on every Domain: ascending by
`message.sent_at` truncated to whole seconds, then by `message.federation_id`
compared as lowercase strings. Every Domain **MUST** present a thread's
messages in this order, so that every member reads the same conversation
however and whenever each message reached them. Comparing whole seconds keeps
the order the same between implementations that store time at different
precisions.

- The Origin **MUST** set `message.sent_at` from its own clock when the message
  is written, and **MUST** assign `message.federation_id` at the same moment,
  not later. A UUIDv7 begins with its creation time in milliseconds, so the
  identifier orders messages written within the same second, and it never
  changes.
- A Destination takes `message.sent_at` as given and **MUST NOT** replace it
  with the time it received the message, whether it lies in the past (an
  envelope may legitimately arrive up to 72 hours after it was written, §6.4)
  or ahead of the Destination's own clock.
- A message that arrives late is placed at its send time, which may be above
  messages that reached the Destination before it. Implementations **SHOULD**
  make such a message noticeable to the reader, for example by marking it
  unread.

A reply belongs to the thread, not to a message: nothing in an envelope says
which earlier message it answers, and `thread.in_reply_to` names a thread.
A thread is one conversation in one order, read the same by every member.

The order rests on each Origin's clock, so two messages written seconds apart
on different Domains can be read in a different order than they were written,
but every member reads the same one. A Domain whose clock is wrong, or that
dates its own messages earlier or later on purpose, moves them up or down a
thread. That changes only the order a conversation is read in, never who wrote
what.

### 5.6 Membership changes

Who is on a thread changes in three ways, and each travels as a message in the
thread, so every member sees it happen and every Domain learns of it the same
way:

- **Joining.** A member adds someone with a message saying so. The new address
  is in that message's `thread.members`, and its Domain is among the
  Destinations. A Domain that already holds the thread **SHOULD** show a member
  it newly receives the thread for its earlier messages, so that an invitation
  brings the history. How the history reaches a Domain that does not hold the
  thread yet is not defined in this version.
- **Leaving.** Only a member's own Domain can say they left. It sends a message
  in the thread from the member, saying they left, to every other member's
  Domain, with the member in `thread.left` and not in `thread.members`. After
  that, its Domain does not deliver the thread to them and does not accept a
  message on it from them. An envelope written before the notice reached its
  sender may still name them: the Destination delivers it to nobody who left
  and does not refuse them, since they exist, and answers `202` even when that
  leaves nobody to deliver to.
- **Refusal.** An address that does not exist is refused by its own Domain,
  which tells the thread in the same way (§6.5).

Nobody can remove another member: a Destination applies `thread.left` and
`thread.refused` only to addresses on the sender's own domain (§5.3).

Nobody can add themselves either. A Destination that holds the thread named
by `thread.federation_id` (or, failing that, by `thread.in_reply_to`)
**MUST** refuse a message on it whose `message.sender_email` is not a member
of that thread there, with `425 not_a_member`, and **MUST NOT** record the
sender as a member on the strength of `thread.members`. A Domain's
`mailer-daemon` (§6.5) is exempt. The refusal is transient on purpose: a new
member's Domain may send before the message that added them has reached this
Destination, and the Origin's retry (§6.4) then gets in once it has. A sender
who was never added keeps getting `425` until the Origin's budget runs out.

## 6. Inbound transfer

### 6.1 Request

The Origin Domain issues a `POST` to the fixed inbound URL derived from the
Destination's `domain`:

```
POST https://webmail.{destination_domain}/api/v1/federation/inbound
Host: webmail.{destination_domain}
Content-Type: application/json; charset=utf-8
Content-Length: {decimal length of body}
Date: {RFC 7231 IMF-fixdate, UTC}
X-Federation-Version:   0.2
X-Federation-Sender:    {origin_domain}
X-Federation-Nonce:     {unique per sender per 10-minute window}
X-Federation-Signature: ed25519:{base64(signature)}

{envelope JSON}
```

The path `/api/v1/federation/inbound` is fixed by this specification (§4.2) and
**MUST NOT** be configured by either peer. An Origin that receives a `3xx`
redirect on this URL **MUST** abort; redirects are not honored.

All listed headers are **REQUIRED**. The `Date` header **MUST** be present (the
§6.2 clock-skew check depends on it).

`X-Federation-Nonce` **MUST** be a 128-bit value encoded as RFC 4648 §5
base64url without padding (22 chars). A ULID or a UUIDv7 is acceptable as long
as the encoded form is base64url-unpadded. The value must be unique per sender
within a 10-minute window.

HTTP version: `HTTP/1.1` or `HTTP/2` **MUST** be supported by every conformant
Destination. `HTTP/3` **MAY** be supported. `Transfer-Encoding: chunked` is
permitted; `Content-Encoding` on the request body is not (§5.1).

### 6.2 Signature

Ed25519 (RFC 8032) is the only signature scheme in this version. The signature
is computed over the following bytes, concatenated in order with no additional
separators beyond the explicit `0x0A` bytes shown:

```
signing_input =
    <X-Federation-Version, UTF-8 bytes>        0x0A
    <X-Federation-Sender,  UTF-8 bytes>        0x0A
    <X-Federation-Nonce,   UTF-8 bytes>        0x0A
    <Date,                 UTF-8 bytes>        0x0A
    <request body bytes as transmitted>

signature = Ed25519.sign(private_key_of(origin_domain), signing_input)
```

- No pre-hashing. Ed25519 handles hashing internally.
- The request body bytes are the exact bytes the Origin transmitted (after
  reassembling any HTTP chunking, before any hypothetical decompression — none
  is allowed on the request).
- `ed25519:{base64}` is RFC 4648 §4 standard base64 with padding. The encoded
  signature is 64 raw bytes → 88 base64 chars (including trailing `=`).

Verification on the Destination:

```
signing_input = reconstruct from the same four headers + received body
Ed25519.verify(resolved_public_key, signature, signing_input)
```

Where `resolved_public_key` is the current `public_key` of the sender's cached
descriptor (§4.3), or any entry in `previous_public_keys` — the verifier
**MUST** accept any match.

The Destination **MUST** reject with `401 Unauthorized` if any of the following
is true:

- `X-Federation-Signature` does not verify against any of the sender's currently
  valid keys (→ `bad_signature`).
- `X-Federation-Sender` does not match `envelope.origin_domain` (→
  `sender_mismatch`).
- `X-Federation-Sender` does not match the domain part of every
  `message.sender_email` (→ `sender_mismatch`).
- `X-Federation-Nonce` has been seen within the last 10 minutes from this sender
  (→ `replay`).
- `Date` is absent, unparseable, or more than 5 minutes from the Destination's
  clock (→ `stale_request`).

### 6.3 Responses

| Status | Condition                                                                                                   | Body                                                                             |
| ------ | ----------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| 202    | Envelope accepted (new or idempotent replay), for at least one recipient.                                  | `{"envelope_id": "...", "status": "accepted", "refused_recipients": [...]}`      |
| 400    | Malformed envelope, unsupported version, schema violation, attachment mismatch.                             | `{"error": "<code>", "detail": "..."}`                                           |
| 401    | Signature, nonce, sender, or date check failed.                                                             | `{"error": "bad_signature" \| "sender_mismatch" \| "replay" \| "stale_request"}` |
| 403    | Origin domain is not on the Destination's allowlist.                                                        | `{"error": "peer_not_allowed"}`                                                  |
| 404    | All `recipients` are unknown at the Destination and none were onboarded.                                    | `{"error": "no_recipients"}`                                                     |
| 410    | A task for a list that is deleted, or from which every recipient was removed (§16.2, §16.6).                | `{"error": "list_deleted"}`                                                      |
| 413    | Envelope body exceeds `max_envelope_bytes`.                                                                 | `{"error": "too_large"}`                                                         |
| 415    | `Content-Type` is not `application/json; charset=utf-8`, or `Content-Encoding` was set on the request body. | `{"error": "unsupported_media_type"}`                                            |
| 425    | `message.sender_email` is not a member of a thread the Destination holds (§5.6).                           | `{"error": "not_a_member"}`                                                      |
| 429    | Rate limit exceeded.                                                                                        | `{"error": "rate_limited", "retry_after_seconds": n}`                            |
| 5xx    | Transient Destination failure.                                                                              | `{"error": "server_error"}`                                                      |

**Partial acceptance.** When the Destination delivers to some recipients but
not to others, it answers `202` and lists every recipient it did not deliver to
in `refused_recipients`, an array of objects `{"address": "...", "error":
"<code>"}`. The only code defined in this version is `unknown_recipient`: the
address is on the Destination's DNS domain and has no account there. The field
is omitted or empty when every recipient was delivered to. A replay of the
envelope (§5.4) **MUST** return the same list. When no recipient can be
delivered to, the Destination answers `404 no_recipients` instead. An Origin
that does not understand the field ignores it (§10), and so does not bounce
the refused recipients.

`400`, `401`, `403`, `404`, `410`, `413`, and `415` are **permanent**; the Origin
**MUST NOT** retry the same envelope. A `410` is not bounced (§16.2). `408`, `425`, `429`, and `5xx` are
**transient** and **SHOULD** be retried per §6.4.

Every error response **SHOULD** carry a `Retry-After` HTTP header on `429`;
`retry_after_seconds` in the JSON body is a convenience mirror.

### 6.4 Retry policy

Retry schedule for transient failures (chat envelopes use the shorter one of
§14.4):

- **Base delay:** 30 seconds.
- **Backoff:** Exponential with base 2 and full jitter per attempt. Cap delay at
  1 hour.
- **Budget:** exactly 72 hours from the first attempt. **MUST NOT** retry after
  the budget has elapsed.
- **Rate-limit pushback:** On `429` with `Retry-After` or `retry_after_seconds`,
  the Origin **MUST** delay at least that long for the next attempt to that
  Destination and **SHOULD** pause other outbound sends to the same Destination.

Network-level errors (connection refused, TLS failure, connect timeout, read
timeout) are treated as transient.

**Backfill.** A message whose envelope used up the budget without a response
is not abandoned. The Destination may only have been unreachable, and its
members would otherwise have a gap in the thread for good. The Origin
**SHOULD** keep such a message and, once the Destination answers again (for
example, its peer descriptor can be fetched), send it again: a new envelope
with a new `envelope_id`, the same `thread` and `message`, and the same
`recipients`. The new envelope has a budget of its own. The Destination stores
the message in its place in the thread (§5.5), so it may appear above
messages that reached it earlier, and **SHOULD** make it noticeable as for any
late message. An envelope refused with a permanent `4xx` is not sent again.

### 6.5 Destination processing and bounce semantics

On accepting an envelope the Destination **MUST**:

1. Record `(X-Federation-Sender, envelope_id)` in the dedup table (retention per
   §5.4).
2. For each recipient in `recipients`, resolve or create the target User account
   within the Destination's tenancy. Onboarding policy for
   unknown-but-acceptable recipients is implementation-defined and out of scope
   for this document. A recipient that is neither resolved nor onboarded is
   not delivered to: the Destination lists it in `refused_recipients` (§6.3),
   or responds `404 no_recipients` when that leaves no recipient at all.
3. Persist per-recipient delivery state (the specific table layout is out of
   scope; the federation identifiers **MUST** be retrievable so that reply
   correlation by `thread.federation_id` is possible).
4. Emit the Destination's notification to each recipient. The notification body
   is out of scope.

On permanent failure (retry budget exhausted, or a permanent 4xx received), the
Origin **MUST** generate a local bounce back to the sender. On a `202` whose
`refused_recipients` is not empty, the Origin **MUST** generate one for those
recipients, with the `error` code each entry carries; it **MUST** ignore any
entry whose address was not in the envelope's `recipients`, so a Destination
cannot cause bounces for addresses it was never sent.

A recipient refused as `unknown_recipient`, or named in an envelope answered
`404 no_recipients`, did not receive the message and is not a member of the
thread. The Origin **SHOULD** stop treating it as one: leave it out of
`thread.members` and out of the `recipients` of later envelopes for that
thread, so that the sender is told once rather than on every reply.

The thread's other Domains may already have recorded the refused address as a
member, from the `thread.members` of the envelope that named it. The Domain
that refused it **SHOULD** tell them the way an addition is told: with a
message in the thread from `mailer-daemon@{its domain}`, saying which addresses
do not exist there, sent to every other member's Domain like any other message,
with those addresses in `thread.refused`. Unlike a bounce, this message is
federated. `mailer-daemon` is never a member of a thread: such a message's
`thread.members` need not include it, and a Destination does not record it.

In either case:

- The bounce is a local `message` row inserted into the sender's inbox, under
  the same `customer` tenancy as the original sender.
- Subject: `"Delivery failed: {original subject}"`.
- Body: a plain-text summary identifying (a) the failed recipient addresses and
  their Destination Domain, (b) the terminal HTTP status and `error` code
  received (or `"timed_out"` if the budget was exhausted), (c) the `envelope_id`
  for correlation, and (d) for `"timed_out"`, that the message will be sent
  again when the Destination can be reached (§6.4).
- `sender_email`: a reserved local-part `mailer-daemon@{origin_domain}`.
- The bounce is local — it is **NOT** a federated envelope and **MUST NOT**
  leave the Origin Server.

## 7. Attachment transfer

All attachment bytes **MUST** be carried inline in the envelope. The `data`
field is the attachment bytes encoded as RFC 4648 §4 standard base64 (with
padding). After a Destination accepts an envelope it holds a self-contained
copy; no subsequent request to the Origin is ever required to read an
attachment. This preserves readability if the Origin is decommissioned.

Per-attachment field rules:

| Field             | Type    | Required | Constraint                                                                |
| ----------------- | ------- | -------- | ------------------------------------------------------------------------- |
| `federation_id`   | string  | yes      | UUIDv7.                                                                   |
| `file_name`       | string  | yes      | UTF-8, max 255 bytes. Receivers **MUST** sanitize for storage/display.    |
| `mime_type`       | string  | yes      | RFC 6838 media type. Max 255 bytes.                                       |
| `file_size`       | integer | yes      | Decoded byte length of `data`. **MUST** match the decoded length exactly. |
| `hash_sha256_hex` | string  | yes      | SHA-256 of the decoded attachment bytes, lowercase hex, exactly 64 chars. |
| `data`            | string  | yes      | Base64-encoded attachment bytes.                                          |

The Destination **MUST** decode `data`, recompute `file_size` and
`hash_sha256_hex`, and reject the envelope with `400 attachment_mismatch` if
either differs.

Size limits:

- An Origin **MUST NOT** send an envelope exceeding the Destination's advertised
  `max_envelope_bytes` (counted as the body size in bytes after JSON
  serialization).
- An Origin **MUST NOT** send an attachment whose decoded size exceeds the
  Destination's advertised `max_attachment_bytes`.
- A Destination receiving either kind of violation **MUST** respond
  `413 too_large`.
- An Origin that needs to send an attachment larger than any Destination will
  accept **MUST** generate a permanent local bounce to the sender per §6.5. This
  protocol does not define an out-of-band transfer.

This design trades bandwidth and envelope size against simplicity, durability,
and the "all data local to every Domain" invariant. The tradeoff is deliberate
and is normative.

## 8. Registrar extension

This section defines additional wire protocol that applies only to Domains
advertising `"registrar": true` in their peer descriptor (§4.2). Non-Registrar
Domains are affected only by the Origin-side rules of §8.2: they send
External-addressed envelopes to their Default Registrar.

### 8.1 Registrar advertisement

A Domain **MAY** advertise `"registrar": true`. A Domain whose descriptor omits
`registrar`, or whose `registrar` is `false`, is a non-Registrar.
Non-Registrars:

- **MUST NOT** accept envelopes containing External addresses in `recipients`
  (§8.2).
- **MUST NOT** serve `/api/v1/registrar/lookup` or
  `/api/v1/registrar/pending-shadows` (or MAY return `404 Not Found` at those
  paths).
- **MUST NOT** accept `POST /api/v1/federation/claim-by-real-email` (§8.5).

A change in `registrar` status takes effect from a peer's next descriptor
refresh. Because refresh is rate-limited to once per 24 hours (§4.3), a flip has
up to 24h of lag at any given peer.

### 8.2 Recipient rule relaxation

When an envelope is delivered to a Domain whose current peer descriptor
advertises `"registrar": true`:

- `recipients` **MAY** contain External addresses.
- The Destination **MUST NOT** reject the envelope on grounds of `recipients`
  domain mismatch.
- The Destination is responsible for resolving or onboarding each External
  recipient. Internal resolution semantics are out of scope.

An Origin **MUST NOT** include any address that is not on the Destination's DNS
domain in `recipients` when sending to a non-Registrar Destination, whether it
is an External address or an address on another Domain. Such an envelope, if
received, **MUST** be rejected with `400 not_registrar`. One code covers both
because a Destination cannot tell them apart without discovering the other
domain, and the Origin's mistake is the same: only a Registrar accepts
addresses that are not its own.

An envelope mixing Destination-domain recipients and External recipients is
valid only when the Destination is a Registrar. An Origin **MAY** split by
recipient class and send separate envelopes.

**Stable selection of a Registrar for a given External address.** For any given
External recipient in an outbound send, an Origin **MUST** select exactly one
Registrar Domain as the Destination for that recipient and **MUST** keep that
selection stable across retries of the same envelope, across Origin restarts,
and across queue replays. Specifically:

- The chosen Registrar's DNS domain **MUST** be persisted in the Origin's
  outbound queue alongside the `envelope_id`, and **MUST** be re-read from the
  queue on each retry attempt. Fresh re-selection on retry is forbidden.
- If the chosen Registrar's descriptor no longer advertises `registrar: true` at
  retry time, the Origin **MUST** treat the send as permanently failed
  (`registrar_revoked`) and generate a bounce per §6.5.

**Default Registrar.** Every non-Registrar Domain **MUST** have a Default
Registrar: one Registrar Domain, on the same Server or another, that it sends
every External-addressed envelope to. How it is configured is out of scope, but
a non-Registrar Domain without one is not conformant (§11), and an
implementation **SHOULD** refuse to start without one. A Registrar is its own
Default Registrar and **MAY** resolve External recipients locally rather than
federating them.

Because every Domain has a Default Registrar, an Origin always has somewhere to
send an External recipient. It **MUST NOT** refuse, silently drop, or rewrite
such a recipient. If the Default Registrar cannot be reached, the retry and
bounce rules of §6.4 and §6.5 apply as for any other Destination, and the
stability requirement above still holds: every retry of an envelope goes to the
Registrar it was first queued for.

### 8.3 Registrar lookup

A Registrar **MUST** expose, at its Federation hostname:

```
POST https://webmail.{domain}/api/v1/registrar/lookup
Content-Type: application/json; charset=utf-8

{
  "version": "0.2",
  "hash":    "{sha256_hex of lowercased external address}"
}
```

This endpoint is `POST` rather than `GET` to keep the hash out of HTTP access
logs and proxy caches (§9.8). It is idempotent despite being `POST` and **MAY**
be retried freely. The request carries no authentication.

| Status | Condition                    | Body                                                                                                |
| ------ | ---------------------------- | --------------------------------------------------------------------------------------------------- |
| 200    | Authoritative record exists. | `{"canonical": "...", "forward_canonical": "..." \| null, "issued_at": "...", "expires_at": "..."}` |
| 404    | No authoritative record.     | `{"error": "not_found"}`                                                                            |
| 415    | Wrong content type.          | `{"error": "unsupported_media_type"}`                                                               |
| 429    | Rate limit exceeded.         | `{"error": "rate_limited", "retry_after_seconds": n}`                                               |

Rules:

- A Registrar **MUST** answer only from its own authoritative state. It **MUST
  NOT** recursively proxy through peer Registrars and serve the result as its
  own.
- A Registrar **MUST NOT** return records whose `expires_at` is in the past.
- At most one `{canonical, forward_canonical}` pair may be authoritative per
  `hash`; collisions are impossible by construction because
  `(domain_id, real_email)` is unique (the hash is per-address).
- A caller **MAY** cache `200` responses keyed by `(hash, responder_domain)`
  until `expires_at`. A caller **MUST NOT** serve cached peer responses via its
  own `/lookup` to third parties.
- Routing: if `forward_canonical` is non-null, deliver to the Domain
  authoritative for the domain of `forward_canonical` using `forward_canonical`
  as the recipient. Otherwise deliver to the Domain authoritative for the domain
  of `canonical` using `canonical` as the recipient.

### 8.4 Pending-shadow query

A Registrar **MUST** expose, at its Federation hostname:

```
POST https://webmail.{domain}/api/v1/registrar/pending-shadows
Content-Type: application/json; charset=utf-8
Date: {IMF-fixdate}
X-Federation-Version:   0.2
X-Federation-Sender:    {peer_registrar_domain}
X-Federation-Nonce:     {unique per sender per 10-minute window}
X-Federation-Signature: ed25519:{base64(signature)}

{
  "version": "0.2",
  "hash":    "{sha256_hex of lowercased external address}"
}
```

Authentication is identical to §6.2 with the request body in place of the
envelope. The Destination **MUST** reject with `401` if:

- The signature does not verify (→ `bad_signature`),
- `X-Federation-Sender`'s current descriptor does not advertise
  `registrar: true` (→ `not_registrar`),
- The nonce or `Date` checks fail (→ `replay` or `stale_request`).

| Status | Condition                                       | Body                                                                                                                                                                                                     |
| ------ | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 200    | One or more pending records exist for the hash. | `[ { "record_id": "...", "message_count": n, "oldest_sent_at": "...", "newest_sent_at": "...", "summary": [ { "federation_id": "...", "subject": "...", "sender_email": "...", "sent_at": "..." } ] } ]` |
| 404    | No pending records.                             | `{"error": "not_found"}`                                                                                                                                                                                 |
| 401    | Auth check failed.                              | `{"error": "<code>"}`                                                                                                                                                                                    |
| 429    | Rate limit exceeded.                            | `{"error": "rate_limited", "retry_after_seconds": n}`                                                                                                                                                    |

A "pending record" is a Registrar-internal state holding messages for an
External address not yet bound to a canonical. Internal life cycle is out of
scope.

### 8.5 Claim by real email

A Registrar **MUST** accept, at its Federation hostname:

```
POST https://webmail.{domain}/api/v1/federation/claim-by-real-email
Content-Type: application/json; charset=utf-8
Date: {IMF-fixdate}
X-Federation-Version:   0.2
X-Federation-Sender:    {origin_domain}
X-Federation-Nonce:     {unique per sender per 10-minute window}
X-Federation-Signature: ed25519:{base64(signature)}

{
  "version":    "0.2",
  "claim_id":   "{uuidv7}",
  "token":      "{opaque bearer token previously issued by the Registrar}",
  "real_email": "{external address}",
  "canonical":  "{federated address of the claiming user}"
}
```

Signing rules: identical to §6.2 with the request body in place of the envelope.

**Token threat model.** The `token` is a bearer credential the Registrar issued
to the External address via out-of-band email (typically an "onboarding
invite"). Anyone with access to the External address's inbox at issue time
through the validity window can consume the token. Protection against hijack
relies on (a) the External inbox being under the rightful recipient's control
and (b) the claiming Origin's Ed25519 signature proving that Origin vouches for
the `canonical`. Compromise of the External inbox at a specific moment can
permanently bind the real_email to an attacker's canonical; the Registrar
**MUST** bound the window by issuing tokens with an explicit expiry
(recommended: 30 days) and by making tokens single-use.

The Registrar **MUST**:

1. Verify the signature (§6.2). On failure: `401 bad_signature`.
2. Verify that the DNS domain of `canonical` equals `X-Federation-Sender`. On
   mismatch: `401 bad_sender`. Subdomain relationships (e.g. `mail.example.com`
   vs `example.com`) are not considered matches; the two strings must be
   byte-identical.
3. Resolve `token` against its internal issue log. On any of unknown / expired /
   already-consumed / bound-to-different-real-email: `400 invalid_token`.
4. Deduplicate on `(X-Federation-Sender, claim_id)`. A duplicate **MUST** return
   the original outcome (the original `2xx` or the original `4xx`) without
   further side effects.

On success, the Registrar:

- Binds `real_email` → `canonical` with `issued_at = NOW`,
  `expires_at = NOW + 90 days`. The binding is served via §8.3.
- **MUST** re-dispatch any pending-shadow messages for `real_email` to the
  Domain authoritative for `canonical`, via ordinary §6 inbound envelopes, with
  `recipients` rewritten to `[canonical]` and with `origin_domain`,
  `message.sender_email`, `message.federation_id`, and `thread.federation_id`
  preserved from the original envelopes. Because `envelope_id` is preserved, the
  receiving Destination deduplicates naturally on retry.
- **MUST** sign the re-dispatched envelopes with the original Origin's key
  **only if the Registrar was itself the Origin** of those messages; otherwise
  the Registrar **MUST** drop the re-dispatch and queue the messages for the
  canonical to pull once the canonical's Domain federates with the Registrar.
  The Registrar **MUST NOT** forge signatures on behalf of other Origins. (An
  alternative architectural choice — Registrar-as-relay with its own signature —
  is explicitly not permitted; re-dispatch authenticity is upstream.)

| Status | Condition                                        | Body                                                                        |
| ------ | ------------------------------------------------ | --------------------------------------------------------------------------- |
| 202    | Claim accepted (new or idempotent replay).       | `{"claim_id": "...", "status": "accepted"}`                                 |
| 400    | Invalid token, malformed body, version mismatch. | `{"error": "<code>", "detail": "..."}`                                      |
| 401    | Auth check failed.                               | `{"error": "bad_signature" \| "bad_sender" \| "replay" \| "stale_request"}` |
| 429    | Rate limit exceeded.                             | `{"error": "rate_limited", "retry_after_seconds": n}`                       |

### 8.6 Trust model for Registrars

This protocol does not define a global Registrar directory. Each operator
curates a local set of peer Registrars whose `/lookup` responses it will consult
and whose `/pending-shadows` queries it will answer. Peer selection is operator
policy and is out of scope.

A Registrar that is not on a Domain's peer list is, for the purposes of
§8.3–§8.5, identical to a non-Registrar: its lookup responses **MUST NOT** be
trusted and its pending-shadow queries **MUST** be rejected on signature grounds
(its key will not be pinned in §4.3).

Removal of a peer from the configured set is effective immediately. A Domain
that has cached lookup responses originating from a removed peer **MUST** purge
those cache entries within 60 seconds of the configuration change. This is a
hard requirement, not a best-effort hint.

### 8.7 Interaction with §5.4

`(origin_domain, envelope_id)` dedup (§5.4) applies unchanged to envelopes
carrying External addresses and to Registrar re-dispatches (§8.5). A re-dispatch
preserving `envelope_id` is collapsed at the final Destination naturally.

## 9. Security considerations

### 9.1 Threat model

This section enumerates attackers and the protection this protocol does or does
not provide.

**In scope.** The protocol defends against the following adversaries:

- **Network MITM on the path between two Servers.** Defense: HTTPS with Web PKI
  certificate validation (§9.2), TLS 1.2+ minimum.
- **Another federated peer attempting to impersonate a third peer.** Defense:
  per-Domain Ed25519 keys pinned via TOFU (§4.3), header-and-body authentication
  of every request (§6.2), `origin_domain` ↔ `sender_email` domain ↔
  `X-Federation-Sender` triple check.
- **Replay of a previously-captured signed request.** Defense: 10-minute nonce
  window and 5-minute clock-skew window (§6.2), mandatory `Date` header.
- **A peer's past key being reused after rotation.** Defense: explicit
  `previous_public_keys` with bounded rotation window (§9.5).
- **Traffic-log mining of query parameters.** Defense: sensitive lookups use
  POST with JSON bodies (§8.3), not GET with query strings.
- **An attacker attempting to cause double-delivery by replaying an envelope.**
  Defense: `envelope_id` dedup per-sender, retention ≥ 96h (§5.4).

**Out of scope.** This protocol does not defend against:

- **Compromise of a sender's private key at the Server.** Once the Origin's
  signing key is exfiltrated, the attacker can sign arbitrary envelopes as that
  Origin. Key protection is an operator concern.
- **Compromise of a certificate authority in the Web PKI.** Defense is
  Certificate Transparency monitoring, which is out of scope for this document.
- **A rogue authoritative Registrar in a peer's trusted set.** A peer who trusts
  a misbehaving Registrar may receive misrouted outbound traffic. Defense is
  curation (§8.6).
- **Content-level confidentiality from the Destination.** The Destination holds
  the plaintext body; there is no end-to-end encryption between end users.
- **Denial-of-service attacks by legitimate peers.** Rate-limiting is advisory
  (§9.10).
- **Spam and content-based abuse.** Out of scope.
- **Compromise of a User's External inbox during a §8.5 claim window.** See §8.5
  threat model.

### 9.2 Transport

All endpoints defined in this document **MUST** be served exclusively over HTTPS
at `webmail.{domain}`. Specifically:

- TLS 1.2 or TLS 1.3 **MUST** be negotiated. TLS versions below 1.2 **MUST** be
  rejected.
- The presented X.509 certificate **MUST** be valid for the hostname
  `webmail.{domain}`, **MUST** chain to a CA in the fetching peer's Web PKI
  trust store, and **MUST** have a valid not-before / not-after window. Subject
  Alternative Names covering `webmail.{domain}` are required; subject Common
  Name matches **MUST NOT** be relied on.
- Domain-validated (DV) certificates are the minimum acceptable validation
  level. Self-signed certificates, private-CA certificates not in the Web PKI,
  and IP-address certificates **MUST** be rejected at the TLS layer before any
  protocol bytes are read.
- HSTS (`Strict-Transport-Security`) **SHOULD** be served with
  `max-age ≥ 15552000` (180 days) and `includeSubDomains` at operator
  discretion.
- Plaintext HTTP **MUST NOT** be used, including as a redirect source. Peers
  encountering any `http://` URL in a descriptor, configuration, or redirect
  **MUST** abort the request.

A peer **MUST NOT** accept or generate protocol URLs rooted at any hostname
other than `webmail.{domain}`. Configuration that specifies alternative
hostnames (`mail.`, `api.`, the apex, IP addresses, `.onion`, `.local`) **MUST**
be rejected at configuration load time.

### 9.3 Authentication scope

Signatures in Webmail-Federation authenticate **the Domain**, not the end user.
A recipient **MUST NOT** infer from a valid envelope signature that the message
content was authored by the claimed `sender_email`; the only assertion is that
the `origin_domain` Domain stands behind the content. End-user authentication is
out of scope.

The Customer layer (§1.2) is not authenticated and is not visible on the wire. A
peer **MUST NOT** act on any claim about Customer membership because no such
claim is carried by this protocol. Implementations **MUST NOT** add headers,
envelope fields, or descriptor fields that disclose Customer identity, Customer
membership across Domains, or the number of Domains a Customer owns.

### 9.4 Replay and clock skew

The `X-Federation-Nonce` and `Date` header requirements in §6.2 exist to limit
replay and stale-request windows. Destinations **MUST** retain nonce state for
at least 10 minutes per sender per endpoint-kind (inbound, claim,
pending-shadows). Nonce memory **MAY** be partitioned per endpoint-kind to bound
the state size.

### 9.5 Key rotation

The protocol supports non-disruptive key rotation via the `previous_public_keys`
array in the peer descriptor (§4.2):

1. To rotate, a Domain generates a new Ed25519 keypair.
2. It publishes a new descriptor with `public_key` = new key and
   `previous_public_keys` = `[old key]`.
3. All outgoing signatures are now made with the new key.
4. Peers refresh descriptors on their own schedule (up to 24 hours). During that
   refresh gap, peers verify incoming signatures against whatever keyset is
   currently cached: the incoming signature with the new key will fail
   verification, which triggers a forced refresh per §4.3.
5. After 48 hours, the rotating Domain removes the old key from
   `previous_public_keys`. Peers that have not observed this by then will have
   refreshed descriptors (because subsequent incoming signatures using the new
   key force a refresh within 24h of first such signature).
6. A key **MUST NOT** appear in `public_key` or `previous_public_keys` more than
   48 hours after it has been superseded.

Rationale: TOFU pinning without a rotation mechanism is operationally
catastrophic; explicit `previous_public_keys` avoids relying on out-of-band key
distribution and keeps the wire format self-describing.

### 9.6 Peer identity and spoofing

A Destination **MUST** reject any envelope where `envelope.origin_domain`,
`message.sender_email`'s domain part, and `X-Federation-Sender` do not all
agree.

When a Registrar re-dispatches an envelope (§8.5), the original Origin's domain
remains the authoritative `origin_domain`. The Registrar **MUST NOT** forge
signatures as another Origin.

### 9.7 Allowlisting and refusal

An operator **MAY** configure an allowlist of permitted peer domains; envelopes
from peers not on the allowlist **MUST** be rejected with
`403 peer_not_allowed`. An operator **MAY** additionally refuse traffic from any
peer for operational reasons using `403`. These mechanisms are not authenticated
at the protocol level; they are policy.

### 9.8 Federation hostname and DNS trust

Locating the peer descriptor at `webmail.{domain}` rather than at the apex is
consistent with RFC 8615 §3, which delegates the hostname-scope choice to the
application specification. The choice carries an implicit trust assumption: a
descriptor at `webmail.example.com` claims authority over mailboxes at
`example.com`, a parent DNS label. RFC 8615 §4.3 warns against policy published
at one host applying to another; here, that cross-host assumption is deliberate
and load-bearing.

The trust root is DNS: whoever controls the `example.com` zone controls both the
`webmail` label and the authoritative nameservers, and therefore can publish
descriptors and direct address-level routing. This is the same trust root SMTP
and MX records rely on. No stronger anchor is assumed.

Consequences:

- A peer **MUST NOT** accept a descriptor for DNS domain `D` unless it was
  fetched from `https://webmail.D/.well-known/webmail-federation` over a TLS
  connection whose certificate is valid for `webmail.D` under the Web PKI.
  Fetching from any other host does not establish authority over `D`.
- An operator who publishes `webmail.{domain}` is asserting authority for
  `{domain}`. There is no scoped or non-authoritative mode.

### 9.9 Privacy

The peer descriptor is public. Domains **MUST NOT** include user data, account
counts, or internal topology in it.

`/registrar/lookup` (§8.3) reveals, for a given External-address hash, whether a
binding exists and what federated canonical it resolves to. Because the endpoint
uses POST with the hash in the body (not in the URL), the hash is not written to
HTTP access logs by standard servers. Operators **SHOULD** ensure their logging
configuration does not opt into body logging. The endpoint is still an oracle
for anyone who possesses the plaintext External address; knowing the address is
prerequisite to meaningful querying.

`/registrar/pending-shadows` (§8.4) reveals the existence of unclaimed messages
for a given External-address hash. This is a stronger disclosure than `/lookup`
because it signals activity, not just binding. Access is peer-authenticated, and
operators **SHOULD** treat it as sensitive peer metadata: a rogue entry in
`registrar_peers` can enumerate queried addresses. The trust model (§8.6)
assumes operators monitor peer behavior.

Timing side-channels on authenticated endpoints are not mitigated by this
document.

### 9.10 Abuse and rate limiting

A Destination **SHOULD** apply per-sender rate limits and per-sender daily
quotas, with explicit `429` responses carrying `retry_after_seconds`. A
Destination **MAY** refuse traffic from any peer using `403 peer_not_allowed`.
Registrars **SHOULD** additionally rate-limit `/registrar/lookup` per source IP
or per signing sender to mitigate enumeration attempts.

## 10. Versioning

The `versions` field in the peer descriptor is the authoritative statement of
what versions a Domain supports. Origins select exactly one version per outbound
envelope:

- The Origin **MUST** pick a `version` string that appears in the Destination's
  advertised `versions`.
- The Origin **SHOULD** pick the highest version string both peers advertise,
  ordered by string-ordered dotted-decimal comparison (e.g. `0.3` > `0.2` >
  `0.1`). This is not strictly a negotiation — it's Origin-side selection with
  Destination-side validation.
- The Destination **MUST** accept every version it advertises in its current
  descriptor.
- The Destination **MUST** reject with `400 unsupported_version` any envelope
  whose `version` does not appear in its current advertised `versions`.

Future versions **MAY** add optional envelope or descriptor fields. Unknown
fields in an otherwise valid envelope or descriptor **MUST** be ignored by the
receiver (with no side effects). Breaking changes **MUST** be expressed as a new
`version` string; an implementation that cannot speak the new version continues
to speak the old.

This document's revision is not the protocol version. Revision 0.3 still
specifies protocol version `0.2`, because everything it adds is an optional
field or a rule a 0.2 peer is not affected by. A Domain implementing this
revision advertises `["0.2"]`.

Protocol version `0.3` adds `kind` to the envelope, so that one version can
carry envelopes other than mail. A chat envelope has no `thread`, which a `0.2`
Destination requires, so it cannot be an optional addition to `0.2`. A `0.3`
envelope without `kind`, or with `"mail"`, is a mail envelope, unchanged from
`0.2`. Every other kind belongs to an extension, advertised by a descriptor
field of its own: `chat` and `chat_read` to chat (§14), `meeting` and
`meeting_rsvp` to calendar (§15), `task_list`, `task_list_leave` and `task`
to tasks (§16). An Origin **MUST NOT** send a kind to a
Destination that does not advertise its extension, and a Destination **MUST**
reject an envelope of a kind it does not implement with
`400 unsupported_kind`, so that it is never read as mail. A Domain that
implements any extension advertises `["0.2", "0.3"]` and **MAY** send mail as
either; one that implements none goes on advertising `["0.2"]`.

## 11. Conformance

A **Basic Webmail-Federation Domain** **MUST** implement:

- §4 (peer discovery, TOFU, rotation via `previous_public_keys`).
- §5 (envelope format, field rules, idempotency and retention).
- §6 (inbound transfer, signature, responses, retry, bounces).
- §7 (inline attachments with size caps and hash verification).
- §9.1–§9.5, §9.8 (transport, auth scope, replay, rotation, DNS trust).
- §10 (versioning and unknown-field policy).
- §8.2 Origin-side rules: a Default Registrar, and sending every
  External-addressed envelope to it with a stable selection.

A **Registrar Domain** **MUST** implement all of the above, plus:

- §8.1–§8.7 (every Registrar endpoint).
- §9.6 peer identity (strict, with attention to Registrar re-dispatch rules).
- §9.9 privacy considerations specific to `/lookup` and `/pending-shadows`.

A **Chat Domain** implements the Basic tier, plus:

- §14.1–§14.8, advertised with `"chat": true` and version `"0.3"`.

A **Calendar Domain** implements the Basic tier, plus:

- §15.1–§15.8, advertised with `"calendar": true` and version `"0.3"`.

The two extensions are independent: a Domain may implement either, both or
neither.

An implementation that cannot satisfy the Basic tier is not a conformant
Webmail-Federation Domain. An implementation that implements some but not all of
the Registrar endpoints **MUST NOT** advertise `"registrar": true`.

## 12. IANA considerations

This document requests registration of the following well-known URI suffix under
RFC 8615:

- **URI Suffix:** `webmail-federation`
- **Change Controller:** The Webmail-Federation project.
- **Specification:** This document.
- **Related Information:** The suffix identifies the peer descriptor (§4.2).

## 13. References

### 13.1 Normative references

- **RFC 2119** — Key words for use in RFCs to Indicate Requirement Levels.
- **RFC 3339** — Date and Time on the Internet: Timestamps.
- **RFC 4648** — The Base16, Base32, and Base64 Data Encodings.
- **RFC 5321** — Simple Mail Transfer Protocol (for addr-spec syntax).
- **RFC 5322** — Internet Message Format (for addr-spec syntax and line-length
  guidance).
- **RFC 6838** — Media Type Specifications and Registration Procedures.
- **RFC 7231** — HTTP/1.1: Semantics and Content (including `Date` header and
  `IMF-fixdate`).
- **RFC 8032** — Edwards-Curve Digital Signature Algorithm (EdDSA), specifically
  Ed25519.
- **RFC 8174** — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words.
- **RFC 8259** — The JavaScript Object Notation (JSON) Data Interchange Format.
- **RFC 8446** — The Transport Layer Security (TLS) Protocol Version 1.3.
- **RFC 8615** — Well-Known Uniform Resource Identifiers.
- **RFC 9562** — Universally Unique IDentifiers (UUIDs), including UUIDv7.

### 13.2 Informative references

- RFC 8615 §3 (delegated hostname scope) and §4.3 (cross-host policy caveat),
  both cited in §9.8.

## 14. Chat extension

This section defines how a chat crosses Domains. It is optional: a Domain that
does not advertise it (§14.1) is unaffected, and its users cannot be reached in
a chat from another Domain. A chat reuses what mail already defines: discovery
and trust (§4), the request, its signature, the responses and the retry policy
(§6), idempotency (§5.4), message order (§5.5) and attachments (§7). What
differs is the envelope (§14.2), how a chat comes to exist on another Domain
(§14.3), how fast it is delivered (§14.4), what happens when someone joins
(§14.5), and how members learn who has read a message (§14.7).

A chat is one conversation, either **direct**, between exactly two people, or a
**group**, with a name and any number of members. It has no subject and no
folder. Everything below that says "member" means a member of the chat.

### 14.1 Advertisement

A Domain that implements this section advertises `"chat": true` in its peer
descriptor (§4.2) and lists `"0.3"` in its `versions` (§10). A Domain that
advertises `chat` **MUST** implement all of §14.

An Origin **MUST NOT** send a chat envelope to a Destination whose current
descriptor does not advertise both. When a user adds such an address to a
chat, or starts a chat with it, the Origin **MUST** tell the user at once, with
a local message in the chat from `mailer-daemon@{origin_domain}` naming the
addresses that cannot be reached, and **MUST NOT** record them as members. Like
a bounce (§6.5), that message is local and never leaves the Origin.

### 14.2 Chat envelope

A chat envelope is an envelope of protocol version `0.3` whose `kind` is
`"chat"`. It carries a `chat` object where a mail envelope carries `thread`;
every other member is as in §5.2.

```json
{
  "version": "0.3",
  "kind": "chat",
  "envelope_id": "018f4d2b-9f21-7890-abcd-ef01234567a0",
  "origin_domain": "103mail.com",
  "origin_sent_at": "2026-10-25T10:15:00.000Z",
  "chat": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef01234567a1",
    "type": "group",
    "name": "Launch",
    "members": [
      "alice@103mail.com",
      "bob@example.com",
      "erin@mail.acme.io"
    ]
  },
  "message": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef01234567a2",
    "sender_email": "alice@103mail.com",
    "sender_name": "Alice",
    "body": "Docs are ready",
    "sent_at": "2026-10-25T10:15:00.000Z"
  },
  "attachments": [],
  "recipients": ["bob@example.com"]
}
```

Field rules, in addition to those of §5.3 for the fields both kinds share:

| Field                | Type    | Required | Constraint                                                                                                                                                                          |
| -------------------- | ------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version`            | string  | yes      | `"0.3"`.                                                                                                                                                                            |
| `kind`               | string  | yes      | `"chat"`, or `"chat_read"` for a read receipt (§14.7). An envelope of version `0.3` without `kind`, or with `"mail"`, is a mail envelope as in §5.                                |
| `thread`             | object  | no       | **MUST** be absent. A chat envelope that carries one is rejected with `400 schema_violation`.                                                                                       |
| `chat.federation_id` | string  | yes      | UUIDv7, chosen by the Domain of the member who created the chat (§14.3).                                                                                                           |
| `chat.type`          | string  | yes      | `"direct"` or `"group"`.                                                                                                                                                            |
| `chat.name`          | string  | no       | Required for a group, max 255 bytes. **MUST** be absent or null for a direct chat.                                                                                                  |
| `chat.members`       | array   | yes      | Everyone in the chat when the message was sent, on any Domain, as `thread.members` in §5.3. Exactly 2 entries for a direct chat; 1–1000 for a group.                               |
| `chat.left`          | array   | no       | As `thread.left` (§5.6).                                                                                                                                                            |
| `chat.refused`       | array   | no       | As `thread.refused` (§6.5).                                                                                                                                                         |
| `message.history`    | boolean | no       | `true` for an earlier message sent to someone who has just joined (§14.5). Defaults to `false`.                                                                                     |

`recipients` and `chat.members` relate as `recipients` and `thread.members` do
(§5.3): each Destination gets its own envelope, listing only its own addresses
in `recipients`, and all of them carry the same `chat.members`.

A chat envelope sent in error to a Destination that does not advertise `chat`
is rejected with `400 unsupported_version` if it does not list `"0.3"`, and
with `400 unsupported_kind` (§10) if it does, so it cannot be read as mail.

### 14.3 Creating a chat

A chat reaches another Domain only with a message in it.

- **Group.** Creating a group chat with members on other Domains sends a
  message from its creator saying so, for example "Alice created the group
  Launch", to every other member's Domain. That message's `chat.members` is
  the group as created.
- **Direct.** A direct chat travels with its first message. A Domain **MAY**
  hold a direct chat with no messages locally, but sends nothing until one is
  written.

A Destination that receives a message for a `chat.federation_id` it does not
hold creates the chat for its `recipients`, with `chat.type`, `chat.name` and
`chat.members` as given.

A direct chat is identified by its two members, not by its `federation_id`.
There is at most one direct chat for a pair of addresses on each Domain. Two
people may start one with each other at the same moment, each from their own
Domain, with two `federation_id`s. A Destination **MUST** deliver a direct-chat
envelope into the direct chat it holds with the same two members, whatever its
`chat.federation_id`, and from then on **MUST** use the lower of the two,
compared as lowercase strings, in the envelopes it sends, so that both sides
settle on one.

### 14.4 Delivery

A chat message is delivered the way mail is: the Origin persists it as an
outbound envelope (§3.1) and a background worker sends what is due in small
batches. Chat is read as it is written, so the Origin **MUST** start delivering
a chat message no later than one second after it has persisted it, and
**SHOULD** drain chat envelopes in a loop of their own, so that mail waiting
for a slow Destination does not hold chat up. When both Domains are reachable,
a member on another Domain **SHOULD** see a message within a few seconds of it
being sent.

Retries follow §6.4 with a shorter schedule, because a chat message is worth
the most while the conversation is still going on:

- **Base delay:** 1 second.
- **Backoff:** as §6.4, capped at 1 minute.
- **Budget:** exactly 1 hour from the first attempt. **MUST NOT** retry after
  the budget has elapsed.
- **Rate-limit pushback:** as §6.4.

A chat message that used up its budget without a response is sent again once
the Destination answers, as the backfill of §6.4 describes, with a new
envelope that has a 1-hour budget of its own.

Each Destination gets its own envelope, independently (§3.1). A message that
cannot reach one Domain still reaches the others at once.

Every Domain **MUST** show a chat's messages in the order of §5.5, with
`chat.federation_id` in the role of the thread.

### 14.5 Membership

Joining, leaving and refusal travel as messages in the chat, as §5.6 and §6.5
define for a thread, with `chat.members`, `chat.left` and `chat.refused` in
place of the `thread` fields. As there, nobody can remove another member and
nobody can add themselves: a Destination refuses a message from a sender who is
not a member of a chat it holds with `425 not_a_member`. Roles such as creator
or admin are local to a Domain and are not carried.

**History.** Someone added to a chat sees its earlier messages. Unlike §5.6,
this is required for a member whose Domain does not hold the chat yet. Every
Domain that holds the chat and learns of an addition, by sending it or by
receiving it, **MUST** send the added members' Domains the earlier messages its
own users wrote in the chat, in envelopes addressed to the added members only,
with the original `message.federation_id` and `message.sent_at` and with
`message.history` set to `true`. Each Domain sends only its own users'
messages, so every message is still signed by the Domain its sender belongs
to, and no Domain can put words in the mouth of another's user.

A Destination stores a history message in its place in the chat (§5.5). It
**MUST NOT** notify anyone of it or count it as unread, and it **MUST** accept
it from a sender who has since left the chat. It **MUST** deduplicate by
`message.federation_id`, since an addition may be learnt of twice.

**Leaving.** A member who left keeps the messages written before they left and
receives nothing after, as for a thread.

### 14.6 State that stays local

The following are a user's own and **MUST NOT** be carried between Domains:

- Deleting or hiding a chat. Whoever deletes a chat stays a member, so other
  Domains go on delivering to them, and their own Domain decides what a new
  message does to the deleted chat.
- Muting and notification preferences.
- Typing indicators and presence.

Read state is not among them: who has read a message is carried by read
receipts (§14.7).

**Edits and deletions.** This version cannot carry a change to a message once
it has been sent. An implementation that lets an author edit or delete a
message within a window **MUST NOT** offer that for a message in a chat that
has members on other Domains, so that every member keeps reading the same
conversation.

### 14.7 Read receipts

A member who writes in a chat can see who has received their message and who
has read it, wherever those members are.

**Delivery** needs nothing new. A Destination's `202` (§6.3) tells the Origin
that the envelope's `recipients` have the message, less any it lists in
`refused_recipients`, and the Origin **MAY** show the message as delivered to
them.

**Reading** is carried by a receipt: an envelope of version `0.3` whose `kind`
is `"chat_read"`, saying that one member has read a chat up to and including
one message.

```json
{
  "version": "0.3",
  "kind": "chat_read",
  "envelope_id": "018f4d2b-9f21-7890-abcd-ef01234567b0",
  "origin_domain": "example.com",
  "origin_sent_at": "2026-10-25T10:16:30.000Z",
  "chat": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef01234567a1",
    "type": "group",
    "name": "Launch",
    "members": [
      "alice@103mail.com",
      "bob@example.com",
      "erin@mail.acme.io"
    ]
  },
  "read": {
    "reader_email": "bob@example.com",
    "up_to": "018f4d2b-9f21-7890-abcd-ef01234567a2",
    "read_at": "2026-10-25T10:16:29.000Z"
  },
  "recipients": ["alice@103mail.com"]
}
```

| Field               | Type   | Required | Constraint                                                                                                                                 |
| ------------------- | ------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `kind`              | string | yes      | `"chat_read"`.                                                                                                                             |
| `chat`              | object | yes      | As in §14.2, so the Destination can find the chat, including a direct chat by its two members (§14.3).                                     |
| `message`           | object | no       | **MUST** be absent, as **MUST** `attachments` and `thread`. Otherwise `400 schema_violation`.                                              |
| `read.reader_email` | string | yes      | The member who read. An addr-spec on the Origin's own DNS domain, since a Domain speaks only for its own users. Otherwise `400 schema_violation`. |
| `read.up_to`        | string | yes      | UUIDv7: the `message.federation_id` of the newest message, written by one of `recipients`, that the reader has read.                      |
| `read.read_at`      | string | yes      | When the reader read it, with the rules of `message.sent_at` (§5.3).                                                                       |
| `recipients`        | array  | yes      | The members on the Destination whose messages the reader has newly read, all on its DNS domain (§5.3).                                     |

**Sending.** When a member reads a chat, their Domain **MUST** send a receipt
to every other Domain one of whose users wrote a message the reader has newly
read, naming in `read.up_to` the newest such message by that Domain's users and
in `recipients` those users. It sends none for messages of its own users,
which it records itself, and none for a message delivered as history (§14.5).
A receipt goes only to the Domains of the people whose messages were read: the
rest of a group learns nothing of it.

Receipts are cumulative, so a later one says everything an earlier one did. A
Domain **SHOULD** send at most one receipt per chat, reader and Destination
every few seconds, and **MAY** drop a queued receipt once a later one for the
same chat, reader and Destination is queued. Otherwise a receipt is retried as
§6.4 says.

**Receiving.** A Destination refuses a receipt from a reader who is not a
member of the chat with `425 not_a_member`, as it refuses a message (§14.5).
Otherwise it records that the reader has read every message of the chat, up
to and including `read.up_to` in the order of §5.5, written by any of
`recipients`. A reader's position only moves forward: a receipt that says less
than one already recorded is accepted with `202` and changes nothing. So is a
receipt whose `read.up_to` the Destination does not hold.

**Turning them off.** A Domain **MAY** let its users turn read receipts off.
It then sends none for them. Whether such a user still sees when others have
read their messages is up to their Domain.

### 14.8 Security and privacy

Chat envelopes are authenticated, deduplicated and limited exactly as mail
envelopes are (§6.2, §5.4, §7, §9). The no-SMTP property of §2.1 holds for
chat as for mail: a chat message's body **MUST NOT** be delivered to a host
that is not a Webmail Domain, so whatever a Destination emits to tell a user
of a chat message (§6.5, step 4) carries none of its content.

A chat discloses its membership to every member's Domain, as a thread does.
History (§14.5) discloses earlier messages to a new member's Domain, which is
what adding someone means. A read receipt (§14.7) discloses when a member read
a chat, and only to the Domains of the people whose messages they read.

Chat produces far more, and far smaller, envelopes than mail. A Destination
**SHOULD** rate-limit chat envelopes separately from mail envelopes (§9.10), so
that a busy chat cannot hold up mail from the same peer, nor mail a chat.

## 15. Calendar extension

This section defines how a meeting crosses Domains. It is optional: a Domain
that does not advertise it (§15.1) is unaffected, and its users cannot be
invited to a meeting on another Domain. Like chat (§14), it reuses discovery
and trust (§4), the request, its signature, the responses and the retry policy
(§6), idempotency (§5.4) and attachments (§7).

It is not built on iCalendar, iTIP or iMIP. A meeting travels between Domains
as a signed envelope, the way a message does, never as a mail message that
carries an invitation, and its format is the JSON of §15.2.

A meeting is moved, renamed and cancelled, and its attendees answer and
change their answer, but nothing about it is ever edited or deleted, as no
message in a thread is (§14.6). Each change is a new revision of the meeting,
sent whole (§15.3), and each answer is a new answer, sent from the Domain of
the person answering (§15.5). Every Domain keeps every revision and every
answer, stacked as a thread stacks its messages: a meeting is shown as its
latest revision and each attendee's latest answer, and the earlier ones are
its history.

Every meeting has one **organizer**, and the organizer's Domain is the only
Domain that says what the meeting is: its time, its recurrence, its
description, its documents and who is invited. Every other Domain holds a copy.
Everything below that says "attendee" means an address in the meeting's
`attendees`, the organizer included.

### 15.1 Advertisement

A Domain that implements this section advertises `"calendar": true` in its peer
descriptor (§4.2) and lists `"0.3"` in its `versions` (§10). A Domain that
advertises `calendar` **MUST** implement all of §15.

An Origin **MUST NOT** send a meeting or an answer to a Destination whose
current descriptor does not advertise both. When an organizer invites an
address on such a Domain, or an External address, which this version cannot
reach, the Origin **MUST** tell the organizer at once, with a local message in
their inbox from `mailer-daemon@{origin_domain}` naming the meeting and the
addresses that cannot be reached, and **MUST NOT** list those addresses in
`attendees`. Like a bounce (§6.5), that message is local and never leaves the
Origin.

### 15.2 Meeting envelope

A meeting envelope is an envelope of protocol version `0.3` whose `kind` is
`"meeting"`. It carries a `meeting` object where a mail envelope carries
`thread` and `message`, and the meeting's documents in `attachments`.

```json
{
  "version": "0.3",
  "kind": "meeting",
  "envelope_id": "018f4d2b-9f21-7890-abcd-ef01234567c0",
  "origin_domain": "103mail.com",
  "origin_sent_at": "2026-10-25T10:15:00.000Z",
  "meeting": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef01234567c1",
    "revision": 3,
    "changed_at": "2026-10-25T10:14:58.000Z",
    "status": "confirmed",
    "organizer": { "email": "alice@103mail.com", "name": "Alice" },
    "attendees": [
      "alice@103mail.com",
      "bob@example.com",
      "erin@mail.acme.io"
    ],
    "title": "Launch review",
    "description": "Walk through the open items",
    "start": "2026-11-03T08:00:00Z",
    "end": "2026-11-03T09:00:00Z",
    "time_zone": "Europe/Amsterdam",
    "all_day": false,
    "repeat": {
      "frequency": "weekly",
      "weekdays": ["tu"],
      "count": 6
    },
    "overrides": [
      { "occurrence": "2026-11-10T08:00:00Z", "status": "cancelled" }
    ]
  },
  "attachments": [],
  "recipients": ["bob@example.com"]
}
```

Field rules, in addition to those of §5.3 for the fields all kinds share:

| Field                       | Type    | Required | Constraint                                                                                                                                                 |
| --------------------------- | ------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version`                   | string  | yes      | `"0.3"`.                                                                                                                                                   |
| `kind`                      | string  | yes      | `"meeting"`, or `"meeting_rsvp"` for an answer (§15.5).                                                                                                   |
| `thread`, `chat`, `message` | object  | no       | **MUST** be absent. Otherwise `400 schema_violation`.                                                                                                     |
| `meeting.federation_id`     | string  | yes      | UUIDv7, chosen by the organizer's Domain when the meeting is created. It never changes.                                                                   |
| `meeting.revision`          | integer | yes      | 1 or more. See §15.3.                                                                                                                                      |
| `meeting.changed_at`        | string  | yes      | When the organizer made this revision, with the rules of `message.sent_at` (§5.3). Not changed by retries or backfill.                                     |
| `meeting.status`            | string  | yes      | `"confirmed"` or `"cancelled"`.                                                                                                                           |
| `meeting.organizer.email`   | string  | yes      | An addr-spec on the Origin's own DNS domain, since only the organizer's Domain sends a meeting. Otherwise `400 schema_violation`.                         |
| `meeting.organizer.name`    | string  | no       | Max 255 bytes.                                                                                                                                             |
| `meeting.attendees`         | array   | yes      | 1–1000 addr-specs: everyone invited, on any Domain, the organizer included.                                                                               |
| `meeting.removed`           | array   | no       | 0–1000 addr-specs removed from the meeting by this revision (§15.4). None of them may appear in `attendees`.                                              |
| `meeting.title`             | string  | yes      | May be empty. Max 255 bytes.                                                                                                                               |
| `meeting.description`       | string  | yes      | Plain text. May be empty. Max 1048576 bytes (1 MiB).                                                                                                       |
| `meeting.description_html`  | string  | no       | Max 4194304 bytes (4 MiB).                                                                                                                                 |
| `meeting.start`             | string  | yes      | Start of the meeting, or of its first occurrence, with the rules of `message.sent_at` (§5.3).                                                             |
| `meeting.end`               | string  | yes      | Same rules, and later than `start`.                                                                                                                        |
| `meeting.time_zone`         | string  | yes      | An IANA time zone identifier, max 255 bytes. A Destination that does not know it rejects the envelope with `400 unknown_time_zone`.                       |
| `meeting.all_day`           | boolean | no       | Defaults to `false`. See §15.6.                                                                                                                            |
| `meeting.repeat`            | object  | no       | Absent or null for a single meeting. See §15.6.                                                                                                            |
| `meeting.overrides`         | array   | no       | 0–1000 entries, only with `repeat`. See §15.6.                                                                                                             |
| `attachments`               | array   | yes      | 0–64 entries, as in §7: every document the meeting has at this revision.                                                                                   |
| `recipients`                | array   | yes      | As in §5.3: addresses on the Destination's DNS domain only. Each **MUST** be in `attendees` or in `removed`. Otherwise `400 schema_violation`.             |

`recipients` and `attendees` relate as `recipients` and `thread.members` do
(§5.3): each Destination gets its own envelope, listing only its own addresses
in `recipients`, and all of them carry the same `meeting`. A Destination with
more than 100 attendees gets as many envelopes for each revision as it takes.

### 15.3 Revisions

A meeting travels whole. Each time the organizer's Domain changes anything in
`meeting` or in its documents, it makes a new revision and sends the meeting
as it now is to every attendee's Domain, and to the Domain of every address it
removed (§15.4).

- **Numbering.** Each revision is one higher than the one before. The
  organizer's Domain **MUST** persist the revision with the meeting and
  **MUST NOT** use a number twice, so that a later state always carries a
  higher number. An answer (§15.5) is not a change to the meeting and makes no
  revision.
- **Stacking.** A Destination stores every revision it receives and changes
  none it holds. The meeting is shown as its highest revision, which stands on
  its own: a field it leaves out is not the meeting's, and a document that is
  not in its `attachments` is not the meeting's, though both stay in the
  revisions that carried them. A revision that arrives after a higher one is
  stored in its place in the history and does not change what is shown. A
  revision the Destination already holds is accepted with `202` and changes
  nothing. The order envelopes arrive in therefore does not matter, and a late
  or retried envelope cannot undo a later change.
- **Creating.** A Destination that receives a meeting it does not hold creates
  it for those of its `recipients` that are in `attendees`, whatever the
  revision. A revision is never refused for arriving first.
- **Authority.** A Destination that holds a meeting **MUST** reject an envelope
  for the same `meeting.federation_id` with a different
  `meeting.organizer.email` with `400 organizer_mismatch`. With the rule that
  the organizer is on the Origin's own domain (§15.2), this means no Domain
  but the organizer's can change a meeting.
- **Cancelling.** A cancelled meeting is a revision with `status` set to
  `"cancelled"`. A Destination keeps it and shows it as cancelled. A later
  revision may confirm it again. A meeting is never deleted between Domains.
- **History.** A newly invited attendee's Domain receives the current
  revision, not the earlier ones: their history starts at the invitation.

The documents of a meeting travel with every revision, so a Destination never
has to ask for one, and every revision is self-contained as §7 requires. A
Destination **MAY** store the bytes of a document it already holds, with the
same `federation_id` and `hash_sha256_hex`, only once.

**Delivery.** The Origin **SHOULD** start delivering a revision as soon as it
has persisted it (§3.1). Retries follow §6.4 unchanged, because a meeting may
lie days ahead, and the backfill of §6.4 sends the latest revision. An Origin
**MAY** drop a queued revision once a later revision of the same meeting is
queued for the same Destination and the same `recipients`, since the later one
says everything the earlier one did.

**Notifying.** Which revisions are worth telling a recipient about is up to
their Domain. It **SHOULD** tell them of an invitation, of a change of time
and of a cancellation.

### 15.4 Attendees

Only the organizer invites people to a meeting or removes them from it, by
sending a new revision. An attendee's Domain cannot add or remove anyone: it
can only answer for its own users (§15.5).

- **Inviting.** The new revision lists the new attendees in `attendees`, and
  their Domains receive it with them in `recipients`. They see the answers
  given so far, because every Domain that holds the meeting and learns of an
  addition, by sending or receiving the revision that makes it, **MUST** send
  the latest answers of its own users to the added attendees' Domains, in
  answers addressed to the added attendees only (§15.5).
- **Removing.** The new revision leaves the removed addresses out of
  `attendees` and lists them in `removed`, and their Domains receive it with
  them in `recipients`. Their Domain shows the meeting to them as cancelled.
  Later revisions do not list them in `removed` and are not sent to them.

  A Destination that holds a meeting treats any of its own attendees that a
  higher revision leaves out of `attendees` as removed, whether or not it is
  in `removed`, so that a removal is not lost when the Destination never
  received the revision that made it.
- **Refusal.** An attendee that its Domain refuses as `unknown_recipient`
  (§6.3) does not exist. The Origin bounces it to the organizer (§6.5), with
  the subject `"Invitation failed: {title}"`, and **MUST** send a new revision
  that leaves it out of `attendees`, so that the other Domains stop listing
  it. A refused address is not listed in `removed` and is sent nothing.
- **Declining.** An attendee who answers `"no"` stays an attendee and goes on
  receiving revisions. Nobody leaves a meeting but by the organizer removing
  them.

### 15.5 Answers

An answer is an envelope of version `0.3` whose `kind` is `"meeting_rsvp"`,
saying how one attendee answered the meeting or one occurrence of it.

```json
{
  "version": "0.3",
  "kind": "meeting_rsvp",
  "envelope_id": "018f4d2b-9f21-7890-abcd-ef01234567d0",
  "origin_domain": "example.com",
  "origin_sent_at": "2026-10-25T10:20:00.000Z",
  "meeting": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef01234567c1",
    "organizer": { "email": "alice@103mail.com" }
  },
  "rsvp": {
    "attendee_email": "bob@example.com",
    "answer": "yes",
    "revision": 3,
    "answered_at": "2026-10-25T10:19:58.000Z"
  },
  "recipients": ["alice@103mail.com"]
}
```

| Field                     | Type    | Required | Constraint                                                                                                                                         |
| ------------------------- | ------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kind`                    | string  | yes      | `"meeting_rsvp"`.                                                                                                                                  |
| `meeting.federation_id`   | string  | yes      | The meeting answered.                                                                                                                              |
| `meeting.organizer.email` | string  | yes      | Its organizer. Other members of `meeting` are ignored: an answer never changes the meeting.                                                       |
| `thread`, `chat`, `message`, `attachments` | any | no | **MUST** be absent. Otherwise `400 schema_violation`. |
| `rsvp.attendee_email`     | string  | yes      | The attendee who answered. An addr-spec on the Origin's own DNS domain, since a Domain speaks only for its own users, and not the organizer. Otherwise `400 schema_violation`. |
| `rsvp.answer`             | string  | yes      | `"yes"`, `"no"` or `"maybe"`.                                                                                                                      |
| `rsvp.revision`           | integer | yes      | The revision of the meeting the attendee answered.                                                                                                 |
| `rsvp.answered_at`        | string  | yes      | When they answered, with the rules of `message.sent_at` (§5.3).                                                                                    |
| `rsvp.occurrence`         | string  | no       | The occurrence answered, identified as in `overrides` (§15.6). Absent for the whole meeting.                                                      |
| `recipients`              | array   | yes      | The attendees on the Destination, all on its DNS domain (§5.3).                                                                                    |

The organizer attends their own meeting: every Domain shows the organizer's
answer as `"yes"`, and none is sent for them.

**Sending.** When an attendee answers, their Domain **MUST** send the answer to
every other Domain that has an attendee, the organizer's included, listing all
of that Domain's attendees in `recipients`. Every attendee sees every answer,
wherever they are. A Domain **MAY** drop a queued answer once a later answer by
the same attendee, for the same meeting, occurrence and Destination, is queued.
Otherwise an answer is retried as §6.4 says.

**Receiving.** A Destination that does not hold the meeting refuses the answer
with `425 not_a_member`, since the revision that invites the Destination's
users may still be on its way. So does a Destination whose copy does not list
`rsvp.attendee_email` in `attendees`, when `rsvp.revision` is higher than the
revision it holds. When it is not, the attendee was removed, and the answer is
accepted with `202` and changes nothing.

Otherwise the Destination stores the answer with the attendee's earlier
ones. An attendee's answer for the whole meeting is their stored answer for it
with the latest `answered_at`, and so is their answer for one occurrence; an
occurrence's effective answer is whichever of the two is later, so that
answering for the whole meeting again also answers every occurrence. An answer
that arrives after a later one is stored and changes nothing shown.

An answer given to a revision lower than the one a Domain holds was given to
an earlier version of the meeting. A Domain **MAY** show it as such, for
example when the time has changed since.

### 15.6 Time and recurrence

`start` and `end` are instants in UTC. `time_zone` is the zone the organizer
meant them in: it decides the local time of day a recurring meeting keeps, and
a Domain shows each attendee the meeting in their own zone.

**All-day meetings.** When `all_day` is `true`, `start` and `end` are midnight
in `time_zone`, `end` is exclusive and at least one day after `start`, and a
Domain shows the meeting as dates, not times, in every zone. An all-day
envelope whose `start` or `end` is not midnight in `time_zone` is rejected
with `400 schema_violation`.

**Recurrence.** `repeat` describes the dates on which the meeting recurs. Its
semantics follow the RRULE of RFC 5545 for the parts listed here, written as
JSON:

```json
"repeat": {
  "frequency": "weekly",
  "interval": 2,
  "weekdays": ["tu", "th"],
  "until": "2026-12-31T23:00:00Z",
  "extra": ["2026-12-30T08:00:00Z"]
}
```

| Field        | Type    | Required | Constraint                                                                                                                                                   |
| ------------ | ------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `frequency`  | string  | yes      | `"daily"`, `"weekly"`, `"monthly"` or `"yearly"`.                                                                                                           |
| `interval`   | integer | no       | 1–1000. Every `interval`th day, week, month or year. Defaults to 1.                                                                                          |
| `count`      | integer | no       | 1–1000. The number of occurrences, `extra` not counted. **MUST NOT** appear with `until`.                                                                    |
| `until`      | string  | no       | No occurrence of the rule starts after this instant. Rules of `message.sent_at` (§5.3). **MUST NOT** appear with `count`. Neither means the meeting recurs without end. |
| `weekdays`   | array   | no       | 1–7 distinct entries of `"mo"`, `"tu"`, `"we"`, `"th"`, `"fr"`, `"sa"`, `"su"`. Only with `"daily"`, where it limits the days, or `"weekly"`, where it names the days of each week. |
| `month_days` | array   | no       | 1–31 distinct integers from 1 to 31 or from -31 to -1, the last day being -1. Only with `"monthly"`. A month without that day has no occurrence on it.      |
| `extra`      | array   | no       | 0–1000 instants, rules of `message.sent_at` (§5.3): occurrences outside the rule, each as long as the meeting.                                               |

The rule is expanded in the local time of `time_zone`. The first occurrence
is always `start`. The rule then gives dates from the date of `start` onwards,
counting weeks from Monday, and each occurrence starts on its date at the
local time of day of `start` and lasts as long as the meeting, for an all-day
meeting the same number of days. An occurrence whose local start does not
exist, in the gap of a daylight saving change, moves forward by the length of
the gap; one whose local start occurs twice takes the first. Without
`weekdays` or `month_days`, a rule recurs on the weekday, day of the month or
date of `start`.

A Domain **MUST** show every attendee the same occurrences. How many it
expands ahead of time, for a meeting that recurs without end, is up to the
Domain.

**Overrides.** An entry of `overrides` changes one occurrence:

```json
"overrides": [
  { "occurrence": "2026-11-10T08:00:00Z", "status": "cancelled" },
  { "occurrence": "2026-11-17T08:00:00Z",
    "start": "2026-11-18T08:00:00Z", "end": "2026-11-18T09:00:00Z" }
]
```

| Field                                                       | Required | Constraint                                                                                                                                         |
| ----------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `occurrence`                                                | yes      | The start the occurrence has by the rule, or an entry of `extra`. At most one override per occurrence. An override for an instant the rule does not give is ignored. |
| `status`, `start`, `end`, `title`, `description`, `description_html` | no | As in §15.2, for this occurrence only. A field left out is the meeting's.                                                                     |

An occurrence is taken out of a series by cancelling it, so there is no list of
excluded dates. When the organizer changes the rule, the Origin **SHOULD**
leave out of the next revision every override for an occurrence the new rule
no longer gives.

**Unknown members.** The rule of §10 that unknown fields are ignored does not
apply inside `repeat` or an entry of `overrides`. A Destination **MUST**
reject an envelope with a member there that it does not know, or a
combination this section does not allow, with `400 unsupported_repeat`. A
recurrence read with a part ignored is expanded into the wrong dates, and a
Domain cannot tell which parts are safe to ignore.

**Time zone data.** Each Domain expands a rule with its own time zone
database. Two Domains with different versions of it may disagree about an
occurrence after a zone changes its rules. Domains **SHOULD** keep their time
zone data current.

### 15.7 State that stays local

The following are a user's own and **MUST NOT** be carried between Domains:

- Reminders, which calendar a meeting is shown in, its colour, and
  notification preferences.
- Deleting or hiding a meeting, which only ever removes it from that user's
  own view. Whoever deletes a meeting stays an attendee, so other Domains go
  on sending them revisions and answers, and their own Domain decides what a
  new revision does to the deleted meeting. Deleting is not an answer: to tell
  the others, the attendee answers `"no"`.

### 15.8 Security and privacy

Meeting envelopes and answers are authenticated, deduplicated and limited
exactly as mail envelopes are (§6.2, §5.4, §7, §9).

The no-SMTP property of §2.1 holds for meetings as for mail. A meeting's
title, description, time and documents **MUST NOT** be delivered to a host that
is not a Webmail Domain, and no Domain sends an iCalendar object or any other
form of the meeting by email. Whatever a Domain emits to tell a user of a
meeting (§6.5, step 4) carries none of it. That is also why an External
address cannot be invited in this version (§15.1): the only way to reach it
would be to put the meeting in an email.

Only the organizer's Domain can change a meeting (§15.3), so an attendee's
Domain cannot move, cancel or rewrite a meeting it was invited to, nor invite
anyone. Only an attendee's own Domain can answer for them (§15.5).

A meeting discloses its attendees to every attendee's Domain, as a thread
discloses its members. Answers are disclosed to every attendee's Domain, so
everyone invited sees who is coming. A removed attendee's Domain receives the
revision that removed them, and with it the attendees who remain.

A meeting envelope carries all of the meeting's documents with every revision,
so a meeting with large documents that is changed often is heavy. A
Destination **SHOULD** rate-limit meeting envelopes separately from mail and
chat (§9.10), and an Origin **SHOULD** drop superseded revisions from its queue
as §15.3 allows.

## 16. Tasks extension

This section defines how a list of tasks is shared across Domains. It is
optional: a Domain that does not advertise it (§16.1) is unaffected, and its
users cannot be given a list from another Domain. Like chat (§14) and calendar
(§15), it reuses discovery and trust (§4), the request, its signature, the
responses and the retry policy (§6) and idempotency (§5.4). Tasks have no
attachments in this version.

A **list** is a named set of tasks that one or more people keep together, such
as a shopping list. Its **owner** is the address that created it, and the
owner's Domain is the only Domain that says what the list is: its name and who
its **members** are, the owner included. Every member can add, change,
complete and delete the list's tasks. Everything below that says "member" means
an address in the list's `members`.

Lists change the way meetings do (§15.3): the owner's Domain sends the whole
list, with a revision number that only goes up. Tasks change the way answers
do (§15.5): the Domain of the member who changed a task sends the whole task
to every other member's Domain. No Domain is the authority for a task, so two
members can change one at the same moment, each on their own Domain, and every
Domain settles on the same result by the rule of §16.4.

### 16.1 Advertisement

A Domain that implements this section advertises `"tasks": true` in its peer
descriptor (§4.2) and lists `"0.3"` in its `versions` (§10). A Domain that
advertises `tasks` **MUST** implement all of §16.

An Origin **MUST NOT** send a list or a task to a Destination whose current
descriptor does not advertise both. When an owner adds an address on such a
Domain, or an External address, the Origin **MUST** tell the owner at once,
with a local message in their inbox from `mailer-daemon@{origin_domain}`
naming the list and the addresses that cannot be reached, and **MUST NOT**
list those addresses in `members`. Like a bounce (§6.5), that message is local
and never leaves the Origin.

### 16.2 List envelope

A list envelope is an envelope of protocol version `0.3` whose `kind` is
`"task_list"`, sent only by the owner's Domain.

```json
{
  "version": "0.3",
  "kind": "task_list",
  "envelope_id": "018f4d2b-9f21-7890-abcd-ef01234567e0",
  "origin_domain": "103mail.com",
  "origin_sent_at": "2026-12-17T10:15:00.000Z",
  "task_list": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef01234567e1",
    "revision": 2,
    "changed_at": "2026-12-17T10:14:58.000Z",
    "status": "active",
    "owner": { "email": "alice@103mail.com", "name": "Alice" },
    "name": "Groceries",
    "members": ["alice@103mail.com", "bob@example.com"]
  },
  "recipients": ["bob@example.com"]
}
```

| Field                         | Type    | Required | Constraint                                                                                                                       |
| ----------------------------- | ------- | -------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `version`                     | string  | yes      | `"0.3"`.                                                                                                                         |
| `kind`                        | string  | yes      | `"task_list"`, `"task_list_leave"` (§16.5) or `"task"` (§16.3).                                                                  |
| `thread`, `chat`, `message`, `meeting`, `attachments` | any | no | **MUST** be absent. Otherwise `400 schema_violation`.                                                                 |
| `task_list.federation_id`     | string  | yes      | UUIDv7, chosen by the owner's Domain when the list is created. It never changes.                                                 |
| `task_list.revision`          | integer | yes      | 1 or more, numbered as `meeting.revision` (§15.3).                                                                               |
| `task_list.changed_at`        | string  | yes      | When the owner's Domain made this revision, with the rules of `message.sent_at` (§5.3).                                          |
| `task_list.status`            | string  | yes      | `"active"` or `"deleted"`.                                                                                                       |
| `task_list.owner.email`       | string  | yes      | An addr-spec on the Origin's own DNS domain. Otherwise `400 schema_violation`.                                                   |
| `task_list.owner.name`        | string  | no       | Max 255 bytes.                                                                                                                   |
| `task_list.name`              | string  | yes      | 1–255 bytes.                                                                                                                     |
| `task_list.members`           | array   | yes      | 1–1000 addr-specs: everyone the list is shared with, the owner included.                                                        |
| `task_list.removed`           | array   | no       | 0–1000 addr-specs removed by this revision (§16.5). None of them may appear in `members`.                                        |
| `recipients`                  | array   | yes      | As in §5.3. Each **MUST** be in `members` or in `removed`. Otherwise `400 schema_violation`.                                     |

List revisions are stacked, created, deduplicated and kept to their owner
exactly as meeting revisions are (§15.3), with `task_list` in the role of
`meeting`, `owner` in the role of `organizer`, `members` in the role of
`attendees`, and the error code `400 owner_mismatch` in the role of
`organizer_mismatch`. A list is shown as its highest revision. A Destination
that receives a list it does not hold creates it for those of its
`recipients` that are in `members`.

**Deleting.** A deleted list is a revision with `status` set to `"deleted"`,
sent to every member's Domain. A Destination removes the list and its tasks
from its users' view and **MUST** refuse every later task for it with
`410 list_deleted`, which the Origin treats as a permanent failure that is not
bounced. A deleted list is never active again.

### 16.3 Task envelope

A task envelope is an envelope of version `0.3` whose `kind` is `"task"`. It
carries one task as the member who changed it left it.

```json
{
  "version": "0.3",
  "kind": "task",
  "envelope_id": "018f4d2b-9f21-7890-abcd-ef01234567f0",
  "origin_domain": "example.com",
  "origin_sent_at": "2026-12-17T10:20:00.000Z",
  "task_list": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef01234567e1",
    "owner": { "email": "alice@103mail.com" },
    "revision": 2
  },
  "task": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef01234567f1",
    "revision_id": "018f4d2b-9f21-7890-abcd-ef01234567f2",
    "changed_at": "2026-12-17T10:19:58.000Z",
    "changed_by": "bob@example.com",
    "created_at": "2026-12-16T18:02:11.000Z",
    "created_by": "alice@103mail.com",
    "status": "active",
    "title": "Milk",
    "note": "",
    "important": false,
    "done": true,
    "done_at": "2026-12-17T10:19:58.000Z",
    "due": "2026-12-18",
    "repeat": { "every": 1, "unit": "week", "weekdays": ["fr"] },
    "steps": [
      { "id": "018f4d2b-9f21-7890-abcd-ef01234567f3", "title": "Oat milk", "done": false }
    ],
    "categories": ["Red category", "Errands"],
    "assignee": "alice@103mail.com",
    "position": 3.5
  },
  "recipients": ["alice@103mail.com"]
}
```

| Field                    | Type    | Required | Constraint                                                                                                                                          |
| ------------------------ | ------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `task_list.federation_id`| string  | yes      | The list the task is in. A task never moves to another list: moving is deleting it here and creating a new task there.                              |
| `task_list.owner.email`  | string  | yes      | Its owner. Other members of `task_list` but `revision` are ignored: a task never changes the list.                                                   |
| `task_list.revision`     | integer | yes      | The revision of the list the Origin held when the task was changed.                                                                                 |
| `task.federation_id`     | string  | yes      | UUIDv7, chosen by the Domain of the member who created the task. It never changes.                                                                  |
| `task.revision_id`       | string  | yes      | UUIDv7, chosen by the Origin for this change, and new for every change. It identifies the revision, and breaks ties between changes (§16.4).        |
| `task.changed_at`        | string  | yes      | When the member made the change, with the rules of `message.sent_at` (§5.3). Not changed by retries.                                                |
| `task.changed_by`        | string  | yes      | The member who made the change. An addr-spec on the Origin's own DNS domain, except in history (§16.6). Otherwise `400 schema_violation`.            |
| `task.created_at`, `task.created_by` | string | yes | When and by whom the task was created. The same in every revision.                                                                        |
| `task.status`            | string  | yes      | `"active"` or `"deleted"`.                                                                                                                          |
| `task.title`             | string  | yes      | 1–255 bytes.                                                                                                                                        |
| `task.note`              | string  | yes      | Plain text. May be empty. Max 65536 bytes.                                                                                                          |
| `task.important`         | boolean | yes      |                                                                                                                                                     |
| `task.done`              | boolean | yes      |                                                                                                                                                     |
| `task.done_at`           | string  | no       | When it was completed, with the rules of `message.sent_at`. Only with `done`.                                                                        |
| `task.due`               | string  | no       | A date, `YYYY-MM-DD`, without time or time zone. Absent or null for none.                                                                           |
| `task.repeat`            | object  | no       | Only with `due`. `every`, an integer 1–999; `unit`, one of `"day"`, `"week"`, `"month"`, `"year"`; `weekdays`, only for `"week"`, 1–7 distinct weekday codes as in §15.6. Otherwise `400 unsupported_repeat`. |
| `task.steps`             | array   | yes      | 0–100 objects, each with `id` (UUIDv7, unique in the task), `title` (1–255 bytes) and `done` (boolean), in their order.                             |
| `task.categories`        | array   | no       | 0–25 category names, each 1–255 bytes without white space before or after it, none twice when case is ignored, in the order the member put them. Absent is none. Otherwise `400 schema_violation`. |
| `task.assignee`          | string  | no       | The member the task is assigned to, an addr-spec. Absent or null is nobody. Otherwise `400 schema_violation`. A Domain shows an assignee who is not, or no longer, in the list's `members` as nobody. |
| `task.position`          | number  | yes      | Where the task is in the list when it is sorted by hand. Lower comes first. Equal positions are ordered by `task.federation_id`.                   |
| `history`                | boolean | no       | `true` for the current state sent to a member who has just joined (§16.6). Defaults to `false`.                                                     |
| `recipients`             | array   | yes      | The members on the Destination, all on its DNS domain (§5.3).                                                                                       |

A task travels whole: every field above is the task as it is after the change,
not the difference.

**Repeating.** When a member completes a repeating task, their Domain or their
client makes the next one: a new task with a new `federation_id`, the next due
date by `repeat`, and the steps not done. The completed task loses its
`repeat`. Each is sent as its own task envelope. Other Domains do nothing to a
repeating task when they receive it completed.

### 16.4 Concurrent changes

Each Domain stores every task revision it receives and changes none it holds.
A task is shown as its **winning** revision: the one with the latest
`changed_at`, and among those with the same `changed_at`, the one with the
highest `revision_id`, compared as lowercase strings. Every Domain that holds
the same revisions shows the same task, whatever order they arrived in. A
revision the Destination already holds, by `revision_id`, is accepted with
`202` and changes nothing.

A task with any revision whose `status` is `"deleted"` is deleted, whichever
revision wins, so that a change made while another member deleted the task
does not bring it back. A deleted task is never active again.

A Destination **SHOULD** limit how far ahead of its own clock it lets
`changed_at` count: a revision whose `changed_at` is more than 5 minutes ahead
of the time the Destination receives it **MAY** be stored with that receive
time in its place. Conflicts are resolved per task, not per field: a change to
the note made at the same moment as a change to the title by someone else
loses one of the two. Clients **SHOULD** send a change as soon as it is made,
which keeps such races short.

### 16.5 Members

Only the owner adds people to a list or removes them, by sending a new list
revision, as an organizer invites and removes attendees (§15.4), with these
differences:

- **Joining.** A newly added member's Domain receives the current list
  revision, and then the tasks as §16.6 describes.
- **Removing.** As removing an attendee (§15.4). The removed member's Domain
  removes the list and its tasks from their view, and refuses later tasks for
  them as for a deleted list.
- **Refusal.** A member that its Domain refuses as `unknown_recipient` (§6.3)
  does not exist. The Origin bounces it to the owner (§6.5), with the subject
  `"Sharing failed: {name}"`, and **MUST** send a new revision that leaves it
  out of `members`.
- **Leaving.** A member who is not the owner can leave. Their Domain removes
  the list from their view at once and sends the owner's Domain a
  `task_list_leave` envelope: `task_list` with `federation_id` and
  `owner.email` only, and `leave` with `member_email`, an addr-spec on the
  Origin's own DNS domain, and `left_at`. `recipients` is the owner. The
  owner's Domain **MUST** then send a revision that removes the member, as if
  the owner had. It refuses a leave for a list it does not hold, or from an
  address that is not a member, with `202` and does nothing. The owner cannot
  leave: deleting the list (§16.2) is how an owner stops sharing it.

### 16.6 Sending and receiving tasks

**Sending.** When a member changes a task, their Domain **MUST** send the task
to every other Domain that has a member, listing all of that Domain's members
in `recipients`. An Origin **MAY** drop a queued task once a later revision of
the same task is queued for the same Destination and the same `recipients`,
since the later one says everything the earlier one did. Otherwise a task is
retried as §6.4 says; the backfill of §6.4 sends the latest revision.

**Receiving.** A Destination that does not hold the list refuses the task with
`425 not_a_member`, since the revision that adds its users may still be on its
way. So does a Destination whose copy does not list `task.changed_by` in
`members`, when `task_list.revision` is higher than the revision it holds.
When it is not, the member was removed, and the task is accepted with `202`
and changes nothing. A task for a deleted list, or for a list from which all of
the `recipients` were removed, is refused with `410 list_deleted`.

**History.** Someone added to a list sees its tasks. When the owner's Domain
sends a revision that adds members, it **MUST** then send those members'
Domains the winning revision of every task of the list that is not deleted,
completed ones included, with `history` set to `true`, addressed to the added
members only. Because a member's Domain may no longer hold a task's last
author, history is sent by the owner's Domain alone, and it is the only case
in which `task.changed_by` may be on another Domain than the Origin's. A
Destination accepts such a revision only from the owner's Domain, as it does
any other, and **MUST NOT** notify anyone of it.

### 16.7 State that stays local

The following are a user's own and **MUST NOT** be carried between Domains:

- Whether a task is in their My Day, and its reminder.
- Which group a list is in, the order of their lists, a list's colour or
  theme, how it is sorted and whether completed tasks are shown.
- Which lists they hold that are not shared: a list whose only member is its
  owner is never sent anywhere.

`important`, `due`, `repeat`, `categories`, `assignee` and `position` are the
task's, not the user's: every member sees the same. How a client colours a
category is its own; a category is only its name.

### 16.8 Security and privacy

Task and list envelopes are authenticated, deduplicated and limited exactly as
mail envelopes are (§6.2, §5.4, §9). The no-SMTP property of §2.1 holds: a
list's name and tasks **MUST NOT** be delivered to a host that is not a
Webmail Domain, and whatever a Domain emits to tell a user they were given a
list carries none of them.

Only the owner's Domain can rename a list, add or remove members, or delete
it. Any member's Domain can change any task of the list, which is what sharing
a list means: a member can delete every task. Each revision names who made it
(`changed_by`), and every Domain keeps every revision, so what was changed, by
whom and when can always be shown.

A list discloses its members to every member's Domain. A Destination
**SHOULD** rate-limit task envelopes separately from mail and chat (§9.10).

## Appendix A. Example exchange

### A.1 Origin-side send

Alice at `103mail.com` composes a message to `bob@example.com` and
`carol@example.com`.

The Origin splits fan-out by domain and, for `example.com`, fetches (or reuses
cached) `https://webmail.example.com/.well-known/webmail-federation`, then
issues:

```
POST https://webmail.example.com/api/v1/federation/inbound
Host: webmail.example.com
Content-Type: application/json; charset=utf-8
Content-Length: 612
Date: Thu, 23 Apr 2026 10:15:00 GMT
X-Federation-Version:   0.2
X-Federation-Sender:    103mail.com
X-Federation-Nonce:     AbCdEfGhIjKlMnOpQrStUw
X-Federation-Signature: ed25519:YTa8u3VX4uTGz...ZqJ0OQ== (88 chars)

{
  "version": "0.2",
  "envelope_id": "018f4d2b-9f21-7890-abcd-ef0123456789",
  "origin_domain": "103mail.com",
  "origin_sent_at": "2026-04-23T10:15:00.000Z",
  "thread": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef012345678a",
    "subject": "Hello from 103mail",
    "in_reply_to": null
  },
  "message": {
    "federation_id": "018f4d2b-9f21-7890-abcd-ef012345678b",
    "sender_email": "1234567@103mail.com",
    "sender_name": "Alice",
    "body": "Hi Bob and Carol — ...",
    "body_html": "<p>Hi Bob and Carol — ...</p>",
    "sent_at": "2026-04-23T10:15:00.000Z"
  },
  "attachments": [],
  "recipients": ["bob@example.com", "carol@example.com"]
}
```

### A.2 Destination-side accept

```
HTTP/1.1 202 Accepted
Content-Type: application/json

{"envelope_id": "018f4d2b-9f21-7890-abcd-ef0123456789", "status": "accepted"}
```

The Destination writes per-sender state (the specific schema is out of scope),
onboards or matches Bob and/or Carol as required by its internal policy, and
emits its notifications linking back to `https://webmail.example.com`.

### A.3 Reply

Carol replies. Her Origin Domain (`example.com`) issues a new envelope back to
`103mail.com` with `thread.federation_id` set to the value from A.1 and
`thread.in_reply_to` equal to that same thread `federation_id`.
`103mail.com` matches by `thread.federation_id` and appends to the existing
thread.

## Appendix B. Test vector

The following end-to-end vector enables an implementation to verify its
signature and envelope handling.

**Origin private key** (Ed25519 seed, 32 bytes, hex):

```
9d 61 b1 9d ef fd 5a 60 ba 84 4a f4 92 ec 2c c4
44 49 c5 69 7b 32 69 19 70 3b ac 03 1c ae 7f 60
```

**Derived public key** (32 bytes, hex):

```
d7 5a 98 01 82 b1 0a b7 d5 4b fe d3 c9 64 07 3a
0e e1 72 f3 da a6 23 25 af 02 1a 68 f7 07 51 1a
```

Which in descriptor form is:

```
"public_key": "ed25519:11qYAYKxCrfVS/7TyWQHOg7hcvPapiMlrwIaaPcHURo="
```

**Request headers** (exact bytes, CRLF line endings):

```
POST /api/v1/federation/inbound HTTP/1.1
Host: webmail.example.com
Content-Type: application/json; charset=utf-8
Content-Length: 35
Date: Thu, 23 Apr 2026 10:15:00 GMT
X-Federation-Version: 0.2
X-Federation-Sender: 103mail.com
X-Federation-Nonce: AbCdEfGhIjKlMnOpQrStUw
```

**Request body** (exact bytes, 35 bytes, no trailing newline):

```
{"version":"0.2","envelope_id":"x"}
```

(This body is intentionally minimal for test-vector readability; in a real
request the body is the full envelope of §5.2.)

**Signing input** (concatenation per §6.2; UTF-8 with explicit 0x0A separators,
104 bytes in total):

```
"0.2" 0x0A "103mail.com" 0x0A "AbCdEfGhIjKlMnOpQrStUw" 0x0A
"Thu, 23 Apr 2026 10:15:00 GMT" 0x0A
body_bytes
```

**Signature.** Ed25519 is deterministic, so the inputs above give exactly one
signature:

```
X-Federation-Signature: ed25519:yIBEYJueERqYiye1shfinI0NfcnbsyC/UZxRDPcZMnPNZFm3dL6hiy7/jYj9PSUXVq3t1AXLSD/4Z2KEV8mqBQ==
```

An implementation is conformant if, given the private key above and the request
above, it produces exactly this `X-Federation-Signature` header, and if its
verifier accepts it with the listed public key and rejects it once any byte of
the signing input changes.

## Appendix C. Change log

- **Unreleased:**
  - §16 new: the tasks extension, on protocol version `0.3`. A list is owned
    by the address that created it, and only the owner's Domain sends the
    list, as an envelope of kind `task_list` with a revision that only goes
    up, naming its members; a member leaves with `task_list_leave`. Any
    member's Domain sends a changed task whole, as an envelope of kind
    `task`, to every other member's Domain. Revisions stack; the one with the
    latest `changed_at`, then the highest `revision_id`, wins, and a deleted
    task stays deleted. My Day, reminders, groups and list order stay local.
    A new member gets the current tasks from the owner's Domain. A task for a
    deleted list is refused with `410 list_deleted`.
  - §4.2, §10: the descriptor's optional `tasks` field and its kinds.
  - §15 new: the calendar extension, on protocol version `0.3`. A meeting is
    sent whole, as an envelope of kind `meeting` with a `revision` that only
    goes up and the time of the change in `changed_at`, by the organizer's
    Domain only, to every attendee's Domain. Revisions and answers stack like
    messages in a thread: every Domain keeps all of them, edits and deletes
    none, and shows the latest. Only the organizer invites and
    removes attendees. Each attendee's own Domain sends their answer, an
    envelope of kind `meeting_rsvp`, to every other attendee's Domain, for the
    whole meeting or one occurrence. Times are UTC instants with an IANA
    zone; recurrence is a JSON rule modelled on RRULE, with overrides for
    single occurrences, and an unknown member in it is refused rather than
    ignored. Documents travel with every revision. Nothing about a meeting is
    sent by email, and External addresses cannot be invited.
  - §10, §14.2: `kind` is general to `0.3`. Each kind other than mail belongs
    to an extension with its own descriptor field, and a Destination refuses a
    kind it does not implement with `400 unsupported_kind`.
  - §2, §4.2, §11: the goal and non-goal of calendar, the descriptor's
    optional `calendar` field, and a Calendar Domain tier.
  - §14 new: the chat extension, protocol version `0.3`. A chat envelope
    carries a `chat` object instead of `thread`; a group chat reaches another
    Domain with a message saying it was created, a direct chat with its first
    message, and a direct chat is identified by its two members. Chat goes
    through the outbox like mail, drained by a loop of its own within a
    second of being persisted, with retries from 1 second up to 1 minute
    apart, a 1-hour budget, and backfill after it. Joining, leaving and
    refusal work as for threads, and a new member's Domain gets the earlier
    messages from each Domain for its own users. Read receipts, an envelope
    of kind `chat_read`, tell the Domains of the people whose messages were
    read how far a member has read. Typing, presence and deleting a chat stay local, and messages in
    a cross-Domain chat cannot be edited.
  - §2, §4.2, §10, §11: the goal and non-goals of chat, the descriptor's
    optional `chat` field, version `0.3`, and a Chat Domain tier.
  - §5.6, §6.3: a Destination refuses a message on a thread it holds from a
    sender who is not a member of it with `425 not_a_member`, and never adds
    a sender because `thread.members` names them.
  - §5.5: a reply belongs to the thread, not to a message; there is no link
    from a reply to the message it answers.
  - Appendix A.3 corrected: `thread.in_reply_to` is the thread's
    `federation_id`, as §5.3 says, not the original message's.
- **0.3 (2026-10-21):** still protocol version `0.2` on the wire (§10): every
  change is an optional field or a rule about behaviour.
  - §4.1.1 new: a Domain may be a subdomain; its Federation hostname is
    `webmail.` prepended to its full DNS domain, and it shares nothing with its
    parent.
  - §5.2, §5.3: optional `thread.members` carries a thread's membership across
    Domains, so `recipients` can hold only the Destination's own addresses as
    §5.3 requires while a reply still reaches every member.
  - §5.3, §8.2: a non-Registrar refuses any recipient not on its own domain
    with `400 not_registrar`, whether it is External or on another Domain.
  - §5.3, §6.5: an address refused as unknown is not a member of the thread;
    the Destination does not record it and the Origin stops sending to it. The
    refusing Domain tells the thread's other Domains with a message from its
    `mailer-daemon` carrying optional `thread.refused`, which a Destination
    accepts only for addresses on the sender's own domain.
  - §5.5 new: every Domain shows a thread's messages in one order, by
    `message.sent_at` in whole seconds and then `message.federation_id`, which
    is assigned when the message is written; `sent_at` is taken as given.
  - §5.6 new: joining, leaving and refusal each travel as a message in the
    thread; optional `thread.left` carries a departure from the member's own
    Domain, and an invitation brings the history where the Domain holds it.
  - §6.3: a `202` may list `refused_recipients` with the code
    `unknown_recipient`, for an envelope delivered to some recipients but not
    others. §6.5: the Origin bounces those recipients.
  - §6.4: a message that used up its retry budget is sent again as a new
    envelope once the Destination answers, so its members get no gap. The
    timeout bounce says so.
  - §8.2: every non-Registrar Domain **MUST** have a Default Registrar, so an
    Origin always has a Registrar for an External address. Replaces the rule
    that an Origin with no Registrar refuses the send at compose time. Added to
    the Basic tier in §11 and defined in §1.3.
  - Appendix B: the vector's body is 35 bytes, not 37, and the vector now gives
    the exact signature it produces.
- **0.2 (2026-04-23):**
  - Signature: dropped pre-SHA-256, added header coverage, specified 0x0A
    separators and exact byte encodings. Ed25519 signs directly.
  - Key rotation: added `previous_public_keys` descriptor field and 48-hour
    rotation window (§9.5).
  - Descriptor: added size cap (65536 bytes), removed `backend` and `inbound` /
    `inbound_path` fields — every endpoint path is fixed by §4.2 and derived
    from `domain`; specified base64 and key byte-length validation.
  - Envelope: added required/optional/length rules for every field (§5.3),
    capped `recipients` (100) and `attachments` (64), specified millisecond
    timestamp resolution.
  - Retention: dedup window bounded at 96 hours; retry budget fixed at 72 hours
    (was "at least 48").
  - Attachments: unified on hex SHA-256 (`hash_sha256_hex`), removed base64 hash
    variant.
  - §6.3: added `415 unsupported_media_type`; mandatory `Date` header.
  - §8.3: `/registrar/lookup` moved to POST with JSON body to keep hashes out of
    access logs.
  - §8.5: explicit token threat model, signature-forgery prohibition for
    Registrar re-dispatch.
  - §8.6: peer-removal cache purge hardened from SHOULD to MUST within 60s.
  - §9: new §9.1 threat model, new §9.5 key rotation, tightened §9.2 transport,
    §9.9 privacy expansion.
  - §10: recast "negotiation" as Origin-side selection.
  - §11 new: conformance tiers (Basic vs Registrar).
  - §12: IANA registration requested for `webmail-federation` well-known suffix.
  - §13: expanded normative references.
  - Appendix A signature example replaced (was ECDSA prefix `MEU...`); test
    vectors added as Appendix B.
- **0.1 (2026-04-18):** initial draft.
