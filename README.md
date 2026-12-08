# Lợi Lợi さん — Website giáo viên tiếng Nhật

Website một trang, 3 ngôn ngữ (Tiếng Việt / English / 日本語), chạy trực tiếp trên Vercel, không cần build.

## Cấu trúc
- `index.html` — toàn bộ trang (giao diện, nội dung, bản dịch)
- `images/` — ảnh dùng trên trang (`chan-dung.png`, `giao-vien-2.jpg`)

## Thêm ảnh
Đặt ảnh vào thư mục `images/` đúng tên sau, trang sẽ tự hiện:
`khoa-1.jpg` … `khoa-12.jpg` (ảnh khóa học), `hv-1.jpg` … `hv-3.jpg` (ảnh học viên),
`blog-1.jpg` … `blog-3.jpg` (ảnh bài viết), `qr.png` (mã QR Zalo).

## Video giới thiệu
Mở `index.html`, tìm dòng `var VIDEO_URL = "";` và dán link dạng
`https://www.youtube.com/embed/MÃ_VIDEO`.

## Cập nhật
Sửa file trên GitHub → Commit → Vercel tự cập nhật trang sau vài giây.
