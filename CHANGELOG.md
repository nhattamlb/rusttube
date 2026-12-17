# Changelog / Nhật ký Cập nhật

All notable changes to **RustTube** (Windows 11 64-bit Edition) are documented in this file.

---

## [v1.3.17] — 2026-12-17

### 🇻🇳 Tiếng Việt
- **Sửa triệt để lỗi treo mạng / quay vòng vô tận khi bật Cloudflare 1.1.1.1 (WARP) hoặc chuyển đổi VPN:**
  - **Nhận diện tự động Cloudflare 1.1.1.1 / WARP (<0.1ms, không gửi gói tin):** Tự động ưu tiên định tuyến IPv6 riêng của từng phiên WARP (`2606:4700::/32`) khi giải mã `yt-dlp`, tránh tường chặn bot của YouTube trên IPv4 dùng chung (`104.28.x.x`) và loại bỏ độ trễ chuyển hướng `302` trên WebView2; đồng thời tự động chuyển dự phòng IPv6 nếu IPv4 trên VPN khác gặp chặn bot hoặc quá hạn.
  - **Hết treo vĩnh viễn tiến trình con `yt-dlp`:** Chuyển toàn bộ lõi gọi `yt-dlp` sang `tokio::process` bất đồng bộ có hạn chờ cứng (`--socket-timeout 8`, timeout 15–18s), đọc song song `stdout`/`stderr` chống nghẽn pipe và chủ động thu hồi tiến trình con + tệp cookie tạm ngay khi hết hạn.
  - **Tự làm mới kết nối tức thì khi gạt bật/tắt 1.1.1.1 giữa chừng:** Thay `HTTP_CLIENT` tĩnh bằng pool tự làm mới theo giao diện mạng (`connect_timeout 5s`, `pool_idle_timeout 20s`, tự thử lại 1 lần trên socket sạch khi gặp lỗi truyền tải), tự động xóa cache luồng cũ theo IP trước khi bật VPN, giới hạn tối đa 4 kết nối song song khi kiểm tra thông báo kênh, và tự cấp lại link phát ngay đúng giây đang xem mà không cần tắt mở lại app.

### 🇬🇧 English
- **Full Cloudflare 1.1.1.1 (WARP) & VPN Switch Resilience:**
  - **Zero-Packet WARP / Route Detection:** Automatically prefers WARP's dedicated per-session IPv6 (`2606:4700::/32`) for `yt-dlp` to bypass YouTube's bot wall on shared WARP IPv4 egress and eliminate WebView2 `302` redirects, with automatic IPv6 failover on bot-check/timeout errors.
  - **Bounded Async `yt-dlp` Execution with Explicit Child Cleanup:** Replaces blocking `Command::output()` with async `tokio::process` + `--socket-timeout 8` + 15–18s hard deadlines, concurrent pipe draining, guaranteed `start_kill()` + `wait()` reaping, and per-invocation disposable cookie cleanup.
  - **Instant Hot-Recovery on Mid-Session VPN/WARP Toggle:** Replaces static `OnceLock` HTTP client with a route-aware resettable `Client` pool (`connect_timeout 5s`, automatic single retry on transport errors), flushes stale IP-bound stream/region caches, caps background RSS concurrency to 4, and emits `network-changed` so active playback silently re-signs URLs at the exact current second.

---

## [v1.3.16] — 2026-12-17

### 🇻🇳 Tiếng Việt
- **Sửa dứt điểm lỗi đứng hình quay vòng spinner vô tận giữa video:**
  - Loại bỏ hoàn toàn cơ chế tự gọi `.pause()` lên chính luồng đang thiếu đệm (nguyên nhân khiến Chromium ngừng tải dữ liệu mạng và kẹt vòng lặp 5 giây vô tận); chuyển sang cơ chế **đồng bộ bất đối xứng (Asymmetric Companion Hold)** chỉ tạm giữ luồng đi kèm để luồng thiếu đệm luôn tải hết tốc lực và không còn bị lặp lại 1 giây âm thanh.
  - Bổ sung bộ **Tự Hồi Phục 3 Tầng (Dead-Socket Auto-Recovery)** sau `7 giây` đứng hình: (1) tự kết nối lại socket HTTP/2 ngay đúng giây đang xem, (2) tự hạ/đổi codec sang `H.264` hoặc `M4A AAC 140`, (3) tự gọi backend cấp lại link `googlevideo.com` mới tinh (`forceRefresh`) mà không làm mất mốc thời gian của bạn.

### 🇬🇧 English
- **Eliminate Infinite Mid-Video Spinner Deadlock & Add 3-Stage Auto-Recovery:**
  - Replaces dual-pause holding with Asymmetric Companion-Only Sync so starved `<video>`/`<audio>` elements are never paused while fetching from the network (keeping zero-rewind A/V sync without throttling Chromium).
  - Adds a 3-stage dead-socket/expired-URL watchdog after 7s of stalled playback: soft Range reconnect at exact timestamp -> automatic codec/M4A fallback -> silent backend signed-URL refresh (`forceRefresh`).

---

## [v1.3.15] — 2026-12-17

### 🇻🇳 Tiếng Việt
- **Sửa triệt để lỗi kẹt `0:00 / 0:00` không chịu phát (đặc biệt ở chế độ Chỉ nghe âm thanh):**
  - Gỡ bỏ deadlock khởi động trong `enterNetworkBufferHold()` (không còn tự gọi `.pause()` ngay lúc `readyState === 0` khi luồng vừa bắt đầu nạp, đồng thời thêm mốc thoát kẹt tối đa `5 giây`).
  - Khôi phục cờ `--autoplay-policy=no-user-gesture-required` cho WebView2 (và gỡ `MemorySaverModeAvailable` gây bóp bộ đệm âm thanh/video), giúp video tự động phát ngay kể cả khi giải mã mất hơn 5 giây.
  - Dời lệnh tua tiếp mốc đang xem dở (`resumeFrom`) sang sau `onLoadedMetadata`, hiển thị ngay tổng thời lượng thực của video và bổ sung cơ chế tự chuyển sang luồng dự phòng M4A AAC `140` (hoặc `H.264`) nếu luồng chính chậm quá `8 giây`.
- **Tăng tốc độ mở video nhanh gần gấp đôi (~3.5s):** Ưu tiên giải mã `visionos;player_skip=js` bỏ qua bước tải 2.5 MB `base.js` ở lượt đầu, vẫn giữ đủ 1080p/4K, Opus `251`, AAC `140`, chương video và phụ đề.

### 🇬🇧 English
- **Fix Permanent `0:00 / 0:00` Playback Deadlock (Especially in Audio-Only Mode):**
  - Guards `enterNetworkBufferHold()` so it never pauses `<audio>`/`<video>` at `readyState === 0` before initial playback begins, and adds a 5-second escape hatch on mid-stream holds.
  - Restores `--autoplay-policy=no-user-gesture-required` in WebView2 `additionalBrowserArgs` and removes `MemorySaverModeAvailable` media throttling.
  - Defers initial audio resume seeks until `onLoadedMetadata`, displays `initialDuration` immediately, and adds an 8-second stall watchdog that falls back to fast-seek M4A AAC (`140`) or `H.264`.
- **Nearly 2x Faster Stream Resolution:** Uses `visionos;player_skip=js` on the primary pass (~3.5s) while keeping full HD/4K, Opus `251`, AAC `140`, chapters, and captions.

---

## [v1.3.14] — 2026-12-17

### 🇻🇳 Tiếng Việt
- **Tích hợp AI Tự Động Sửa Lỗi (FreeLLM Auto-Doctor • Key ẩn an toàn • 0 MB RAM nền):**
  - Tự động liên kết ẩn với **FreeLLMAPI** trên máy kèm cơ chế **mã hoá XOR lúc biên dịch** (tuyệt đối không lưu key dạng chữ trong `.exe` hay GitHub).
  - Khi mở video gặp lỗi kỹ thuật, AI Auto-Doctor tự động phân tích lỗi (đã che sạch thông tin cá nhân) và điều khiển bộ công tắc sửa lỗi an toàn: dọn thư mục tạm & cache, cập nhật nóng `yt-dlp`, tự chuyển `player_client` (`ios`, `tv_simply`, `android_vr`, `web_safari`), tự đổi định tuyến `IPv4/IPv6`, hoặc bỏ qua cookie bị kẹt — rồi **tự động phát lại ngay lập tức**. Nếu FreeLLMAPI đang tắt hoặc mất mạng, tầng tự phục hồi Offline vẫn tự chạy dự phòng.
  - Bổ sung nút **`🤖 AI Tự sửa lỗi & Phát lại`** ngay trên màn hình báo lỗi xem video và bảng điều khiển **FreeLLM Auto-Doctor** (kiểm tra kết nối, quét log tự sửa, đặt lại cấu hình) trong Cài đặt.
- **Khoá cứng Sandbox Temp riêng cho `yt-dlp` (`%APPDATA%\rusttube\tmp`) & Bản sao Cookie tạm:** Ép biến môi trường `TEMP`/`TMP`/`TMPDIR` của `yt-dlp` vào thư mục riêng của ứng dụng và dùng bản sao `cookies_work.txt` khi đọc, triệt tiêu 100% nguy cơ lỗi `Permission denied` ở `C:\Windows\System32` trên mọi máy Windows.

### 🇬🇧 English
- **Embedded AI Auto-Doctor (FreeLLMAPI Integration • Hidden Key • 0 MB Idle RAM):**
  - Connects automatically to local **FreeLLMAPI** with a compile-time XOR-obfuscated fallback key (zero plain-text key in `.exe` or Git).
  - On playback extraction failure, automatically diagnoses sanitized errors via AI (with built-in offline heuristic fallback), applies safe whitelisted remediation actions (temp/cache cleanup, live `yt-dlp` update, dynamic `player_client` switching, IPv4/IPv6 toggle, broken-cookie bypass), and immediately retries playback.
  - Adds a 1-click **`AI Tự sửa lỗi & Phát lại`** button on the Watch error card and a dedicated **FreeLLM Auto-Doctor** control panel in Settings.
- **Isolated `yt-dlp` Sandbox Temp & Disposable Cookie Copy:** Routes `TEMP`/`TMP`/`TMPDIR` into `%APPDATA%\rusttube\tmp` and uses a temporary copy for `--cookies`, permanently eliminating Windows System32 `Permission denied` failures.

---

## [v1.3.13] — 2026-12-16

### 🇻🇳 Tiếng Việt
- **Sửa triệt để lỗi `Permission denied: 'C:\WINDOWS\system32\tmp*.tmp'`:** Đặt thư mục làm việc an toàn (`TEMP`) ngay khi khởi động `RustTube` và gắn `--no-cache-dir` + `.current_dir(temp_dir())` cho mọi tiến trình `yt-dlp` (phát video, tải xuống, tìm kiếm, đồng bộ cookie & tự cập nhật), ngăn chặn hoàn toàn việc `yt-dlp` kế thừa `C:\Windows\System32` khi app được gọi từ link ngoài hoặc khởi động cùng Windows.

### 🇬🇧 English
- **Fix `Permission denied: 'C:\WINDOWS\system32\tmp*.tmp'`:** Sets a safe working directory (`TEMP`) on startup and applies `.current_dir(temp_dir())` + `--no-cache-dir` across all `yt-dlp` invocations so Windows System32 inheritance never blocks stream extraction or downloads.

---

## [v1.3.12] — 2026-12-16

### 🇻🇳 Tiếng Việt
- **Sửa lỗi video tải lâu / kẹt `0:00 / 0:00` do định tuyến IPv6 (403 Forbidden):** Thêm `--force-ipv4` cho `yt-dlp` khi lấy luồng phát và tải xuống, giúp máy chủ GoogleVideo phản hồi tức thì (`~48ms` với Opus `251`) thay vì ký chữ ký theo IPv6 rồi bị từ chối `403`.
- **Tự động dự phòng khi luồng âm thanh gặp lỗi ở chế độ Chỉ nghe nhạc:** Khi đang bật **Chỉ nghe âm thanh**, nếu luồng audio chính bị lỗi, trình phát tự động chuyển sang track/luồng dự phòng thay vì đứng im ở `0:00`.

### 🇬🇧 English
- **Fix Slow Stream Loading & `0:00 / 0:00` Stall via `--force-ipv4`:** Forces IPv4 during `yt-dlp` stream resolution and downloads, avoiding GoogleVideo CDN `403 Forbidden` mismatches on IPv6-signed URLs and cutting Opus `251` first-byte latency to ~48ms.
- **Audio-Only Stream Error Fallback:** Automatically switches to an alternate audio track or playable stream when the primary audio stream fails in Audio-Only mode.

---

## [v1.3.11] — 2026-12-15

### 🇻🇳 Tiếng Việt
- **Bật hệ thống ghi Log lỗi chẩn đoán trên bản Release (`RustTube.log`):** Khắc phục tình trạng tệp nhật ký `RustTube.log` luôn trống `0 byte` trên bản cài đặt chính thức bằng cách ghi nhận các cảnh báo/lỗi phát video, tải xuống và đồng bộ với giới hạn xoay vòng `512 KB` siêu nhẹ.
- **Tự động thu gọn tệp SQLite WAL (`rusttube.db-wal`):** Bổ sung `PRAGMA wal_autocheckpoint=100` & `wal_checkpoint(TRUNCATE/PASSIVE)` khi mở app và khi ẩn xuống khay hệ thống, xử lý triệt để tình trạng tệp `-wal` phình `4.1 MB` không thu hồi.
- **Sửa lỗi vặt hệ thống:** Thêm cờ ẩn cửa sổ `CREATE_NO_WINDOW` khi kiểm tra `ffmpeg` trong trình tải xuống (hết nháy CMD), chuẩn hoá đường dẫn đầu ra và loại bỏ hoàn toàn `.unwrap()` trên đường dẫn cookie trong `auth.rs`.

### 🇬🇧 English
- **Release Diagnostics Logging (`RustTube.log`):** Enables lightweight `Warn`-level rotating file logging (`512 KB` max) in release builds so playback, download, and sync errors are properly recorded instead of leaving a `0`-byte log file.
- **SQLite WAL Auto-Checkpoint & Shrink:** Runs `wal_autocheckpoint=100` and `wal_checkpoint(TRUNCATE/PASSIVE)` on startup and tray-hide to prevent `rusttube.db-wal` bloat.
- **Stability & Windows Polish:** Adds `CREATE_NO_WINDOW` to `ffmpeg` probe in `download.rs`, normalizes download output paths, and removes `.unwrap()` on cookie paths in `auth.rs`.

---

## [v1.3.10] — 2026-12-02

### 🇻🇳 Tiếng Việt
- **Siêu tiết kiệm RAM (Giảm hơn 120MB bộ nhớ khi chạy):**
  - Chuyển ảnh thu nhỏ thẻ video trên Trang chủ / Tìm kiếm / Kênh sang độ phân giải tối ưu (`mqdefault` / `<=480px`), giảm tới 10–16 lần lượng RAM texture giải mã ảnh trong `gpu-process` & `renderer`.
  - Bật chế độ tiết kiệm bộ nhớ `MemorySaver` + giới hạn V8 heap (`192MB`) & disk cache (`50MB`) cho WebView2, tắt các dịch vụ Edge nền thừa.
  - Chia nhỏ 2 đợt đồng bộ tài khoản YouTube (`sync_youtube_account`), giới hạn `VIDEO_CACHE` còn `8` mục, giới hạn `homeFeedCache` còn `3` tab và tự động giải phóng Working Set RAM của `rusttube.exe` khi xong việc hoặc ẩn xuống khay hệ thống.

### 🇬🇧 English
- **Memory Footprint Reduction (>120MB RAM Saved):**
  - Switches grid card thumbnails to `mqdefault` (`<=480px`) instead of decoding `1280×720` RGBA textures per card, cutting GPU/renderer texture memory dramatically.
  - Configures WebView2 with `MemorySaverModeAvailable`, a `192MB` V8 heap cap, `50MB` disk cache cap, and disables unused Edge background services.
  - Splits `sync_youtube_account` into two lightweight stages, trims process working set on sync/tray-hide, and caps `VIDEO_CACHE` (8 items) and `homeFeedCache` (3 tabs).

---

## [v1.3.9] — 2026-12-02

### 🇻🇳 Tiếng Việt
- **Sửa triệt để lỗi không load được video từ Lịch sử xem & tăng tốc mở video gấp 2–3 lần:** Đảo chiều ưu tiên giải mã trong `yt-dlp` sang luồng công khai (`visionos`/`android_vr`) trước khi dùng `cookies.txt`, loại bỏ hoàn toàn tình trạng YouTube trả lỗi `Requested format is not available` khi tài khoản đã đăng nhập (chỉ dùng `cookies.txt` làm lớp dự phòng cho video giới hạn tuổi/hội viên), đồng thời xác thực JSON trả về phải chứa luồng hình phát được thực sự.
- **Khắc phục triệt để tình trạng đơ lag toàn ứng dụng:** Loại bỏ 60+ lớp `backdrop-filter: blur(22px)` trùng lặp trên từng thẻ `.glass-card` (thay bằng kính mờ tối ưu GPU + `contain: layout paint style` và `content-visibility: auto` trong Lịch sử xem), gỡ bỏ việc tự động spawn `yt-dlp.exe` hàng loạt khi rê chuột qua thẻ video, tối ưu vòng lặp `AmbientLight` và giảm tải GPU compositor trên Windows 11.

### 🇬🇧 English
- **History Video Loading Fix & 2–3x Faster Stream Resolution:** Prioritizes fast anonymous client extraction before falling back to `cookies.txt`, preventing YouTube's `Requested format is not available` errors on signed-in sessions and validating playable video formats before caching.
- **System-Wide Anti-Lag & GPU Compositor Optimization:** Eliminates per-card `backdrop-filter` compositor bottlenecks on `.glass-card`, adds `content-visibility: auto` to History lists, removes aggressive hover-triggered `yt-dlp` spawning, and caps concurrent background prefetching to keep UI scrolling and playback silky smooth.

---

## [v1.3.8] — 2026-11-30

### 🇻🇳 Tiếng Việt
- **Tự động lọc bỏ Video Hội viên trả phí & Sắp công chiếu + Thẻ thông báo thông minh:** Loại bỏ hoàn toàn các thẻ video bị khoá **Hội viên kênh (`Members-only`)**, **Mua/Thuê (`YPC`)** và **Sắp công chiếu chưa phát (`Upcoming Premiere`)** khỏi Trang chủ, Thịnh hành, Đăng ký, Tìm kiếm và Đề xuất tiếp theo để không bao giờ bị văng lỗi đỏ khi đang xem hoặc tự chuyển bài; nếu người dùng mở trực tiếp link video giới hạn, ứng dụng hiển thị hộp kính **Liquid Glass** lịch sự kèm nút **Quay lại / Bỏ qua sang video tiếp theo** (và tự động chuyển bài sau `1.8s` khi đang phát Danh sách chờ).
- **Sửa triệt để lỗi lặp lại 1 giây & Khựng tiếng khi mạng yếu (Smart Dual-Stream Cushion Hold):** Khi mạng lag khiến luồng hình hoặc tiếng thiếu đệm (`readyState <= 2`), trình phát tự động khoá tạm dừng **cả Video lẫn Audio cùng lúc**, chờ nạp đủ `2.4 giây` đệm an toàn rồi mới phát tiếp mượt mà; đồng thời thay thế lệnh tua cứng `currentTime` bằng cơ chế bù lệch tốc độ siêu mịn `±4%` giúp loại bỏ hoàn toàn hiện tượng phát lặp lại 1 giây trước đó.

### 🇬🇧 English
- **Locked Members-Only & Unreleased Premiere Filtering + Graceful Auto-Skip:** Automatically filters out locked `Members-only`, paid/rental (`YPC`), and unstarted `Upcoming Premiere` videos across Home, Trending, Subscriptions, Search, and Watch-Next recommendations; direct links to restricted videos now show a clean Liquid Glass notice card with Back / Next buttons and automatic queue skip.
- **Smart Dual-Stream Buffer Cushion & Zero-Rewind Audio Sync:** Eliminates the 1-second audio replay loop during network lag by synchronously holding both `<video>` and `<audio>` until a `2.4s` buffer cushion is ready and replacing hard `currentTime` seeks with imperceptible `±4%` `playbackRate` drift alignment.

---

## [v1.3.7] — 2026-11-26

### 🇻🇳 Tiếng Việt
- **Âm thanh Studio Opus `251`/`774` (`160–256kbps`):** Nâng cấp bộ chọn luồng âm thanh lên chuẩn Opus dải tần đầy đủ `20kHz` (thay cho `AAC 128kbps` cũ) kết hợp mở khoá bitrate cao nhất qua phiên đăng nhập và bỏ qua bộ ép giảm âm lượng `-14 LUFS`.
- **Đồng bộ tự động 2 chiều thời gian thực với YouTube:** Xem video, tua/xem dở, bấm Like (`+1` tức thì), Đăng ký kênh và lưu Xem sau (`WL`) đều tự đồng bộ ngầm 2 chiều với tài khoản Google/YouTube mà không cần bấm thủ công.
- **Nút Chuông thông báo khi Đăng ký & Thông báo Video mới (3 phút/lần):** Bổ sung menu chuông (`🔔 Tất cả` / `🔉 Dành riêng cho bạn` / `🔕 Tắt` / `Huỷ đăng ký`), hộp thư thông báo `🔔` trên Header, thẻ báo nổi trong App và thông báo hệ thống Windows 11.
- **Tuỳ chỉnh trực tiếp Thanh điều hướng (Sidebar) trong Cài đặt:** Cho phép người dùng tự kéo chỉnh Chiều rộng (`46px–80px`), Cỡ chữ (`9.5px–13px`), Cỡ Icon, Nhãn gọn hoặc chế độ Chỉ hiện Icon theo ý thích.

### 🇬🇧 English
- **Studio Opus 251/774 Audio Engine (160–256kbps):** Prioritizes full-range 20kHz Opus streams over 128kbps AAC with zero `-14 LUFS` loudness throttling.
- **Seamless Real-Time 2-Way YouTube Sync:** Watch history & resume timestamps (`videostats`), Likes (with instant `+1` counter), Subscriptions, and Watch Later (`WL`) automatically sync in both directions.
- **Subscription Notification Bell & Live New-Upload Alerts:** Interactive YouTube-style bell dropdown (`All` / `Personalized` / `None` / `Unsubscribe`), Header Notification Center (`🔔`), and native Windows 11 alerts.
- **Live Customizable Sidebar in Settings:** Adjust Sidebar rail width, font size, icon size, compact labels, or icon-only mode in real time.

---

## [v1.3.6] — 2026-11-26

### 🇻🇳 Tiếng Việt
- **Đồng bộ trực tiếp dữ liệu Tài khoản Google / YouTube (`SAPISIDHASH`):** Ngay sau khi đăng nhập trong App, RustTube tự động đồng bộ **Tên & Ảnh đại diện tài khoản thật**, toàn bộ **Kênh đã đăng ký**, **Lịch sử xem trên điện thoại/web (kèm đúng mốc phút giây đang xem dở)**, **Video đã thích** và **Đề xuất Trang chủ chính chủ (`FEwhat_to_watch`)**.
- **Trang Kênh đăng ký mới, Nút Đăng ký & Thu gọn thanh bên `68px` cân đối:** Bổ sung mục **Đăng ký** trên thanh điều hướng trái (thu gọn từ `82px` xuống `68px` thanh thoát, hiển thị trọn vẹn nhãn không bị cắt `...`), dải Avatar lọc nhanh từng kênh và nút **Đăng ký / Đã đăng ký ✓** trên trang xem video & trang kênh.

### 🇬🇧 English
- **Authenticated Google / YouTube Account Cloud Sync (`SAPISIDHASH`):** Signing in automatically syncs your real YouTube profile name/avatar, Subscribed Channels, cross-device Watch History (with resume progress!), Liked Videos, and personalized YouTube Home feed (`FEwhat_to_watch`).
- **Dedicated Subscriptions Feed & Subscribe Controls:** Added a `Subscriptions` tab in the left navigation rail with a channel avatar filter strip, plus instant Subscribe/Unsubscribe buttons on Watch and Channel pages.

---

## [v1.3.5] — 2026-11-26

### 🇻🇳 Tiếng Việt
- **Bộ định tuyến Link Hệ thống Windows 11 (Smart Link Router — Mở thẳng từ Zalo, Discord, Messenger, Mail...):** Đăng ký chuẩn `RustTube` vào **Windows 11 Default Apps** (`StartMenuInternet` + `RustTubeHTM`). Khi bấm bất kỳ link video YouTube nào từ ứng dụng khác (kể cả link bọc qua `l.messenger.com` / `l.facebook.com`), Windows mở thẳng video trong **RustTube** mà không bật tab trình duyệt; mọi link trang web khác được bộ định tuyến nhân Rust chuyển thẳng sang trình duyệt thật của bạn (Chrome / Edge / Cốc Cốc / Brave / Firefox) trong `< 2ms`.

### 🇬🇧 English
- **Windows 11 System-Wide Smart Link Router:** Registers **RustTube** in Windows 11 Default Apps (`StartMenuInternet` + `RustTubeHTM`) so clicking any YouTube link in external apps (Zalo, Discord, Messenger, Telegram, Mail, Office — including social redirect wrappers) opens directly inside RustTube with zero browser tabs, while forwarding all non-YouTube URLs straight to your chosen browser in `< 2ms`.

---

## [v1.3.4] — 2026-11-26

### 🇻🇳 Tiếng Việt
- **Đăng nhập YouTube trực tiếp ngay trong App (Khắc phục triệt để lỗi Cookie DPAPI v20):** Tích hợp cửa sổ đăng nhập WebView2 chính chủ ngay trong RustTube, tự động lưu cookie phiên cục bộ mà không cần đóng Chrome/Edge, không cần cài tiện ích phụ và miễn nhiễm hoàn toàn với khoá App-Bound Encryption (`v20`) trên Windows 11.
- **Watch Sheet kéo thả trực tiếp 60 FPS kiểu YouTube Mobile:** Giữ Trang chủ hiển thị sống động ngay bên dưới trang Xem; khi nhấn kéo video đang phát xuống (hoặc kéo MiniPlayer ngược lên), khung video thu phóng liên tục theo ngón tay/chuột đồng bộ thời gian thực với nền Trang chủ và hiệu ứng Ambient Light mà không khựng hay dừng phát.
- **Khử trùng lặp video đề xuất & Giới hạn spam kênh tổng hợp:** Bổ sung bộ lọc dấu vân tay tiêu đề kết hợp giới hạn tối đa số video mỗi kênh và chống xếp cạnh nhau trên Trang chủ, Thịnh hành và cột Đề xuất.
- **Tự mở Link YouTube thẳng trong App:** Hỗ trợ giao thức `rusttube://`, bắt link trực tiếp trong phần mô tả/bình luận, dán vào thanh Tìm kiếm, bấm `Ctrl+V` toàn cục hoặc gợi ý nhanh từ Clipboard kèm Bookmark chuyển 1 chạm từ trình duyệt.

### 🇬🇧 English
- **Built-in Native WebView2 YouTube Sign-In (Zero DPAPI v20 Errors):** Sign in to Google/YouTube directly inside RustTube without closing Chrome/Edge, installing extensions, or hitting Chromium 127+ App-Bound Encryption (`DPAPI`) blocks on Windows 11.
- **YouTube-Mobile 2-Layer Watch Sheet & Live 60 FPS Synchronized Video Drag:** Keep the Home/Browse grid alive underneath Watch; dragging the playing video downward (or pulling the MiniPlayer upward) smoothly interpolates the live video, Ambient Light fade, and Home reveal at 60 FPS with harmonic spring physics.
- **Smart Recommendation Deduplication & Channel Diversity:** Eliminates near-identical compilation re-uploads via normalized title fingerprinting, enforces per-channel caps, and spaces out same-creator videos.
- **Direct In-App YouTube Link Handling:** Registered `rusttube://` Windows protocol, in-app description/comment link interception, Search bar & global `Ctrl+V` URL paste, smart Clipboard detection pill, and 1-click browser Bookmarklet.

---

## [v1.3.3] — 2026-11-26

### 🇻🇳 Tiếng Việt
- **Gộp thanh tiêu đề Frameless Liquid Glass chuẩn Windows 11 (`48px`):** Loại bỏ thanh tiêu đề hệ điều hành chồng chéo phía trên, tích hợp nút điều khiển cửa sổ (`─ □ ✕`) + bo góc tròn DWM gốc của Windows 11, gộp kính lúp & gợi ý phím `/` vào trong ô tìm kiếm và mở rộng thêm `42px` không gian hiển thị kèm hiệu ứng Ambient Light tràn sát mép trên.

### 🇬🇧 English
- **Unified 48px Frameless Windows 11 Liquid Glass Titlebar & Header:** Merged OS titlebar and app header into a single `48px` frosted glass bar with native Windows 11 DWM rounded corners, integrated search capsule (`🔍` + `/` shortcut badge), quick language/theme toggles, and native-style caption buttons (`─ □ ✕`).

---

## [v1.3.2] — 2026-11-26

### 🇻🇳 Tiếng Việt
- **Tinh chỉnh nút Thu nhỏ MiniPlayer 60 FPS:** Giữ thao tác thu nhỏ / phóng to mượt 60 FPS thuần bằng nút bấm (`⌄` góc trên trái, nút MiniPlayer dưới thanh điều khiển và phím tắt `I`) để tránh trượt chuột nhầm khi đang xem trên máy tính.

### 🇬🇧 English
- **Refined Button-Driven 60 FPS MiniPlayer Morphing:** Streamlined MiniPlayer transitions to clean button triggers (`⌄` top-left chevron, bottom-dock MiniPlayer button, and `I` shortcut) to prevent accidental mouse drags on desktop.

---

## [v1.3.1] — 2026-11-26

### 🇻🇳 Tiếng Việt
- **Hiển thị đầy đủ Ảnh bìa (Thumbnail) ở MiniPlayer khi bật Chỉ nghe âm thanh:** Sửa lỗi mất ảnh bìa khi thu nhỏ trình phát ở chế độ Audio-Only và tự động dự phòng ảnh `hqdefault` sắc nét cho mọi video.

### 🇬🇧 English
- **Audio-Only MiniPlayer Cover Art Fix:** Fixed missing thumbnail cover art when minimizing the player in Audio-Only mode, with automatic `hqdefault` fallback support.

---

## [v1.3.0] — 2026-11-26

### 🇻🇳 Tiếng Việt
- **Cử chỉ kéo thu nhỏ & Hiệu ứng chuyển cảnh 60 FPS (Pull-to-MiniPlayer FLIP):** Hỗ trợ nhấn giữ chuột kéo trực tiếp khung video xuống góc phải dưới (hoặc kéo ngược từ MiniPlayer lên) kèm nút thu nhỏ `⌄` góc trên trái và nút MiniPlayer dưới thanh điều khiển — chuyển cảnh mượt mà 60 FPS không khựng hình.

### 🇬🇧 English
- **Interactive Pull-to-MiniPlayer Gesture & 60 FPS FLIP Morphing:** Drag the video downward to dock smoothly into the bottom-right MiniPlayer (or drag upward to expand), paired with dedicated top-left `⌄` and player-dock MiniPlayer buttons.

---

## [v1.2.9] — 2026-11-26

### 🇻🇳 Tiếng Việt
- **Thanh Chip Liquid Glass tự thích ứng:** Nút chủ đề trên Trang chủ dùng hiệu ứng kính mờ phản quang đồng bộ và tự động thay đổi thể loại + ghim Kênh/Nghệ sĩ yêu thích theo dữ liệu xem cục bộ (hoặc nhận diện vùng theo IP khi không dùng Cookie).
- **Bộ đệm Trang chủ thông minh & Header tinh gọn:** Chuyển qua lại giữa Cài đặt / Thư viện và Trang chủ tức thì (`0ms`, không bị tự làm mới gây giật); dời Logo sát góc trái và giữ cố định cột điều hướng gọn.
- **Ambient Light tràn toàn cửa sổ:** Nâng cấp chiếu ánh sáng thời gian thực qua lớp Portal kết hợp DirectComposition GPU Pyramid Blur — ánh sáng tràn mượt dưới cả Header và Sidebar kính mờ.
- **Chế độ Offline & Tự động kết nối lại:** Tích hợp trình phát `.mp4` / `.mp3` ngoại tuyến ngay trong ứng dụng; chia thông báo mất mạng thông minh cho 2 trường hợp (đang mở cửa sổ App vs đang chạy nền dưới System Tray Windows 11); tự nối lại đúng giây đang xem khi có mạng lại; đề xuất tải dự phòng MP4/MP3 khi xem lâu phòng hờ mất điện.
- **Cài đặt hệ thống mới & Sao lưu JSON:** Tuỳ chỉnh độ mờ kính (Liquid Glass Opacity), hành vi đóng cửa sổ (`System Tray` / `Thoát hẳn`), khởi động cùng Windows 11, tải nhanh 1 chạm (`MP4 1080p` / `MP3 320kbps`) và Sao lưu / Khôi phục thư viện ra tệp `.json`.

### 🇬🇧 English
- **Adaptive Liquid Glass Topic Chips:** Home category bar dynamically adapts to your local watch & like history (pinning favorite genres and creators) with IP-based regional cold-start support.
- **Instant Home Feed Cache & Streamlined Header:** Zero-reload switching between Settings/Library and Home; cleaner top-left brand header paired with a fixed compact Liquid Glass navigation rail.
- **Full-Window Unclipped Ambient Light:** Upgraded to a viewport Portal + DirectComposition GPU Pyramid Blur so real-time video light refracts seamlessly beneath the frosted Header and Sidebar.
- **Built-in Offline Mode & Smart Auto-Reconnect:** Play local `.mp4` and `.mp3` files directly inside RustTube without Internet; distinct offline notifications for Foreground (Liquid Glass pill) vs Background System Tray (native Windows 11 toast); seamless timestamp auto-resume when back online; proactive power/network-outage backup download prompt.
- **Overhauled Windows 11 Settings & JSON Backup:** Added System/Dark/Light theme sync, Liquid Glass opacity slider, Close-to-Tray vs Exit toggle, Launch at Windows Startup, 1-click Quick Download (`MP4 1080p` / `MP3 320kbps`), and `.json` Library Backup & Restore.

---

## [v1.2.8] — 2026-11-25
- Integrated real-time video-synced **Ambient Light for YouTube™** (`⚙️ AL` player dock menu + `[G]` shortcut).
- Responsive CSS Container-Query player control dock preventing button overlap on narrow split-screen windows.

## [v1.2.7] — 2026-11-25
- Streamlined core VOD & Music experience by removing Live/Shorts/Subscriptions clutter.
- Standardized **Windows 11 (64-bit)** exclusive hardware architecture.

## [v1.2.6] — 2026-11-25
- Restored pure Windows 11 DirectComposition D3D11VA hardware-decoded playback up to **4K/8K 60FPS** and dropped legacy 32-bit builds.

## [v1.2.5] — 2026-11-25
- Added Autoplay Queue, Subtitles `CC` (with Vietnamese auto-translation), Video Chapters, Theater Mode, Audio-Only Mode, Sleep Timer, and Return YouTube Dislike.
