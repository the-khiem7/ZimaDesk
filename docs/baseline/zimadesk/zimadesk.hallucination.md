---
baseline_schema: "3.1.0"
pack: "zimadesk"
document: "hallucination"
status: "active"
updated: "2026-12-06"
code_ref: "uncommitted"
---

# ZimaDesk: decisions and open questions

## Entry index

| ID | Subject | Status | Related |
|---|---|---|---|
| ZMD-D1 | Language and UI framework | closed | ZMD-Q1 |
| ZMD-D2 | Target ZimaOS version | closed | ZMD-Q10 |
| ZMD-D3 | Scope: full replacement of the web UI | closed | ZMD-Q2, ZMD-Q6, ZMD-Q7 |
| ZMD-Q1 | Rune identity and acceptance of its pre-release risk | open | ZMD-D1, ZMD-Q11 |
| ZMD-Q2 | How to open the web UIs of installed Docker apps | open | ZMD-D3, ZMD-Q3 |
| ZMD-Q3 | Network paths to the server and extra ports | open | ZMD-Q2, ZMD-Q5 |
| ZMD-Q4 | Terminal approach | open | ZMD-Q1 |
| ZMD-Q5 | VM console approach | open | ZMD-Q3 |
| ZMD-Q6 | PeerDrop priority | open | ZMD-D3 |
| ZMD-Q7 | File preview and editing approach | open | ZMD-D3 |
| ZMD-Q8 | Target desktop platforms and packaging | open | - |
| ZMD-Q9 | UI languages | open | - |
| ZMD-Q10 | Live-server testing rules | open | ZMD-D2 |
| ZMD-Q11 | Workspace layout and async model | open | ZMD-Q1 |

## Closed decisions

### ZMD-D1: Language and UI framework

- Decision: build ZimaDesk as a desktop app in Rust with the Rune UI framework. Decided by the user, 2026-12-06.
- Why: the user's stated requirement for the app [user].
- Which project "Rune" names, and whether its risks are accepted, is open in `ZMD-Q1`.

### ZMD-D2: Target ZimaOS version

- Decision: develop and test against ZimaOS v1.5.3, the version running on the user's server; do not build against the latest release first. Decided by the user, 2026-12-06.
- Why: there is no server running a later version to test on [user].

### ZMD-D3: Scope: full replacement of the web UI

- Decision: ZimaDesk must cover every need the ZimaOS web UI serves today, so the user can operate the server from the desktop app without opening the web UI. Decided by the user, 2026-12-06.
- Why: the user's goal for the project [user].

## Open questions

### ZMD-Q1: Is "Rune" the framework at github.com/anomalyco/rune, and do you accept its pre-release risk?

- Context: the only Rust UI framework named Rune is `anomalyco/rune` (native GPU UI, MIT, 9.7k stars, created 2026-10-22, version 0.0.1, no releases, no outside pull requests). It is installed from git with a 9-crate patch block (winit, wgpu-hal, naga, accesskit and others). The crate named `rune` on crates.io is an unrelated scripting language. Evidence: `docs/research/zimaos-1.5.3/B-rune-ui.md`.
- Gaps for ZimaDesk: no embedded webview, no terminal widget, no VNC viewer, no HTTP image loading on native.
- Recommendation: yes, use `anomalyco/rune`; pin one tested rev, mirror the repository, keep all ZimaOS logic outside the UI crate, and rule go or no-go at the end of Phase 1 after a windowed spike on Windows.

### ZMD-Q2: How should ZimaDesk open the web UIs of installed Docker apps?

- Context: each installed app (for example Firefox or Jellyfin) serves its own web UI on its own port. These pages are the apps themselves, not the ZimaOS web UI, and Rune cannot embed a webview.
- Options: (a) open in the system default browser, (b) open in a separate webview window (wry) next to the Rune windows, (c) both, chosen in settings.
- Recommendation: (a) for the first release, with (b) evaluated after parity.

### ZMD-Q3: Which network paths will ZimaDesk use to reach the server?

- Context: through Cloudflare only HTTPS 443 of `<your-zima-host>` is reachable. The VM console (libvirt WebSocket port), btop (dynamic ttyd port), the web terminal (7681) and Docker app UIs use other ports, which need LAN or ZeroTier access.
- Questions: does this PC reach the server on the LAN, and at which address? Are any app ports published through other Cloudflare hostnames?
- Recommendation: a server profile holds several endpoints (remote URL plus LAN URL); ZimaDesk prefers the LAN endpoint when it answers, and features that need extra ports show as unavailable, with the reason, on the Cloudflare-only path.

### ZMD-Q4: How should terminals work?

- Context: the web UI offers a container exec terminal (`/v1/container/{id}/terminal`), a host SSH terminal (`/v1/sys/wsssh`), btop through a ttyd page on a dynamic port, and a ttyd web terminal on port 7681. Rune has no terminal widget.
- Options: (a) a native terminal widget (vte or alacritty_terminal parsing, drawn by Rune) for container exec and host SSH, with btop run inside the host SSH session; (b) open the ttyd pages in the browser.
- Recommendation: (a); it works through Cloudflare because both WebSockets go through the gateway on 443, while the ttyd pages do not.

### ZMD-Q5: How should the VM console work?

- Context: the ZVM web module shows VM screens with noVNC (RFB over a raw WebSocket on a libvirt port, no token in the URL). Rune has no VNC viewer; it can display frames produced by other code.
- Options: (a) a native RFB-over-WebSocket viewer inside ZimaDesk, (b) launch an external VNC viewer.
- Recommendation: (a), reachable only on the network paths of `ZMD-Q3`.

### ZMD-Q6: Can PeerDrop be the last feature phase?

- Context: PeerDrop is in scope under `ZMD-D3`. It needs a full WebRTC stack compatible with browser peers, which makes it the costliest single feature, and it does not block any other feature.
- Recommendation: yes, keep it as Phase 10, after Files.

### ZMD-Q7: How should file previews and editing work?

- Context: the web Files module renders images, video, PDF, Word, Excel and Markdown in the browser, and edits text files in place (`PUT /file`).
- Options: (a) in-app image viewer and text, code and Markdown editor, while video, PDF and Office files open in the OS default app from a streamed temporary download; (b) build every viewer in-app (video player, PDF, Word, Excel).
- Recommendation: (a).

### ZMD-Q8: Which desktop platforms and packaging?

- Recommendation: Windows 11 x64 first, since it is the development and test machine; keep code portable; add macOS and Linux builds after parity. Ship a portable executable during development and an installer at Phase 11.

### ZMD-Q9: Which UI languages?

- Recommendation: English and Vietnamese from the first screen, English as the default.

### ZMD-Q10: What are the rules for testing against the live server?

- Context: the only test server is the user's production server, and many web UI actions are destructive (format, RAID, factory reset, uninstall, power, network changes).
- Recommendation:
  - The agent may run read-only GET calls with credentials the user supplies through environment variables (`ZIMADESK_URL`, `ZIMADESK_USER`, `ZIMADESK_PASSWORD`), never written to the repository or logs.
  - Every mutating call runs only after the user approves that specific action in the session, on throwaway targets (a test folder, a test app, a test VM).
  - Format, RAID, factory reset, network and port changes are verified only by the user in person.
  - The real server host name, user paths and account details never enter tracked files; they stay in the git-ignored project steering rule and in environment variables.

### ZMD-Q11: How should the code be laid out?

- Options: (a) a Cargo workspace with `zimadesk-api` (HTTP, Socket.IO, models, tokio, no UI), `zimadesk-core` (session, state, caches, task queues) and `zimadesk-app` (Rune views), with tokio on its own thread feeding the UI; (b) one crate.
- Recommendation: (a); it lets the API layer be tested headless against the server, and a framework change after the Phase 1 gate would rewrite only `zimadesk-app`.
