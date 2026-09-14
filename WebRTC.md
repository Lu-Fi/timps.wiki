# WebRTC / WHEP

`src/webrtc/` (`stun.c`, `dtls.c`, `srtp.c`, `webrtc.c`) implements a
browser-facing, low-latency alternative to the [HTTP fMP4 preview](Streaming-Protocols.md#http-fmp4-preview-srcmp4httpdc--srcmp4fmp4c):
a `POST /webrtc/whep` endpoint that speaks the
[WHEP](https://datatracker.ietf.org/doc/draft-ietf-wish-whep/) signalling
convention (a browser posts an SDP offer, the camera answers with an SDP
answer and a `Location` for teardown) in front of a hand-rolled **ICE-lite +
DTLS-SRTP** media path. Built with `USE_WEBRTC` (**on by default** as of
2026-09-14 — see [Building](Building.md#feature-flags-use_)); gated at
runtime by `webrtc.enabled`, which defaults to `2` (on, plaintext signalling
accepted even where the http port has TLS configured — most cameras have no
http→https redirect set up, so defaulting to `1` would silently `426` the
very feature this turns on) whenever the feature is compiled in — see
[Configuration Reference](Configuration-Reference.md#webrtc--whep-endpoint).

No new library: DTLS reuses the same mbedTLS `USE_TLS` already links
(`src/tls.c`'s separate stream-transport config vs. this feature's own
`MBEDTLS_SSL_TRANSPORT_DATAGRAM` one), and STUN/SRTP are pure C written for
this feature (`stun.c`'s HMAC-SHA1/CRC-32, `srtp.c`'s own AES-128 — the
latter deliberately independent of mbedTLS so `make test-srtp` can compile
it for the host with no mbedTLS present at all, meaning the exact crypto
that protects real media is the crypto the test vectors check). This keeps
the project's zero-heavy-dependency stance: no libwebrtc, no Pion, no
usrsctp.

## Why WHEP instead of the fMP4 preview

The HTTP fMP4/MSE player already gives sub-2-second glass-to-glass latency
in most browsers, but it is still HTTP-chunked-transfer-over-TCP with a
deliberate client-side buffer margin (`http.adaptive_drop`,
[Streaming Protocols](Streaming-Protocols.md#http-fmp4-preview-srcmp4httpdc--srcmp4fmp4c)).
WebRTC's UDP/SRTP path removes head-of-line blocking and the buffer margin
entirely, at the cost of needing a real DTLS/ICE stack on both ends. See
[Known limitations](#known-limitations) for exactly what this
implementation does not attempt (TURN, congestion control, retransmission)
— none of that blocks a LAN/VPN deployment, which is why both `USE_WEBRTC`
and `webrtc.enabled` default on, but it is why the *preview page's* own
default player is still buffered fMP4 unless a same-browser first visit
[confirms WHEP would actually work](#client-format-selection-browser-support--persistence).

## Scope: what is and is not implemented

| | |
| --- | --- |
| **Video** | H.264 only (the offer's payload matched against the live SPS's actual profile — see [Payload/profile negotiation](#payload-and-profile-negotiation) below); H.265 is not carried. |
| **Audio** | G.711 (PCMU/PCMA) only — either the primary `audio.codec` when it's already G.711, or the optional [dual-encode `audio.codec2`](Audio.md#webrtc-audio-audiocodec2) when the primary is AAC. Opus/AAC are never offered over WHEP; the m-section is answered with port 0 instead. |
| **ICE** | **ICE-lite responder only.** No STUN/TURN *client*, no candidate gathering, no connectivity checks of our own — the browser does all of that (it is the ICE-*full* agent) and this code only answers Binding Requests on the one host candidate it offers. No TURN relay, so this only works when the browser can reach the camera directly (LAN or VPN) — never across a NAT the camera itself sits behind. |
| **Congestion control / bandwidth adaptation** | None. The video bitrate is whatever `videoN.bitrate` already encodes at; there is no REMB/TWCC feedback loop, no simulcast. |
| **Reliability** | PLI (`a=rtcp-fb: nack pli`) and FIR are honored (both just trigger a fresh IDR, which the shared encoder can always give); plain `nack`/retransmission is **not** offered, and there is no FEC. A lost packet is lost. |
| **Sessions** | Up to **4 concurrent** (`WEBRTC_MAX_SESSIONS`), one thread + one UDP socket each. A 5th offer gets `503`. |
| **IPv6, H.265, RTP header extensions, SCTP data channels** | Not implemented. |

This list is deliberate, not a backlog snapshot: after shipping the feature
above, a full "complete WebRTC" expansion (TURN + congestion control +
NACK/RTX + FEC + simulcast + IPv6 + H.265 + SCTP) was scoped and estimated
at **4,000–7,000+ additional lines** — TURN alone needs real relay-server
infrastructure as a separate operational decision, congestion control is
research-grade difficulty to get right, and SCTP for data channels could
rival the size of everything built so far. That does not fit a
minimal-dependency LAN/VPN camera daemon, so it was explicitly decided
against rather than left as an oversight.

## Wire flow

```
Browser                              timps (src/webrtc/webrtc.c)
   │  POST /webrtc/whep               │
   │  (SDP offer, application/sdp)    │
   ├──────────────────────────────────►  webrtc_whep(): parse, validate,
   │                                   │  pick H264 pt, decide audio,
   │  201 Created                     │  allocate a session slot + UDP
   │  Location: /webrtc/whep/<id>     │  socket, build SDP answer
   ◄──────────────────────────────────┤  (a=ice-lite, a=setup:passive)
   │  (SDP answer)                    │
   │                                   │
   │  STUN Binding Request (ICE)      │  one session thread per session:
   ├──────────────────────────────────►  verify MESSAGE-INTEGRITY + write
   │  STUN Binding Response           │  XOR-MAPPED-ADDRESS response,
   ◄──────────────────────────────────┤  peer-reflexively latch the source
   │                                   │
   │  DTLS ClientHello ...            │  ms_dtls_handshake() as the
   ├──────────────────────────────────►  passive/server side, requesting
   │  ... DTLS handshake completes    │  (not requiring) the browser's cert
   ◄──────────────────────────────────┤
   │                                   │  sess_start_media(): verify the
   │                                   │  peer cert's SHA-256 against the
   │                                   │  offer's a=fingerprint, export
   │                                   │  SRTP keys, subscribe to the hub
   │  SRTP video (+ audio) ...        │
   ◄══════════════════════════════════┤  rtp.c packetizer -> srtp.c
   │  SRTCP RR / PLI/FIR as needed    │
   ├──────────────────────────────────►  handle_rtcp(): PLI/FIR -> IDR
   │                                   │  (rate-limited to 1/s)
   │  DELETE /webrtc/whep/<id>        │
   ├──────────────────────────────────►  webrtc_delete(): stop the session
   │  200 OK (once actually released) │  thread, wait for it to release
   ◄──────────────────────────────────┤  socket/hub-subs/DTLS-SRTP state
```

## WHEP signalling (`webrtc_whep()`, `src/webrtc/webrtc.c`)

- **Route**: `POST /webrtc/whep` on the HTTP port (`http.port`, default
  8880 — the same port fMP4/MJPEG/snapshot serve on, not a separate one).
  `DELETE /webrtc/whep/<id>` tears a session down; the id is the tail of
  the `Location` header the `201` handed out. Any other method or path
  under `/webrtc/whep` is `405`/`404`.
- **Auth**: the exact same rule as `/control` — localhost, a valid
  `?token=`, or configured HTTP credentials (Basic/Digest, already enforced
  by the global gate before this route runs). `webrtc.c` itself
  authenticates nothing; `httpd.c`'s route handler does.
- **Body size**: read via a 16 KB heap buffer (`read_body_heap()`), not the
  shared 4 KB stack buffer other small POSTs use — a real offer with
  ICE/DTLS/codec attributes across up to `WEBRTC_MAX_MSEC` (4) m-sections
  can run several KB.
- **Offer validation** (each failure mode answers `400` rather than
  half-negotiating): must start with `v=0`; must contain a `video`
  m-section using an `SAVP`-family proto (`UDP/TLS/RTP/SAVPF`, ...) — a
  plain `RTP/AVP` offer is refused rather than echoed back to wait forever
  for a DTLS handshake that will never come; must carry `a=ice-ufrag`,
  `a=ice-pwd`, and a `sha-256` `a=fingerprint` (any other hash algorithm is
  rejected outright — accepting one we then compare as SHA-256 would pass
  every certificate); `a=setup` must be `actpass` or `active` (this
  endpoint always answers `a=setup:passive`, so a passive-only offerer
  would leave both sides waiting forever).
- **Session-limit / readiness failures**: `503` when all 4 session slots
  are in use, or when no H.264 SPS/PPS exists yet for the target stream —
  encoding is on-demand (see [Architecture](Architecture.md)), so a fresh
  boot with nobody else subscribed briefly has none; the handler warms the
  stream up (subscribes, requests an IDR, waits up to 2 s) exactly like
  RTSP `DESCRIBE` does before giving up.

### Payload and profile negotiation

Milestone-1 code echoed the offer's *first* payload type, which on Chrome
is VP8 — harmless while nothing was actually sent, wrong once real media
started flowing. `pick_h264_pt()` instead requires
`packetization-mode=1` (the only mode `rtp_send_h264()` emits, RFC 6184
FU-A), then scores every remaining H.264 entry against the encoder's live
SPS (`vparam_sdp_fmtp()`): an exact `profile-level-id` match wins, a
matching `profile_idc` alone is next-best, anything else is a last resort.
Chrome, which offers no High-profile H.264 entry at all, still plays —
Chrome's decoder initializes from the in-band SPS, not the SDP. Firefox,
which really is baseline-only, needs a genuine profile match (see
[Firefox interop](#firefox-interop) below).

### Audio negotiation

An offer's `audio` m-section is only answered (rather than rejected with
port 0) when **all** of: the daemon has a G.711 source to give it
(`audio.codec` is already `pcmu`/`pcma`, **or** the optional
[`audio.codec2 = pcmu`](Audio.md#webrtc-audio-audiocodec2) dual-encode is
armed), the m-section's proto is `SAVP`-family, and the offerer put both
the video and audio `mid`s in one `a=group:BUNDLE` (this endpoint has a
single ICE transport — one UDP socket per session — so two separate
transports could never be answered). The primary source is always tried
first, so a camera whose `audio.codec` is *already* G.711 behaves exactly
as it did before `audio.codec2` existed.

## ICE-lite (`stun.c`)

A STUN Binding **Request** is only accepted (and therefore answered) when
it carries a `USERNAME` matching `<our-ufrag>:<their-ufrag>`, a valid
`MESSAGE-INTEGRITY` (HMAC-SHA1 keyed on this session's local ICE password,
RFC 5389 §15.4), and a valid `FINGERPRINT` (CRC-32, RFC 5389 §15.5) —
`stun_parse_request()` requires both `integrity_ok` and `fingerprint_seen`
before returning success. The response repeats the transaction id and adds
`XOR-MAPPED-ADDRESS` (so the browser's own consent check completes), its
own `MESSAGE-INTEGRITY`, and its own `FINGERPRINT`.

**Peer-reflexive learning** (RFC 8445 §7.3.1.3): the first authenticated
source address becomes the session's peer; a later, *nominated*
(`a=use-candidate` carried in the Binding Request) source can still replace
it, but only until DTLS has started — after that the transport address is
bound for the life of the session. This is the entire "connectivity check"
this endpoint performs: since it never sends a Binding Request of its own
(true ICE-lite), the remote ICE password from the offer is parsed but never
actually used for anything.

## DTLS-SRTP (`dtls.c`)

DTLS 1.2 via mbedTLS (**mbedTLS 3.x required** — the 2.x DTLS-SRTP API
differs; several `#error`s at compile time enforce the exact mbedTLS build
options this needs: `MBEDTLS_SSL_PROTO_DTLS`, `MBEDTLS_SSL_DTLS_SRTP`,
`MBEDTLS_THREADING_C` — one shared `CTR_DRBG` across session threads —
`MBEDTLS_SSL_KEEP_PEER_CERTIFICATE`, `MBEDTLS_SSL_KEYING_MATERIAL_EXPORT`).
`BR2_PACKAGE_MBEDTLS_DTLS_SRTP` is `select`ed automatically by
`BR2_PACKAGE_TIMPS_WEBRTC` on the thingino-firmware side because it changes
mbedTLS's *own* build config — see
[the build-flag note](Building.md#feature-flags-use_) about the resulting
package-staleness trap.

The certificate/key are the **same** `http.tls_cert`/`http.tls_key` pair
`USE_TLS` already uses for HTTPS/RTSPS — no separate WebRTC certificate.

**Security invariant — no DTLS cookie mechanism (`HelloVerifyRequest`)**:
normally a DTLS server enables cookies specifically to stop a spoofed
source address from making it do handshake work for free. Here that job is
already done one layer up — `webrtc.c` only ever feeds a datagram to DTLS
from a peer address that has already passed `stun_parse_request()`'s
`MESSAGE-INTEGRITY` check. `mbedtls_ssl_conf_dtls_cookies(&c->conf, NULL,
NULL, NULL)` is explicitly called for exactly this reason (and is **not**
optional dressing — without it, mbedTLS's default dummy cookie callbacks
always fail and no handshake can ever complete). Documented at both the
DTLS config site and the demux call site in `webrtc.c`; **any future
change that feeds DTLS from an unvalidated address must restore real
cookies here.**

**Peer certificate: `VERIFY_OPTIONAL`, checked by hand.** Passing `NONE`
would skip requesting a `CertificateRequest` entirely — no peer cert would
ever reach the wire, so there would be nothing to check the offer's
`a=fingerprint` against. `OPTIONAL` gets the browser's self-signed
certificate on the wire and *records* mbedTLS's own (meaningless, since
WebRTC certs chain to no CA) verification failure without aborting the
handshake — `sess_start_media()` then does the real check: SHA-256 of that
certificate against the `a=fingerprint` the offer promised (RFC 8827 §6.5),
dropping the session on a mismatch. This is what actually binds "whoever
completed this DTLS handshake" to "whoever sent this specific SDP offer" —
skipping it would let a DTLS handshake alone prove nothing about identity.

**A known mbedTLS 3.6 quirk, worked around, not patched around it blindly**:
`mbedtls_ssl_export_keying_material()` (which pulls the SRTP session keys
out per RFC 5764 §4.2) dereferences `ssl->transform`, which mbedTLS leaves
`NULL` for a short window after a DTLS handshake completes (it keeps the
last flight around for retransmission and frees the transform lazily).
`dtls.c` works around this by lending `transform_negotiate` for the
duration of the call — verified against the actual thread model (one
`mbedtls_ssl_context` per session thread, never shared across threads;
only the `CTR_DRBG` is cross-thread, which is exactly why
`MBEDTLS_THREADING_C` is a hard build requirement).

## SRTP (`srtp.c`)

RFC 3711, exactly one profile: `SRTP_AES128_CM_HMAC_SHA1_80` (RFC 5764
§4.1.2) — no AES-GCM, no MKI, no key-derivation rate. Own AES-128
implementation (not mbedTLS's), specifically so `make test-srtp` builds and
runs this file on the host with zero mbedTLS dependency, against real RFC
3711 Appendix B.3 test vectors.

- **Per-SSRC rollover counter (ROC)**: keyed per SSRC, not a single
  session-wide counter — necessary the moment video and audio are bundled
  on one transport, since their independent sequence-number spaces would
  otherwise corrupt each other's IV derivation if they shared one ROC.
- **Per-sender-SSRC inbound SRTCP replay index**: the browser is
  recvonly for media but sends RTCP (receiver reports, PLI/FIR), and a
  shared replay-index table would silently reject legitimate reports from
  a second SSRC — this is keyed per sender SSRC the same way the outbound
  ROC is.
- **Outbound only for RTP** — a WHEP viewer never sends media, only RTCP,
  so there is no inbound SRTP unprotect path for RTP, only SRTCP.

`make test-srtp` / `make test-stun` (host-buildable, `USE_WEBRTC`-guarded
sources compiled directly for the host toolchain — see
[Building](Building.md#self-test-target)) exercise both layers
independently of any browser or camera.

## Session lifecycle

- **Slots**: `WEBRTC_MAX_SESSIONS` (4) fixed slots, one OS thread + one UDP
  socket each. A 5th concurrent offer is refused with `503` rather than
  queued.
- **UDP port**: `webrtc.port` (default 0 = one ephemeral OS-assigned port
  per session — fine behind no firewall) or a configured range
  `webrtc.port` … `webrtc.port_max` (default: `port` through
  `port + 3`, i.e. exactly as wide as the session table) for a deployment
  that wants a predictable, firewallable port range. See
  [Configuration Reference](Configuration-Reference.md#webrtc--whep-endpoint).
- **Setup timeout**: a session that has not completed ICE+DTLS within
  **30 s** of being created is torn down — on a LAN this normally
  completes in tens of milliseconds, so 30 s already means the peer went
  away mid-negotiation.
- **Idle timeout**: **30 s** without any received packet (STUN consent
  check, RTCP, or otherwise) tears the session down — a connected browser
  sends STUN consent checks every few seconds per RFC 7675, so silence
  this long means the tab is gone.
- **Teardown**: `DELETE /webrtc/whep/<id>` (which every well-behaved WHEP
  client, including this project's own player integrations, sends on
  `pagehide`/`beforeunload` with `fetch(..., {keepalive:true})` so it
  survives the tab actually closing) stops the session thread and only
  answers `200` once it has *actually* released its socket, hub
  subscriptions, and DTLS/SRTP state — not merely "asked to go". A
  session nobody tears down still self-reaps at the 30 s idle timeout, so
  an abandoned tab costs at most one held slot for half a minute.
- **Keyframe on connect and on loss recovery**: media start (right after
  the DTLS handshake completes) and any PLI/FIR both trigger
  `hub_request_idr()`, rate-limited to once per second so one unhappy
  client cannot spike the shared encoder's bitrate for every other
  subscriber (video or otherwise).

## Detecting availability from a client

There is **no** `caps.webrtc` entry in `GET /control` — availability has to
be probed directly. `GET /webrtc/whep` (no body) resolves to one of:

| Status | Meaning |
| --- | --- |
| `405` | Compiled in and enabled — the endpoint exists, only `POST`/`DELETE` are valid on it. |
| `426` | Compiled in and enabled, but plaintext signalling is refused **here** — see [TLS gating](#tls-gating-for-signalling-webrtcenabled) below. |
| `503` | Compiled in, but `webrtc.enabled=0` — built into this firmware, just turned off. |
| `404` | `USE_WEBRTC=0` (the route doesn't exist at all), or some other startup failure left `webrtc_available()` false (e.g. no usable DTLS certificate — see `webrtc_start()`'s own `LOGE`). |
| `403` | Reached, but nothing this request sent was authenticated. |

`503` vs. `404` is a deliberate split (`src/mp4/httpd.c`, checked before
`webrtc_available()`): a client can tell "this firmware has WebRTC, an
operator just switched it off" apart from "this firmware was never built
with it" without parsing the response body. `preview.html` acts on the
difference — see [Client format selection](#client-format-selection-browser-support--persistence)
below.

This is exactly the probe both this project's `scripts/whep-test.html`
standalone test page and the production WebUI's `preview.html` "WebRTC
(WHEP)" option (`#ms-latency`) use, since parsing the response *body* is
deliberately not a supported contract (`"disabled"`/`"not found"` are
human-readable log-adjacent text, not an API).

## TLS gating for signalling (`webrtc.enabled`)

The WHEP **offer** carries the DTLS fingerprint the camera is held to, and
the **answer** carries the ICE password that authenticates the whole
session — a plaintext signalling exchange an attacker can rewrite in
transit hands over the entire session, even though the media itself is
always encrypted (DTLS-SRTP). `webrtc.enabled` is a tri-state exactly
mirroring `audio.talk_ws`'s pattern
([Audio](Audio.md#browser-push-to-talk-talk-use_bc_ws)):

| `webrtc.enabled` | Behavior |
| --- | --- |
| `0` | `/webrtc/whep` not served — `webrtc_available()` is false, every request is `404`. |
| `1` | Served; if this HTTP port also has TLS configured (`http.https`), a **plaintext** POST/DELETE is refused with `426 Upgrade Required` rather than downgraded silently. A port with no TLS configured at all is unaffected — refusing plaintext there would only break a working setup, since a WHEP *playback* session needs no secure browser context to function (`RTCPeerConnection` construction and `createOffer()` work outside a secure context; only `getUserMedia()`/`VideoDecoder` need one). |
| `2` (default on `USE_WEBRTC` builds) | Same as `1`, but a plaintext signalling POST is accepted anyway on a TLS-configured port — a deliberate, explicit opt-out, the same category of hand-edit as `audio.talk_ws=2`. Default because most cameras have no `http`→`https` redirect configured, so defaulting to `1` would silently `426` the signalling POST on the very camera this feature is meant to work on out of the box. |

`GET /webrtc/whep` reports the resolved answer as the `426` vs. `405`
status distinction above, so a client (like `preview.html`) never needs to
separately fetch or parse the raw config value.

## Firefox interop

Chrome/Edge decode this daemon's H.264 output fine because their decoder
initializes from the in-band SPS regardless of what profile the SDP
advertised. Firefox's WebRTC H.264 decoder is genuinely baseline-profile
constrained and will refuse a High-profile stream the SDP negotiation
didn't actually agree to. There is no code-side fix for this short of
re-encoding a second, Baseline-profile stream specifically for WebRTC — the
practical workaround is pointing `webrtc.channel` (below) at an existing
lower-profile substream (`video1`, if configured `profile=baseline` /
similarly conservative settings) rather than the main stream.

## Client format selection: browser support & persistence

`package/timps/files/www/preview.html`'s `#ms-latency` select offers five
delivery formats — buffered fMP4/MSE (0/0.5/1.5/3s margin), the WebCodecs
real-time canvas player, and WHEP — and remembers whichever one a viewer
actually picks, per camera and per browser.

**Browser support**, as actually gated in the page's own capability checks
(not every combination has been hardware-verified against this daemon —
the table says what the *code* checks for, and separately what's been
*confirmed working live* this project):

| Format | Requires | Chrome/Edge | Firefox | Safari |
| --- | --- | --- | --- | --- |
| Buffered fMP4 (MSE) | `MediaSource` (or iOS's `ManagedMediaSource`) | confirmed working | confirmed working | expected to work, not separately verified |
| Real-time (WebCodecs) | `window.VideoDecoder` + `EncodedVideoChunk` — Chrome/Edge 94+, Safari 16.4+, Firefox 130+ | confirmed working | option offered if the API exists; untested against this daemon's output | option offered if the API exists; untested against this daemon's output |
| WebRTC (WHEP) | `window.RTCPeerConnection` | confirmed working (decodes from the in-band SPS regardless of SDP profile) | option stays selectable, but the daemon's H.264 stream needs a **profile-matched substream** — see [Firefox interop](#firefox-interop) | untested against this daemon; no confirmed report either way |

**The WHEP option itself** reacts differently depending on *why* it can't
be offered, using the [status codes above](#detecting-availability-from-a-client):
missing browser support (no `RTCPeerConnection`) or a `404` probe (not
built into this firmware) removes it from the select entirely — offering
something that can only ever fail is worse than not offering it. A `503`
(built in, `webrtc.enabled=0`) instead leaves it in the list, disabled,
with a tooltip saying it's turned off — a visible hint that the feature
exists and an operator could enable it, rather than making it look
unsupported. A `426` (needs HTTPS) stays fully selectable, since reloading
over `https://` fixes it immediately.

**Persistence** (`localStorage["ms.latency"]`, not `sessionStorage` — survives
closing the browser): once a viewer picks anything, that choice is what
loads next time, for that camera, in that browser. If the choice becomes
unavailable (`refreshRtOption()`/`refreshWhepOption()` finding it disabled
on a later visit), the page falls back to buffered fMP4, shows a toast
explaining why (`showAlert`, 12s), and overwrites the stored preference —
a stale `rt`/`whep` choice self-heals rather than silently retrying forever.

**First-visit default** (no stored preference at all, for this
camera+browser pair): the page prefers WHEP over the compiled-in 1.5s
buffered default, but only when both hold:
- the browser is Chromium-family (`Chrome/` or `Edg/` in the UA, not
  Firefox) — the one case confirmed to just work, per the table above;
- a `GET /webrtc/whep` probe returns `405` (built, enabled, not
  [TLS-gated](#tls-gating-for-signalling-webrtcenabled) on this page's
  scheme) — a `426`/`403`/unreachable probe falls through to buffered
  instead of auto-selecting something that would immediately fail.

This costs one extra round trip only on that first visit; every later load
already has a stored preference and skips straight to it. Any existing
preference — including an explicit choice of buffered fMP4 — is never
second-guessed by this logic.

## Config keys

See
[Configuration Reference](Configuration-Reference.md#webrtc--whep-endpoint)
for the full `webrtc.*` table. All four keys
(`enabled`/`port`/`port_max`/`channel`) are **File-only** — read once at
`webrtc_start()` during boot, no `/control` POST path exists for this
section at all, so changing any of them needs a restart. Briefly:

- `webrtc.enabled` — tri-state, see [TLS gating](#tls-gating-for-signalling-webrtcenabled) above. Default `2` on `USE_WEBRTC` builds.
- `webrtc.port` / `webrtc.port_max` — the UDP media port range. Default `0` = one ephemeral port per session.
- `webrtc.channel` — which hub video source (`0`/`1`/...) WHEP serves. Default `0` (the main stream).

`audio.codec2` (the optional G.711 dual-encode that gives an AAC camera
WebRTC audio) lives in the `audio.*` section instead — see
[Audio](Audio.md#webrtc-audio-audiocodec2) and
[Configuration Reference](Configuration-Reference.md#audio--capture-encode-speaker-defaults).

## Build flag and binary size

`USE_WEBRTC=1` (on by default) implies `USE_TLS=1` and `USE_CONTROL=1` —
the DTLS handshake, the X.509 parse, and the SHA-256 fingerprint check all
need `USE_TLS`'s mbedTLS link, and the WHEP route is only reachable via the
same auth/routing infrastructure `USE_CONTROL` builds. On the
thingino-firmware side, `BR2_PACKAGE_TIMPS_WEBRTC` (`default y`) expresses
the same two dependencies as Kconfig `depends on` and additionally
`select`s `BR2_PACKAGE_MBEDTLS_DTLS_SRTP` — see
[Building](Building.md#building-as-part-of-thingino-firmware) for the
resulting package-staleness trap that selecting a new mbedTLS build option
creates for every other package that already had mbedTLS staged in its own
per-package sysroot.

Measured on a stripped MIPS `timpsd` (T31-class build): enabling
`USE_WEBRTC` costs **+28,692 bytes (+28 KB)**; `USE_WEBRTC=0` reproduces
the pre-feature binary byte-for-byte. The optional `audio.codec2` dual
audio encode on top of that (present whenever `USE_WEBRTC` is, but only
*active* — see [Audio](Audio.md#webrtc-audio-audiocodec2) — while a WHEP
session with audio is actually connected) costs a further **+4,108 bytes**
and, measured under real RTSP+WHEP load, **+0.82 CPU percentage points**
only while a session is actually consuming G.711 audio — armed-but-idle
costs nothing measurable (+0.09 pp, within run-to-run noise).

## Known limitations

- **No TURN, no NAT traversal beyond one host candidate** — LAN or VPN
  only, by design (see [Scope](#scope-what-is-and-is-not-implemented)).
- **No congestion control / bandwidth adaptation** — the stream is sent at
  whatever `videoN.bitrate` already encodes; a weak WebRTC link has no
  automatic quality fallback (contrast with the fMP4 preview's
  `http.adaptive_drop`, which does have one).
- **No retransmission/FEC** — a lost packet stays lost; only a fresh
  keyframe (PLI/FIR) recovers visible corruption.
- **No `caps.webrtc` in `GET /control`** — availability must be probed via
  a raw `GET /webrtc/whep` status code (see
  [Detecting availability](#detecting-availability-from-a-client)).
- **Firefox needs a profile-matched stream** — see
  [Firefox interop](#firefox-interop).
- **RTP/RTCP timestamp overflow after ~2.8–3 years of continuous uptime**
  — the same deferred `L13` issue documented in the "Known limitations"
  section at the bottom of [Streaming Protocols](Streaming-Protocols.md)
  applies identically here, since WHEP media reuses the same
  `src/rtsp/rtp.c` packetizer and timestamp math as RTSP.
