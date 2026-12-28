# Suno Downloader: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/suno-downloader](https://duckspace.net/suno-downloader/)

---

## Đăng nhập &amp; mua gói Suno

**Quét và tải cần gói Suno còn hạn - không có bản miễn phí.** Mở ứng dụng và đăng nhập bằng Google. Chưa có gói thì bạn vẫn xem và thiết lập mọi thứ được; bấm **Mua gói** trên thanh tiêu đề để xem thời hạn, giá và thanh toán ngay trong ứng dụng. Gói Suno là gói riêng, tách khỏi các gói của G-Labs Studio, tính theo thời hạn và không tự gia hạn.

Gói nào cũng mở toàn bộ tính năng. Một tài khoản dùng **một máy tại một thời điểm** - đăng nhập máy khác thì máy cũ tự đăng xuất. Ngày hết hạn hiện ở trang **Tài khoản** và **Cài đặt**, kèm nút **Gia hạn**.

Ứng dụng **tự kiểm tra bản mới** lúc mở và mỗi 12 giờ, chỉ tải khi bạn bấm **Cập nhật ngay** (bấm số phiên bản trên thanh tiêu đề, hoặc vào **Cài đặt**). Bộ cài mới được so với mã băm SHA-256 do GitHub công bố; tệp hỏng hay bị sửa sẽ không bao giờ được chạy. Trên Windows bộ cài chạy luôn; trên macOS tệp `.dmg` mới mở ra để bạn kéo ứng dụng vào Applications lần nữa.

---

## Lần chạy đầu tiên

1. **Mở ứng dụng và đăng nhập bằng Google.**
2. **Nạp cookie Suno** ở trang **Tài khoản**. Bài công khai có thể tải không cần cookie; bài riêng tư và bài Suno chỉ cho nghe thử thì cần.
3. **Dán link Suno** vào ô trên cùng bên trái trang **Tải nhạc** - một bài, playlist, hồ sơ hay trang khám phá - rồi bấm **Quét bài**. Trang nhiều bài mất khoảng 30 giây vì ứng dụng tự cuộn để nạp hết.
4. **Chọn bài** trong danh sách hiện ra (đã chọn sẵn tất cả), rồi bấm **Tải ngay N bài**, hoặc **Thêm N bài** để đưa vào bảng và tải sau.
5. Bài nào xong thì bấm ▶ để nghe, hoặc biểu tượng thư mục để mở trong Finder / Explorer.

---

## Tính năng

![Suno Downloader](screenshots/vi/cover.webp)

- **Một link, cả loạt bài** - bài lẻ · playlist · hồ sơ · trang khám phá; ứng dụng tự quét rồi đưa danh sách cho bạn chọn.
- **Chọn đúng bài muốn** - tìm, chọn tất cả, giữ chuột kéo qua nhiều dòng; bài đã có được gắn nhãn **Đã tải**, bấm **Bỏ N bài đã tải** là bỏ chọn hết.
- **Tải ngay hoặc tải sau** - tải luôn, hoặc thêm bài trước rồi bấm **Bắt đầu tải** khi sẵn sàng. **Tạm dừng** và **Dừng hẳn** là hai nút riêng.
- **Định dạng &amp; bitrate** - MP3, AAC, Opus (đúng âm thanh của Suno, không chuyển đổi), FLAC, WAV - xem [Định dạng](../README.vi.md#định-dạng).
- **Tải 1-5 bài cùng lúc**, mỗi dòng có ảnh bìa, phần trăm, dung lượng và thời lượng.
- **Kiểm tra từng tệp** - thiếu đoạn, bị lặp hay sai thời lượng thì **báo lỗi** kèm lý do, không bao giờ lặng lẽ lưu nửa bài. Rớt mạng thì ứng dụng tự thử lại trước.
- **Giữ nguyên bảng tải** - đóng ứng dụng giữa chừng, lần sau mở lại các bài vẫn còn; bấm **Bắt đầu tải** để chạy tiếp.
- **Trình phát sẵn có** - nghe bài đã tải ngay trong ứng dụng.
- **Ảnh bìa** lưu cạnh bài hát, cùng tên.
- **Cookie cho bài riêng tư** - dán `cookies.txt` chuẩn Netscape, JSON từ tiện ích trình duyệt hay chuỗi header thô `a=1; b=2`; ứng dụng cho biết đó là tài khoản Suno nào và **đã đăng nhập** hay chưa. Ứng dụng không tự đọc kho cookie của trình duyệt.
- **Kho proxy** - dán proxy kiểu nào cũng được, kiểm tra tất cả, rồi xoay vòng cả kho hoặc dùng một cái cố định.
- **Lịch sử tải** - mọi bài đã tải, có ô tìm; cũng là nguồn của nhãn *Đã tải*.
- **Giao diện sáng và tối, 6 ngôn ngữ** - English · Tiếng Việt · 简体中文 · Español · Русский · العربية (viết phải→trái).

---

## Các trang

### 🔗 Dán link &amp; quét

![Cửa sổ chính](screenshots/vi/main.webp)

Dán một trong các dạng sau vào ô trên cùng bên trái rồi bấm **Quét bài** (**Huỷ quét** để dừng):

| Link | Kết quả |
|---|---|
| `https://suno.com/song/<id>` | đúng bài đó |
| `https://suno.com/playlist/<id>` | mọi bài trong playlist |
| `https://suno.com/@<tên>` | các bài của hồ sơ đó |
| `https://suno.com/explore` | những bài trên trang khám phá |

### ✅ Chọn bài để tải

![Chọn bài](screenshots/vi/scan.webp)

Danh sách mở ra là đã chọn sẵn tất cả. Gõ vào ô tìm để lọc, bấm **Chọn tất cả / Bỏ chọn**, hoặc giữ chuột kéo xuống để chọn nhiều dòng. Nhãn **Đã tải** là bài đã có trong lịch sử; **Bỏ N bài đã tải** sẽ bỏ chọn chúng. **Tải ngay N bài** chạy luôn, **Thêm N bài** chỉ đưa vào bảng.

### ⬇️ Hàng đợi tải

![Hàng đợi](screenshots/vi/queue.webp)

**Bắt đầu tải** để chạy; **Tạm dừng** không lấy bài mới nhưng bài đang tải vẫn xong; **Dừng hẳn** huỷ tất cả. Lọc theo **Đang chờ / Đang tải / Xong / Lỗi** hoặc tìm theo tên. Dòng đã xong có nút nghe, mở thư mục và xoá khỏi bảng; dòng lỗi ghi rõ lý do và có nút **Tải lại**. Nút **⋯** chứa lịch sử tải, mở thư mục, thử lại mọi bài lỗi và xoá các bài đã xong.

Định dạng, bitrate, số bài tải cùng lúc và thư mục lưu nằm ngay cột bên trái, đổi được mà không cần mở Cài đặt.

### ⚙️ Cài đặt

![Cài đặt](screenshots/vi/settings.webp)

- **Ngôn ngữ** và **giao diện** (sáng, tối hoặc theo hệ thống).
- **Thư mục lưu** - mặc định `Music/Suno Downloader`.
- **Định dạng** và **bitrate** - xem [Định dạng](../README.vi.md#định-dạng).
- **Lưu ảnh bìa cạnh bài hát** - ghi ảnh bìa cạnh tệp nhạc, cùng tên.
- **Số bài tải cùng lúc** - 1 đến 5. Mỗi bài chạy một cửa sổ trình duyệt ẩn riêng nên RAM tăng theo số bài; 1-2 là đủ cho đa số máy.
- **Gói sử dụng**, **cập nhật** và liên kết cộng đồng.

### 👤 Tài khoản &amp; cookie Suno

![Tài khoản](screenshots/vi/cookies.webp)

Bấm **Nạp cookie Suno**, dán vào rồi bấm **Nạp cookie**. Nhận `cookies.txt` chuẩn Netscape, JSON từ tiện ích cookie như [Cookie Exporter](https://duckspace.net/cookie-exporter/), hoặc chuỗi header thô như `__session=abc; other=1`. Dòng bên dưới cho biết tài khoản Suno, số cookie, và **Đã đăng nhập** khi có phiên thật - không có thì bài riêng tư sẽ tải lỗi. Email được che một phần; bấm biểu tượng mắt để hiện.

### 🌐 Proxy

![Kho proxy](screenshots/vi/proxy.webp)

Tuỳ chọn. Ở trang **Tài khoản**, mở **Kho proxy** rồi bấm **Thêm proxy**, mỗi dòng một cái. Nhận HTTP, HTTPS và SOCKS5, đặt tên được:

```
203.0.113.24:8080
user:pass@198.51.100.7:3128
US 1 | socks5://user:pass@192.0.2.55:1080
```

**Kiểm tra tất cả** thử với `suno.com` (hoặc trang bạn tự đặt) và cho xoá proxy lỗi bằng một nút. Sau đó chọn ở cột **Proxy** của tài khoản Suno: không dùng, xoay vòng cả kho, hoặc một proxy cố định.

### 🕘 Lịch sử

![Lịch sử](screenshots/vi/history.webp)

Mở từ nút **⋯** phía trên bảng: mọi bài đã tải - ảnh bìa, nghệ sĩ, tên bài, độ dài, dung lượng, ngày - kèm ô tìm. Đây cũng là nguồn của nhãn *Đã tải*, nên quét lại cùng một playlist sẽ không mất công tải trùng. **Xoá lịch sử** chỉ dọn danh sách, tệp nhạc vẫn còn nguyên.

### 🌍 Ngôn ngữ

![Giao diện phải→trái (العربية)](screenshots/07-rtl-arabic.png)

Giao diện có English, Tiếng Việt, 简体中文, Español, Русский và العربية; chọn tiếng Ả Rập thì toàn bộ bố cục chuyển sang viết phải→trái.
