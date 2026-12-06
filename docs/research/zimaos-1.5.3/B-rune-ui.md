# B. Rune UI framework assessment for ZimaDesk

Date: 2026-12-06. Scope: anomalyco/rune at rev a990f2b9 (dev HEAD at checkout time).
Notation: **[V]** verified from a cited source. **[I]** inference or recollection, not verified in this session.
`CO` = `<cargo-home>\git\checkouts\rune-c9b805e9ed8a3730\a990f2b` (cargo git checkout, reused, nothing re-downloaded).
`SP` = `<research-root>\spike-rune`.
`DB` = `<cargo-home>\git\db\rune-*` (bare repo used for `git log`).

## 1. What anomalyco/rune is

| Item | Finding | Source |
|---|---|---|
| Purpose | "A native GPU-rendered Rust UI framework for macOS, Windows, Linux, iOS, Android and the web, with its own renderer, text, layout and springs." Every app can run headless (PNG render, element-tree dump, scripted input), aimed at coding agents. [V] | CO\README.md:3-5, 43-47 |
| It is the "Rune framework UI" | GitHub description "Rune: Native UI framework", org `anomalyco`, default branch `dev`. [V] | https://api.github.com/repos/anomalyco/rune |
| License | MIT, "Copyright (c) 2026 Anomaly". Third-party bundled assets listed in THIRD_PARTY_NOTICES.md. [V] | CO\LICENSE:1-3; CO\README.md:113; GitHub API `license.spdx_id=MIT` |
| Version | Every crate is `0.0.1`. [V] | CO\crates\rune\Cargo.toml:3 (`version = "0.0.1"`) |
| Releases/tags | None. GitHub tags `[]`, releases `[]`. CHANGELOG: "Rune has no releases yet; consumers pin `dev` revs." README: "Rune is pre-release. Pin a rev of `dev`; `dev` is never rewritten." [V] | https://api.github.com/repos/anomalyco/rune/tags ; .../releases ; CO\CHANGELOG.md:3 ; CO\README.md:67-68 |
| Age and activity | Repo created 2026-10-22; last push 2026-12-06. 4573 commits reachable from a990f2b, first commit 2026-10-22, 834 in the 7 days before 2026-12-06 (about 120 per day). [V] | GitHub API `created_at`, `pushed_at`; `git rev-list --count a990f2b`, `git log --since=2026-11-29` in DB |
| Popularity | 9,697 stars, 456 forks, 63 open issues, 28 subscribers (2026-12-06). [V] | https://api.github.com/repos/anomalyco/rune |
| Contributions | "We don't take pull requests"; PRs are `collaborators_only`. Bugs go through issues. [V] | CO\README.md:108-111; GitHub API `pull_request_creation_policy` |
| crates.io | Official path is a git `rev` pin. Maintainers can publish `0.0.0-dev.N` snapshots under the name `rune-ui` (with `[lib] name="rune"`), but a crates.io search for `rune-ui` returned 0 results, so nothing is published. Consumers of such snapshots would still need the `[patch.crates-io]` block. [V] | CO\README.md:84-91; https://crates.io/api/v1/crates?q=rune-ui&per_page=3 |
| Name confusion | `rune` on crates.io is the Rune scripting language: "an embeddable dynamic programming language for Rust", repo rune-rs/rune, v0.14.2, MIT OR Apache-2.0, 199k downloads. It is unrelated to anomalyco/rune. `cargo add rune` would pull the wrong crate. [V] | https://crates.io/api/v1/crates/rune |

### Crate layout (workspace of ~30 member crates; 3771 `.rs` files under `crates/`)
Members listed at CO\Cargo.toml:3-74. Descriptions from each crate's Cargo.toml `description`:
- `rune` (facade: elements, layout, renderer, runtime, windows, OS integration) - GPU-rendered UI on wgpu and winit, keyed element trees, Taffy layout, analytic springs: CO\crates\rune\Cargo.toml:5.
- `rune-text` (shaping, layout, fonts, glyph raster): CO\crates\rune-text\Cargo.toml:6.
- `rune-edit` (single and rich text editing, undo, IME composition, HTML import/export): CO\crates\rune-edit\Cargo.toml:6.
- `rune-media` (video and audio, zero-copy native surfaces, recording): CO\crates\rune-media\Cargo.toml:6.
- `rune-staging` (per-frame GPU upload staging memory): CO\crates\rune-staging\Cargo.toml:7.
- `rune-gpu` (adapter selection, backend dispatch, springs, Apple Metal backend): CO\ARCHITECTURE.md:45.
- `rune-image` (decoding, mips, atlas, SVG/AVIF/JXL): CO\crates\rune-image\Cargo.toml:5.
- `rune-kit` (themable component library), `rune-highlights` (80-language syntax highlighting from Pierre's Highlights translated to Rust): CO\crates\rune-kit\README.md:3-4; CO\crates\rune-highlights\Cargo.toml:7.
- `rune-notify` (notifications: macOS UNUserNotificationCenter, Windows toast, Linux org.freedesktop.Notifications): CO\crates\rune-notify\Cargo.toml:6.
- Others: `rune-cli` (`rune new`, `rune dev` hot reload), `rune-headless`, `rune-fx`, `rune-light`, `rune-mermaid`, `rune-spell`, `rune-i18n`, `rune-psychoscript` (sandboxed JS UI scripting), `rune-perf*`, `rune-knobs`, `rune-mac`, `rune-taffy`, `rune-register`, `rune-ref`, `rune-justify`, `rune-motion`, `procwatch`: CO\Cargo.toml:3-74.
- 51 example packages; index with a per-example API table: CO\examples\README.md. Docs: CO\crates\rune\README.md, CO\ARCHITECTURE.md, CO\PLAN.md, CO\WEB.md, CO\AGENTS.md; live component gallery https://anoma.ly/rune/components/ (CO\README.md:106). [V]

### Rendering and platforms
- Own renderer on `wgpu ~30.0.1` and `winit 0.30.13` (workspace deps), `taffy 0.15` layout, `parley 0.12` text; native Metal backend on Apple. [V] CO\Cargo.toml:262,272,279,284; CO\ARCHITECTURE.md:45
- Platform targets: macOS, Windows, Linux (Wayland + X11), iOS, Android, web (wasm). Linux loads libxkbcommon and libwayland-client by `dlopen`. [V] CO\README.md:3; CO\crates\rune\README.md:76-90
- Windows: MSVC toolchain needs only the VS C++ build tools; GNU toolchain needs MinGW binutils. [V] CO\README.md:76-82
- Patched forks vendored in the repo: `wgpu-hal`, `naga`, `winit`, `sctk-adwaita`, `parley_engine`, `accesskit_windows`, `accesskit_macos`, `accesskit_atspi_common`, `accesskit_unix`. Cargo does not inherit `[patch]` from dependencies, so every consumer must copy a 9-entry patch block at the same rev. [V] CO\ARCHITECTURE.md:58; CO\README.md:55-70; SP\Cargo.toml:9-18

### Spike result
`SP\Cargo.toml` pins rev a990f2b9 and the 9 patches. `cargo check` finished in 4m 26s on rustc 1.100.0 / Windows (SP\check.log, last line "Finished `dev` profile ... in 4m 26s"). [V] Only `cargo check` was run, not a windowed run, so runtime behavior on this machine (GPU backend, IME) is **unverified**. SP\src\main.rs exists. I did not run additional spike code this session.

## 2. Coverage for a NAS management client

Legend: Yes = shipped and documented in source. Partial = exists with a gap. No = nothing found (grep of README/examples/crates for webview/wry/vt100/vte/alacritty found nothing relevant).

| Need | Status | Evidence |
|---|---|---|
| Login form (text input, password, validation) | Yes. `TextInput`, `TextArea`, `Field` with `.error()`, `on_submit`; `rune::credentials` for secret storage. Password-masking mode not confirmed [I]. | CO\crates\rune-kit\README.md (Text inputs & forms); CO\crates\rune\README.md:269-270 |
| Dashboard live charts | Partial. `LineChart`, `BarChart` in rune-kit; `Live<f32>` updates at 60-120 Hz from background threads without rebuilding the view. No pie/gauge/time-axis charting seen [I]. Custom `canvas`/`Shape` vector drawing available. | CO\crates\rune-kit\src\chart\line.rs:37; chart\bar.rs:25; CO\crates\rune\README.md:110-113; CO\examples\README.md (live-values, shapes) |
| Images from URLs | **No on native.** `ImageCache::url` on native loads only paths or `file:` URLs: "On native, where Rune has no HTTP client...". Must fetch bytes yourself (reqwest/ureq) and pass to `ImageCache` byte loaders. Decoders: PNG, SVG (resvg), AVIF, JXL. | CO\crates\rune-image\src\from_url.rs:1-5, 70; CO\crates\rune-image\Cargo.toml:5 |
| App grid (icons, cards, hover) | Yes via `el()`/`col()`/`row()` flex layout (Taffy), `Card`, `Badge`, `Skeleton`, springs. No ready "app grid" widget [I]. | CO\README.md:26-40; CO\crates\rune-kit\README.md |
| YAML/code editor | Partial. `TextEdit` multi-line/rich, undo, multi-caret, `rune-highlights` 80 languages (YAML likely included, not checked [I]). No documented line-number gutter code editor beyond DiffView; `gutter`/`line_info` modules exist in rune-kit. | CO\crates\rune\README.md:214-220; CO\crates\rune-highlights\Cargo.toml:7 |
| Virtualized lists/tables | Yes, strongest area. `El::virtual_rows`, `virtual_items`; `Table` with sticky resizable headers, sort, frozen/virtual columns, 100k+ rows; `PopupList`/`Combobox` virtualized. | CO\crates\rune\README.md:118-120; CO\crates\rune-kit\README.md (Tree and Table) |
| Tree view | Yes. `Tree`, `FileTree`, lazy-loaded branches, 50k nodes ~0.4 ms p50 (vendor claim). | CO\crates\rune-kit\README.md (Tree and Table) |
| Menus / context menus | Yes. Native menu bar `App::menu`, `Tx::popup_menu`, kit `Menu` + `context_menu` with submenus, `Select`, `Popover`, `Tooltip`, `Toast`. | CO\crates\rune\README.md:264-266; CO\crates\rune-kit\README.md |
| Multi-window | Yes. `run_windows`, `open_window`, `shared_window` over shared state. | CO\crates\rune\README.md:257-263; CO\examples\README.md (launcher) |
| File dialogs | Yes, feature `native-file-dialog` (rfd; XDG portal on Linux), plus `MessageDialog`. | CO\crates\rune\Cargo.toml:40-41; CO\CHANGELOG.md (MessageDialog entry) |
| OS drag-and-drop | Yes, in and out: `on_drop_files`, `drag_out` (macOS, Windows, Wayland, X11). | CO\crates\rune\README.md:267-269; CO\examples\README.md (drag-out, drop-files) |
| Clipboard | Yes. Text, HTML, RTF, images via arboard. | CO\crates\rune\Cargo.toml:192-205; CO\examples\README.md (rich-clipboard) |
| Notifications | Yes, `rune-notify` (not in default-members; WinRT features). | CO\crates\rune-notify\Cargo.toml:6; CO\Cargo.toml:75-79 |
| System tray | Yes. `App::tray`: Windows notification icons, macOS NSStatusItem, Linux StatusNotifierItem; `keep_running`/`windowless`. | CO\crates\rune\README.md:261, 265-266; CO\examples\README.md (background) |
| IME / Vietnamese | IME bridges documented for Windows (IMM32), macOS, Wayland (`text_input_v3`), Android, web. X11 IME not listed. Vietnamese Telex/VNI go through the OS IME composition path, so this should work on Windows but is **unverified**; needs a hands-on typing test. | CO\crates\rune\README.md:214-218 |
| Accessibility | Yes. AccessKit tree on all platforms (patched accesskit crates), role/label APIs, component a11y golden tests. | CO\README.md:33-37; CO\crates\rune-kit\README.md (Accessibility) |
| Async / tokio | Partial. No tokio dependency in `rune`. Own primitives: `rune::task::spawn`/`serve`, `Latest<T>` (debounced latest-wins worker), `AppHandle::update_if`. A tokio runtime on a separate thread plus `AppHandle` should work [I]. | CO\crates\rune\README.md:114-117; CO\crates\rune\Cargo.toml (no tokio match); CO\examples\README.md (fetch) |
| Embedded webview (docker app UIs) | **No.** No webview/wry code; only a web target where Rune itself runs in a browser canvas. Third-party web UIs would need `open_url` to the system browser or a separate wry window outside Rune. | grep over CO\crates and CO\examples (no matches); CO\crates\rune\src\open_url.rs |
| Terminal emulator widget | **No.** No vt100/vte/alacritty usage. Would need alacritty_terminal or vte plus a custom `canvas`/text grid. | grep over CO (no matches) |
| VNC / remote console | **No** built-in. `NativeSurface`/`ByteFrame` (rune-media) can display externally produced frames, so a VNC client crate could feed it [I]. | CO\examples\README.md (video-tiles); CO\crates\rune-media\Cargo.toml:6 |

Net: strong on lists, tables, trees, menus, windows, OS integration. Missing: HTTP image loading on native, webview, terminal, VNC. Rich charts and a code editor with gutter are thin.

## 3. Comparison (late 2026)

**Caveat [I]:** rows for other frameworks come from my background knowledge up to roughly 2025, not fetched in this session. Verify versions, stars, and licenses before deciding. The Rune row is verified above.

| Framework | Rendering | Maturity | Widget coverage | Webview embedding | Terminal widget option | License |
|---|---|---|---|---|---|---|
| Rune | wgpu + winit (patched), own text/layout | 0.0.1, no releases, git-only, created 2026-10-22 [V] | Broad kit: tables, trees, dialogs, menus; no webview/terminal [V] | None [V] | None; build own [V] | MIT [V] |
| Slint | Own renderers (Skia, FemtoVG, software) | Stable 1.x, commercial backing | Good; native-looking styles; table/list, no rich code editor | No first-class | None | GPLv3 / royalty-free / commercial [I] |
| Iced | wgpu or tiny-skia | 0.1x, API still shifting | Moderate; community widgets | Via third-party (iced_webview) | Community (iced_term) | MIT [I] |
| egui / eframe | wgpu or glow, immediate mode | Very widely used, 0.3x | Good for tools; plots via egui_plot, tables via egui_extras; weaker IME/a11y | egui-wry experiments only | Community (egui_term) | MIT / Apache-2.0 [I] |
| Dioxus | Webview (desktop), or experimental Blitz native renderer | 0.6/0.7 era | Web-style; any HTML/JS component | Yes, it is a webview | xterm.js inside the webview | MIT / Apache-2.0 [I] |
| Tauri 2 | System webview (WebView2/WKWebView/WebKitGTK) | Stable 2.x | Whole web ecosystem | Yes, native, multi-webview | xterm.js | MIT / Apache-2.0 [I] |
| GPUI | Own GPU renderer (Zed) | Used in Zed; crate tied to Zed repo, API changes | Growing (gpui-component library: tables, trees, editor) | No | alacritty-based terminal exists in Zed code | Apache-2.0 [I] |
| Freya | Skia via Dioxus-style components | Young, 0.x | Moderate | No | Community | MIT [I] |
| Makepad | Own GPU shaders | Used in Robrix/Moly; 1.0-ish, DSL | Wide custom set, includes code editor | No | No | MIT / Apache-2.0 [I] |
| Xilem (Masonry) | Vello + wgpu | Alpha | Limited | No | No | Apache-2.0 [I] |
| Floem | wgpu/vger/Vello, Lapce's UI | 0.x, tied to Lapce | Moderate; has editor view | No | Lapce has terminal (alacritty), not a reusable widget [I] | MIT [I] |

## 4. Recommendation

**Verdict: Rune is technically capable but not a safe primary choice for ZimaDesk today.** Treat it as a viable option for a time-boxed prototype, not for the committed architecture. [inference from the facts above]

### Why it is attractive
- Best-in-class list/table/tree virtualization and a complete desktop-integration surface (tray, drag-and-drop in/out, native dialogs, multi-window, a11y). [V] sections 1-2
- MIT license, active (about 120 commits/day), 9.7k stars, 4m26s cold `cargo check` on this machine. [V]
- Headless render-to-PNG and element-tree dump make UI regression tests easy. [V] CO\README.md:5

### Main risks
1. **API instability.** Version 0.0.1, no tags, no releases, and the changelog lists output-changing edits on `dev`. The project is 45 days old. [V] Rev bumps will break code without a migration guide.
2. **Git-only dependency.** Not on crates.io; relies on github.com/anomalyco/rune at a pinned rev. If the repo moves, is deleted or force-restructured, builds fail. "`dev` is never rewritten" is a promise, not a guarantee. [V] CO\README.md:67-68
3. **Patched forks.** Nine patched crates (winit, wgpu-hal, naga, accesskit_*, sctk-adwaita, parley_engine) that every consumer must replicate; they will diverge from upstream, and mixing with another crate that needs stock winit/wgpu will conflict. [V] CO\README.md:55-70
4. **Governance.** No external PRs; only the vendor's agents fix issues. A small number of owners controls the roadmap. [V] CO\README.md:108-111
5. **Feature gaps vs ZimaDesk needs.** No embedded webview, no terminal, no VNC, no native HTTP image loading (section 2). These are three of the most visible NAS-client features (docker app UIs, console/terminal, remote VM console). [V] for absence in source, [I] for their priority.
6. **Unverified on this machine.** No windowed run, no Vietnamese IME test, no GPU backend check. [V] limitation.

### Mitigations if you proceed
- Pin rev a990f2b9 (or a newer tested rev) in `Cargo.toml` with all 9 patches, enforce with Rune's `scripts/check_rune_pins.py` (CO\README.md:72-74).
- Vendor the full repo into your own git remote (the README documents mirror use, CO\README.md:71-74) and commit `Cargo.lock`.
- Keep a thin UI-adapter layer: all ZimaOS API logic in a UI-agnostic crate (reqwest + tokio, models, state), so a UI swap costs only view code.
- Fetch images with reqwest and feed bytes to `ImageCache`; run tokio on its own thread and push results via `AppHandle::update_if`.
- For webview/terminal/VNC: open third-party app UIs in the system browser or a separate wry window; spend a spike on `alacritty_terminal` + `canvas` and on `NativeSurface` for VNC frames before committing.
- Day-1 spike checklist: run a windowed build, type Vietnamese (Telex) into `TextInput`, test tray + notifications on Windows, measure memory and idle CPU.

### Strongest fallback
**Tauri 2** [I]. System webview gives the embedded third-party web UIs for free, xterm.js gives the terminal, noVNC gives remote console, and the Rust backend keeps the "Rust desktop client" requirement. IME, accessibility, and charting come from the web stack. Cost: not a pure native UI, WebView2 dependency on Windows, two languages (Rust + TS).
Second fallback for a fully native Rust UI: **egui/eframe** (most mature pure-Rust, immediate mode) or **Slint** (retained, stable, license check needed) [I].

## Limitations
- GitHub API rate limit hit (HTTP 403) after the first calls; star/fork/tag data are from calls made before that. Last-commit date taken from the local DB (Sun Dec 6 20:20:20 2026 +1000 for a990f2b), not the GitHub API.
- Competitor table not re-verified online. Widget coverage was judged from README/Cargo/example text, not by running the examples. No new spike code was written. `zimadesk-research\src\rune` holds only a few Markdown files (AGENTS, ARCHITECTURE, CHANGELOG, PLAN, WEB, and flattened crate READMEs), not source code; I used the full cargo checkout `CO` instead.
