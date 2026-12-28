<h1 align="center">Suno Downloader: Tải nhạc Suno về máy ở chất lượng gốc</h1>

<p align="center"><b>Tải nhạc Suno về máy ở chất lượng gốc - một link cho một bài, cả playlist, cả hồ sơ hay trang khám phá.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-setup.exe"><img alt="Suno Downloader: Tải về Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-arm64.dmg"><img alt="Suno Downloader: Tải về Mac Apple Silicon" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-intel.dmg"><img alt="Suno Downloader: Tải về Mac Intel" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/suno-downloader/"><img alt="Trang web" src="https://img.shields.io/badge/Trang%20web-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/suno-downloader/"><img alt="Suno Downloader - Tải nhạc Suno về máy ở chất lượng gốc" src="docs/screenshots/vi/cover.webp" width="860"></a></p>

Ứng dụng tải nhạc suno.com ở chất lượng gốc: dán link bài, playlist, hồ sơ hoặc trang khám phá rồi tải cả loạt. Xuất MP3, AAC, Opus, FLAC, WAV kèm ảnh bìa.

**Hướng dẫn đầy đủ, ảnh và video: [duckspace.net/suno-downloader](https://duckspace.net/suno-downloader/)**

---

## Bắt đầu

### Tải về

Mở bản phát hành mới nhất ở **[Releases](https://github.com/duckmartians/Suno-Downloader/releases/latest)** rồi tải tệp đúng với máy:

| Máy của bạn | Tải tệp | Ghi chú |
|---|---|---|
| 🪟 **Windows (64-bit)** | [`Suno-Downloader-setup.exe`](https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-setup.exe) | Bộ cài |
| 🍎 **Mac chip Apple (M1/M2/M3/M4)** | [`Suno-Downloader-mac-arm64.dmg`](https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-arm64.dmg) | Mac từ khoảng cuối 2020 về sau |
| 🍎 **Mac chip Intel** | [`Suno-Downloader-mac-intel.dmg`](https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-intel.dmg) | Mac đời cũ (trước 2020) |

**Không chắc Mac của bạn chip gì?** Bấm biểu tượng  ở góc trên bên trái → **About This Mac**:
- Có dòng **Chip** ghi "Apple M1 / M2 / M3…" → tải bản **arm64**.
- Có dòng **Processor** ghi "Intel…" → tải bản **intel**.

> Tải nhầm bản **Intel** cho máy Apple thì vẫn chạy được nhưng chậm hơn; còn tải nhầm bản **arm64** cho máy Intel sẽ **không mở được**. Nên chọn đúng.

Không cần cài thêm gì: FFmpeg và trình duyệt nền đã đi kèm trong ứng dụng - không cần Chrome.

### Cài đặt

<details open>
<summary><b>🪟 Trên Windows</b></summary>

1. Mở tệp **`Suno-Downloader-setup.exe`** vừa tải.
2. Bộ cài đã ký số, nhà phát hành **DUCKMARTIANS**. Nếu bản mới vẫn hiện bảng **"Windows protected your PC"** (SmartScreen), kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info** → **Run anyway**.
3. Chờ trình cài đặt chạy xong, rồi mở **Suno Downloader** từ **Start Menu**.

</details>

<details open>
<summary><b>🍎 Trên macOS</b></summary>

1. Mở tệp **`.dmg`** vừa tải, rồi **kéo Suno Downloader vào thư mục Applications**.
2. Vào **Applications**, **chuột phải** (hoặc Control-click) vào **Suno Downloader** → **Open** → bấm **Open** lần nữa trong hộp thoại. *(Ứng dụng chỉ ký ad-hoc, không có Apple Developer ID, nên **lần đầu** phải mở theo cách này; từ lần sau mở bình thường.)*
3. Nếu macOS báo ứng dụng **"bị hỏng / không mở được"**, hoặc không có nút Open, mở **Terminal** và dán:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Suno Downloader.app"
   ```
   Rồi mở lại ứng dụng.

</details>

### Các bước đầu tiên

1. **Dán link Suno rồi quét** - Đăng nhập Google bằng tài khoản của bạn đang có gói Suno, dán link suno.com và bấm Quét bài - ứng dụng tự cuộn trang để nạp đủ danh sách.
2. **Chọn bài &amp; định dạng** - Chọn những bài cần tải (bài đã có được gắn nhãn Đã tải để khỏi tải trùng); định dạng, bitrate và số bài tải cùng lúc nằm ngay cột bên trái.
3. **Bấm Tải ngay** - Nhạc và ảnh bìa lưu vào Music/Suno Downloader; mỗi tệp được kiểm tra toàn vẹn trước khi báo xong.

[Xem video hướng dẫn](https://www.youtube.com/watch?v=_SU46sa3h_k)

---

## Tính năng

### Một link, cả loạt bài

Nhận link bài lẻ `suno.com/song/…`, playlist, hồ sơ `suno.com/@tên` hoặc trang `suno.com/explore`. Trang nhiều bài mất khoảng 30 giây vì ứng dụng phải tự cuộn để nạp hết; bấm Huỷ quét để dừng.

<img alt="Suno Downloader: Một link, cả loạt bài" src="docs/screenshots/vi/main.webp" width="760">

### Chọn bài sau khi quét

Danh sách mở ra với mọi bài đã được chọn sẵn: gõ để lọc, giữ chuột kéo để chọn nhiều dòng. Bài đã có trong lịch sử mang nhãn **Đã tải**, bấm một nút là bỏ chọn hết.

<img alt="Suno Downloader: Chọn bài sau khi quét" src="docs/screenshots/vi/scan.webp" width="760">

### Bảng tải có kiểm soát

**Bắt đầu tải / Tạm dừng / Dừng hẳn** tách riêng, tải 1-5 bài cùng lúc. Lọc theo bài đang chờ, đang tải, xong hay lỗi; bài lỗi ghi rõ lý do. Đóng ứng dụng giữa chừng, lần sau mở lại bảng vẫn còn.

<img alt="Suno Downloader: Bảng tải có kiểm soát" src="docs/screenshots/vi/queue.webp" width="760">

### Định dạng và thư mục lưu

MP3 320/256/192/128 (mặc định), AAC `.m4a`, Opus, FLAC, WAV. Opus giữ đúng âm thanh Suno phát, không mã hoá lại. Chọn thư mục lưu, lưu ảnh bìa cạnh bài hát, giao diện sáng hoặc tối.

<img alt="Suno Downloader: Định dạng và thư mục lưu" src="docs/screenshots/vi/settings.webp" width="760">

### Kiểm tra toàn vẹn từng tệp

Ứng dụng đọc lại cấu trúc tệp và so tổng thời lượng; tệp thiếu hay hỏng sẽ bị báo lỗi chứ không lặng lẽ lưu nửa bài. Rớt mạng hoặc trình duyệt nền bị sập giữa chừng thì tự thử lại, tối đa 3 lần.

<img alt="Suno Downloader: Kiểm tra toàn vẹn từng tệp" src="docs/screenshots/vi/verify.webp" width="760">

### Cookie Suno cho bài riêng tư

Dán `cookies.txt` chuẩn Netscape, JSON từ tiện ích như [Cookie Exporter](https://duckspace.net/cookie-exporter/) hoặc chuỗi header thô; ứng dụng cho biết đó là tài khoản nào và **đã đăng nhập** hay chưa. Ứng dụng không tự đọc kho cookie của trình duyệt.

<img alt="Suno Downloader: Cookie Suno cho bài riêng tư" src="docs/screenshots/vi/cookies.webp" width="760">

### Lịch sử tải

Mọi bài đã tải kèm ảnh bìa, nghệ sĩ, dung lượng, ngày tải và ô tìm kiếm - đây cũng là nguồn của nhãn Đã tải. Xoá lịch sử chỉ dọn danh sách, tệp nhạc vẫn còn.

<img alt="Suno Downloader: Lịch sử tải" src="docs/screenshots/vi/history.webp" width="760">

### Kho proxy

Dán danh sách proxy HTTP, HTTPS hoặc SOCKS5, kiểm tra tất cả và xoá proxy lỗi bằng một nút. Xoay vòng cả kho hoặc dùng một proxy cố định.

<img alt="Suno Downloader: Kho proxy" src="docs/screenshots/vi/proxy.webp" width="760">

---

## Các gói

Một gói duy nhất, theo thời hạn, không tự gia hạn. Gói Suno là gói riêng, tách khỏi Plus/Max của G-Labs Studio. Xem giá và thanh toán ngay trong ứng dụng.

| Gói | Bao gồm |
|---|---|
| **Gói Suno** | Quét bài, playlist, hồ sơ, trang khám phá · MP3, AAC, Opus, FLAC, WAV · Cookie, kho proxy, lịch sử tải · 1 máy tại một thời điểm |

---

## Yêu cầu và thông tin

| | |
|---|---|
| **Hệ điều hành** | Windows x64 · macOS Apple Silicon · macOS Intel |
| **Cần cài thêm** | Không - FFmpeg và trình duyệt nền đã kèm trong ứng dụng, không cần Chrome |
| **Tài khoản** | Tài khoản của bạn (đăng nhập Google) có gói Suno còn hạn; bài riêng tư cần thêm cookie đăng nhập suno.com |
| **Máy** | Mỗi bài đang tải là một cửa sổ trình duyệt ẩn nên RAM tăng theo số bài tải cùng lúc; 1-2 bài hợp với đa số máy |
| **Ngôn ngữ** | 6 ngôn ngữ: English, Tiếng Việt, 简体中文, Español, Русский, العربية (viết phải→trái) |
| **Phiên bản** | [Xem bản mới nhất trên GitHub](https://github.com/duckmartians/Suno-Downloader/releases/latest) · ứng dụng tự báo khi có bản mới |
| **Lưu ý khi cài** | Windows: bộ cài đã ký số, nhà phát hành DUCKMARTIANS (nếu SmartScreen vẫn hiện với bản mới, bấm *More info → Run anyway*); macOS chuột phải → *Open* lần đầu. |

---

## Định dạng

| Chọn | Tệp | Có mã hoá lại? | Bitrate |
|---|---|---|---|
| **MP3** *(mặc định)* | `.mp3` | có | 320 / 256 / 192 / 128 |
| AAC | `.m4a` | có | 256 / 192 / 128 |
| Opus | `.opus` | không - đúng âm thanh của Suno, chỉ đổi hộp chứa | - |
| FLAC | `.flac` | có (hộp không mất chất, nhưng nguồn đã nén) | - |
| WAV | `.wav` | có (không nén) | - |

Suno chỉ phát một luồng âm thanh nén. **Opus** giữ đúng âm thanh đó; mọi lựa chọn khác đều là chuyển đổi - hợp nhiều máy nghe hơn, nhưng không thể hay hơn bản gốc.

---

## Nơi lưu dữ liệu

| Thứ gì | macOS | Windows |
|---|---|---|
| Nhạc tải về (đổi được trong Cài đặt) | `~/Music/Suno Downloader` | `%USERPROFILE%\Music\Suno Downloader` |
| Cài đặt, lịch sử, bảng tải, cookie, kho proxy | `~/Library/Application Support/Suno Downloader` | `%APPDATA%\Suno Downloader` |

Mọi thứ bạn chỉnh - thư mục, số bài tải cùng lúc, định dạng, bitrate, ảnh bìa, ngôn ngữ, giao diện, kho proxy - đều được lưu và khôi phục ở lần mở sau.

---

## Khắc phục sự cố

**"Mới tải được 40% bài" / "thiếu đoạn"** - mạng rớt giữa chừng. Tệp bị từ chối có chủ đích chứ không lưu nửa vời. Bấm **Tải lại** ở dòng đó.

**"Suno chỉ cho nghe thử" / "không tải được dữ liệu âm thanh"** - chưa đăng nhập Suno hoặc cookie đã hết hạn. Nạp lại cookie ở trang **Tài khoản** rồi tải lại.

**Quét không ra bài nào** - kiểm tra link có đúng là địa chỉ `suno.com` không, và mở bằng trình duyệt xem trang đó có bài thật không.

**Quét hay tải đều hỏi mua gói** - gói Suno đã hết hạn. Xem ngày ở trang **Tài khoản** rồi gia hạn.

**Bị đăng xuất** - tài khoản vừa đăng nhập ở máy khác. Đăng nhập lại để dùng trên máy này.

**Ứng dụng chậm hoặc ngốn nhiều RAM** - mỗi bài đang tải là một cửa sổ trình duyệt ẩn. Hạ **Số bài tải cùng lúc** xuống 1-2.

**Windows hiện bảng "Windows protected your PC"** - bộ cài đã ký số DUCKMARTIANS, nhưng SmartScreen vẫn có thể cảnh báo với bản vừa phát hành. Kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info → Run anyway**.

**macOS báo ứng dụng bị hỏng / không mở được** - ứng dụng không ký bằng Apple Developer ID. Lần đầu hãy chuột phải → **Open**, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/Suno Downloader.app"`.

**Cập nhật không cài được** - tải bản mới nhất thủ công ở [Releases](https://github.com/duckmartians/Suno-Downloader/releases/latest).

---

<sub>Suno Downloader là công cụ độc lập, không liên kết hay được Suno, Inc. bảo trợ. Chỉ tải nội dung bạn có quyền sử dụng và tuân thủ điều khoản của Suno.</sub>

---

## Câu hỏi thường gặp

**Tải được những link nào?**<br>
Bài lẻ (`suno.com/song/…`), playlist (`suno.com/playlist/…`), hồ sơ (`suno.com/@tên`) và trang khám phá `suno.com/explore`.

**Chất lượng có bằng bản gốc không?**<br>
Chọn **Opus** để giữ đúng âm thanh Suno phát, không mã hoá lại. MP3, AAC, FLAC, WAV là bản chuyển đổi - hợp nhiều máy nghe hơn nhưng không thể hay hơn bản gốc.

**Có bản dùng thử miễn phí không?**<br>
Không - quét và tải cần gói Suno còn hạn. Chưa có gói thì bạn vẫn mở ứng dụng xem và thiết lập được; có thể mua gói 1 tháng để dùng thử.

**Bài riêng tư báo "không tải được dữ liệu âm thanh"?**<br>
Bài đó cần phiên đăng nhập Suno - hãy nạp cookie ở trang Tài khoản rồi tải lại.

**Báo "Mới tải được 40% bài"?**<br>
Mạng bị rớt giữa chừng; ứng dụng cố ý không lưu tệp thiếu. Bấm **Tải lại** ở dòng đó.

**Dùng được mấy máy?**<br>
Một máy tại một thời điểm - đăng nhập trên máy khác thì máy cũ tự đăng xuất.

**Nhạc và dữ liệu nằm ở đâu?**<br>
Nhạc ở `Music/Suno Downloader` (đổi được). Cài đặt, lịch sử, cookie ở thư mục dữ liệu ứng dụng trên máy bạn. Máy chủ bản quyền chỉ dùng để kiểm tra gói - xem [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

**macOS báo ứng dụng hỏng / không mở được?**<br>
Ứng dụng chưa ký với Apple. Lần đầu chuột phải → *Open*, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/Suno Downloader.app"`.

**Xem giá và thanh toán ở đâu?**<br>
Xem giá và mua ngay trong ứng dụng. Ngày hết hạn gói hiện ở trang Tài khoản và Cài đặt, kèm nút Gia hạn.

**Có hoàn tiền không?**<br>
Có, trong 24 giờ đầu tiên sau khi thanh toán. Chi tiết ở [Chính sách hoàn tiền](https://duckspace.net/refunds.html#vi).

---

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.vi.md): từng trang, từng tuỳ chọn và mẹo dùng

---

## Công cụ khác

- [G-Labs Music Forge](https://duckspace.net/music-forge/)
- [G-Labs Video Downloader](https://duckspace.net/video-downloader/)
- [G-Labs Voice Studio](https://duckspace.net/voice-studio/)
- [G-Labs Studio](https://duckspace.net/g-labs-studio/)
- [Xem mọi ứng dụng](https://duckspace.net/apps/)

---

<p align="center"><a href="https://duckspace.net/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Suno Downloader là công cụ độc lập, không liên kết và không được Suno, Inc. tài trợ hoặc xác nhận. "Suno" là thương hiệu của chủ sở hữu. Chỉ tải nội dung bạn có quyền sử dụng và tuân thủ điều khoản của Suno.</sub>
