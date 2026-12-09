# remdesk — Implementation Plan (Phase 1 output)

Status: Phase 1 complete (analysis only, no code modified). Date: 2026-12-09.
Scope: personal portable Windows x64 remote desktop built on upstream RustDesk, for owned or explicitly authorized devices only.

---

## 1. Upstream pin

| Item | Value |
|---|---|
| Repository | https://github.com/rustdesk/rustdesk |
| **Pinned tag** | **`1.5.4`** — latest stable release (published 2026-12-05) |
| Commit | `244a2dc3e66453747902824b618f5a73dfd17d80` |
| Submodule `libs/hbb_common` | `4aa4ed26519b15ede45ca3fa5b955c687b4cd3ae` (2026-11-27) |
| Newer tag | `1.5.5` (2026-12-08) is marked **Pre-release** on GitHub — not pinned |
| License | AGPL-3.0 (`LICENCE`) |

**Watch item:** 1.5.5 includes "authentication for the portable service IPC server on Windows". This build disables the portable (elevated) service entirely (see §5), so the fix does not block us, but we rebase onto 1.5.5 once it is promoted to stable, before Phase 4 packaging. Diff 1.5.4→1.5.5: 61 files, +1228/−394.

Verified locally: `git ls-remote` shows tag `1.5.4` → `244a2dc…`; `Cargo.toml` version = `1.5.4`.

---

## 2. Architecture (as found in the repo)

```
rustdesk.exe (Flutter runner)  ──FFI (flutter_rust_bridge 1.80)──>  librustdesk.dll (Rust)
                                                                       │
   ┌───────────────────────────────────────────────────────────────────┤
   │ src/client.rs, src/client/*      controller side: decode, render, input send
   │ src/server/*                     host side: video_service, input_service,
   │                                   clipboard_service, audio, connection.rs (auth, permissions)
   │ src/rendezvous_mediator.rs       ID registration + NAT hole punch via hbbs
   │ src/ipc.rs                       named-pipe IPC between main / server / --cm processes
   │ src/ui_cm_interface.rs           Connection Manager (the visible "someone is connected" window)
   │ src/platform/windows.rs (+.cc)   install/uninstall, elevation, UAC, sessions, registry
   │ src/privacy_mode/*               screen blanking on host (magnifier / virtual display)
   │ src/server/portable_service.rs   elevated helper for the portable exe (UAC → SYSTEM)
   └── libs/
        hbb_common  (submodule) config, rendezvous protobuf, sockets, crypto (sodiumoxide), passwords
        base        option keys (libs/base/src/config/keys.rs), message proto, file transfer (fs.rs)
        scrap       screen capture (DXGI Desktop Duplication / GDI on Windows) + codecs (VP8/VP9/AV1, hwcodec, vram)
        enigo       input injection (SendInput)
        clipboard   clipboard incl. file clipboard
        portable    the self-extracting packer that produces the portable exe (see §4)
        virtual_display, remote_printer   Windows drivers integration (not needed)
flutter/lib/desktop/pages/   desktop_home_page, connection_page, remote_page, server_page (CM),
                             desktop_setting_page, file_manager_page, install_page, terminal_*, port_forward_*
```

**Process model on Windows (portable, non-installed):** one exe, several roles selected by args: main UI, `--server` (host service in user context), `--cm` (Connection Manager window shown while a peer is connected). All run as the logged-in user unless elevation is requested.

**Network:** client registers with a rendezvous server (hbbs, TCP/UDP 21116, WS 21118) and falls back to relay (hbbr, 21117 / WS 21119). Defaults: `rs-ny.rustdesk.com` with public key baked into `hbb_common/src/config.rs` (`RENDEZVOUS_SERVERS`, `RS_PUB_KEY`). Direct P2P via UDP hole punch / KCP; optional WebRTC transport (`hbb_common` feature `webrtc`). End-to-end encryption: NaCl (sodiumoxide) key exchange per session, peer identity via Ed25519 keys.

**Dependencies:** 1,026 crates in `Cargo.lock` (61 from git, mostly `rustdesk-org` forks). Native via vcpkg (`vcpkg.json`): libvpx, libyuv, opus, aom, libjpeg-turbo, mfx-dispatch. Flutter app (`flutter/pubspec.yaml`, lockfile-enforced).

---

## 3. Windows-specific components and what we do with each

| Component | Location | Needed? | Plan |
|---|---|---|---|
| DXGI/GDI capture | `libs/scrap` | Yes | Keep |
| HW codec (`hwcodec`, `vram`) | `libs/scrap` features | Yes (perf) | Keep `hwcodec`; evaluate `vram` in Phase 2 baseline |
| SendInput injection | `libs/enigo`, `src/server/input_service.rs` | Yes | Keep |
| Connection Manager window | `--cm`, `server_page.dart` | Yes (session indicator, approve/reject, disconnect, per-session permissions) | Keep |
| Install / service / firewall | `platform/windows.rs` `install_me` (`sc create`, `netsh advfirewall`, registry) | **No** (out of scope) | Hide all install UI; guard entry points (§5) |
| Portable elevation service | `portable_service.rs`, `elevate()`, `run_as_system()` via `impersonate_system` | **No** | Disable (§5) |
| Privacy mode | `src/privacy_mode/*` | **No** | Disable |
| `RuntimeBroker_rustdesk.exe` | `libs/portable/src/main.rs` copies `C:\Windows\System32\RuntimeBroker.exe` into the extraction dir under a new name (used by the magnifier privacy mode) | **No** | **Remove the copy**: a renamed copy of a system binary is the kind of identity-masking artifact EDR products flag, and spec §7 forbids it |
| Virtual display driver (usbmmidd_v2), printer driver | CI downloads, `libs/virtual_display`, `libs/remote_printer` | No (need admin) | Exclude from package |
| `RustDeskTempTopMostWindow` DLL | third-party workflow | No (privacy mode) | Exclude |
| Sciter legacy UI | `src/ui/`, `sciter.dll` (proprietary binary) | No | Use Flutter build only |
| Auto-update | `check_software_update`, `src/updater*` | No | Disable (`enable-check-update=N`, `allow-auto-update=N`) |
| Terminal, TCP tunnel, camera, remote restart, recording, WoL | various | No | Off by default, hidden in UI |

---

## 4. Portable packaging — how it actually works

Built by `build.py --flutter` → `build_flutter_windows()`:
1. `cargo build --features <f> --lib --release` → `librustdesk.dll`
2. `flutter build windows --release` → folder `flutter/build/windows/x64/runner/Release/` (rustdesk.exe + DLLs + `data/`)
3. `libs/portable/generate.py` brotli-compresses the whole folder into `data.bin` + `app_metadata.toml` (build timestamp), then `cargo build` of `rustdesk-portable-packer` embeds it → `rustdesk-<ver>-install.exe` (despite the name, it is the portable exe).

At runtime (`libs/portable/src/main.rs`):
- **Extracts** the full app to **`%LOCALAPPDATA%\rustdesk\`** (`dirs::data_local_dir()` + exe stem). Re-extracts only when the embedded timestamp differs from `meta.toml`. Shows a small "unpacking" window the first time.
- Copies `RuntimeBroker.exe` (see §3; we remove this).
- Launches the extracted `rustdesk.exe` with `RUSTDESK_APPNAME` env.
- Special filenames change behavior: name ending `install.exe` with no args → **runs `--install`**; `-qs-`/`_qs.exe` → quick-support mode. **We rename the output** (e.g. `remdesk-<ver>-portable-x64.exe`) and remove the `install.exe` trigger.

**What the app itself writes (non-installed, user context):**
- Config: `%APPDATA%\RustDesk\config\` (`RustDesk.toml`, `RustDesk2.toml`, `RustDesk_local.toml`, `peers\*.toml`) — ID keypair, options, recent peers. App name drives the folder; our build sets its own name so it never shares RustDesk's config.
- Logs: `%APPDATA%\RustDesk\log\`.
- No service, no Run key, no firewall rule unless install/elevation paths run. **Windows Firewall will prompt** on first listen (user may cancel; outbound rendezvous/relay still works).

Phase 4 verifies all of the above with a before/after snapshot (Sysinternals Autoruns + `reg export` + file tree diff) on a clean VM.

**Extracted runtime dependencies to document:** Flutter engine (`flutter_windows.dll`, custom RustDesk engine build pinned by SHA-256 in CI), `librustdesk.dll`, `dylib_virtual_display.dll` (we drop), plugin DLLs, `data/` (Flutter assets, ICU). MSVC runtime is statically linked per upstream config (verify in Phase 2).

---

## 5. Customization plan (minimal-diff strategy)

Principle: every change lives in a small number of clearly marked places, so rebasing onto new upstream tags is mechanical. All diffs recorded in `UPSTREAM_CHANGES.md`.

**5.1 Defaults (one new module, no option-key changes).** RustDesk's `custom.txt` mechanism is signed with RustDesk's private key (`src/common.rs::read_custom_client`), so we cannot use it. Instead add `src/remdesk_defaults.rs`, called once at startup, filling the existing `DEFAULT_SETTINGS` / `OVERWRITE_SETTINGS` / `HARD_SETTINGS` maps in `hbb_common::config`:

| Option | Value | Why |
|---|---|---|
| `verification-method` | `use-temporary-password` | Temp password only (spec §7) |
| `approve-mode` | `both` (upstream default: correct temp password **or** a click on Accept in the CM) | Upstream has no "password AND click" mode; adding one is a ~10-line change in `src/server/connection.rs` login path, decided in Q3 |
| `temporary-password-length` | `8` | Stronger than the 6 default |
| `enable-file-transfer` | `N` (default) | Off until granted per session in CM |
| `enable-clipboard` | `N` (default) | Same |
| `enable-audio`, `enable-tunnel`, `enable-terminal`, `enable-remote-restart`, `enable-record-session`, `allow-remote-config-modification` | `N` (overwrite) | Not needed |
| `enable-lan-discovery` | `N` | Reduce exposure |
| `direct-server` | `N` | No inbound listener on 21118 |
| `enable-check-update`, `allow-auto-update` | `N` (overwrite) | No phoning home, no self-update |
| `allow-hide-cm` | `N` (overwrite) | Session indicator can never be hidden (upstream already only allows hiding with password-only + permanent password, which we disable) |
| app name | `remdesk` | Separate config dir, honest identity |

**5.2 Guard dangerous code paths (compile-time, not just hidden UI).**
- `--install`, `--elevate`, `--run-as-system`, `--portable-service`, `--service` arg handlers in `src/core_main.rs`: reject with a log line behind a `remdesk` cargo feature.
- Controller-side "Request elevation" menu: hidden; host-side handler refuses.
- Privacy mode: not compiled into supported impl list.
- Remove `copy_runtime_broker` and the `install.exe` / `-qs-` filename triggers in `libs/portable`.

**5.3 UI (Flutter, `flutter/lib/desktop/`).** Keep existing pages; hide, don't rewrite:
- Home: ID, temp password, copy, regenerate (exist). Remove install banner, "elevate" banner, account/login, address book, tabs we don't need.
- Remote connection: ID field + Connect + Recent (exist).
- Remote session toolbar: fullscreen, quality, monitor, clipboard/file toggles, disconnect (exist). Hide terminal, tunnel, camera, recording, privacy mode, elevation.
- Settings: keep General (quality), Security, Network (ID/relay server, key), About. Add a **License** panel showing AGPL-3.0 text, upstream credit, and the exact source commit URL.
- Branding: own name/icon; keep "Based on RustDesk" and copyright notices (see §6).

**5.4 Audit trail.** Upstream logs connection events to the log file; the CM shows them live. Add a small append-only `connections.log` (timestamp, peer ID, auth method, accept/reject, permissions granted, end reason) written from the existing hooks in `src/server/connection.rs`. No passwords logged.

**Requirement coverage:** every P0 item and every P1 item except the audit log already exists upstream (approval, temp password, CM indicator, disconnect from both sides, quality, fullscreen, multi-monitor, clipboard/file permission toggles, recent peers, trusted devices, auto-reconnect, FPS/latency overlay). Work is defaults + removal + verification, not new features.

---

## 6. AGPL-3.0 obligations

| Obligation | How we satisfy it |
|---|---|
| Keep license and notices (§4–5) | Keep `LICENCE`, all file headers, `Cargo.toml` authors; About/License page credits RustDesk / Purslane Tech Pte. Ltd. |
| Mark modifications with date (§5a) | `UPSTREAM_CHANGES.md` + `CHANGELOG.md`, "modified by" note in About |
| License whole work under AGPL (§5c) | Fork stays AGPL-3.0; no proprietary additions |
| Provide Corresponding Source when conveying (§6) | If the exe is ever given to anyone (including installing it on a second person's PC), publish the exact source commit + build scripts alongside it |
| Network interaction (§13) | Remote peers interact with the modified program over a network → offer source to them: About page links to the source at the exact commit. Simplest compliant route is a **public** fork repo. A private repo is fine only while every user is you |
| Trademark | AGPL grants no trademark rights. Don't ship as "RustDesk"; use own name and icon, state "based on RustDesk" |
| Third-party binaries | Exclude Sciter (proprietary) and the drivers; SBOM covers the rest |

Not legal advice; good-faith engineering reading of the license text.

---

## 7. Build environment

**Recommended: build in GitHub Actions on the fork** (`windows-2022` runner), reusing upstream's `flutter-build.yml` job `build-for-windows-flutter` trimmed to x64. It already pins every tool and verifies downloads by SHA-256, which makes builds reproducible and avoids a 30+ GB local toolchain. Upstream also already has a `generate-sbom` job (Syft → CycloneDX) we reuse for Phase 6.

Pinned toolchain (from `.github/workflows/flutter-build.yml` @1.5.4):

| Tool | Version |
|---|---|
| Rust (Windows job) | 1.75 |
| Flutter | 3.24.5 + RustDesk custom engine `windows-x64-release.zip` (SHA-256 `ec8cabf3…036e`) |
| flutter_rust_bridge_codegen | 1.80.1 |
| LLVM | 15.0.6 |
| vcpkg | commit `9e593bb18ea69cc5095e012465dcd675a822ed0d` |
| Windows SDK / MSVC | VS 2022 (runner image `windows-2022`) |
| Python | 3.x (`build.py`, `generate.py` with `brotli`) |

Local Windows build stays possible (documented in `BUILD.md`) but is not on the critical path.

**What needs your Windows devices:** not the build. Phase 2 and 5 need **two Windows 10/11 x64 machines you own or are authorized to use**, ideally one clean VM (Hyper-V / VirtualBox snapshot) for the "no install, no traces" checks. I can drive tests on one of them through Remote Control; the second machine needs you to accept the connection prompt by hand, which is itself one of the test cases.

---

## 8. Phase plan and exit criteria

| Phase | Work | Where | Exit criteria |
|---|---|---|---|
| 2 Baseline | Fork, trim CI to Win x64, build unmodified 1.5.4, launch, connect A↔B, measure FPS / latency / CPU idle & active / RAM at 1080p | GitHub Actions + 2 Windows PCs | Unmodified build connects; `BUILD.md` + baseline numbers recorded |
| 3 Customize | §5.1–5.4 behind feature `remdesk`; UI trimming; branding; License page | Fork branch, PR per change group | Builds green; upstream diff listed in `UPSTREAM_CHANGES.md` |
| 4 Portable | Packer changes (§4), rename output, SHA-256, clean-VM before/after snapshot (files, registry, services, Run keys, scheduled tasks, firewall rules) | CI + clean VM | No service/startup/registry persistence; extracted files documented |
| 5 Testing | 11 scenarios from spec §8 Phase 5 | 2 Windows PCs | `TEST_REPORT.md` with pass/fail + evidence (screenshots, logs) |
| 6 Security review | SBOM (Syft), `cargo audit` + `cargo deny`, network destinations list, permissions list, modification report | CI | `SECURITY.md`, `sbom.cdx.json`, audit output |

Deliverables per spec §10 are produced across phases: README, ARCHITECTURE (from §2–3 here), BUILD, SECURITY, CHANGELOG, TEST_REPORT, SBOM, CI scripts, checksums, upstream modification report.

---

## 9. Known limitations (expected, will be measured)

- **Without admin, the host cannot control elevated windows or UAC prompts** (Windows UIPI). Upstream works around this with the elevation service; we disable it by design. Remote user sees a black/frozen area on the secure desktop until the local user handles it.
- Lock screen / Ctrl+Alt+Del cannot be controlled in non-installed, non-elevated mode.
- First launch triggers a Windows Firewall prompt; declining still allows relayed and outbound P2P connections.
- Unsigned exe → SmartScreen warning. Code signing is out of scope unless you have a certificate.
- Endpoint security may flag any remote-access tool. Per spec, testing stops on that endpoint and it is documented.

---

## 10. Open questions for you

1. **Q1 Fork location:** where should the fork live? (Asked separately; nothing is pushed until you answer.)
2. **Q2 Server:** use RustDesk's public rendezvous/relay servers (free, shared, rate-limited, third-party traffic path) or self-host `rustdesk-server` (hbbs/hbbr) on a VPS/home box? Self-hosting fits "comply with environment network policy" better and the client just needs host + public key in Settings → Network. The plan works with either.
3. **Q3 Approval mode:** keep upstream `both` (temp password **or** click-to-accept, no code change), or add a strict mode that needs **both** the temp password **and** a click on Accept? Strict mode needs someone at the host for every session, which matches "no unattended access", and costs one small patch in `connection.rs`. Note upstream also lets a recently authorized peer reconnect without re-auth (`is_recent_session`), which is how P1 "reconnect with authorization preserved" is met.
4. **Q4 Name:** is `remdesk` the product name for the exe, window title and config folder?
