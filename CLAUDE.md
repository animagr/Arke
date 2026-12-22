# CLAUDE.md

Arke is a file explorer written in Rust (edition 2024, toolchain pinned to 1.100.0) on GPUI, the Zed editor's UI framework. Windows is the main target (rendered with Direct3D 11); a Linux port (X11/Wayland) ships as a preview. On Windows it is one statically linked `arke.exe` that is also its own helper processes (`--shell-host`, `--thumb-host`, `--video-host`, `--phone-host`, `--indexd`). Upstream: https://github.com/Koimsurai/Arke. This fork: https://github.com/animagr/Arke, upstream plus this file, no source changes. Analysed at commit `a272bf9becaae11a505f73b8811899d1f848b0ef` (tag `v0.14.2`, 2026-12-22). License: AGPL-3.0-only (`Cargo.toml:29`, `LICENSE`); the patched GPUI copies in `third_party/` stay Apache-2.0.

## Owner's build and settings

**This is the build to use.** Do not suggest the unsigned download, the installer or `cargo xtask build` for the owner's own copy.

```powershell
# from the repo root, with Arke closed (Windows can't replace a running exe)
cargo build --locked --release -p arke-app --bin arke    # -> target\release\arke.exe
```

| What | Value |
| --- | --- |
| Source | upstream release tag merged into `main` (now `v0.14.2`), never upstream's moving `main` |
| Toolchain | `1.100.0-x86_64-pc-windows-msvc`, chosen by `rust-toolchain.toml` |
| Profile | `release`: fat LTO, `codegen-units = 1`, `opt-level = 3`, debug info stripped. Slow and memory-hungry (one `rustc` was seen above 3.5 GB) |
| CRT | static, from `.cargo/config.toml` |
| HLSL compiler | `fxc.exe` from Windows SDK 10.0.26100.0, found without `GPUI_FXC_PATH` |
| Environment | no `ARKE_*`, `RUSTFLAGS`, `RUSTC_WRAPPER` or `CARGO_TARGET_DIR` set. Keep it so: see the next point |
| Channel | `dev`, the default when `ARKE_CHANNEL` is unset (`crates/app/build.rs:303`) |

- **Update checks are compiled out** because `ARKE_RELEASES_REPO` is empty (`crates/app/build.rs:305`, `crates/app/src/update.rs:278`). `"update_auto": true` in the settings file has no effect in this build. Updates come only from merging a new tag. "Report a problem" also has no GitHub button, only Copy (`crates/app/src/workspace/report_page.rs:785`).
- For a quick test build only: `--profile release-fast` (no LTO, incremental, output in `target\release-fast\`). A plain `cargo build` is a debug exe: slower, and it panics on any disk call made on the UI thread.

Runtime settings the owner has changed from the defaults (`%APPDATA%\Arke\settings.json`):

| Key | Owner | Default | Meaning |
| --- | --- | --- | --- |
| `keep_running` | `false` | `true` | no tray process; Arke quits with its last window |
| `fast_recycle` | `false` | `true` | deletes go through Windows' own engine |
| `fast_copy` | `false` | `true` | copies go through Windows' own engine |
| `network_thumbnails` | `false` | `true` | see the trap below |

Left off, as by default: `global_search`, `open_folders_in_arke`, `win_e_opens_arke`, `autostart`. So there is no search service, folder registration, keyboard hook or startup shortcut. Don't turn any of these on without being asked.

- Trap: the first start of 0.14 or later migrates the settings to version 4 and switches `network_thumbnails` on once (`migrate_to_4`, `crates/app/src/settings.rs:2535`). Turn it off again in Settings › Browsing; it then stays off.
- The copy isn't portable: state is in `%APPDATA%\Arke` and `%LOCALAPPDATA%\Arke`.
- Kept from before the 0.14.2 update: `target\arke-0.12.1.exe` (`cargo clean` deletes it) and `%APPDATA%\Arke-backup-0.12.1`.

### Updating to a new release

```powershell
Copy-Item "$env:APPDATA\Arke" "$env:APPDATA\Arke-backup-<old version>" -Recurse
Copy-Item target\release\arke.exe target\arke-<old version>.exe
git fetch upstream --tags
git merge v<new version>
cargo build --locked --release -p arke-app --bin arke
```

Then recheck this file: line numbers, the settings table and any new settings migration.

## Read first

- `.codemapy/summary.md` before answering any structure question (hubs, largest files, cycles). Check that its git commit matches the checkout; it is untracked and must be regenerated after a merge.
- `docs/architecture.md` (crate layering, what a path can be, what the source checks enforce) and `CONTRIBUTING.md` (ground rules, release process).
- `docs/system-changes.md` (every registry key, file and service Arke can create, and its network access), `docs/integration.md` (JSON API), `docs/design.md` (theme tokens, components), `docs/search.md` and `docs/change-journal.md` (whole-PC index), `third_party/README.md` (every patch and how to re-apply them).
- Upstream closes pull requests automatically until about 1.0 (`CONTRIBUTING.md:16`); a fork cannot upstream changes.

## Build, run, test

Prerequisites: Windows 10 1809 or later, MSVC build tools, the Windows SDK, rustup (it reads `rust-toolchain.toml`). Release builds of `third_party/gpui-pre-windows` compile HLSL with `fxc.exe` (`third_party/gpui-pre-windows/build.rs:105`, override with `GPUI_FXC_PATH`). The owner's build command is above.

```bash
cargo arke                                                  # alias: run --bin arke (.cargo/config.toml)
cargo nextest run --locked --workspace --profile ci         # CI test command (ci.yml:127); needs cargo-nextest
cargo fmt --all --check                                     # ci.yml:95
cargo clippy --locked --workspace --all-targets -- -D warnings   # ci.yml:99; `cargo lint` is the alias
cargo shear ; typos ; cargo deny check                      # unused deps, spelling, licenses/advisories
cargo xtask build stable --arch x64                         # upstream's packaged build (+ installer with Inno Setup); turns update checks on
cargo xtask gpui-patches check                              # third_party copies == pristine crate + patches
cargo xtask i18n check                                      # locale files against the language list
```

- `cargo-nextest`, `cargo-deny` and the other extra cargo tools are separate installs; `cargo-deny` and `cargo-audit` were not on the owner's PATH on 2026-12-22.
- `cargo xtask build` bakes in the repo named in `release.toml`, which is still upstream's.
- Debug builds use a separate single-instance pipe (`-dbg` suffix, `crates/app/src/platform/windows/pipe.rs:48`), so they coexist with a running release copy.
- `.cargo/config.toml` sets `global-min-publish-age = "7 days"`: resolving skips crate versions younger than a week. `--locked` builds are unaffected.
- Never run `arke --uninstall` against a real profile while developing; see the sandbox recipe in `CONTRIBUTING.md:86`.

## Architecture

Crates (dependencies point downward only; only `arke-app` and `arke-ui` may name GPUI):

| Crate | Owns |
| --- | --- |
| `crates/app` (`arke-app`, 335k lines with tests) | windows, tabs, panes, settings, menus, file-op UI, updater, uninstaller, host-process entry points |
| `crates/platform` (`arke-platform`) | every OS call: `src/windows/` (fileops, recycle, menus, icons, takeover, registry, http), `src/linux/` |
| `crates/ui` (`arke-ui`) | design system: `theme.rs`, `components/`, text input, popups |
| `crates/remote` | SFTP (russh + tokio), WebDAV, FTP, MTP phones behind the `Fs` trait; `routing.rs` picks disk, server or archive |
| `crates/indexd` | optional elevated search service (Windows: NTFS MFT / USN journal; Linux: fanotify) |
| `crates/video`, `crates/video-host` | video host protocol; the separate GStreamer host, Linux only (a stub on Windows) |
| `crates/core` (`arke-core`) | `Fs` trait, directory service, model, sort, search, index, archives and archives as folders, thumbnails |
| `crates/formats`, `crates/notes`, `crates/lang` | file-format readers; changeset/changelog format; the one list of languages |
| `third_party/` | patched `gpui-pre`, `gpui-pre-windows`, `gpui-pre-linux`, `gpui-pre-wgpu`, `accesskit_windows`, `nucleo-matcher`, `xim-ctext` |

**A `PathBuf` is not always a disk path.** It can be a server address (`sftp://...`) or a place in an archive (`archive://C:/docs/pack.zip!/photos`). Ask `arke_core::site` (`off_disk`, `site_of`) before reading a path directly, taking it apart or handing it to Windows (`docs/architecture.md`, "Where a path is").

Navigate-to-folder path:
1. `Explorer::go_to` (`crates/app/src/explorer/navigation.rs:271`) asks the directory service for the folder.
2. `DirService::navigate` (`crates/core/src/service.rs:285`) does no I/O: it bumps a generation counter and spawns a fresh `list-N` thread per request, so a request stuck on a dead share never blocks the next one. It returns early when a listing started ahead of the window already covers the request.
3. `Job::list_dir` (`service.rs:616`) reads through `RealFs::read_dir` (`crates/core/src/fs.rs:459`) and `winfs::read_dir` (`crates/core/src/winfs.rs:892`). Local drives are read through a folder handle (`crates/core/src/winfs/by_handle.rs`), file servers and fallbacks with `FindFirstFileExW`, very long paths with std. `ARKE_OLD_LISTING=1` turns the handle route off. Staleness is checked every 512 entries; partial snapshots go out every 200 ms, then the complete list.
4. The sink sends `AppEvent::Io` (`crates/app/src/explorer.rs:1685`); a foreground task awaits `recv_async` (`:1709`) and calls `handle_event` (`crates/app/src/explorer/events.rs:24`).
5. Rows are drawn by GPUI `uniform_list` (`crates/app/src/explorer/view/list.rs:1117`), which renders only the visible range.

Threading: one UI thread (GPUI foreground executor); everything else is named OS threads or the GPUI background executor. `arke_core::fs::mark_ui_thread()` (`crates/app/src/lib.rs:381`) makes any `Fs` call on the UI thread panic in debug builds and in `FakeFs` tests (`fs.rs:400`); release builds do not check. Watching: `dir-watch` serves local folders and `dir-watch-net` file servers (`winfs.rs:330`), plus one `watch-batch` thread that turns events into deltas (`crates/core/src/service/watch_hub.rs:61`). Process model: by default the first instance stays resident in the tray after its last window closes and later launches hand off over a named pipe (`crates/app/src/instance.rs`, setting `keep_running`; off for the owner).

## Conventions

- `rustfmt.toml`: max width 100, Unix newlines. Clippy pedantic with `-D warnings`; `todo!`, `dbg!`, `println!` and `mod.rs` are denied (`Cargo.toml:184-194`), `#[path]` by a source check.
- Every `unsafe` block holds one operation and a `// SAFETY:` comment (`multiple_unsafe_ops_per_block`, `undocumented_unsafe_blocks` = deny). Lint exceptions use `#[expect(..., reason = "...")]`, never `#[allow]`.
- `std::sync::{Mutex,RwLock,Condvar}` are disallowed; use `parking_lot`. So are `image::load_from_memory*`; use `arke_core::thumbs` (`clippy.toml`).
- UI text lives only in `crates/app/locales/*.yml`, `crates/core/locales/core.yml`, `crates/remote/locales/remote.yml`; every key in all 15 languages of `crates/lang/src/lib.rs`. Colours and sizes come only from `crates/ui/src/theme.rs`; controls only from `arke_ui::components`. `crates/app/src/tests/source_checks.rs` fails the tests otherwise.
- OS calls go in `crates/platform`; shared app code must not name the `windows` crate. Files under `%APPDATA%\Arke` / `%LOCALAPPDATA%\Arke` are located only through `crates/platform/src/paths.rs`.
- Tests use `FakeFs` or `tempfile::tempdir()`, never real user files or the real registry.
- Conventional Commits, subject under 72 chars (`tools/check-commit-msg.sh`, `.githooks/commit-msg`). User-visible changes get a changeset: `cargo xtask change <patch|minor|major> "<text>" --zh-TW ... --zh-CN ...`.
- Code, comments and logs are English.

## Portability and privileges

- The exe runs with no installer: static CRT (`.cargo/config.toml:4`), manifest `asInvoker` (`third_party/gpui-pre/resources/windows/gpui.manifest.xml`), no WebView2/.NET/VC++ redist. Needs Direct3D 11 at feature level 10.1 or higher (`third_party/gpui-pre-windows/src/directx_devices.rs`).
- Portable mode: a file named `portable` (or `portable.txt`) or a folder `data` next to `arke.exe` puts all state in `data\` (`crates/platform/src/paths.rs:129`, `:149`). Portable mode also disables the Startup and Start-menu shortcuts and the jump list (`crates/app/src/follow_settings.rs:84`, `:129`, `:382`), folder-handler registration (`crates/app/src/platform/windows/folder_handler.rs:226`) and the index service (`crates/app/src/global_search.rs:722`).
- Without the marker: settings and `session.json` (open tabs, window places, recent folders; split out of the settings in 0.14.2) in `%APPDATA%\Arke`; log, index, thumbnails and updates in `%LOCALAPPDATA%\Arke`. No registry writes by default.
- Registry writes exist in one file, `crates/platform/src/windows/registry.rs`, restricted to `Software\Classes`, and only for the opt-in "Open folders in Arke" setting (default off, `crates/app/src/settings.rs:1445`) or `arke --restore-explorer`.
- Admin is requested only by explicit user action: `run_elevated` with verb `runas` (`crates/platform/src/windows.rs:204`) for the index service install, the HKLM COM class (`--register-elevated`), "Continue as administrator" on an access-denied file op (`crates/app/src/explorer/elevate.rs`), and "Get access permanently..." on a folder (`crates/app/src/platform/windows/folder_continue.rs`), which gives the account lasting Full control of the folder and everything in it.
- Installer (`installer/arke.iss`): Inno Setup, `PrivilegesRequired=lowest` with an all-users option, `MinVersion=10.0.17763`; adds shortcuts, the uninstall entry, and for all-users installs the HKLM COM class (`installer/arke.iss:342-345`).
- Upstream releases x64 and ARM64 for Windows and Linux. Systems without a port build against stand-ins (`crates/app/src/platform/unported.rs`).

## Security notes

- Network access: GitHub for updates (compiled out of the owner's build) and the shares and servers the user opens. No telemetry was found in the 0.14.2 source.
- Auto-update, in builds that have it, is on by default (`crates/app/src/settings.rs:1505`): hourly check of GitHub (`crates/app/src/lib.rs:705`), download, exe swap. Downloads install only with a minisign signature whose trusted comment names the asset and version (`crates/app/src/update_sig.rs:18`, `:39`). A fork that ships updates must replace `KEYS` and `release.toml`; otherwise leave `ARKE_RELEASES_REPO` empty.
- FTP is plain text, password included. Arke refuses to send a password until the user allows it for that location (`crates/remote/src/ftp.rs`, `Login::check`). There is no FTPS; prefer SFTP.
- WebDAV redirects (`crates/remote/src/redirect.rs`): another server needs the user's approval and never gets the sign-in; https to http is never followed.
- Third-party shell extensions load only in the `--shell-host` child (`crates/app/src/shell_host.rs`); video thumbnail providers in `--thumb-host`. Opening a file still calls `ShellExecuteEx` in-process (`SECURITY.md`).
- Archives, extracted or opened as folders: every name passes `safe_relative_path` (`crates/core/src/archive.rs:1537`), which rejects `..`, absolute paths and leading drive letters and replaces `:` elsewhere; links on the way to the destination are refused (`:1778`); zip symlink entries are skipped (`:2149`). Files from a downloaded archive keep the mark of the web (`crates/core/src/archive/mark.rs`).
- Permanent delete never follows links (`crates/platform/src/windows/purge.rs`); fast copy refuses trees containing reparse points other than cloud placeholders (`crates/platform/src/windows/fast_copy.rs`).
- `fast_recycle` (default on, off for the owner) writes Recycle Bin `$I`/`$R` records itself, an undocumented format, and makes room in a full bin by deleting the oldest items (`crates/platform/src/windows/fast_recycle.rs`, `bin_evict.rs`); CI job `live-recycle` guards it.
- Process spawns: external programs start directly with a quoted command line, never through `cmd` (`crates/app/src/external.rs`, `crates/app/src/platform/windows.rs:2534`); the one `cmd.exe` use is self-deletion on uninstall, guarded by `check_exe` (`crates/app/src/uninstall.rs:403`).
- IPC: per-user named pipe with `PIPE_REJECT_REMOTE_CLIENTS` and, new since 0.12.1, an ACL for SYSTEM and the current user plus a check of the client's account (`crates/app/src/platform/windows/pipe.rs:88`, `:94`, `:122`); also `WM_COPYDATA`. Both accept the JSON API (`crates/app/src/api.rs`), so any same-user process can still make Arke open folders or run commands.
- A low-level keyboard hook exists (`crates/platform/src/windows/e_hook.rs`), installed only with the Win+E takeover setting.
- About 2,600 `unsafe` sites, 1,900 of them in `crates/platform`. DLLs loaded by name use `LOAD_LIBRARY_SEARCH_SYSTEM32` (`crates/core/src/archive/libarchive.rs:71`, `crates/platform/src/windows/dll.rs:45`).
- Dependencies: `Cargo.lock` matched against RustSec on 2026-12-22 had no known vulnerability, only "unmaintained" notices and `unsound` warnings for `heapless` 0.9.3. 0.12.1 had two, in `p521` and `curve25519-dalek`.

## Performance notes

Must not regress:
- No file system, shell or network call on the UI thread; keep new I/O behind `Fs`/`Shell` so the debug assertion and `FakeFs` hang tests cover it.
- Generation-checked listing threads and the 200 ms streaming snapshots (`crates/core/src/service.rs:228`, `:669`, `:685`). Each snapshot sorts only the new entries and merges them into the list so far.
- Collation keys built once per name, in parallel from 4,096 entries (`crates/core/src/collate.rs:23`); re-sorts above 1,000 rows run on the background executor (`crates/app/src/explorer/sort_filter.rs:25`).
- `Loader` drops requests for rows that scrolled away (`crates/core/src/loader.rs`); thumbnails are decoded off-thread and cached compressed in segment files (`crates/core/src/thumb_cache.rs`).
- Patched idle vsync so an idle window does not wake the UI thread (`third_party/README.md`, "Idle vsync").

Known lag risks:
- `DirModel::apply_delta` runs on the UI thread with linear `position` scans and an `Arc::make_mut` that copies the whole entry vector when another holder exists; bounded by `MAX_INLINE_DELTA_COST` (`crates/core/src/model.rs:66`, `:112-131`).
- Drag-out runs `SHDoDragDrop`'s modal loop on the UI thread (`crates/platform/src/windows/fileops/drag.rs:382`).
- Startup spawns a `--shell-host` child that loads shell extensions (`crates/app/src/lib.rs:750`).
- Whole-PC search is off by default (`crates/app/src/settings.rs:1389`); without the admin service it walks the folders instead of reading the MFT, so upstream's benchmarks don't apply.

## Fork notes

- Directory listing: `crates/core/src/winfs.rs`, `crates/core/src/winfs/by_handle.rs`, `crates/core/src/service.rs`, `crates/core/src/entry.rs`.
- File operations: `crates/app/src/explorer/ops.rs` -> `Shell` trait in `crates/app/src/shell.rs` -> `crates/app/src/platform/windows.rs` -> `crates/platform/src/windows/fileops/`, `fast_copy.rs`, `fast_move.rs`, `fast_recycle.rs`, `purge.rs`.
- Archives as folders: `crates/core/src/archive_path.rs`, `crates/core/src/archive_fs.rs`, `crates/core/src/archive_service.rs`, `crates/core/src/archive/edit.rs` (changing a zip in place).
- Layout: `crates/app/src/workspace/` (tabs, panes, sidebar, `render.rs`), `crates/app/src/explorer/view/`. Theme: `crates/ui/src/theme.rs`. Context menu order: `crates/app/src/workspace/menu_editor.rs`.
- Keybindings: defaults are bound where actions are declared and listed in `crates/app/src/commands.rs` (`default_keys`, `:82`); user overrides are `Settings::shortcuts`.
- Settings: `crates/app/src/settings.rs` (`Default` at `:1369`), session state in `crates/app/src/session_state.rs`, per-folder views in `crates/app/src/folder_views.rs`, UI in `crates/app/src/workspace/settings_panel/`.
- Traps: editing a patched GPUI copy without `cargo xtask gpui-patches export` fails `check`; GPUI is pinned to `=0.3.14` and its API changes between snapshots; `crates/app/src/tests/source_checks.rs` also lists shared statics, test hooks, drop targets and window refreshes, so adding one requires updating a list there; new UI strings must be added to all 15 languages; AGPL obligations apply to any distributed fork.
