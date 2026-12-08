# Lợi Lợi さん — Website giáo viên tiếng Nhật

Website một trang, 3 ngôn ngữ (Tiếng Việt / English / 日本語), chạy trực tiếp trên Vercel, không cần build.

## Cấu trúc
- `index.html` — toàn bộ trang (giao diện, nội dung, bản dịch)
- `images/` — ảnh dùng trên trang (`chan-dung.png`, `giao-vien-2.jpg`)

## Ảnh
- Hình minh họa khóa học, bài viết và logo được vẽ sẵn bằng SVG ngay trong `index.html`.
- Ảnh giáo viên: `images/chan-dung.png` (tách nền), `images/giao-vien-2.jpg`.
- Mã QR Zalo: đặt file `images/qr.png` để thay ô trống.

## Video giới thiệu
Mở `index.html`, tìm dòng `var VIDEO_URL = "";` và dán link dạng
`https://www.youtube.com/embed/MÃ_VIDEO`.

## Cập nhật
Sửa file trên GitHub → Commit → Vercel tự cập nhật trang sau vài giây.
