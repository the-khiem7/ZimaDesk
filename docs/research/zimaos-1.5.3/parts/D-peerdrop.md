## PeerDrop

Source analysed: `modules/icewhale_peerdrop/index-D9YU4Wn_.js` (single Vite bundle, 484,280 chars; offsets below are character offsets as printed by `work/find.py`), `index-BfYHDqfr.css`, `index.html` (title "PeerDrop"). Server-side corroboration comes from CasaOS v1 source (`src/CasaOS/route/v1/file.go` lines 852-1068, `src/CasaOS/service/socket.go`, `service/peer.go`), the older CasaOS-UI client it was forked from (`src/CasaOS-UI/src/components/filebrowser/drop/Network.js`, `DropPage.vue`) and the files OpenAPI package (`src/npm/rafflesgun__icewhale-files-openapi`, base `/v2`, ops `/filedrop/ws`, `/filedrop/peers`). The ZimaOS 1.5.3 server for `/v2/filedrop` (port 37813) is closed source, so server behaviour taken from CasaOS v1 is marked "uncertain" where it matters.

**What PeerDrop is:** a Snapdrop clone (Snapdrop's `ServerConnection` / `Peer` / `RTCPeer` / `WSPeer` / `PeersManager` / `FileChunker` / `FileDigester` / `Events` classes survive almost verbatim, minified to `qh` / `Kh` / `gn(Ro)` / `Jh` / `Gh` / `Yh` / `Zh` / `be`). The NAS only does **signaling** over one WebSocket. File bytes go **browser-to-browser over a WebRTC DataChannel** (STUN only, no TURN). Nothing is uploaded to the NAS, and received files are saved on the receiving device: the browser downloads them through FileSaver.js, and the Zima desktop app saves them through an Electron IPC call. The UI has no rooms, pairing codes, text/clipboard sharing or history. The protocol does contain a `text` message, but the UI never sends it and never shows a received one.

App shell: Vue 3.4 + vue-i18n 9.13 + PrimeVue (Toast, Tooltip) + VueUse + axios. It runs standalone or as a **wujie micro-frontend** inside the ZimaOS main UI: `window.__POWERED_BY_WUJIE__?(window.__WUJIE_MOUNT=qu,window.__WUJIE_UNMOUNT=Rx):qu()` (@484194). Because of this it shares the main UI's origin and its localStorage (`access_token`, `refresh_token`, `expires_at`, `lang`).

### Client layer

**HTTP client** (@289488-289612):
```js
const m0=Le.create();ly(m0);
const k2=new da.Configuration({}),S2="/v2/local_storage",E2=new da.DiskMethodsApi(k2,S2,m0)
```
- The axios instance has no baseURL, so every path is relative to the page origin. The only generated API instance is `DiskMethodsApi` with base `/v2/local_storage`. The `Configuration` is empty (no apiKey), so the generated `setApiKeyToObject(...,"Authorization",...)` adds nothing. The interceptor adds the header.
- **Request interceptor** `ly` (@193590): `t.interceptors.request.use(o=>{const{access_token:s}=Rs();return s&&(o.headers.Authorization=s),o}` sends header `Authorization: <raw access_token>` with no `Bearer` prefix. `Rs()` (@193034) reads `localStorage.access_token` / `refresh_token` and provides `setTokens` (writes `access_token`, `refresh_token`, `expires_at`) and `clearTokens`. These are the same keys the main UI and the Files module use, so the token is shared.
- **401 handling** (@193944-194770): if `config.url!=="/users/register"` and the status is 401, it starts one refresh (later 401s are queued):
  `t.post("/v1/users/refresh",{refresh_token:l}).then(f=>{if(f.data.success==200)return i({accessToken:f.data.data.access_token,refreshToken:f.data.data.refresh_token,expiresAt:f.data.data.expires_at}),a.headers.Authorization=f.data.data.access_token,t.defaults.headers.Authorization=f.data.data.access_token,e=!1,f.data.data.access_token;n()})`
  Queued requests are retried with `a.headers={},a.headers.Authorization=<new token>`. On failure `n()` clears the tokens and redirects to `/` + `#/login?redirect=`+`encodeURI(location.href)` (@193740-193944). `expires_at` is stored but never used for a refresh before expiry.
- The only HTTP call that goes through this axios instance is `E2.getDiskInfo()` at mount (@290014). Its response is discarded. In practice it works as the auth probe: if the token has expired, the 401 triggers refresh or the login redirect. The WebSocket cannot trigger a refresh by itself (inference, see Unresolved).

**WebSocket URL** (`qh._endpoint`, @73426):
```js
_endpoint(){const e=location.protocol.startsWith("https")?"wss":"ws",r=document.location.host.startsWith("localhost")?Wh:document.location.host,n=localStorage.getItem("access_token")||null,o=localStorage.getItem("peerId")||null;return`${e}://${r}/v2/filedrop/ws?token=${n}&peer=${o}`}
```
- `Wh="10.0.0.88"` (@72336) is a developer fallback used when the host starts with `localhost`. Note that it drops the port.
- The URL is `ws[s]://<host[:port]>/v2/filedrop/ws?token=<raw access_token>&peer=<peerId>`. The values are **not URL-encoded**. On a first visit `peer=null` is sent literally, and `token=null` if there is no token.
- `peerId` is localStorage key `peerId`. It is written from the server's `display-name` message (`cd()` @82235: `localStorage.setItem("peerId",n)`; handler @290686). It is read again on every (re)connect, so the server-assigned identity is reused.
- `/v2/filedrop` is routed to the local files service (gateway route table), the same service as `/v2/file`, `/v3/file` and `/v2_1/files`. The files OpenAPI spec (base `/v2`) declares `GET /filedrop/ws` (operationId `fileWSServer`, "Flash-enabled socket server", query `peer`, security `access_token` header) and `GET /filedrop/peers` (`getFiledropPeers`, returns `PeerModel[]` = `{id, model, os, browser, device_name, display_name}`). PeerDrop does not use the generated client for these and never calls `/filedrop/peers`.
- Token lookup on the server: the CasaOS-Common JWT middleware (`src/CasaOS-Common/utils/jwt/jwt_helper.go:51-57`) checks the `Authorization` header first and then `?token=`. A native client can therefore send either. Whether 37813 does the same is uncertain.
- The CasaOS v1 server also sets cookie `peerid=<id>; Path=/` on the upgrade response and prefers it over a new uuid (`service.GetPeerId`). Browsers send this cookie back automatically. Whether v2 does this is uncertain.
- `ws.binaryType="arraybuffer"`. Messages are JSON text only.

**Reconnect and lifecycle** (`qh`, @72387-74243):
- `_onDisconnect`: `be.fire("notify-user","Connection lost. Retry in 5 seconds...")`, then `setTimeout(()=>this._connect(),5e3)`.
- `visibilitychange`: when the page becomes visible again it calls `_connect()`, which does nothing if already open or connecting.
- On window `beforeunload` / `pagehide` (`be.on` = `window.addEventListener`) it calls `_disconnect()`: `this.send({type:"disconnect"}),this._socket.onclose=null,this._socket.close()`.
- `send(e)` sends only if `readyState===OPEN`. Otherwise the message is silently dropped.
- Unmount (`Ho`, @290302) removes the UI listeners but does not close the socket (leak in wujie mode).

**Locale** (@326940): `navigator.language.toLocaleLowerCase().replace("-","_")`, overridden by `localStorage.lang`. Supported locales are `en_us` and `zh_cn`, with fallback `en_us`.

**Internal event bus** `be` (@81967): `fire(e,r)` is `window.dispatchEvent(new CustomEvent(e,{detail:r}))` and `on`/`off` wrap window listeners. Events used: `peers`, `peer-joined`, `peer-left`, `signal`, `display-name`, `notify-user`, `file-progress`, `file-received`, `text-received`, `files-post`, `send-text`, plus the native `beforeunload` and `pagehide`.

### Endpoint catalogue

HTTP and network calls the UI really makes:

| Method | Path | Used by |
|---|---|---|
| GET | `/v2/local_storage/disk/info` (no `path` query; header `Authorization: <token>`) | `App` onMounted (@290014 `E2.getDiskInfo()`). The response is ignored. Its effect is to run the 401→refresh/login logic before the socket is used (purpose inferred, uncertain). |
| POST | `/v1/users/refresh` body `{"refresh_token":"<rt>"}`; reads `data.success==200`, `data.data.{access_token,refresh_token,expires_at}` | axios 401 interceptor (@194065) |
| GET → WebSocket upgrade | `ws(s)://<host>/v2/filedrop/ws?token=<access_token>&peer=<peerId or "null">` | Signaling for discovery and WebRTC (@73426) |
| UDP STUN | `stun:stun.l.google.com:19302` | ICE server for every RTCPeerConnection (@82144) |
| GET (external, hidden iframe) | `https://zimaos.oss-accelerate.aliyuncs.com/client/releases/latest/squirrel.windows/x64/Zima-latest%20Setup.exe` | Tip panel "Windows Client" (@104987) |
| GET (external, hidden iframe) | `https://zimaos.oss-accelerate.aliyuncs.com/client/releases/latest/Zima-latest-arm64.dmg` / `.../Zima-latest-x64.dmg` | Tip panel "MacOS Client". arm64 is chosen when the WebGL `UNMASKED_RENDERER_WEBGL` matches `/Apple/` and not `/Apple GPU/` (@105411) |
| GET (static) | `./appicon.png`, `./assets/laptop-DSZgVpmp.svg` (missing locally), `./assets/britti-sans-regular-BZQrSCMj.woff` | favicon, laptop device icon, font |

`index.html` also loads `https://static.cloudflareinsights.com/beacon.min.js`. This is a Cloudflare beacon injected by the proxy in front of <your-zima-host>, not part of ZimaOS.

PeerDrop uses no message bus: there is no socket.io and no `/v2/message_bus` anywhere in the bundle. It makes no file upload or download requests to the NAS.

Generated but unused (all `/v2/local_storage`, bundled via `da.*MethodsApi`; only `getDiskInfo` is instantiated and called):

| Method | Path | Op |
|---|---|---|
| GET | `/disk?free=` | getDisks |
| GET | `/merge/init` | getMergeInitStatus |
| GET | `/merge?mount_point=` | getMerges |
| POST | `/merge/init` (body mountPoint) | initMerge |
| POST | `/merge` (body merge) | setMerge |
| GET | `/mount?id=&mount_point=&type=&source=` | getMounts |
| POST | `/mount` | mount |
| DELETE | `/mount?mount_point=` | umount |
| PUT | `/mount?mount_point=` | updateMount |
| POST | `/raid` | createRaid |
| DELETE | `/raid?path=` | deleteRaid |
| GET | `/raid?path=` | getRaids |
| PUT | `/raid` | updateRaid |
| POST | `/storage` | createStorage |
| DELETE | `/storage?path=` | deleteStorage |
| GET | `/storages` | getAllStorages |
| GET | `/storage?system=&path=` | getStorage |

Not in this bundle but in the files spec: `GET /v2/filedrop/peers` returns the persisted peers (CasaOS v1 adds an `online` flag and wraps the list in `{success,message,data}`). A native client could use it to list known offline devices (uncertain for v2).

Realtime messages. WebSocket messages are JSON text frames. DataChannel messages travel between peers.

| Direction | Type | Fields | Meaning |
|---|---|---|---|
| S→C (WS) | `peers` | `peers: [Peer]`, where Peer = `{id, name:{model, os, browser, deviceName, displayName}, rtcSupported}` | Sent once after connect. It lists the other clients online at that moment (self excluded). The receiver becomes the WebRTC **caller** for each listed peer. |
| S→C (WS) | `peer-joined` | `peer: Peer` | Another client connected. The UI adds a node. PeersManager does nothing and waits for that peer's offer. |
| S→C (WS) | `peer-left` | `peerId` | A client disconnected or sent `disconnect`. The UI removes the node. The RTCPeer object is not destroyed (@80000). |
| S→C (WS) | `display-name` | `message: {id, displayName, deviceName}` | Your own identity. The client saves `id` as localStorage `peerId` and shows `displayName` under the logo. |
| S→C (WS) | `ping` | none | Keepalive. In CasaOS v1 it is sent right after connect and broadcast every 30 s by cron (`*/30 * * * * ?`). |
| C→S (WS) | `pong` | none | Reply to `ping` (@73215). |
| C→S (WS) | `disconnect` | none | Sent on page unload. The server unregisters the client and broadcasts `peer-left`. |
| C→S (WS) | `signal` | `to`, plus `sdp: {type:"offer"\|"answer", sdp}` **or** `ice: {candidate, sdpMid, sdpMLineIndex, usernameFragment}` | WebRTC signaling (`_sendSignal` @78832: `e.type="signal",e.to=this._peerId,this._server.send(e)`). |
| S→C (WS) | `signal` | `sender`, plus `sdp` or `ice` (the server strips `to` and adds `sender`) | Relayed signaling. The server forwards any message that has `to` to that client. A message without `to` is broadcast to all clients (CasaOS v1). |
| S→C (WS) | anything else | none | `console.error("WS: unkown message type",r)` |
| Sender→Receiver (DC text) | `header` | `name, mime, size` | Starts one file (`_sendFile` @75008). |
| Sender→Receiver (DC binary) | ArrayBuffer | ≤64,000 bytes | File chunk. A frame is treated as a chunk when `typeof data!="string"`. |
| Sender→Receiver (DC text) | `partition` | `offset` (bytes sent so far) | Sent after every ≥1,000,000 bytes (16 chunks = 1,024,000 B), except at end of file. The sender stops and waits for the ack. |
| Receiver→Sender (DC text) | `partition-received` | `offset` (echo) | Ack. The sender reads the next partition. |
| Receiver→Sender (DC text) | `progress` | `progress` (float 0..1) | Sent each time the receiver's progress has grown by ≥0.01. |
| Receiver→Sender (DC text) | `transfer-complete` | none | Sent after the receiver has assembled the whole file. The sender shows the toast "File transfer completed." and sends the next queued file. |
| Either (DC text) | `text` | `text` = base64 of the UTF-8 text | Text message. No UI sends or shows it. |

### Realtime

**Peer model and naming.** The server derives names from the **User-Agent** of the WS upgrade request. In CasaOS v1 (`service/socket.go` `GetName`), it parses the UA with `github.com/mileusna/useragent`:
- `model` is `"desktop"`, `"mobile"` or `"tablet"`.
- `os` and `browser` come from the parsed UA.
- `deviceName` is the device name, or the browser name if there is none.
- `displayName` is `"<Device> <Browser>"` or else `"<OS> <Browser>"`. A duplicate gets the suffix `_1`, `_2`, and so on.
- The peer is persisted in the DB table `PeerDriveDBModel` (`id, user_agent, display_name, device_name, model, ip, os, browser`). The server keeps at most 10 peers and deletes the oldest offline ones beyond 10.
- `rtcSupported` is always `true`.

The client does no UA sniffing for naming. It only renders:
- `Es` (@106623) builds `label = name.displayName || name.deviceName || id`.
- `PeerNode` (@91393) picks the icon from `name.model`: `{PC,pc,desktop → desktop; Laptop,laptop,notebook → laptop; iPad,pad,tablet → tablet; iPhone,phone,mobile → phone}`, defaulting to desktop.

Server behaviour on ZimaOS 1.5.3 is uncertain, but the client expects exactly these fields.

**Discovery scope.** In CasaOS v1 every client connected to the same NAS service is in one global map, with no IP or subnet grouping, no rooms and no codes. Any authenticated browser, LAN or remote, sees all others. The ZimaOS v2 scope is uncertain. The client has no room or pair code concept at all.

**Connection roles** (PeersManager `Gh`, @79179):
```js
_onMessage(e){this.peers[e.sender]||(this.peers[e.sender]=new gn(this._server)),this.peers[e.sender].onServerMessage(e)}
_onPeers(e){e.forEach(r=>{if(this.peers[r.id]){this.peers[r.id].refresh();return}zh&&r.rtcSupported?this.peers[r.id]=new gn(this._server,r.id):this.peers[r.id]=new Jh(this._server,r.id)})}
```
- When a client gets `peers`, it immediately creates an `RTCPeer` as caller for each listed peer (`r&&this._connect(r,!0)`, @76907). Connections are opened in advance, before any file is chosen.
- A peer that is already online answers when the first `signal` arrives from an unknown `sender`.
- `Jh` (WSPeer, @80065) is a no-op stub (`sendFiles(){}sendText(){}`). There is **no WebSocket relay fallback**.

**RTCPeer** (`gn`/`Ro`, @76907-79169; `...` marks parts left out of the quote):
```js
gn.config={sdpSemantics:"unified-plan",iceServers:[{urls:"stun:stun.l.google.com:19302"}]}   // @82144
_openChannel(){const e=this._conn.createDataChannel("data-channel",{ordered:!0});e.onopen=r=>this._onChannelOpened(r),this._conn.createOffer().then(r=>this._onDescription(r))...}
_onDescription(e){this._conn.setLocalDescription(e).then(r=>this._sendSignal({sdp:e}))...}
_onIceCandidate(e){e.candidate&&this._sendSignal({ice:e.candidate})}
onServerMessage(e){...this._conn||this._connect(e.sender,!1),e.sdp?(r=this._conn)==null||r.setRemoteDescription(new RTCSessionDescription(e.sdp)).then(n=>{if(e.sdp.type==="offer")return this._conn.createAnswer().then(o=>this._onDescription(o))}).catch(...):e.ice&&this._conn.addIceCandidate(new RTCIceCandidate(e.ice))}
_onChannelOpened(e){const r=e.channel||e.target;r.binaryType="arraybuffer",r.onmessage=n=>this._onMessage(n.data),r.onclose=n=>this._onChannelClosed(),this._channel=r}
_onChannelClosed(){this._isCaller&&this._connect(this._peerId,!0)}
```
- The data channel has label `"data-channel"` and is ordered and reliable (default). The callee takes it from `ondatachannel`.
- ICE is trickled one candidate per `signal` message. The end-of-candidates `null` is not sent. No TURN is configured.
- `connectionState` `"disconnected"` triggers `_onChannelClosed`. `"failed"` sets `_conn=null` and then calls `_onChannelClosed`. Only the caller re-dials, by creating a new channel and offer, which means renegotiation on the same PC unless `_conn` was nulled.
- `_send(e)`: `if(!this._channel)return this.refresh();this._channel.send(e)`. If the channel does not exist yet, the message is **dropped** and a reconnect is started.

**File transfer framing** (`Kh` @74244, `Yh` FileChunker @80264, `Zh` FileDigester @81330):
```js
_sendFile(e){this.sendJSON({type:"header",name:e.name,mime:e.type,size:e.size}),this._chunker=new Yh(e,r=>{var n;return(n=this._send)==null?void 0:n.call(this,r)},r=>this._onPartitionEnd(r)),this._chunker.nextPartition()}
_onPartitionEnd(e){this.sendJSON({type:"partition",offset:e})}
_onReceivedPartitionEnd(e){this.sendJSON({type:"partition-received",offset:e})}   // @75291; e is the whole parsed {type:"partition",offset} object
switch(e=JSON.parse(e),e.type){case"header":this._onFileHeader(e);break;case"partition":this._onReceivedPartitionEnd(e);break;case"partition-received":this._sendNextPartition();break;case"progress":this._onDownloadProgress(e.progress);break;case"transfer-complete":this._onTransferCompleted();break;case"text":this._onTextReceived(e);break}   // @75609
this._chunkSize=64e3,this._maxPartitionSize=1e6   // @80471
_onChunkReceived(e){if(console.log("no file-progress",e),!!e.byteLength&&this._digester){this._digester.unchunk(e);const r=this._digester.progress;if(this._onDownloadProgress(r),r-this._lastProgress<.01)return;this._lastProgress=r,this._sendProgress(r)}}   // @76083
unchunk(e){if(this._buffer.push(e),this._bytesReceived+=e.byteLength||e.size,this.progress=this._bytesReceived/this._size,isNaN(this.progress)&&(this.progress=1),this._bytesReceived<this._size)return;let r=new Blob(this._buffer,{type:this._mime});this._callback({name:this._name,mime:this._mime,size:this._size,blob:r})}   // @81646
_onFileReceived(e){be.fire("file-received",{...e,senderPeerId:this._peerId}),this.sendJSON({type:"transfer-complete"})}
sendText(e){const r=btoa(unescape(encodeURIComponent(e)));this.sendJSON({type:"text",text:r})}
```
- Note on `partition-received` (exact code @75291): `case"partition":this._onReceivedPartitionEnd(e)` passes the **whole parsed message object** and then does `sendJSON({type:"partition-received",offset:e})`. On the wire it is therefore `{"type":"partition-received","offset":{"type":"partition","offset":N}}`. The sender ignores `offset` (`case"partition-received":this._sendNextPartition()`). A native peer must accept either an integer or an object there.
- The sender reads the file with FileReader in 64,000-byte slices, sends each slice as a binary frame, and pauses after each partition of ≥1,000,000 bytes until the ack. It does not check `bufferedAmount`.
- The receiver keeps the whole file in memory as a Blob. Completion means `bytesReceived>=size`. An empty `mime` defaults to `application/octet-stream`.
- Files are sent one at a time from a queue: `_busy` stays set until `transfer-complete` arrives.
- Zero-byte files never complete. The sender sends one empty chunk, which the receiver ignores because of the `!!e.byteLength` check, so the sender waits forever.
- Each file in a multi-file selection gets its own header and its own save prompt. No file-count message is sent; the CasaOS-UI ancestor sent one, PeerDrop dropped it.

**Progress events.** `file-progress {sender: remotePeerId, progress}` fires on the receiver for each chunk. It fires on the sender when the remote's `progress` message arrives, and with `progress=1` on `transfer-complete`. The App keeps `tpps=[{senderId, progress}]` (@291269) and removes the entry when progress ≥1. `PeerNode` draws a progress ring around the matching peer.

**Saving received files** (@290951):
```js
_=A=>{let D=A.detail,L=o.value.find(X=>X.id===D.senderPeerId);if(L&&(D.senderName=L==null?void 0:L.label),navigator.userAgent.toLowerCase().indexOf("zima")>-1){const{name:X,blob:V}=D;V==null||V.arrayBuffer().then(y=>{(k=window.ipcRenderer)==null||k.invoke("device.fileDrop.saveFile",X,y)})}else s.value.push(D)}
```
- In the Zima desktop client (UA contains "zima"), the file is auto-saved through Electron IPC `device.fileDrop.saveFile(name, ArrayBuffer)` with no prompt. The save location is chosen by the desktop app and is unknown.
- In a normal browser, the file is queued in the ReceivedFilesDock. **Save** calls `FileSaver.saveAs(blob,name)` (@101169), which is an anchor download with an object URL revoked after 40 s. **Ignore** discards it.
- Nothing is saved to the NAS. There is no `/DATA/...` path anywhere.

### Feature inventory

All UI strings live in the compiled vue-i18n object `ho` (@292541). The en_us text is listed below, with zh_cn in brackets.

1. **Page header** (top-left): title `$t("Peer Drop")` = "Peer Drop" (文件闪送), followed by the hard-coded, untranslated "Test version: 0.0.16" (@289767).
2. **Background / self card** (`DropBackground` @96711):
   - Two animated ripple circles (CSS keyframes `inner-ripple-552e7e04`, `outer-ripple-552e7e04`).
   - A centre "File drop icon" (blue radar svg).
   - "PeerDrop" (文件闪送) and **this device's display name** from `display-name.message.displayName`.
   - The subtitle "Drop files to another device anytime, anywhere" (随时随地，传输文件), hidden below the md breakpoint.
3. **Peer map** (`PeersSquare` @93017):
   - On desktop (`(min-width: 768px)`, and the UA is not Firefox or QuarkPC), peers are placed on two concentric rings using CSS `offset-path` (`#peer-r1`, `#peer-r2`). The inner ring holds list indices 0,1,5,8,9 and the outer ring 6,3,2,4,7. Positions come from `updateNodePath` (@106886), so **at most 10 peers are shown** in ring mode.
   - Otherwise peers are shown in a 2-column grid with all peers at 75% scale.
   - Peers are hidden while the window is being resized (debounced 200 ms, maxWait 400 ms).
   - Each node (`PeerNode`) shows a device-type icon, the label, a progress ring during a transfer, a hover highlight and a drag-over highlight.
4. **Send files to a peer** (`files-post` @93642):
   - **Click** a peer node to open the native file picker (multiple, accept `*`, no directories). The selected files are sent to that peer.
   - **Drag and drop** files onto a peer node. The target is read from the hovered element's `data-peer-id`, then the files are sent.
   - Dropping outside a node with no earlier click target throws an error (`peers[undefined]`) and nothing is sent.
   - A received file's sender label also appears in the dock.
5. **Receive files** (`ReceivedFilesDock` @101004), a bottom bar that shows the first file in the queue:
   - "Save file from {n}:" (保存来自于 {n} 的文件:) followed by the filename, where n is the sender's label.
   - Buttons **Ignore** (忽略) and **Save** (保存).
   - Files queue up and are handled one at a time.
   - In the Zima desktop app, files are auto-saved through IPC instead (see Realtime).
6. **Transfer progress**: a ring on the remote peer's node, on both sender and receiver.
7. **Toasts** (PrimeVue Toast, `severity:"info"`, `life:3e3`, @291506), with two hard-coded English messages:
   - "Connection lost. Retry in 5 seconds..." when the socket closes.
   - "File transfer completed." on the sender after each file.
8. **Tip panel** (`TipPanel` @105287):
   - A round help/plus icon button at the bottom-right.
   - The panel opens automatically 820 ms after mount if the peer list is empty (@290089), and closes when a peer joins. It has a close (×) button.
   - Content: heading "Access the following address with another device" (使用其他设备访问如下地址). A "Local Area Network Access" (局域网链接) box shows `document.location.host`. A "Remote Access" (远程访问) box has the links "MacOS Client" (MacOS 客户端) and "Windows Client" (Windows 客户端), which download the Zima desktop installers through the hidden iframe `#filePanelHiddenDownloader`.
9. **Peer list maintenance**:
   - Only the first `peers` message updates the UI list (`be.off("peers",d)` inside the handler @290636). Later lists after a reconnect are not applied, though PeersManager still refreshes connections.
   - `peer-joined` adds a node, or replaces it if the id already exists (buggy no-op `L=D`).
   - `peer-left` removes the node.
   - `display-name` removes self from the list and re-lays out the nodes.
10. **Identity persistence**: localStorage `peerId` is reused on reconnect.
11. **Language**: en_us and zh_cn, from `localStorage.lang` or the browser language.
12. **Dead or debug code**:
    - Mock mode `c()` builds 10 fake "macOS N" peers (`ob` @107583). It is gated by a constant `false`.
    - Unused i18n template keys: `title` "Vue3 WebUI Template", `logoDescription`, `helloworld`, `count`, `editFileToTestHMR`, `checkFileToGetStarted`, `homeInfo`, `otherInfo`.
    - Text send/receive is in the protocol only (`send-text` is listened for at @79410 but never fired; `text-received` is fired at @76861 with no listener).
    - `/v2/local_storage` is used only for the `getDiskInfo` probe. There is no save-location picker, no disk or mount UI, and no history, settings or rename screen.

There are no context menus, settings or history screens, and the display name cannot be renamed from the UI.

### Hard parts

1. **WebRTC interop with browser peers.** The Rust client needs a full WebRTC data-channel stack (webrtc-rs, or libdatachannel through `datachannel-rs`) with unified-plan SDP, DTLS and SCTP. It must take both roles:
   - **Caller** toward everyone in the `peers` list it receives: create channel `"data-channel"` (ordered), create an offer, trickle ICE.
   - **Callee** for browsers that join later: accept an offer from an unknown `sender`, answer, take the channel from `ondatachannel`.

   Signaling JSON must match exactly: `{type:"signal",to,sdp:{type,sdp}}` and `{type:"signal",to,ice:{candidate,sdpMid,sdpMLineIndex,usernameFragment}}`.
2. **ICE realities.**
   - Only `stun:stun.l.google.com:19302` is configured and there is no TURN, so peers behind symmetric NAT or off-LAN often fail, with no relay fallback. The browser's WSPeer is a stub.
   - Chrome and Safari hide host candidates behind mDNS `*.local` names. The Rust stack must resolve mDNS candidates, or LAN peers may only connect via srflx.
   - Browsers apply ICE candidates that arrive before the remote description because their operations queue serializes them. A Rust stack must **buffer remote candidates until `set_remote_description` has completed**.
3. **Data-channel framing compatibility.**
   - Control messages must be **text** frames (the browser checks `typeof data!="string"`). Chunks must be **binary** frames of ≤64,000 bytes.
   - Implement the partition/ack flow control: after ≥1,000,000 bytes, send `partition` and wait for `partition-received`.
   - Accept the malformed `partition-received.offset` (an object).
   - Send `progress` floats at least every 1%, then `transfer-complete`.
   - Handle files one at a time.
   - Zero-byte files deadlock browser peers. When a Rust receiver gets `size:0`, it should reply `transfer-complete` right away. A Rust sender should skip empty files or warn.
   - Browsers assemble the whole file in RAM, so very large sends to a browser may fail on memory. A Rust receiver should stream to disk instead.
4. **Stale or renegotiated connections.**
   - Browsers never delete an `RTCPeer` on `peer-left` (@80000). When a Rust client reconnects with the same id, its new offer may hit the browser's old RTCPeerConnection (renegotiation on a dead transport) until that PC reaches `failed`.
   - A browser caller re-dials on `disconnected`/`failed` by sending a fresh offer on the existing PC, which adds a new data channel. The Rust side must accept re-offers on an existing PC and switch to the newest channel, and should retry its own offer with a timeout.
   - There is no glare handling.
5. **Device naming.** The name comes from the server's User-Agent parsing. A native client must send a realistic UA header on the WS upgrade, for example a Windows or macOS desktop UA, to get model `desktop` and a meaningful `displayName`. Otherwise it may appear as " " or under a generic name. Duplicate names get `_N` suffixes.
6. **Identity and the 10-peer cap.**
   - Persist the `display-name.message.id` and send it as `peer=`. Optionally keep the `peerid` cookie from the upgrade response (CasaOS v1 behaviour).
   - A new id on every launch fills the server's 10-peer table and pushes out other devices' records.
   - Ring mode in browsers shows only 10 peers.
7. **Auth over the WebSocket.**
   - The token goes in `?token=` (raw, not URL-encoded). The `Authorization` header may also work (uncertain).
   - A failed upgrade gives no 401 handling in the browser, which simply retries every 5 s. The native client should refresh via `POST /v1/users/refresh` before connecting and when the upgrade returns 401.
   - Reply `pong` to every `ping`.
8. **The text feature is invisible to browser users.** The browser UI never shows received `text` and cannot send it. Text interop is only useful between native clients (base64 of UTF-8 bytes).
9. **Save destination.** Browsers prompt Save or Ignore. The Zima Electron app auto-saves through `device.fileDrop.saveFile`. A native client chooses its own folder; mimicking Electron's location is uncertain.

### Unresolved

- **uncertain:** whether the ZimaOS 1.5.3 closed-source service on :37813 (`/v2/filedrop/ws`) behaves like CasaOS v1 `ConnectWebSocket`:
  - message shapes, the `peers` list excluding self, `display-name.message.id`
  - the 30 s `ping` broadcast, global (not IP-grouped) discovery
  - the 10-peer DB cap, UA-based naming, the `peerid` cookie, broadcast of messages without `to`
  - The client code is consistent with all of these.
- **uncertain:** whether `/v2/filedrop/ws` accepts the `Authorization` header as well as `?token=`, and whether the gateway or the service validates it (the CasaOS-Common extractor checks the header first, then `?token=`).
- **uncertain:** the purpose of `GET /v2/local_storage/disk/info` at mount. It is inferred to be an auth probe that triggers refresh or login; its result is unused.
- **uncertain:** the save location and behaviour of the Zima desktop client's `device.fileDrop.saveFile` IPC. ZimaClient source is not available (only a README).
- **uncertain:** how "Remote Access" peers connect when they are outside the LAN. The panel only offers desktop-client downloads, and with STUN only, cross-NAT transfers may fail.
- **uncertain:** the response shape of `GET /v2/filedrop/peers` on v2. The spec says `PeerModel[]` with snake_case fields. CasaOS v1 wraps it in `{success,message,data}` and adds `online`. PeerDrop never calls it.
- **uncertain:** whether the server ever sends `rtcSupported:false` (always `true` in v1) or a `kickout` message (commented out in v1).
- The `laptop-DSZgVpmp.svg` icon is missing locally (image only). The server never sends model `laptop` in v1, so it is rarely shown.
