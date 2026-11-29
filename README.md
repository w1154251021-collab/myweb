# 黃美美 (Mei) · Math Portfolio

Trang cá nhân tĩnh (một file `index.html`) giới thiệu hồ sơ học thuật, các mô hình toán học và dự án của **Mei** – nghiên cứu viên toán ứng dụng / khoa học tính toán. Giao diện tiếng Trung phồn thể (`zh-Hant`), có chế độ **Bảng đen** (tối) và **Giấy luận văn** (sáng).

> Demo (sau khi bật GitHub Pages): `https://<username>.github.io/<repo>/`

## ✨ Tính năng

- **Hero động**: canvas vẽ đường hoa hồng cực (polar rose) và đường xoắn ốc vàng (golden spiral), phản ứng theo chuột.
- **Công thức toán KaTeX**: mô hình LWR (dòng giao thông) và ELBO / KL divergence.
- **Bộ thử LaTeX trực tiếp**: gõ LaTeX và xem kết quả ngay, kèm vài preset (đồng nhất thức Euler, tích phân Gauss, phương trình Faraday).
- **Phòng thí nghiệm hình học**: đường cong Lissajous với thanh trượt `a`, `b`, `δ` và điểm chuyển động.
- **Chuyển giao diện sáng/tối**, ghi nhớ lựa chọn bằng `localStorage`.
- **Responsive**, có menu mobile, tôn trọng `prefers-reduced-motion`.
- Nút **sao chép email** (Clipboard API, có fallback).

## 🧱 Công nghệ

| Thành phần | Dùng để |
| --- | --- |
| HTML5 + Canvas 2D | Cấu trúc trang, hoạt ảnh toán học |
| [Tailwind CSS (CDN)](https://tailwindcss.com/) | Giao diện |
| [KaTeX 0.16.11](https://katex.org/) | Hiển thị công thức |
| Google Fonts | Inter, JetBrains Mono, Noto Sans/Serif TC |

Không cần build, không có dependency cục bộ. Cần Internet để tải Tailwind, KaTeX và font từ CDN.

## 🚀 Chạy cục bộ

```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>

# Cách 1: mở trực tiếp
open index.html            # macOS  (Linux: xdg-open, Windows: start)

# Cách 2: chạy server tĩnh
python3 -m http.server 8000
# rồi mở http://localhost:8000
```

## 🌐 Triển khai lên GitHub Pages

1. Tạo repo mới trên GitHub, rồi đẩy code lên:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
2. Vào **Settings → Pages**.
3. Ở mục **Build and deployment**, chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)` → **Save**.
4. Sau ~1 phút, trang sẽ có tại `https://<username>.github.io/<repo>/`.

> Nếu đặt tên repo là `<username>.github.io`, trang sẽ nằm ngay ở `https://<username>.github.io/`.

## ✏️ Tùy chỉnh nội dung

Tất cả nội dung nằm trong `index.html`. Những chỗ nên sửa trước khi công khai:

| Việc cần làm | Tìm trong file |
| --- | --- |
| Tên, tiêu đề, mô tả | thẻ `<title>`, `<meta name="description">`, `<h1>` |
| Email liên hệ | `id="email-text"` (hiện là `mei.math@example.com`) |
| Link GitHub / Scholar / ORCID / LinkedIn | các thẻ `<a href="https://github.com">` … ở mục **Contact** |
| Link Live Demo / GitHub Source của 3 dự án | mục **Projects** (hiện đều trỏ về trang chủ) |
| Ảnh đại diện | `id="avatar-img"` (hiện là ảnh placeholder từ `placehold.co`) |
| Bảng màu / font | khối `tailwind.config` trong `<head>` |

## 📁 Cấu trúc repo

```
.
├── index.html     # toàn bộ trang web
├── README.md      # tài liệu này
└── BUGFIXES.md    # nhật ký các lỗi đã sửa
```

## 🐞 Lỗi đã sửa

Xem chi tiết trong [BUGFIXES.md](./BUGFIXES.md).

## 📄 Giấy phép

Chọn một giấy phép phù hợp (ví dụ MIT) và thêm file `LICENSE`. Nếu chưa chọn, mặc định mọi quyền được bảo lưu cho tác giả.
