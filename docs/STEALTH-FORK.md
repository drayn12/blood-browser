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
- `navigator.userAgentData` brands: Chromium / Google Chrome / Not?A_Brand,
  full version list and `uaFullVersion` to match
  (`pkg/engine/web/win_navigator.blood`).
- `navigator.vendor` is `Google Inc.`; `navigator.platform` translates
  client-hints platform names (`Windows` -> `Win32`, etc.) so an identity
  overridden through CDP `userAgentMetadata` stays coherent — that metadata
  is now honoured instead of ignored (`pkg/app/cdp_net.blood`).
- `navigator.webdriver` is false by default
  (`pkg/engine/web/inspect.blood`);
  `Emulation.setAutomationOverride` can still set it.
- WebGL vendor/renderer/version strings claim ANGLE on Mesa Intel UHD
  Graphics 620 — the GPU in the NUC this runs on
  (`pkg/webgl/state.blood`).

Deliberately not faked, because a half-fake is worse than an honest gap:
`navigator.plugins`/`mimeTypes` stay empty with `pdfViewerEnabled` false
(the Plugin/MimeType interfaces have no members upstream, so five named
plugins would be empty objects), and `navigator.oscpu` still exists
(removing it means surgery on the generated binding tables).

## Remaining fingerprints

- TLS ClientHello: own stack, no GREASE / X25519MLKEM768 / ALPS / SCT /
  certificate compression, three groups, fixed extension order. JA3/JA4
  will not match Chrome.
- HTTP/2: three SETTINGS, stateless HPACK. Akamai-style H2 fingerprint
  will not match Chrome.
- Canvas/WebGL rendering is a deterministic software rasterizer; only 17
  WebGL extensions. Container fonts (Liberation/DejaVu/Noto) are a Linux
  font set, consistent with the claimed Linux profile.
- JS is interpreted (no JIT): timing and heavy-page performance differ.
- Input arrives over CDP: no human mouse path unless the client makes one.

## Building

`.github/workflows/stealth-build.yml` (manual dispatch) builds linux-x64 on
a standard `ubuntu-24.04` runner — upstream's linux-x64 job uses a custom
runner — with swap provisioned for the ~20 GiB compiler peak, runs the
upstream smoke tests plus identity checks (navigator surface and request
headers against a local echo server), builds and tests the Docker image,
pushes `ghcr.io/drayn12/blood-browser:stealth`, and uploads the program as
an artifact. Source builds need ~20 GiB RAM+swap, so the NUC (16 GiB)
pulls the image instead of building.
