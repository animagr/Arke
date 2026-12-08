# CLAUDE.md

Arke is a Windows-only file explorer written in Rust (edition 2024, toolchain pinned to 1.100.0) on GPUI, the Zed editor's UI framework, rendered with Direct3D 11. It ships as one statically linked `arke.exe` that is also its own helper processes (`--shell-host`, `--thumb-host`, `--video-host`, `--indexd`). Upstream: https://github.com/Koimsurai/Arke. Analysed at commit `767605035ce1c0321a1395c9e60c8c8aac0419cb` (tag `v0.12.1`, 2026-12-08). License: AGPL-3.0-only (`Cargo.toml:24`, `LICENSE`); the patched GPUI copies in `third_party/` stay Apache-2.0.

- **To use**: Arke, with "keep running in tray" and "fast recycle, copy" switched off. Build it from source at a pinned tag rather than downloading the unsigned exe: `cargo build --locked --release -p arke-app --bin arke` gives `target\release\arke.exe` with update checks disabled (no `ARKE_RELEASES_REPO` compiled in). Plain `cargo build` gives a debug exe: slower, and it panics on any disk call made on the UI thread. The owner built the debug exe on 2026-12-08; the bare exe keeps its state in `%APPDATA%\Arke` and `%LOCALAPPDATA%\Arke` and creates no shortcuts or registry keys by default.

## Read first

- `.codemapy/summary.md` before answering any structure question (hubs, largest files, cycles).
- `docs/architecture.md` (crate layering, what the source checks enforce) and `CONTRIBUTING.md` (ground rules, release process).
- `docs/system-changes.md` (every registry key, file and service Arke can create), `docs/integration.md` (JSON API), `docs/design.md` (theme tokens, components), `third_party/README.md` (every GPUI patch and how to re-apply them).
- Upstream closes pull requests automatically until about 1.0 (`CONTRIBUTING.md:9`); a fork cannot upstream changes.

## Build, run, test

Prerequisites: Windows 10/11, MSVC build tools, rustup (it reads `rust-toolchain.toml`: 1.100.0, target `x86_64-pc-windows-msvc`). Release builds of `third_party/gpui-pre-windows` compile HLSL with `fxc.exe` from the Windows SDK (`third_party/gpui-pre-windows/build.rs:9`, override with `GPUI_FXC_PATH`). Nothing in the manifests needs administrator rights (unverified — not run).

```bash
cargo arke                                                  # alias: run --bin arke (.cargo/config.toml)
cargo nextest run --locked --workspace --profile ci         # CI test command (ci.yml:126); needs cargo-nextest
cargo fmt --all --check                                     # ci.yml:94
cargo clippy --locked --workspace --all-targets -- -D warnings   # ci.yml:98; `cargo lint` is the alias
cargo shear ; typos ; cargo deny check                      # unused deps, spelling, licenses/advisories
cargo build --locked --release -p arke-app --bin arke       # plain release exe (perf.yml:100)
cargo xtask build stable --arch x64                         # packaged dist/arke-<ver>.exe (+ installer if Inno Setup 6.7.4+); needs cargo-about
cargo xtask gpui-patches check                              # third_party copies == pristine crate + patches
```

- A plain `cargo build` is a "dev" channel build with `ARKE_RELEASES_REPO` empty, which disables update checks (`crates/app/build.rs:234`, `crates/app/src/update.rs:1159`). `cargo xtask build` bakes in the repo named in `release.toml`.
- Debug builds use a separate single-instance pipe (`-dbg` suffix, `crates/app/src/platform/windows/pipe.rs:42`), so they coexist with an installed release copy.
- `.cargo/config.toml` sets `global-min-publish-age = "7 days"`; a cargo too old to know that key may reject or ignore it (unverified).
- Never run `arke --uninstall` against a real profile while developing; see the sandbox recipe in `CONTRIBUTING.md:63`.

## Architecture

Crates (dependencies point downward only; only `arke-app` and `arke-ui` may name GPUI):

| Crate | Owns |
| --- | --- |
| `crates/app` (`arke-app`, 240k lines) | windows, tabs, panes, settings, menus, file-op UI, updater, uninstaller, host-process entry points |
| `crates/platform` (`arke-platform`) | every OS call: `src/windows/` (fileops, recycle, menus, icons, takeover, registry, http) |
| `crates/ui` (`arke-ui`) | design system: `theme.rs`, `components/`, text input, popups |
| `crates/remote` | SFTP (russh + tokio), WebDAV, MTP phones behind the `Fs` trait |
| `crates/indexd` | optional elevated Windows service reading the NTFS MFT / USN journal |
| `crates/core` (`arke-core`) | `Fs` trait, directory service, model, sort, search, index, archives, thumbnails |
| `crates/formats`, `crates/notes` | file-format readers; changeset/changelog format |
| `third_party/` | patched `gpui-pre`, `gpui-pre-windows`, `accesskit_windows` (46 patch files) |

Navigate-to-folder path:
1. `Explorer::go_to` (`crates/app/src/explorer/navigation.rs:196`) calls `DirService::navigate` and returns; it only sets `pending`.
2. `DirService::navigate` (`crates/core/src/service.rs:243`) bumps a generation counter and spawns a fresh `list-N` thread per request, so a request stuck on a dead share never blocks the next one.
3. `Job::list_dir` (`service.rs:516`) iterates `RealFs::read_dir` (`crates/core/src/fs.rs:234`), which is `FindFirstFileExW` + `FindExInfoBasic` + `FIND_FIRST_EX_LARGE_FETCH` (`crates/core/src/winfs.rs:883`), falling back to `std::fs::read_dir`. It checks staleness every 512 entries, sends a sorted partial snapshot every 200 ms, then one complete sorted `Arc<Vec<Entry>>`.
4. The sink pushes `AppEvent::Io` into an unbounded flume channel; a foreground task awaits `recv_async` and calls `handle_event` (`crates/app/src/explorer.rs:1406-1438`).
5. Rows are drawn by GPUI `uniform_list` (`crates/app/src/explorer/view/list.rs:925`, `:946`), which renders only the visible range.

Threading: one UI thread (GPUI foreground executor); everything else is named OS threads or the GPUI background executor. `arke_core::fs::mark_ui_thread()` (`crates/app/src/lib.rs:306`) makes any `Fs` call on the UI thread panic in debug builds and in `FakeFs` tests (`fs.rs:221`); release builds do not check. Watching: one shared IOCP thread for all `ReadDirectoryChangesExW` watches plus one `watch-batch` thread that turns events into deltas (`winfs.rs:1-20`, `service/watch_hub.rs`). Process model: by default the first instance stays resident in the tray after its last window closes and later launches hand off over a named pipe (`crates/app/src/instance.rs`, setting `keep_running`).

## Conventions

- `rustfmt.toml`: max width 100, Unix newlines. Clippy pedantic with `-D warnings`; `todo!`, `dbg!`, `println!`, `mod.rs`, `#[path]` are denied (`Cargo.toml:155-166`).
- Every `unsafe` block holds one operation and a `// SAFETY:` comment (`multiple_unsafe_ops_per_block`, `undocumented_unsafe_blocks` = deny). Lint exceptions use `#[expect(..., reason = "...")]`, never `#[allow]`.
- `std::sync::{Mutex,RwLock,Condvar}` are disallowed; use `parking_lot` (`clippy.toml`).
- UI text lives only in `crates/app/locales/*.yml`, `crates/core/locales/core.yml`, `crates/remote/locales/remote.yml`; every key in every shipped language. Colours and sizes come only from `crates/ui/src/theme.rs`; controls only from `arke_ui::components`. `crates/app/src/tests/source_checks.rs` fails the build otherwise.
- OS calls go in `crates/platform`; shared app code must not name the `windows` crate. Files under `%APPDATA%\Arke` / `%LOCALAPPDATA%\Arke` are located only through `crates/platform/src/paths.rs`.
- Tests use `FakeFs` or `tempfile::tempdir()`, never real user files or the real registry.
- Conventional Commits, subject under 72 chars (`tools/check-commit-msg.sh`, `.githooks/commit-msg`). User-visible changes get a changeset: `cargo xtask change <patch|minor|major> "<text>" --zh-TW ... --zh-CN ...`.
- Code, comments and logs are English.

## Portability and privileges

- The exe runs with no installer: static CRT (`.cargo/config.toml:3`), manifest `asInvoker` (`third_party/gpui-pre/resources/windows/gpui.manifest.xml`), no WebView2/.NET/VC++ redist. Needs Direct3D 11 at feature level 10.1 or higher (`third_party/gpui-pre-windows/src/directx_devices.rs:286-299`).
- Portable mode: a file named `portable` (or `portable.txt`) or a folder `data` next to `arke.exe` puts all state in `data\` (`crates/platform/src/paths.rs:16-22`, `:66-70`). Portable mode also disables the Startup and Start-menu shortcuts, jump list, folder-handler registration and the index service (`crates/app/src/follow_settings.rs:56`, `:101`, `:317`; `platform/windows/folder_handler.rs:216`; `global_search.rs:638`).
- Without the marker: settings in `%APPDATA%\Arke`, log/index/thumbnails/updates in `%LOCALAPPDATA%\Arke`, remote downloads in `%TEMP%\Arke`. No registry writes by default.
- Registry writes exist in one file, `crates/platform/src/windows/registry.rs`, restricted to `Software\Classes`, and only for the opt-in "Open folders in Arke" setting (default off, `settings.rs:1313`).
- Admin is requested only by explicit user action: `run_elevated` with verb `runas` (`crates/platform/src/windows.rs:165`) for the index service install, the HKLM COM class (`--register-elevated`), and "Continue as administrator" on an access-denied file op (`crates/app/src/explorer/elevate.rs`).
- Installer (`installer/arke.iss`): Inno Setup, `PrivilegesRequired=lowest` with an all-users option, `MinVersion=10.0.17763`; adds shortcuts, the uninstall entry, and for all-users installs the HKLM COM class (`:139-142`).
- x64 and ARM64 are built (`release.yml:55`); other OSes only `cargo check` against stand-ins (`crates/app/src/platform/unported.rs`).

## Security notes

- Auto-update is on by default (`settings.rs:1365`): hourly check of GitHub (`lib.rs:583-597`), download, exe swap. Downloads install only with a minisign signature whose trusted comment names the asset and version (`crates/app/src/update_sig.rs:18`, `:34`). A fork must replace `KEYS` and `release.toml`, or build with an empty `ARKE_RELEASES_REPO`.
- Third-party shell extensions load only in the `--shell-host` child (`crates/app/src/shell_host.rs`); video thumbnail providers in `--thumb-host`. Opening a file still calls `ShellExecuteEx` in-process (`SECURITY.md`).
- Archive extraction: all formats pass `safe_relative_path` (`crates/core/src/archive.rs:1138`) which rejects `..`, absolute paths, drive letters and ADS names; links on the path are refused (`:1247-1275`); symlink entries skipped (`:1486`); nothing is overwritten.
- Permanent delete never follows links (`crates/platform/src/windows/purge.rs:1-16`); fast copy refuses trees containing reparse points (`fast_copy.rs`).
- `fast_recycle` (default on) writes Recycle Bin `$I`/`$R` records itself, an undocumented format (`crates/platform/src/windows/fast_recycle.rs:1-41`); CI job `live-recycle` guards it.
- Process spawns: external programs via `CreateProcess` with `raw_arg`, never through `cmd` (`crates/app/src/external.rs:26-29`, `platform/windows.rs:1774`); the one `cmd.exe` use is self-deletion on uninstall, guarded by `check_exe` rejecting `%` and `"` (`uninstall.rs:402-412`).
- IPC: per-user, per-session named pipe with `PIPE_REJECT_REMOTE_CLIENTS` (`platform/windows/pipe.rs:87`) and `WM_COPYDATA`; both accept the JSON API (`crates/app/src/api.rs`), so any same-user process can make Arke open folders or run commands.
- A low-level keyboard hook exists (`crates/platform/src/windows/e_hook.rs`), installed only with the Win+E takeover setting.
- ~1,900 `unsafe` sites, 1,427 of them in `crates/platform`. DLLs are loaded with `LOAD_LIBRARY_SEARCH_SYSTEM32` only (`crates/core/src/archive/libarchive.rs:69`, `platform/src/windows/dll.rs:45`).

## Performance notes

Must not regress:
- No file system, shell or network call on the UI thread; keep new I/O behind `Fs`/`Shell` so the debug assertion and `FakeFs` hang tests cover it.
- Generation-checked listing threads and the 200 ms streaming snapshots (`service.rs:198`, `:559`, `:572`).
- Collation keys built once per name, in parallel above 4,096 entries (`crates/core/src/collate.rs`); re-sorts above 1,000 rows run on the background executor (`explorer/sort_filter.rs:24`, `:74`).
- `Loader` drops requests for rows that scrolled away (`crates/core/src/loader.rs`); thumbnails are decoded off-thread and cached compressed in segment files (`crates/core/src/thumb_cache.rs`).
- Patched idle vsync so an idle window does not wake the UI thread (`third_party/README.md`, "Idle vsync").

Known lag risks:
- `DirModel::apply_delta` runs on the UI thread with linear `position` scans and an `Arc::make_mut` that copies the whole entry vector when another holder exists; bounded by `MAX_INLINE_DELTA_COST` (`crates/core/src/model.rs:65`, `:111-139`).
- Each partial snapshot clones and re-sorts all entries so far (`service.rs:576-578`), on the listing thread.
- Drag-out runs `SHDoDragDrop`'s modal loop on the UI thread (`crates/platform/src/windows/fileops/drag.rs:214`).
- Startup spawns a `--shell-host` child that loads shell extensions (`lib.rs:623`), plus the tray and resident pipe.
- Whole-PC search is off by default (`settings.rs:1264`); without the admin service it is a low-priority directory walk plus recursive watches, not the MFT read the README benchmarks.

## Fork notes

- Directory listing: `crates/core/src/winfs.rs` (`read_dir`), `crates/core/src/service.rs`, `crates/core/src/entry.rs`.
- File operations: `crates/app/src/explorer/ops.rs` -> `Shell` trait in `crates/app/src/shell.rs` -> `crates/app/src/platform/windows.rs` -> `crates/platform/src/windows/fileops/`, `fast_copy.rs`, `fast_move.rs`, `fast_recycle.rs`, `purge.rs`.
- Layout: `crates/app/src/workspace/` (tabs, panes, sidebar, `render.rs`), `crates/app/src/explorer/view/`. Theme: `crates/ui/src/theme.rs`.
- Keybindings: defaults are bound where actions are declared and listed in `crates/app/src/commands.rs` (`default_keys`, `:83`); user overrides are `Settings::shortcuts`.
- Settings: `crates/app/src/settings.rs` (`Default` at `:1244`), UI in `crates/app/src/workspace/settings_panel/`.
- Traps: editing `third_party/` without `cargo xtask gpui-patches export` fails `check`; GPUI is pinned to `=0.3.14` and its API changes between snapshots; `crates/app/src/tests/source_checks.rs` also lists shared statics, test hooks and window refreshes, so adding one requires updating a list there; new UI strings must be added to all ten locales; AGPL obligations apply to any distributed fork.
