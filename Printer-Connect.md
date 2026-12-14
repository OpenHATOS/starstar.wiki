# Printer-initiated connections (push instead of poll)

Starstar implements the Prusa Buddy Connect WebSocket protocol. A printer can
initiate a connection to Starstar and push telemetry and events. Existing
PrusaLink printers can continue using polling.

The implementation merged into `main` on December 12, 2026. It includes
registration and pairing, telemetry, print and transfer controls, and file
management. The merge includes simulated-printer tests. Operation on a real
MK4 remains unverified. [PR #96](https://github.com/OpenHATOS/starstar/pull/96)

For dashboard and CLI pairing, see the [provisioning guide](Printer-Connect-Provisioning#pair-with-starstar).

| Document | Audience | Content |
|---|---|---|
| [`wire-protocol.md`](Printer-Connect-Wire-Protocol) | server developers | byte-exact protocol: registration, WebSocket handshake, framing, every message and command |
| [`openapi.yaml`](Printer-Connect-OpenAPI) | server developers, tooling | OpenAPI 3.1 description of the endpoints and all message schemas |
| [`provisioning.md`](Printer-Connect-Provisioning) | operators | INI file, TLS and certificate rules, token handling, limits |
| [`implementation-guide.md`](Printer-Connect-Implementation-Guide) | server developers | original design, implemented scope, and the hardware validation checklist |

## Scope and status

* Source: Prusa-Firmware-Buddy tag `v8.0.3` (commit `7d9a6f1e1`), MK4 build.
  Files read: `src/connect/*`, `src/common/http/*`, `src/transfers/*`,
  `src/gui/screen_menu_connect.cpp`.
* **Real-printer validation remains open.** The "Unverified"
  section of the wire protocol and the open questions in the implementation guide
  say what to confirm first.
* The MK4 uses the WebSocket mode. The HTTP-only mode is documented for
  completeness and is not needed.
* PrusaLink polling stays. This work adds a second transport.
* Camera pictures are not part of this protocol.

## Quick reference

* Printer connects to `https://<host>:<port>/p/ws` (or plain HTTP). It sends
  `Fingerprint` (16 chars) and `Token` (at most 20 chars) headers.
* Server answers `101` with subprotocol `prusa-connect`.
* Printer sends JSON text frames: telemetry and events.
* Server sends `J`/`G`/`T` messages: `type + 8 hex id + payload`. Keep `J`/`G`
  under 512 bytes. One command in flight.
* TLS 1.2, ECDSA certificate, the single cipher suite
  `ECDHE-ECDSA-AES128-GCM-SHA256`.
* Pairing: `POST /p/register` returns a `Code` header; the printer then polls
  `GET /p/register` until a `Token` header arrives.

## Regenerating the checks

```sh
uv run --with openapi-spec-validator python -I -c \
  "import yaml; from openapi_spec_validator import validate; \
   validate(yaml.safe_load(open('docs/printer-connect/openapi.yaml'))); print('ok')"
```
