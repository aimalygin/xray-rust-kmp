# API reference (0.13.0)

The API is open for discussion and may change in a later release.

- `XrayRuntime.info()` reads `xray_ffi_version_major/minor` and the capability mask of the loaded
  native library. `XrayRuntime.checkCompatibility()` / `requireCompatible()` fail with a reason when
  the runtime is older than the ABI the binding is built against (1.20, xray-rust-mobile 0.13.0) or
  lacks a required capability.
- ABI 1.19 appends five fields to `XrayTunStats` without adding a capability bit. They count
  loop turns, stack polls, file descriptor reads, reads that would block and file descriptor
  writes. The Swift and Kotlin SDKs expose these counters. The shared KMP API can check the
  `TunStats` capability but does not read the counters.
- ABI 1.20 adds `xray_core_network_changed` and the capability bit `NetworkChange` (32). The
  SDK's Apple provider calls it by itself when the network changes. On Android the service does so
  only after an opt-in that this library does not make (see [android.md](android.md)).
- `XrayProfiles().import(text): Result<XrayProfile>` detects the protocol and routes it explicitly:
  every format `xray_profile_import_json` supports (http, socks,
  trojan, shadowsocks2022, vmess, hysteria2, wireguard) goes through the core; VLESS goes through a
  platform importer (see below). Errors are `XrayImportException` with a reason and no input text.
  `XrayProtocol.Shadowsocks` covers both families of `ss://` links (Shadowsocks 2022 and AEAD-2017):
  the core imports them with one format.
- `XrayTunnel(engine, scope, policy)`: `state: StateFlow<TunnelState>` (`Idle`, `Connecting`,
  `Connected`, `Failed`, `Stopping`), `start(profile)`, `stop()`, `onNetworkChanged()`.
- `TunnelPolicy`: retries, backoff, restart and fallback are app policy. Defaults are conservative:
  3 start attempts with 1 s → 30 s backoff, no restart on network change, no fallback.
  A start attempt that stays silent for `startTimeout` (60 s) counts as failed, so the tunnel
  never hangs in `Connecting`.
  `fallbackWithoutRouting` (drop the `routing` section after all attempts fail) changes where
  traffic goes, so it is only an explicit opt-in.
- Network changes: the engine says which protocols its platform wrapper rebinds without restarting
  the core (`XrayTunnelEngine.rebindsOnNetworkChange`); the controller never restarts those.
  Restarting drops every flow, so any other protocol restarts only with
  `restartOnNetworkChange = true`. Today that is Hysteria2 and WireGuard on iOS and nothing on
  Android (see the known gap in [android.md](android.md)).
- Engine events carry the generation of the start they belong to, so a late `Stopped` or `Failed`
  of a replaced session cannot end the new one.
- `TunnelFailure(kind, message, code)`: the message holds the error type (Android) or the `NSError`
  domain and code (iOS), never core or config text; `code` is the native status when there is one.
  The kind decides what happens next: `StartFailed`, `StartTimeout` and `Fatal` follow the retry
  policy; `ConfigRejected` (the core refused the config) skips the retries of that same config and
  goes straight to the fallback or to `Failed`; `PermissionRequired` (no VPN consent on Android)
  ends the start at once.
- Runtime worker threads (ABI 1.18): the library does not choose how many threads the core's
  runtime uses. The app sets it where its platform creates the core, by overriding
  `runtimeWorkerThreads()` in its `XrayKmpVpnService` subclass on Android or in its
  `PacketTunnelProvider` on iOS (1 to 64; `null`/`nil` keeps the core's default). Both overrides
  come with xray-rust-mobile 0.11.0
  ([xray-rust#384](https://github.com/aimalygin/xray-rust/pull/384)). `XrayRuntime.info().supports(XrayCapability.RuntimeWorkerThreads)` tells whether the
  linked core has the setting.
- A tunnel the library did not start (already up when the app launched, or switched on in the
  system settings) is reported by the engine as `Started(XrayEngineEvent.EXTERNAL_SESSION)`. The
  controller adopts it: the state becomes `Connected(protocol = null)` and `stop()` works. It has
  no profile, so it is never restarted or retried. Today only the iOS engine reports such sessions;
  on Android the service lives in the app process and cannot outlive it.

## VLESS

In 0.10.0 of this library VLESS links go through the platform importers: `XrayVlessUrlImporter`
from the AAR on Android, and on iOS the Swift `XrayVlessURLImporter`, handed to
`XrayProfiles(vlessImporter = …)` as an `XrayLinkImporter`.

xray-rust-mobile 0.10.0 (ABI 1.17) also imports VLESS through the core: `xray_profile_import_json`
accepts `"format":"vless"` ([xray-rust#213](https://github.com/aimalygin/xray-rust/pull/213)) under
the `VLESS_PROFILE_IMPORT` capability. This library does not use that path yet. Switching
`XrayProtocol.Vless` to it would change which parser reads a link (the SDK documents that the core
importer and the platform parsers can disagree on the same link) and leave `vlessImporter`,
`XrayLinkImporter` and `XrayImportException.Reason.NoPlatformImporter` without a job, so it is left
for a later release together with a decision on that API. `XrayCapability` lists every bit up to
ABI 1.20, including `TUN_MTU` (1.16), `VLESS_PROFILE_IMPORT` (1.17), `RUNTIME_WORKER_THREADS`
(1.18) and `NETWORK_CHANGE` (1.20).
