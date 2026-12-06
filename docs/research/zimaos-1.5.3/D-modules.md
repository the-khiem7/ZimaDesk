# D-modules: ZimaOS v1.5.3 built-in web modules (Files, PeerDrop, ZVM)

Scope: static analysis of the downloaded bundles only. No ZimaOS API call was made in this pass.

Conventions
- `M` = `<research-root>\modules`, `W` = `...\zimadesk-research\work`.
- `file@N` = character offset N inside a minified single-line bundle (the bundles have no line breaks). Offsets are those used by the earlier work files and by `W\ctx2.ps1` / `W\sub.ps1` (`sub.ps1 <module\file> <offset> <len>` prints the text).
- "Verified" = read directly in bundle code. "Inference" = deduced, not seen in code. "uncertain" = resolution not proven.
- Route table: `...\probe\routes.json` (prefix to backend port). Relevant: `/v2_1/files`, `/v2/file`, `/v2/folder`, `/v2/pin`, `/v2/share`, `/v2/trash`, `/v2/migration`, `/v3/file`, `/v2/filedrop` all -> 37813; `/v2/files` -> 42055; `/v2/virt_management` -> 36447; `/v2/local_storage` -> 37819; `/v2/users`, `/v1/users` -> 37815; `/v2/message_bus` -> 38317; `/v2/backup` -> 46617.

Common client layer (all three modules, verified)
- Same auth code is copy-pasted in each bundle. Files: `M\icewhale_files\main-DmNt7h4-.js@334707-336500`. PeerDrop: `M\icewhale_peerdrop\index-D9YU4Wn_.js` (lines 193034-194770 of `W\pd\r4.txt`). ZVM: `M\zimaos_zvm\index-DPmpJ2hv.js@80399`.
- Token store: `localStorage` keys `access_token`, `refresh_token`, `expires_at` (and `user` removed on logout). The modules are served same-origin from the main UI, so they share the main UI's localStorage and tokens.
- Request interceptor: `headers.Authorization = <raw access_token>` (no `Bearer` prefix).
- 401 handler: single-flight `POST /v1/users/refresh` body `{refresh_token}`; success check `data.success == 200`; new tokens at `data.data.access_token|refresh_token|expires_at`; failed refresh clears tokens and redirects to `/#/login?redirect=<url>`; queued requests are replayed with the new token. 401 on `/users/register` is excluded.
- OpenAPI-generated clients (axios, `DUMMY_BASE_URL`), each with its own `BASE_PATH`. Swagger "NOAUTH" marks (no security scheme in the generated code) do not change anything: the shared interceptor still attaches `Authorization` to every request.
- Inference: a Rust client needs one HTTP layer with raw-token header + the refresh flow, plus a helper that appends `?token=` for the URL-only cases listed below.

---------------------------------------------------------------------

# 1. Files module (`icewhale_files`, entry `main-DmNt7h4-.js`)

## 1.1 Client layer
Verified:
- Base paths: `Sg="/v2_1/files"` (`main@607091`), app management `/v2/app_management` (compose usage check for migrate), local storage `/v2/local_storage` (storages, mount/umount, raid, disk), users `/v2/users` (samba users, events), search `/v2/search` (`main@2474342`, `main@2482184`), legacy `/v2` file API is NOT used by Files (only by ZVM, see section 3).
- Auth: header `Authorization: <token>` on all axios calls (interceptor above).
- Token in query string (browser cannot set headers for these):
  - Preview and download: `GET /v3/file?token=<access_token>&files=<comma-joined paths>&action=preview|download` (`main@1712442`, function `nhe`). Download is started by pointing a hidden `iframe#iframe-downloader-wrapper` at that URL (`main@1713110`, function `r8`). Multi-select passes all paths in `files=` (inference: server zips when more than one or when a folder; not seen in client code).
  - Thumbnails: `GET /v2_1/files/thumbnail?path=<encodeURIComponent(path)>&token=<t>&type=thumbnail[&tempId=..]`; if the list item has `extensions.thumbnail` (a URL) then `<url>?token=<t>` or `&token=<t>` (`main@1712829`, function `gT`).
  - PeerDrop websocket and video/image/pdf viewers: see their sections. Video player (Artplayer) and image/pdf/doc viewers import the URL builder from main (inference; the viewers contain no `token=` of their own, `VideoPlayer-D8D7Ykgb.js` has none).
- Upload uses header auth, not query token (`main@2315200`).
- Direct-upload fast path (verified, odd): before uploading, the client does `GET //<hostname>:9527/` with Authorization; expected JSON `{tb_ipv4:[ip...], port}`. For each ip it tries `GET //<ip>[:port]/v2/health/dependencies`; if the body is `"OK"` the upload URL becomes `//<ip>[:port]/v2_1/files/file/uploadV2` and chunk size becomes 25 MiB (`main@2313059`, function `nTe`). Skipped when the host starts with `169.` (link-local). This is optional: the normal URL is `/v2_1/files/file/uploadV2`.
- Realtime: socket.io, see 1.3.

## 1.2 Endpoint catalogue
Source for the full generated list: `W\ops_icewhale_files.txt` (offsets in last column). Call-site proof: `W\usage_files.txt`. "Used" means a UI call site was found. Bases: `F=/v2_1/files`, `L=/v2/local_storage`.

Browsing, folders, files
| Method | Path | Used by / fields |
|---|---|---|
| GET | F/file | list folder. Query `path,index,size,sfz,sort,direction`. UI calls `(path,0,10000,"true",sort=name,direction=asc)`. Response `{content:[{name,size,is_dir,modified,sing,thumb,path,type,extensions{pin,shared,share_id,thumbnail,size,used,health}}]}` (`main@2628600`, usage_files). Dot-files are filtered client-side. |
| GET | F/folder | folder info, query `path,size`; response array. Used by ZVM for free space (`[0].free`). |
| POST | F/folder | create folder, body `{path}` |
| PUT | F/folder?path= | rename folder, body `{new_path}` (full path) |
| DELETE | F/folder | body requestBody (not used by UI) |
| PUT | F/file | save text file, body `{path,content}` (code editor and markdown editor) |
| GET | F/file/download?path= | read text content for editors; response `data.data` = string (not a binary download) |
| POST | F/file | create file (generated, no UI call) |
| DELETE | F/file | permanent delete, body = JSON array of paths (`cp.deleteFiles(paths)`) |
| DELETE | F/file/trash | move to trash, body = array of paths; success check `data.result==="success"` |
| POST | F/file/stats | body array of paths; response `data.data[{total_item,total_size}]` (import/migrate preview) |
| POST | F/mediainfo | "Get info", body = selected paths; response is streamed text (`responseType:stream`, lines split on newline) |
| GET | F/file/search | search feature flag, `data.data.status=="enabled"` shows the search box |
| PUT | F/file/search?status= | toggle search (generated; no UI call) |
| POST | F/file/video/generate/image | generated, no UI call |
| GET | F/file/online?path= | generated, no UI call |
| GET | F/web/connect_cloud | sidebar: SMB + cloud mounts list |

Upload (see 1.2.1): POST `F/file/uploadV2` (used); legacy `GET/POST F/file/upload` (`checkUploadChunk`, `postUploadFile`, fields relativePath,filename,totalChunks,chunkNumber,path,file,chunkSize,currentChunkSize,totalSize,identifier) are generated but have zero call sites. `GET F/file/upload_info` unused.

Storage roots / sidebar
| Method | Path | Used by |
|---|---|---|
| GET | L/storages | `getAllStorages` -> storageList. Each item: `name,path,type,extensions{size,used,health}`. Types: System, Hdd, Ssd, Jbod, Other, Usb, Raid0/1/5/6 (enum `StorageAggrgationTypeEnum`). |
| GET | F/driver | cloud driver list for "Cloud, LAN or insert USB" menu; item has `name,icon,auth_url` |
| GET | F/pin | favorites. Item `{path,index,name,type:"pin",font}` |
| POST | F/pin | star a folder, body one pin object (index = max+1) |
| PUT | F/pin | reorder, body `{data:[pins]}` |
| DELETE | F/pin | unstar, body `{path}` |
| GET | F/share/permission?username= | non-admin users: their allowed folders list (replaces storage sidebar) |
| DELETE | F/file/storage?path=&force= ; POST F/file/storage/predelete?path= | generated; no UI call found |
Non-admin users (`userRole!=="admin"`) see only the permission list and trash; admin sees favorites, storages, LAN, cloud, shared (`W\D\layout.txt`, `base_store.txt`).

Copy / move / rename / delete tasks
| Method | Path | Fields |
|---|---|---|
| POST | F/task/copy, /task/cut, /task/duplicate, /task/decompress, /task/import, /task/migrate | body `{src:[paths], dst:"<dir>", user_select:"overwrite"|"skip"|"rename", retain_src_file:bool}`; `retain_src_file` is `retain` for migrate, `true` otherwise. Response `data.data` = task object (`id,visible,status,...`). The UI function `x` maps type: copy->copyFileOrFolder, move->cutFileOrFolder, duplicate->duplicateFileOrFolder, decompress->decompressFile, import->importFileOrFolder, migrate->migrateFileOrFolder (`main@2530200`). Duplicate always uses `overwrite`. |
| GET | F/tasks?visible=&order= | restore task list on load; `data.data[]` with `props{src,dst,...}`, `progress` 0..100 |
| DELETE | F/tasks | cancel and hide, body `{task_list:[ids]}`; ok when `data.message==="success"` |
| POST | F/task/retry | body `{task_list:[ids]}` |
| POST/PUT/DELETE | F/task, F/task/{id} | generated; no UI call |
Rename of a file/folder uses `PUT F/folder?path=` (`putFolderName`) for both. Conflict logic is client-side: before posting, it compares the destination listing with source basenames and shows Skip / Overwrite / Keep both (`main@2529868`). Free-space check client-side vs `extensions.size-used`.
Task statuses seen: `running, pending, calculating, failed, success, cancelled`; types `copy, move, duplicate, decompress, import, migrate`.

Trash
| GET | F/trash?filter=operable | list; items `{name,raw_path,deleted_at,...}` |
| GET | F/trash/stats?filter=operable | `data.data[].total_size` summed |
| POST | F/trash | restore, body = array of ids/paths from list (inference: item paths; shape not proven) ; success `data.result==="success"` |
| DELETE | F/trash | delete permanently, body array |
| POST | F/trash/empty | empty trash |
Tip text: files auto-cleared after 30 days (`trash.tip`).

Samba shares (folders shared out via SMB)
| GET | F/share | list all shares `[{name,path,permission[],tm}]` |
| GET | F/share/list?path= | one share for manage dialog |
| POST | F/share | create, body = array `[{path,name?,permission:[{user,read,write}],anonymous?}]` (right-click share sends `{path,anonymous:true}`) |
| PUT | F/share | modify, body one share object |
| DELETE | F/share/{id} (id=`extensions.share_id`) and DELETE F/share?path= | stop sharing |
| GET/PUT | F/share/samba, F/share/samba/features | service/feature status; no UI call found |
| GET/POST/PUT/DELETE | `/v2/users/samba/user` | Samba members; "Create new member" dialog (name, password) |

Public share links (not HTTP links to the NAS: BitTorrent-style P2P)
| POST | F/torrent/precreate | body `{file_paths:[...]}` -> `{info_hash,file_list[{path,size}],file_count,primary_file_name,share_status}`; error text "can't share empty directory" |
| POST | F/torrent?infohash= | start seeding; status becomes `seeding` |
| GET | F/torrent | list links; UI hides `share_status==="valid"`... see Unresolved |
| PUT | F/torrent/{info_hash} | stop sharing |
| GET | F/torrent/{info_hash} | generated; no call |
Link URL built client-side: `https://share.zimaspace.com/#/r/<info_hash>` (`main@1768792`). Status values: Sharing(seeding), Invalid, Partially invalid, Valid. Recipient side is an external web page, out of scope.

LAN / cloud mounts
| POST | F/connect | SMB mount. Body `{host, username, password}`; guest = `{host, username:"guest", password:""}`. Host is the part before the first `/` of the typed address (user types after the fixed `smb://` prefix). Response `data.data.mount_point` (under `/media/...`). Client stores `{host,guest,username,password}` in `localStorage.networkStorage` in plain text. |
| GET | F/connect, F/web/connect_cloud | lists; types Smb, Drive, Dropbox, Onedrive, Adrive |
| DELETE | F/connect/{id} (`extensions.id`) | disconnect SMB |
| DELETE | F/cloud/{name} | disconnect cloud |
| GET | F/cloud | no UI call |
| GET | F/recover/{type}/ (NOAUTH) | OAuth redirect target for cloud drives; the client opens a popup (500x700) at `driver.auth_url` with `${HOST}` replaced by `encodeURI(origin)` and, if needed, `redirect_uri=http%` rewritten to `https%` (`main@2623800`). The server then emits socket event `casaos:file:recover`. |
| NFS | no NFS UI or endpoint found; `lanStorage` text only supports `smb://` (verified in i18n `lanStorage.addressTip`). |
| POST/PUT/DELETE/GET | L/mount (`mount,umount,updateMount,getMounts`) | USB eject path: `umount(path)` via sidebar "Disconnect" for USB (`W\D\import_store.txt`). L/raid, L/disk, L/storage generated; no Files UI call. |
Migration endpoints `F/migration/*` and `/v2/migration` exist but the Files UI never calls them (usage_files hits=0 for all); data "Migrate" in the UI is `POST F/task/migrate`. Pre-check before migrate: `POST /v2/app_management/web/compose/path {path_list}` and `POST F/web/path/check [paths]`; reply `data.used` + reason shows "being used by {name}".

Search
| POST | /v2/search/file | body `{keyword, dir, cursor}`; response `data.data{hits[{_source{name,dir,is_dir,hl_name,hl_content,...}}],total,cursor}`; path = `${dir}/${name}`; debounce 800 ms; history in `localStorage.search_history` (3 entries) |
| GET | /v2/search/stats | `data.data{status,support_ai}`; "AI recognizes / The image includes results" strings |
| GET | /v2/search/ping | no call |
Backend is a separate indexer (Elasticsearch-like `_source`, `hl_` highlight fields; inference).

History
- `GET/POST/DELETE F/file/history`, `DELETE F/file/history/{id}`: generated, zero call sites in Files UI (file history API unused).

Compress/decompress
- Only decompress: `POST F/task/decompress` (SimpleViewer "Decompress" button for archive types, context action on archives) and legacy `POST F/file/compression`, `GET F/file/compression` unused. No "compress" UI. Archive types include `.001` split-zip handling (`$l` function).

Torrent/download tasks
- No general torrent downloader or URL download in Files. The only "torrent" is share-via-link (above). ZVM has an OS-image downloader (section 3).

Previews (viewer chunks, `M\icewhale_files`)
| Viewer | Chunk | Notes |
|---|---|---|
| Image | `ImageViewer-zxC3DyQb.js` (1.6 MB) | client-side decoding incl. PSD parser and an emscripten FS (likely HEIC/RAW-ish wasm; uncertain which formats) |
| Video | `VideoPlayer-D8D7Ykgb.js` | Artplayer; plays the `/v3/file?action=preview` URL (inference); no HLS/transcode client logic found (`hls` only in unrelated chunks) |
| Audio | `AudioPlayer-BfDvj-xP.js` | 153 bytes, an empty stub component |
| PDF | `PdfViewer-C-tbT7wt.js` | pdf.js (2.8 MB), worker via postMessage |
| Word | `DocViewer-D2SXu3OQ.js` | client-side docx rendering |
| Excel | `ExcelViewer-DgGOh196.js` | x-spreadsheet style editor, read mode |
| Code/text | `CodeEditor-Chd8gXKc.js` | loads via `GET F/file/download?path`, saves `PUT F/file {path,content}`; prompts "save or don't save" |
| Markdown | `MarkdownViewer-rdAFW1Ve.js` | same load/save as code |
| HTML | `HtmlViewer-XcHAu_Qw.js` | `<iframe sandbox="allow-same-origin allow-scripts allow-popups allow-forms">` |
| Other | `SimpleViewer-BuRE7qb3.js` | icon + Download / Decompress buttons |
Viewer dispatch is by extension via `aa()` and the map in `Viewer-OVMs71n_.js`; standalone route reads `?path=` (`Viewer-OVMs71n_.js`). Video thumbnails: no client call; thumbnails come from `GET F/thumbnail` (server generates; `POST F/file/video/generate/image` is unused).

### 1.2.1 Upload protocol (verified, `main@2313059-2322000`)
- `POST /v2_1/files/file/uploadV2`, `multipart/form-data`, `Authorization` header. Default chunk size 10 MiB (`e1`); with the 9527 fast path 25 MiB; then field `chunkSize=<bytes>` is added to tell the server (omitted when 10 MiB).
- Form fields: `path` (destination folder), optional `rename` (empty value; present when the user chose Keep both), optional `chunkSize`, then one or more `file` parts.
- Small files (< chunk size) are batched into one request: each part is `file` with filename `"<relativePath>:<size>"`. A batch is flushed at about chunk-size bytes (+300 bytes per file) or 5000 files. Names are sanitized (control, zero-width, NBSP replaced with `~`).
- Large files are cut into chunks; each part is `file` with filename `"<relativePath>:<n>/<total>/<totalSize>"` where n is 1-based. Chunks of one file are independent POSTs (sent in parallel).
- Concurrency: up to 3 upload tasks (`kz`), up to 5 in-flight request groups (`tx`, `bv`). Files in a batch are sorted by size then numeric name. Files above 1 GiB are first read into an ArrayBuffer per chunk.
- Relative path preserves folder structure for "Upload folder" (`webkitRelativePath`) and directory entries are enumerated 5000 at a time (`dirEnum.getNext(5000)`).
- Progress: axios `onUploadProgress`, Kalman-filtered speed. Cancel: axios CancelToken per request; no server-side abort call.
- Resume: none in uploadV2 (inference: failure marks task failed, user retries whole file). The older chunk-check endpoint `GET /file/upload` (`checkUploadChunk`) is unused.
- Response parsing: none needed; after success the UI inserts a placeholder row and refreshes the folder.

## 1.3 Realtime
Verified (`main@336555`, `W\D\files_events.txt`):
- `socket.io` client (`transports:["websocket"]`, path `/v2/message_bus/socket.io`, `reconnection:true`, 5 attempts, delay 1-5 s, `multiplex:true`), origin = `ws(s)://<window.location.host>`. No token or query is sent in the visible connect options (uncertain whether the server enforces anything; a Rust client should still try to connect without auth first). Protocol version likely EIO=4 (uncertain; bundle shows engine.io v4-style `pingTimeout/maxPayload`).
- After connect Files emits `room:join` with payload `"task"`.
- Publish helper: `POST /v2/message_bus/event/casaos-ui/<name>` with the payload (unused by Files UI).
- Events received (`socket.on(name, fn)`; event payload shape `{Name, Properties:{key: string}}`, where many values are JSON-encoded strings):
  - `task:update` Properties: `task:id, task:status, task:err_msg, task:finished_utc, task:progress (0..100), task:processed_item, task:processed_size, task:total_item, task:total_size, task:speed, task:visible, task:props (JSON with Detail[{Dst}])`. Drives the task panel, refreshes the list on `success`, shows toasts for copy/move/duplicate/decompress/import/migrate (`main@2525200`).
  - `casaos:file:operate` Properties `file_operate` (JSON `{data:[{type,finished,status:"FINISHED",...}]}`) and, for decompress, `type, path, target_path, status:"end"`.
  - `casaos:file:recover` Properties `mount_point` (JSON string) after cloud OAuth.
  - `local-storage:disk:added` (Properties `mount_point`, `tran` "usb"|other), `local-storage:disk:removed`, `local-storage:storage_status` (Properties `data` JSON with `action:"ADDED"`, `volume`), `disk:space:change`, `raid:create-end`, `raid:delete-end`, `usb:removed`: refresh sidebar and show "new device discovered / migrate" toast. Mount path normalization: `/DATA/.media` or `/var/lib/casaos_data/.media` -> `/media`.
  - `pin:delete`: refresh favorites.
- No websocket other than the message bus in Files. `EventSource` appears only in an editor chunk (`index-B_XBCWB-.js`) and is unrelated.

## 1.4 Feature inventory (English i18n; source `W\files_en.json`, `W\D\i18n_scope.txt`)
- Shell: title "Files", "Back to Zima Dashboard"; left sidebar: Favorites (Starred, "Right-click folder to star it"), Storage (Available, External, Eject, Read Only), LAN Storage, Shared, Trash; "Cloud, LAN or insert USB" add menu (driver list + "LAN Storage"); "Zima Client" promo.
- File list: grid/list ("Show as icons"/"Show as list"), columns Name/Size/Date Modified/Type, sort, empty state "It's empty here.", drop zone "Drag here to upload", error "Oops! Something went wrong...", Back/Forward, Refresh, Select all, Invert.
- Context menu (single file/folder): Download, Copy path (folders), Get info, Migrate, Copy, Duplicate, Cut, Rename, Star / Unstar (folders, admin), Share via samba / Manage samba share (folders, admin), Move to trash, Delete permanently (`W\D\filemenu.txt`). Multi-select: Download, Get info, Migrate, Copy, Duplicate, Cut, Move to trash, Delete permanently. Background menu: New folder, Paste n items, Select all, Upload files, Upload folder, Refresh. Read-only folders show "This folder is read-only."
- Action bar buttons: Share to others, Download, Duplicate, Cut, Copy, Paste, Delete, Upload; "Share via link", "Share via samba".
- Dialogs: LAN Storage connect (Server Address `smb://`, Connect as guest, Username, Password, show/hide password, errors); Share via samba (Folder name, Path, Permission read / read & write / remove, Add member, Create new member, "How to configure sharing", Windows Explorer / macOS Finder tips); Share via link (Preparing files, Create sharing link, Copy link, Manage share links, tips on 2GB web limit and file change invalidation); Conflict (Skip / Overwrite / Keep both); Get info (media info); Task panel ("Tasks", "Tasks completed", "Tasks error", "Cancel all and clear", Retry); Import/Migrate wizard (From / To, Select a source, Select a destination, "Retain the original files", Conflict, Import, Migrate, USB / LAN storage / Cloud, verification report with Quantity, Capacity, Started, Finished, Duration); Upload panel (Scanning, Uploading, Upload error, Upload completed, Upload interrupted, Cancel all, Clear and close).
- Search: "Search" / "Search all", History, results with Name/Location/Type/Size, AI image results.
- Trash page: Deleted time, Validity, Put back, Empty trash, Delete permanently, 30-day tip.
- Shared page (`/share`): list Name/Members/Count/Size/Share date/Status/Link; menu Manage Share, View location, Stop sharing.
- Viewers: Previous/Next, Zoom in/out, Rotate left/right, Reset, Save, Don't save, Decompress, Download, Close.
- Folder-name rules: no trailing space, no `% ? # /` (`toast.folderNameError_*`).

## 1.5 Hard parts for a native Rust client
1. Token-in-query URLs for preview, download (iframe), thumbnails: a native client can use headers instead where the server accepts them (uncertain: `/v3/file` and `/thumbnail` may only accept `?token=`; test needed with GET only). Keep the raw-token header and a `?token=` fallback; never log URLs with tokens.
2. Upload: implement the `file` part naming convention exactly (`rel:size` batches, `rel:n/total/size` chunks), `rename` flag, `chunkSize` field, parallel chunks, and re-assembly behaviour on server (unproven resume). The optional :9527 side channel can be ignored.
3. socket.io v4 over websocket without a documented auth; task progress arrives only by events, so polling `GET F/tasks` is a needed fallback.
4. Task/conflict semantics are client-side (name collision check, free-space check) and must be re-implemented.
5. Previews: PDF, docx, xlsx, psd/image formats are rendered in-browser by JS/wasm libraries; native client needs Rust equivalents (pdfium, image crates, docx/xlsx converters) or the server-rendered URL.
6. Search is a separate indexer service with cursor paging and highlight fields.
7. Public links are P2P (info_hash + `share.zimaspace.com`), requires the NAS to keep seeding; not a plain URL.
8. Cloud drives need an OAuth popup whose redirect goes to the NAS origin (`${HOST}`), i.e. a native client must open the system browser and wait for `casaos:file:recover`.
9. LAN credentials are kept in plain text in localStorage by the web UI; a native client should use the OS keyring.

## 1.6 Unresolved (Files)
- Exact body of `POST F/trash` (restore) and `DELETE F/trash`: array element type (path vs id) not proven. See `W\D\ops_other.txt` and `main@2391472`.
- `GET F/torrent` list filter: UI hides `share_status==="valid"` (a literal reading of `main@1766476`); meaning (valid = not yet shared) uncertain.
- Whether `/v3/file` accepts header auth, supports HTTP Range for video seek, and returns a zip for multi-select: not provable statically.
- Video transcode or HLS: no client-side evidence; `POST /file/video/generate/image` unused.
- `/v2/files` (port 42055) and `/doc/v2/files`: no Files-module call; role unknown (maybe the "Zima client" mount service).
- `/v2/backup` is not referenced by these three modules.
- NFS: no support found; verify in main UI if desired.
- Which image formats the ImageViewer decodes via wasm (uncertain).
- Request/response models for `F/file/stats`, `F/mediainfo` beyond fields above.

---------------------------------------------------------------------

# 2. PeerDrop module (`icewhale_peerdrop`, `index-D9YU4Wn_.js`)

## 2.1 What it is
Verified: a Snapdrop/PairDrop-style Vue 3 page ("Test version: 0.0.16", i18n `Peer Drop`, "Drop files to another device anytime, anywhere"). Devices that open the page on the same NAS appear as peers around a radar; the user clicks a peer or drops files on it. Files travel browser-to-browser over a WebRTC data channel; the NAS only does signaling (`W\pd\r1.txt@72387-82235`). Zh name is 文件闪送. Footer panel: "Access the following address with another device" with "Local Area Network Access" (shows `location.host`) and "Remote Access" Zima client downloads (macOS, Windows installers on `zimaos.oss-accelerate.aliyuncs.com`).
It is NOT a NAS-to-peer transfer: files are not stored on the NAS.

## 2.2 Client layer
- Auth shared with main UI (same localStorage keys, same refresh code, `W\pd\r4.txt` 193034-194770).
- Only REST client used: `DiskMethodsApi.getDiskInfo` at `/v2/local_storage` (called once on mount; purpose uncertain, likely an auth probe). Other generated APIs (merge, mount, raid, storage) are unused.
- `GET /v2/filedrop/peers` (`getFiledropPeers`) exists in the Files-module OpenAPI (`F/filedrop/peers`, `F/filedrop/ws`) but PeerDrop does not call the REST peer list; peers come over the websocket.
- Token in query: websocket URL `ws(s)://<host>/v2/filedrop/ws?token=<access_token>&peer=<peerId>` (`W\pd\r1.txt@73426`). If host starts with `localhost` it substitutes a hard-coded dev IP `10.0.0.88` (dev leftover). `peerId` persists in `localStorage.peerId` and is replaced by the server-assigned id from `display-name`.

## 2.3 Endpoint catalogue
| Method | Path | Used by |
|---|---|---|
| GET (WS upgrade) | `/v2/filedrop/ws?token=&peer=` | signaling channel (main) |
| GET | `/v2/local_storage/disk/info` | on mount |
| GET | `/v2/filedrop/peers` | generated only, not called |
Rest of `W\ops_icewhale_peerdrop.txt` (merge, mount, raid, storage) is dead generated code.

## 2.4 Realtime: signaling protocol (verified)
Transport: one websocket, JSON text frames, `binaryType=arraybuffer`. Auto-reconnect after 5 s on close ("Connection lost. Retry in 5 seconds..."), reconnect on tab visible, client sends `{type:"disconnect"}` on `beforeunload/pagehide`.
Server -> client messages (`type`):
- `peers`: `{peers:[{id, name:{model, os, browser, deviceName, displayName}, rtcSupported:bool}]}` (initial list). Client creates a peer connection to every listed peer if `rtcSupported` and the local browser has RTCPeerConnection, else a no-op fallback class (relay path not implemented: `sendFiles()` empty).
- `peer-joined`: `{peer:{...same}}`, `peer-left`: `{peerId}`.
- `display-name`: `{message:{displayName,id,...}}` (own id and name; client stores `peerId`).
- `signal`: relayed WebRTC signaling `{sender:<peerId>, sdp:{type,sdp}|ice:<candidate>}`.
- `ping`: client answers `{type:"pong"}`.
Client -> server: `{type:"signal", to:<peerId>, sdp:<RTCSessionDescription>}` or `{..., ice:<candidate>}`, `{type:"pong"}`, `{type:"disconnect"}`.
Hardcoded model icons by `name.model`: PC/pc/desktop, laptop/notebook, pad/iPad/tablet, phone/iPhone/mobile.
WebRTC: `RTCPeerConnection({sdpSemantics:"unified-plan", iceServers:[{urls:"stun:stun.l.google.com:19302"}]})`; the caller creates a data channel `"data-channel"` (`ordered:true`) and an SDP offer; receiver answers; on channel close the caller reconnects. Needs outside STUN (Google) for non-LAN.

## 2.5 Data-channel framing (verified, `W\pd\r1.txt@74243-81964`)
- Text messages = JSON control, binary = file bytes.
- Sender: `{type:"header", name, mime, size}`, then chunks of 64,000 bytes; after every 1,000,000 bytes (a "partition") it sends `{type:"partition", offset}` and waits for `{type:"partition-received", offset}` before the next partition (flow control). Receiver reports `{type:"progress", progress:0..1}` when it advanced by >= 1 %, and `{type:"transfer-complete"}` after assembling the Blob. Sender then dequeues the next file.
- Text: `{type:"text", text:<base64(utf8)>}`.
- Receiver UI: dock "Save from {n}: <name>" with Ignore / Save; progress ring per peer. In the Zima desktop client (user agent contains "zima") it calls Electron IPC `device.fileDrop.saveFile(name, arrayBuffer)` instead.
- Server notification channel: `notify-user` event is fired locally only (toast).

## 2.6 Feature inventory
Peers radar (two rings, up to 10 slots, mobile grid), click-to-pick file, drag-and-drop onto a peer, received-files dock with Ignore/Save, per-peer progress ring, info panel with LAN address and Zima Client downloads, toast notices. No settings page.

## 2.7 Hard parts for a native Rust client
1. Full WebRTC stack (webrtc-rs) with ICE/STUN and data channels, compatible with browsers (unified-plan SDP, ordered channel, the partition handshake).
2. Interop of the signaling message set above, including `rtcSupported` handling and ping/pong.
3. Token in websocket query string.
4. Browser peers receive Blobs fully in memory (no streaming), so very large files are limited by browser memory (inference); Rust can stream.
5. Server-relay fallback is unimplemented in the web client, so native-to-native transfers still need WebRTC.

## 2.8 Unresolved (PeerDrop)
- Server behaviour on `peer` query value when absent, display name generation, peer scoping (same user vs same LAN vs all logged-in users) - not visible client-side.
- Why `getDiskInfo` is called (uncertain).
- Exact `display-name` payload keys beyond `message.displayName` and `message.id` (`W\pd\r2.txt` lines 290698-290718).

---------------------------------------------------------------------

# 3. ZVM module (`zimaos_zvm`, `index-DPmpJ2hv.js`, i18n title "Zima Virtual Machine")

## 3.1 Client layer
- Same shared auth/refresh code (`index@80399`).
- Bases: `/v2/virt_management` (VM, installation, images, pools), legacy `/v2` file API for the path picker and free space (`/v2/file`, `/v2/folder`, `/v2/pin`, `/v2/share` etc. generated `W\ops_zimaos_zvm.txt`), `/v2/local_storage` (`/storages` in picker).
- Message bus socket.io (`index@985979`): origin `ws(s)://<host>`, `path:/v2/message_bus/socket.io`, `transports:["websocket"]`, no explicit auth; used for image-download progress.
- Console websocket: `ws(s)://<location.hostname>:<port>` (no path, no token in query), noVNC RFB (`index@364657`, component `NoVNC`). `<port>` = `domain.devices.graphics[0].websocket` from the domain definition (`index@1023916`). When editing a VM the client resets `graphics(type=vnc).port=-1, websocket=-1` so libvirt auto-allocates.

## 3.2 Endpoint catalogue
Base V=`/v2/virt_management` (full list `W\ops_zimaos_zvm.txt`). "Used" = call site seen in the UI code.
| Method | Path | Used by / fields |
|---|---|---|
| GET | V/info | host info: used for `networks[{dev}]` (bridge options), `last_target_path`; polled when dialogs open. |
| GET | V/domain | VM list; refreshed every 10 s (`setInterval(...,10000)`). Item: `{domain{name,title,memory{value},vcpu{value},os,devices{disks[],interfaces[],graphics[{type:"vnc",port,websocket}]},metadata{"x-casaos":{source_file}}}, status, info{created_at}}`. `status` enum `DomainStatus` (verified in bundle): `no_state, running, blocked, paused, shutdown, crashed, pm_suspended, shut_off`. Other enums: `Firmware` = `efi|bios`; `DownloadTaskStatus` = `pending, downloading, completed, failed, paused`; `ImageStatus` = `noexist, downloading, complete`; disk `device` = `disk|cdrom`; TPM backend `passthrough|emulator` exists in the domain model (no UI). |
| PUT | V/domain/{name}/status | UI calls `setDomainStatus(name, action)` passing the bare action string as the request body (`index@904947`, `index@521000`). Enum `DomainAction` = `power_on, shut_down, reboot, pause, resume, force_off, force_reset` (`index@~165000` model enum). Whether axios sends it as JSON string `"power_on"` (Content-Type application/json) or an object is uncertain; a bare JSON string is the most likely reading of the generated code (`serializeDataIfNeeded(body)`). |
| DELETE | V/domain/{name}?graceful&purge | context menu "Delete", UI calls without query. |
| PUT | V/domain/{name} | edit settings: body = full domain minus `name`, `type`, `os.type`, disk `address`; fields changed by UI: `title`, `memory.value`, `vcpu.value`, CD-ROM disk (`device:"cdrom", source.file, target{dev:"hdc",bus:"sata"}, driver{name:"qemu",type:"raw"}`) or its removal, `devices.interfaces[0]`, `metadata["x-casaos"].source_file`. Allowed only when VM is `shut_off`. |
| POST | V/installation | create VM: body `{title, domain_memory:{value}, domain_vcpu:{value}, domain_interface:[iface], source_file, target_path, volume_size:{value}, firmware}`; response `data.data.name`; UI then calls power_on (`index@904947`). |
| GET | V/osim/images | OS image catalog (family Windows/Linux, os, version, edition, build, langCode, icon, default_configuration{memory,cpu,disk_size,boot}, status, task_id); also `GET V/osim/images/featured` (no call). |
| POST | V/osim/download | body `{image_id}` or `{http_url}` -> `{id}` |
| DELETE | V/osim/download/{id} | cancel |
| GET | V/osim/image/path?id=&url= | resolves downloaded local path; 404 means "not downloaded yet" |
| GET | V/osim/download, V/osim/download/{id} | generated, no call |
| GET | V/pool, V/pool/{uuid}/volume | storage pools and volumes (listed in store) |
| GET/PUT | V/web/domain/last | name of last opened VM (UI persists selection on click) |
| GET | V/web/domain | generated; UI uses `/domain` instead |
| POST | V/domain/{name}/key | generated "send key"; UI sends keys through the VNC client instead |
| GET/POST/DELETE | V/domain/{name}/disk[/{dev}] | generated; no call site found (no disk add/remove UI) |
| GET | V/domain/{name}/interface?filter | generated; no call |
Also used: `GET /v2/file` (path picker listing, `(path,1,1000,"false","name","asc")`), `GET /v2/folder?path` (free space `data[0].free`), `GET /v2/pin`, `GET /v2/local_storage/storages`.
Create form defaults: memory 4 GiB, vCPU 4, disk 10 GB, firmware `efi`, save to `/DATA/VM` (or `hostInfo.last_target_path`), network NAT = `{type:"network", source:{network:"default"}, model:{type:"e1000e"}}`, bridge = `{type:"direct", source:{dev, mode:"bridge"}, model:{type:"e1000e"}}`, none = `{type:"none"}`. Title max 50. Validation: memory >=0, vcpu >=1.
Missing from the UI (not found in this bundle): snapshots, hardware passthrough (USB/PCI), disk add/resize, multiple NICs, clone. Only endpoint-level hints exist for extra disks and keys.

## 3.3 Realtime
- socket.io events (Properties map string->string): `system-image:download-begin`, `system-image:download-progress`, `system-image:download-end`, `system-image:download-error`, keyed by `Properties["download:id"]`, with `download:progress` (percent), `download:dst` (final local path, sets image path), `message` (error). The UI matches `download:id` to the id returned by `POST /osim/download` (`index@995339-996601`).
- Console: raw VNC-over-WebSocket (RFB) via noVNC (`mt` class = RFB, `km` store). `scaleViewport=true`, background `#151515`; on unclean disconnect reconnects after 1 s; keyboard helper buttons send X11 keysyms through RFB `sendKey` / `sendCtrlAltDel` (Ctrl, Alt, Win toggles, ctrl-alt-del). Fullscreen toggle. Open VM in new tab (`/<name>/hide` sidebar param).
- The VM list is polled (10 s), not pushed.

## 3.4 Feature inventory (en_US, `W\zvm\en_US.json`)
- Sidebar: "Zima Virtual Machine" title, VM list with status dot, "Add VM", "Open in New Tab", toggle sidebar.
- Per-VM top bar: status, title, settings button (tooltip "Shutdown to modify settings" when running), more menu.
- VM context menu: Power On, Shut Down, Restart, Pause, Resume, Force Power Off, Force Reset, Delete ("Are you sure?" confirm, `{0} deleted.`).
- Console panel: Connecting / Connected / Disconnected states, big power-on button when off, resume button when paused, "Create a Virtual Machine" empty state, Full Screen / Exit Full Screen, "Toggle {0}" / "Press {0}" keyboard buttons.
- Select OS dialog: tabs Windows / Linux / Other, "Download OS image from URL" (Invalid URL, Downloading, Cancel), "Select OS image from ZimaOS Files" (supported types per boot image), "Custom Install".
- Create a Virtual Machine dialog: Installation Image ("Supports images in {0} formats"), VM Name, Save to (path picker with "Available: {0}", "Max: {0}"), Disk Size, Advanced Settings (CPU Cores, Memory, Network: NAT / Bridge to {0} / Custom / None, Firmware: BIOS / UEFI / Legacy).
- Virtual Machine Settings dialog: Title, Memory, CPU, CD-ROM (Mount / Eject, choose image), Network, "{0} Modifications" counter, Save/Cancel.
- Toasts: createVMSuccess/Failed, editVMSuccess/Failed, selectImageFailed, downloadImageFailed, getDiskSizeFailed.
- Image sources: ZimaOS curated catalog (`/osim/images`) or custom URL or file from storage (ISO / formats listed by `supportedFileTypes`).

## 3.5 Hard parts for a native Rust client
1. Console: noVNC protocol is plain RFB over a raw WebSocket on a separate port (libvirt websocket port) at the NAS hostname with no auth in the URL (verified: no token appended). Needs an RFB client (vnc-rs or custom) with a websocket transport, framebuffer rendering, keysym mapping, ctrl-alt-del, clipboard if needed. Port reachable only if the firewall allows it; may require a TLS terminator under https (the web UI switches to `wss` when page is https; the server side TLS capability is unknown).
2. VM definition is a libvirt-like JSON domain (nested `devices.*`). Edit uses read-modify-write of the full object with specific fields stripped (`name`, `type`, `os.type`, disk `address`, vnc ports reset), so the Rust types must round-trip unknown fields (use `serde_json::Value` or flattened extras).
3. Body shape for `PUT /domain/{name}/status` must be confirmed (action enum is known).
4. Image download progress arrives only via socket.io; poll `GET /osim/download/{id}` is an available fallback (generated endpoint, `NOAUTH`).
5. 10 s polling of `/domain` is the only list refresh.
6. Missing features (snapshots, passthrough) are not in v1.5.3 UI, so they are out of scope unless the API exists (not seen).

## 3.6 Unresolved (ZVM)
- Exact wire format of the `setDomainStatus` body (bare string vs object). See `W\zvm\seg_menu.txt` and `index@520951`.
- Response shapes for `V/info` beyond `networks[].dev` and `last_target_path`.
- `GET /v2/virt_management/web/domain?ascending` vs `/domain` use: UI uses `/domain`.
- Whether the VNC websocket port is auth-protected server-side (token) or open on the LAN; no token is sent by the client.
- Disk add/remove, `sendKey`, interface status endpoints: generated only; not exercised.
- `index@2` chunk set: ZVM is a single bundle (`index-DPmpJ2hv.js`, plus CSS and locale data inside).

---------------------------------------------------------------------

# Work files used (all under `W`)
`ops_icewhale_files.txt`, `ops_icewhale_peerdrop.txt`, `ops_zimaos_zvm.txt`, `files_ops.txt`, `files_en.json`, `usage_files.txt`, `D\*.txt` (base_store, taskstore, import_store, files_events, sharesamba, sharelink, filemenu, layout, i18n_scope), `pd\r1.txt` (signaling/RTC code), `pd\r4.txt` (auth), `zvm\seg_*.txt`, `zvm\en_US.json`. New helpers written in this pass: `W\ctx2.ps1`, `W\sub.ps1`.
