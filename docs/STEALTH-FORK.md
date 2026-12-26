# Stealth fork notes

Fork of context-dot-dev/blood-browser for one job: an AI agent's browser on a
home NUC, driven over CDP/MCP, that does not announce itself to every site it
visits. Upstream identifies itself honestly by design; this fork presents one
coherent desktop Chrome profile instead. It is not undetectable — see
"Remaining fingerprints" — the goal is to stop failing casual bot checks on
identity alone.

## The profile

Defined in `pkg/net/identity.blood`; every consumer reads from there. Bump
the claimed Chrome version in that one file and keep all values in sync:

- User-Agent: Chrome/151 on X11 Linux x86_64 (macOS string on macOS builds),
  no `blood-browser` suffix.
- `Sec-CH-UA` / `-Mobile` / `-Platform` sent on secure requests
  (`pkg/netio/headers.blood`), and for CDP clients as well as WebDriver
  sessions (`pkg/app/cdp_net.blood`, defaults in `pkg/app/bidi_hints.blood`).
- `navigator.userAgentData` brands: Chromium / Not.A/Brand / Google Chrome —
  Chrome 15x order, with the placeholder brand's real version 24 —
  full version list and `uaFullVersion` to match
  (`pkg/engine/web/win_navigator.blood`, `pkg/net/identity.blood`).
- `navigator.vendor` is `Google Inc.`; `navigator.platform` translates
  client-hints platform names (`Windows` -> `Win32`, etc.) so an identity
  overridden through CDP `userAgentMetadata` stays coherent — that metadata
  is now honoured instead of ignored (`pkg/app/cdp_net.blood`).
- `navigator.webdriver` is false by default
  (`pkg/engine/web/inspect.blood`);
  `Emulation.setAutomationOverride` can still set it.
- `navigator.plugins`/`mimeTypes`: Chrome's five PDF-viewer names, each with
  its own two MIME types, plus the two global ones; `pdfViewerEnabled` true
  (`pkg/engine/web/nav_devices.blood`). `navigator.oscpu` is gone, as in
  Chrome 15x (the IDL member was removed, not just hidden).
- `window.chrome`: `{loadTimes, csi, app}` with Chrome 15x value types and
  no `chrome.runtime` in normal tabs (`pkg/engine/web/win_chrome.blood`).
- WebGL exposes Chrome's full extension lists (46 names, version-gated)
  (`pkg/engine/web/webgl_dispatch.blood`).
- Prototype own-names list `constructor` last, as Chrome orders it
  (`pkg/engine/web/bind.blood`), and the IDL member orders were corrected
  to Chrome's observed ones (PluginArray, Plugin, MimeType, LockManager,
  CredentialsContainer, MediaSession).
- WebGL vendor/renderer/version strings claim ANGLE on Mesa Intel UHD
  Graphics 620 — the GPU in the NUC this runs on
  (`pkg/webgl/state.blood`).

## The TLS handshake

`pkg/tls12/wire.blood` + `hello.blood` now speak Chrome's wire dialect:

- Cipher suites in Chrome's order, including its four CBC-SHA1 suites. The
  std `tls` package seals GCM/ChaCha only, so the CBC suites carry the
  nearest AEAD and hash; servers that prefer AEAD — every modern one —
  never pick them, and one that forces a CBC suite fails the record rather
  than corrupting it.
- GREASE (RFC 8701) in the cipher list, the extension list (empty first,
  1-byte payload last), `supported_groups`, `key_share` (1-byte dummy
  share), `signature_algorithms` and `supported_versions` — seed-derived,
  so a HelloRetryRequest repeats the same values as BoringSSL does.
- Chrome's extension order: server_name, renegotiation_info, trust_anchors
  (Chrome's captured anchor blob), groups, compress_certificate (brotli),
  extended_master_secret, key_share, status_request, ALPN, signature
  algorithms, application_settings/ALPS (h2), ec_point_formats,
  psk_key_exchange_modes, signed_certificate_timestamp, versions, session
  ticket.
- Signature algorithms: Chrome's list (ML-DSA codes first, no SHA-1).
- Groups: X25519, P-256, P-384.

Still missing, because the std `tls` package has no primitives for them:
X25519MLKEM768 (no Kyber), ECH (needs the DNS config/keys), and SHA-1/CBC
record paths. JA3/JA4 will not match Chrome exactly, but the shape, order
and GREASE behaviour are Chrome's.

## Remaining fingerprints

- HTTP/2: Chrome's SETTINGS order (HEADER_TABLE_SIZE first) and window
  sizes match; header order matches. HPACK is still stateless, so Akamai-
  style H2 fingerprints that track the dynamic table will not match.
- Canvas/WebGL rendering is a deterministic software rasterizer. Container
  fonts (Liberation/DejaVu/Noto) are a Linux font set, consistent with the
  claimed Linux profile.
- JS is interpreted (no JIT): timing and heavy-page performance differ.
- Input arrives over CDP: no human mouse path unless the client makes one.

## Building

`.github/workflows/stealth-build.yml` (manual dispatch) builds linux-x64 on
a standard `ubuntu-24.04` runner — upstream's linux-x64 job uses a custom
runner — with swap provisioned for the ~20 GiB compiler peak, runs the
upstream smoke tests plus identity checks (navigator surface, `window.chrome`
and request headers against a local echo server), a Cloudflare live check
(nowsecure.nl must pass; printables.com is reported but not gated — it bot-
scores), and an informational `tests/apis/compare.mjs` run against the
recorded Chrome outputs, builds and tests the Docker image, pushes
`ghcr.io/drayn12/blood-browser:stealth`, and uploads the program as an
artifact. Source builds need ~20 GiB RAM+swap, so the NUC (16 GiB) pulls the
image instead of building.
