# PWA cho iOS & Android — Tiền trọ OFFLINE

## Cấu trúc
- `index.html` (đã chèn manifest + iOS meta + thanh Cài ứng dụng)
- `manifest.webmanifest`
- `sw.js` (Service Worker)
- `icons/` (đủ kích thước, có maskable + apple-touch-icon)

## Cài đặt (Android/Chrome)
1. Mở URL trang (HTTPS).
2. Thanh "⬇️ Cài ứng dụng" sẽ hiện hoặc biểu tượng cài trong thanh địa chỉ.
3. Nhấn **Cài đặt**.

## Cài đặt (iOS — Safari)
1. Mở URL trang trên Safari.
2. Nhấn **Share** (mũi tên ↑) → **Add to Home Screen**.
3. Mở app từ màn hình chính (chạy full-screen, offline).

## Deploy nhanh (GitHub Pages)
- Push toàn bộ thư mục này lên repo GitHub.
- Vào **Settings → Pages**:
  - Source: **Deploy from Branch** (branch: `main`, folder: `/`).
- Chờ build xong, truy cập `https://<tài_khoản>.github.io/<repo>/`.

## Ghi chú
- Cần HTTPS để `beforeinstallprompt` hoạt động (Chrome/Android).
- iOS không có `beforeinstallprompt`, nên có **toast** hướng dẫn người dùng.
- Service Worker cache offline các file tĩnh; nội dung LocalStorage vẫn giữ nguyên.
- Nếu bạn đổi tên file/thêm JS/CSS khác, cập nhật danh sách `ASSETS` trong `sw.js`.
- Khi cập nhật lớn, đổi `CACHE_NAME` để ép người dùng nhận bản mới.