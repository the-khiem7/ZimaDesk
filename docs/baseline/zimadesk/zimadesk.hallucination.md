---
baseline_schema: "3.1.0"
pack: "zimadesk"
document: "hallucination"
status: "active"
updated: "2026-12-06"
code_ref: "a46cdc0"
---
# ZimaDesk: decisions and open questions

## Entry index

| ID      | Subject                                          | Status | Related                 |
| ------- | ------------------------------------------------ | ------ | ----------------------- |
| ZMD-D1  | Language and UI framework: Rust + Slint          | closed | ZMD-Q1                  |
| ZMD-D2  | Target ZimaOS version                            | closed | ZMD-Q10                 |
| ZMD-D3  | Scope: full replacement of the web UI            | closed | ZMD-Q2, ZMD-Q6, ZMD-Q7  |
| ZMD-D4  | Agent tooling for Rust and Slint work            | closed | ZMD-D1, ZMD-D5, ZMD-D14 |
| ZMD-D5  | Rust best-practice skill                         | closed | ZMD-Q12, ZMD-D4         |
| ZMD-D6 | Server endpoints and network paths | closed | ZMD-Q3 |
| ZMD-D7 | Terminal approach | closed | ZMD-Q4 |
| ZMD-D8 | PeerDrop priority | closed | ZMD-Q6 |
| ZMD-D9 | File preview and editing | closed | ZMD-Q7 |
| ZMD-D10 | Platforms and packaging | closed | ZMD-Q8 |
| ZMD-D11 | UI languages | closed | ZMD-Q9 |
| ZMD-D12 | Live-server testing rules | closed | ZMD-Q10 |
| ZMD-D13 | Workspace layout and async model | closed | ZMD-Q11 |
| ZMD-D14 | Builds that carry the Slint MCP server | closed | ZMD-Q13 |
| ZMD-D15 | Opening the web UIs of installed Docker apps | closed | ZMD-Q2, ZMD-D6 |
| ZMD-D16 | VM console approach and priority | closed | ZMD-Q5, ZMD-D6 |

## Closed decisions

### ZMD-D1: Language and UI framework

- Decision: build ZimaDesk as a desktop app in Rust with the Slint UI framework, using the `fluent` style. Decided by the user, 2026-12-06 (direct change; the first choice on the same day was Rune).
- Closes ZMD-Q1.
- Why: the user chose Slint after comparing frameworks for a desktop-native look [user]. Slint is stable 1.x with commercial backing, has built-in desktop widgets (menus, tabs, table, list, combo box, dialogs), gettext i18n, a `.slint` DSL compiled to Rust, retained rendering with a virtualized `ListView`, and an official agent skill plus an MCP server compiled into the app [agent].
- Known gaps: no terminal, VNC viewer, webview or charts; custom styling can approximate the ZimaOS web look to an estimated 85-90%, backdrop blur has no equivalent. License to choose: GPLv3 or the royalty-free license with attribution [agent].
- Keep all ZimaOS logic outside the UI crate, so a later framework change rewrites only the UI layer [agent].
- Rejected: Rune (`anomalyco/rune`, version 0.0.1, git-only with a 9-crate patch block, no webview, terminal, VNC or native HTTP image loading; a `cargo check` spike at rev `a990f2b9` passed without opening a window) - the user chose Slint instead [user]. Evidence: `docs/research/zimaos-1.5.3/B-rune-ui.md`.
- Rejected: GPUI with gpui-component (closest to web styling, unstable API, thin docs), egui (tool-like look, weak layout and IME), Qt via `cxx-qt` (heavy C++ and Qt dependency) - the user chose Slint [user].

### ZMD-D2: Target ZimaOS version

- Decision: develop and test against ZimaOS v1.5.3, the version running on the user's server; do not build against the latest release first. Decided by the user, 2026-12-06.
- Why: there is no server running a later version to test on [user].

### ZMD-D3: Scope: full replacement of the web UI

- Decision: ZimaDesk must cover every need the ZimaOS web UI serves today, so the user can operate the server from the desktop app without opening the web UI. Decided by the user, 2026-12-06.
- Why: the user's goal for the project [user].

### ZMD-D4: Agent tooling for Rust and Slint work

- Decision: agents working on ZimaDesk use the official Slint skill (from `slint-ui/ai-plugins`, installed in the git-ignored `.kiro/skills/slint/`), the `rust-analyzer-mcp` server (rust-analyzer with clippy as the check command) and the `rust-docs-mcp` server (crate docs and source at the exact version in use). Decided by the user, 2026-12-06.
- Why: skills steer the agent toward each tool's conventions, rust-analyzer gives semantic navigation and diagnostics instead of text search, and rust-docs stops the agent guessing APIs of crates newer than its training data [agent].
- Setup facts: `rust-docs-mcp` must be 0.1.2 or later from GitHub (`cargo install --git https://github.com/snowmead/rust-docs-mcp`); the crates.io 0.1.1 build needs an older nightly that fails `doctor`. 0.1.2 needs toolchain `nightly-2026-05-22` for rustdoc JSON format 57; stable stays the default. The workspace MCP config `.kiro/settings/mcp.json` is written by the user, because agent writes to `.kiro/settings/` are blocked by a permission rule.
- Skills only guide the agent; the enforcing gates are `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` and `slint-viewer --check`, wired as hooks once the Cargo workspace exists [agent].
- Rejected: adding the AI-DLC workflow (`awslabs/aidlc-workflows`) beside the baseline pack - both are gated lifecycle frameworks and would overlap [agent].

### ZMD-D5: Rust best-practice skill

- Decision: use the `rust-best-practices` and `rust-review` skills of `morganlinton/BeautifulRust` (commit `b971843`), and adopt its clippy lint table in `[workspace.lints]` when the Cargo workspace is created. Decided by the user, 2026-12-06.
- Closes ZMD-Q12.
- Why: 511-line guide from five sources including async and concurrency, a review skill, and a lint set tested to fire; published benchmark Claude 85% to 94% [agent].

- Rejected: `apollographql/skills` `rust-best-practices` - the user chose BeautifulRust [user]. `rust-port` is not used because ZimaDesk has no code to port [agent].

### ZMD-D6: Server endpoints and network paths

- Decision: A server profile holds several endpoints (remote HTTPS URL plus LAN URL); ZimaDesk prefers the LAN endpoint when it answers, and features that need ports other than 443 show as unavailable, with the reason, on the Cloudflare-only path. Decided by the user, 2026-12-06.
- Closes ZMD-Q3.
- Why: the user approved the recommendation [user].
- Context: through Cloudflare only HTTPS 443 of `<your-zima-host>` is reachable; the VM console, btop, the ttyd terminal (7681) and Docker app UIs use other ports [agent].
- Environment facts from the user: the user reaches terminal tools through a separate Cloudflare-published web terminal hostname, and this PC has SSH host entries for the server on the LAN and through Cloudflare Access (`cloudflared access ssh`) [user]. On 2026-12-06 the LAN address answered on none of ports 22, 80, 443 and 7681 from this PC, so the PC was not on the server LAN at that time [agent]. Real host names and addresses stay in git-ignored files only.

### ZMD-D7: Terminal approach

- Decision: Build a native terminal widget (alacritty_terminal or vte parsing, drawn by Slint) for the container exec terminal (`/v1/container/{id}/terminal`) and the host SSH terminal (`/v1/sys/wsssh`); run btop inside the host SSH session. Decided by the user, 2026-12-06.
- Closes ZMD-Q4.
- Why: both WebSockets go through the gateway on 443, so terminals work through Cloudflare, while the ttyd pages on other ports do not [agent]. The user chose option (a) [user].
- Rejected: opening the ttyd pages in the browser - the user chose the native widget [user].

### ZMD-D8: PeerDrop priority

- Decision: PeerDrop is the last feature phase (Phase 10), after Files. Decided by the user, 2026-12-06.
- Closes ZMD-Q6.
- Why: it needs a full WebRTC stack compatible with browser peers and blocks no other feature [agent]; approved by the user [user].

### ZMD-D9: File preview and editing

- Decision: Build an in-app image viewer and a text, code and Markdown editor; open video, PDF and Office files in the OS default app from a streamed temporary download. Decided by the user, 2026-12-06.
- Closes ZMD-Q7.
- Why: the user chose option (a) [user].
- Rejected: building every viewer in the app (video, PDF, Word, Excel) - the user chose option (a) [user].

### ZMD-D10: Platforms and packaging

- Decision: Target Windows 11 x64 first and port to Linux last; do not target macOS. Every release ships both a portable build and an installer, and the installer must install without administrator rights (per-user install). Decided by the user, 2026-12-06.
- Closes ZMD-Q8.
- Why: the user's stated platforms and distribution needs [user].
- Rejected: macOS builds - the user chose to skip macOS [user].
- What breaks if ignored: an installer that writes to Program Files or HKLM needs elevation and fails the no-admin requirement; install under the user profile and HKCU instead [agent].

### ZMD-D11: UI languages

- Decision: Ship English and Vietnamese from the first screen, English as the default. Decided by the user, 2026-12-06.
- Closes ZMD-Q9.
- Why: approved by the user [user].

### ZMD-D12: Live-server testing rules

- Decision: The agent runs only read-only GET calls with credentials the user supplies through `ZIMADESK_URL`, `ZIMADESK_USER` and `ZIMADESK_PASSWORD`, never written to the repository or logs; every mutating call runs only after the user approves that specific action in the session, on throwaway targets; format, RAID, factory reset, network and port changes are verified only by the user in person; the real host name, user paths and account details never enter tracked files. Decided by the user, 2026-12-06.
- Closes ZMD-Q10.
- Why: the only test server is the user's production server, and many web UI actions are destructive [agent]; approved by the user [user].

### ZMD-D13: Workspace layout and async model

- Decision: Use a Cargo workspace of `zimadesk-api` (HTTP, Socket.IO, models, tokio, no UI), `zimadesk-core` (session, state, caches, task queues) and `zimadesk-app` (Slint views), with tokio on its own thread feeding the UI. Decided by the user, 2026-12-06.
- Closes ZMD-Q11.
- Why: the API layer can be tested headless against the server, and a framework change rewrites only `zimadesk-app` [agent]. The user chose option (a) [user].
- Rejected: a single crate - the user chose the workspace [user].

### ZMD-D14: Builds that carry the Slint MCP server

- Decision: Compile Slint's embedded MCP server only into dev builds (`--features slint/mcp` on the command line, never in `Cargo.toml`), started on demand; the portable build and the installer never carry it. Decided by the user, 2026-12-06.
- Closes ZMD-Q13.
- Why: the server listens on a local port without authentication, so in a shipped build any local process could drive the app and its signed-in session [agent]. The user chose option (a) [user].
- Rejected: carrying it in the shipped bundle behind an environment variable and a prompt - the user chose option (a) [user].

### ZMD-D15: Opening the web UIs of installed Docker apps

- Decision: open each installed app's web UI in the system default browser for the first release; evaluate a separate wry webview window (WebView2 on Windows, WebKitGTK on Linux) next to the Slint windows after parity. Decided by the user, 2026-12-06.
- Closes ZMD-Q2.
- Why: these pages are the apps themselves, Slint cannot embed a webview, and a wry window adds a WebView2 or WebKitGTK dependency, a second event loop beside Slint, and a session separate from the user's browser [agent]. Approved by the user [user].

### ZMD-D16: VM console approach and priority

- Decision: keep VM management (list, power, create, settings, delete) and run the ZVM phase after PeerDrop as the last feature phase; build the console as a native RFB-over-WebSocket viewer in its simplest form (Raw and CopyRect encodings only), reachable only on the network paths of `ZMD-D6`. Decided by the user, 2026-12-06.
- Closes ZMD-Q5.
- Why: the user rarely uses ZimaVM and needs the feature only for release completeness [user]; most desktop VNC viewers cannot connect to the raw WebSocket libvirt port without a local bridge, so an external viewer saves little [agent].
- Rejected: launching an external VNC viewer - the user approved the native minimal viewer [user].

## Open questions

None open.
