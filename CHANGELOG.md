# Changelog

## 2.1.3 (2026-12-26)

### Security

- Needs `ws` 8.23.4 or later: older 8.x versions could be made to use up the memory by a peer that sends
  pings without reading the answers
  ([GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)). The peer here is your own
  TV, so the practical risk is small; the raised floor replaces a vulnerable `ws` that an existing
  installation or lockfile still holds.

## 2.1.2 (2026-12-26)

### Fixed

- webOS 26 fallback manifest: request `READ_INSTALLED_APPS` too, so `listLaunchPoints` and `listApps`
  no longer fail with `401 insufficient permissions` after unsigned pairing. An existing client key
  worked without pairing again on the TV this was tested on
  ([#54](https://github.com/hobbyquaker/lgtv2/pull/54), found, fixed and tested by @jeregon1 — thank you!).

## 2.1.1 (2026-11-25)

### Added

- The `close` event carries `keepaliveTimeout`: `true` when the TV stopped answering the keepalive
  pings and the connection was dropped on this side, `false` when the TV (or the network) closed it.
  Both show up as code 1006 otherwise, which made frequent disconnects hard to tell apart
  (hobbyquaker/node-red-contrib-lgtv#69, thanks @Defplayr).

## 2.1.0 (2026-10-14)

### Fixed

- On a first pairing the new client key is in `clientKey` inside the `connect` listener, and
  `saveKey` has been called before `connect` fires. Before, `clientKey` still held the old value
  there (with a custom `saveKey` it was never updated), and a script that exited right after its
  command could lose the key and get the prompt again on the next run.

### Added

- A `key` event with the new client key, emitted before `connect`.
- Two examples for short scripts: `examples/command.js` (one command, then exit; the key file
  makes every run after the first one connect without a prompt) and `examples/own-key-store.js`
  (keeping the key yourself with `clientKey` and `saveKey`) (#53, thanks @Jibun-no-Kage).

## 2.0.2 (2026-09-05)

### Fixed

- webOS 26 fallback manifest: request `CONTROL_INPUT_TEXT` and `CONTROL_MOUSE_AND_KEYBOARD` too,
  so the pointer/button socket (`getPointerInputSocket`) no longer fails with
  `401 insufficient permissions` after unsigned pairing (#52, thanks @Voodoo2man).

## 2.0.1 (2026-09-05)

### Fixed

- Pairing on webOS 26, which rejects the signed `com.lge.test` manifest with
  `403 Pairing rejected: blacklisted certificate detected`: registration is retried with an
  unsigned manifest on that error. Older TVs still get the unchanged signed manifest first
  (#51, thanks @Voodoo2man).

## 2.0.0 (2026-08-15)

Modernization release. Behaviour towards the TV is unchanged (wss:3001 first, ws:3000 fallback,
opt-in certificate verification, normalized volume payloads). See "Upgrading to 2.0" in the README.

### Changed (breaking)

- ES module (`"type": "module"`, `exports`). `import LGTV from 'lgtv2'`; `require('lgtv2')`
  still returns the constructor via `require(esm)`. Requires Node.js ^20.19 || ^22.12 || >=24.
- Transport switched from `websocket` (WebSocket-Node, unmaintained, native add-ons) to `ws`
  8.x: no native build on install, native handshake timeout, keepalive via ping/pong.
    - `message` event delivers the raw frame as a string.
    - `close` event payload is `{code, reason}`.
    - `wsconfig` → `keepalive`, `keepaliveInterval`, `keepaliveGracePeriod` and `wsOptions`
      (passed to `ws`). A 1.x `wsconfig` incl. `tlsOptions` is still mapped.
- Dev tooling: eslint 10, globals 17, prettier 3.9, @types/node 24; CI on node 20/22/24.

### Added

- Named exports `LGTV`, `wake`, `LG_ISSUER_FINGERPRINTS`, `POWER_STATES`; `wsOptions` and
  `keepalive` properties on the instance.

## 1.9.0 (2026-08-21)

### Added

- `wake()` needs no MAC any more: after pairing the TV's wired and Wi-Fi MAC addresses
  are read from `com.webos.service.connectionmanager/getinfo`, cached in `macFile`
  (default `<keyFile>.mac`) and used by `wake()` when no `mac` is given (both are sent,
  the TV reacts on the interface in use). `learnMac: false` disables it, the `mac`
  option still takes precedence. New `macs`/`mac` properties and a `mac` event.
- `wake()` / `LGTV.wake()` accept an array of MAC addresses.

## 1.8.0 (2026-08-21)

### Added

- `wake([mac], [options])` / `LGTV.wake(mac, [options])`: Wake-on-LAN magic packets
  (`address`, `port`, `count`, `interval` options); `mac` option on the constructor.
- `getPowerState()` / `subscribePowerState()`: `tvpower/power/getPowerState` mapped to
  `on | standby | screen_off | off | unknown` plus the raw payload.
- `verifyCert` option for `wss` connections: `'lg'` pins LG's fleet-wide TV certificate
  "LGE TV SSG" and its issuer "LGE SSG Intermediate CA" by SHA-256 fingerprint
  (either matches), `'tofu'` pins the first seen certificate in `certFile`
  (`<keyFile>.cert`), or pass your own fingerprint(s). Failures emit `error` with
  `code: 'ECERT'` and never register with the TV. New `certificate` event.
- `LGTV2_KEY_DIR` environment variable overrides the key/cert directory.
- TypeScript declarations (`index.d.ts`), checked in CI.
- `LGTV.LG_ISSUER_FINGERPRINTS`, `LGTV.POWER_STATES`.

### Fixed

- Volume payload normalization (`volumeStatus` → `volume`/`muted`/`changed`) now also
  applies when the TV omits the `subscribed` flag on subscription responses, as webOS 6.0
  does. Verified on an OLED65C17LB (webOS 6.0, fw 03.53.45), which also confirmed
  `verifyCert: 'lg'`, the `getPowerState` mapping (incl. the new `screen_saver` state)
  and `wake()` (TV back ~2 s after the magic packet).

## 1.7.0 (2026-08-15)

Drop-in release for everyone on 1.6.x; the callback API is unchanged.

### Added

- `host` / `port` / `secure` options as an alternative to `url`. With only `host`
  given, `wss://<host>:3001` (required by 2023+ firmware) is tried first and
  `ws://<host>:3000` (pre-2018 TVs) second; the working port is remembered for
  reconnects. `secure`, `port` or `url` pin a single endpoint. The `url` option
  works exactly as before (#48, #49, #24).
- `rejectUnauthorized` option (default `false` — TVs use a certificate from LG's
  private PKI that no public CA can verify).
- `handshakeTimeout` option (default 10 s): aborts a connection attempt whose
  websocket handshake never completes and retries, instead of hanging forever
  when the TV's LAN port is half asleep (#50).
- `request()` and `getSocket()` return a promise when no callback is passed;
  `disconnect()` returns a promise that resolves once the socket is closed.
- `unsubscribe(id)`; `subscribe()`/`send()` return the request id.
- `connected` getter, `keyFile` and `wsconfig` properties.
- SSAP error responses (`type: 'error'`, e.g. `404 no such service or method`)
  and `returnValue: false` payloads are delivered as an `Error` (with
  `code: 'ESSAP'`, `errorCode`, `errorText`) instead of a silent empty result
  (#47, #25, #41).
- Tests against an in-process mock TV (`npm test`), GitHub Actions CI.

### Fixed

- A user-supplied `wsconfig` is merged over the defaults instead of replacing
  them, so adding `tlsOptions` no longer disables the keepalive.
- Specialized sockets (`getSocket`, pointer/button input) use the same TLS
  options as the main connection and therefore work on `wss` TVs.
- Pairing rejection on the TV (`403 cancelled`) emits `error`; `prompt` is only
  emitted for the actual pairing prompt. Keys are saved only when non-empty,
  the key directory is created synchronously before writing (#38, #21).
- Key file name derivation uses `new URL()` (IPv6 literals, URLs without a port).
- The key directory is no longer created when a custom `keyFile` is given (#42);
  its parent directory is created on first save instead.
- No crash when neither `HOME` nor `APPDATA` is set (#27).
- Requests pending when the connection drops fail immediately with
  `connection closed` instead of after the request timeout.
- Request timeout timers are cleared on response and no longer keep the process alive.
- Volume subscriptions: newer firmware answers `audio/getVolume` with
  `volumeStatus: {volume, muteStatus}`; this is normalized to `volume`/`muted`
  and `changed` is computed from the previous state, so the documented
  `res.changed.indexOf('volume')` pattern works on all firmware versions.
- A hint is appended to `ECONNREFUSED` errors on `ws://` URLs pointing to `secure: true`.

### Changed

- Requires Node.js >= 20.
- Dependencies `mkdirp` and `persist-path` removed (inlined); `websocket` bumped to ^1.0.35.
- `xo` replaced by eslint + prettier.
- Manual `test.js` moved to `examples/subscribe.js`.

## 1.6.3 (2020-09-27)

- Emit `message` for every received websocket message (debugging aid, #35).

## 1.6.2 (2020-08-23)

- Extended pairing manifest permissions.

## 1.6.1 (2020-08-23)

- Enable websocket keepalive (#31).
