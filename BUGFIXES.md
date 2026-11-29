# Bug Fixes

Các lỗi được tìm thấy trong `index.html` gốc (140 KB, 1763 dòng) và cách đã xử lý. Bản sau khi sửa chỉ còn ~70 KB.

## 🔴 Nghiêm trọng

### 1. Lộ cấu hình Firebase và token xác thực trong mã nguồn
- **Hiện tượng:** Dòng 2–817 là các `<script data-bard-client-injected>` do công cụ tạo trang (Gemini/Bard) chèn vào khi "Lưu trang". Chúng chứa **Firebase `apiKey`, `projectId`, `appId` và một JWT** (`eyJhbGci…`).
- **Rủi ro:** Đưa lên GitHub công khai sẽ làm lộ thông tin, GitHub secret scanning có thể gắn cảnh báo. Ngoài ra các script này gửi `postMessage` lên `gemini.google.com`, chặn phím cuộn và chèn logic không liên quan.
- **Cách sửa:** Xóa toàn bộ 12 script được chèn, giữ lại đúng phần mã của trang.
- **Khuyến nghị:** Token trong file gốc nên coi là đã lộ; nếu từng chia sẻ file này ở đâu đó thì không dùng lại.

### 2. Lỗi JS `TypeError` làm sập toàn bộ hoạt ảnh
- **Hiện tượng:** Đoạn script cuối gọi `document.getElementById('toggle-edit-btn').addEventListener(...)`, nhưng thanh công cụ chỉnh sửa (`#studio-toolbar`) đã bị xóa khỏi HTML, nên kết quả là `null` và script dừng với `TypeError: Cannot read properties of null`.
- **Hậu quả:** Mọi code phía sau không bao giờ chạy, gồm các listener `resize` và `load`. Tức là: canvas hero và canvas Lissajous **không được vẽ**, bộ thử LaTeX không cập nhật, KaTeX không render lại.
- **Cách sửa:** Gỡ hoàn toàn khối "chế độ chỉnh sửa / xuất HTML" (tham chiếu `toggle-edit-btn`, `edit-btn-text`, `avatar-upload-label`, `avatar-input`, `export-html-btn`), cùng CSS `.edit-active` và 7 thuộc tính `data-editable` không còn tác dụng.

## 🟠 Trung bình

### 3. Nhãn thanh trượt Lissajous hiển thị sai giá trị ban đầu
- **Hiện tượng:** HTML ghi cứng `a = 6` và `δ = 1.55`, trong khi thanh trượt thực tế mặc định là `a = 3` và `δ = 1.57`.
- **Cách sửa:** Sửa giá trị tĩnh cho khớp và gọi `updateLissajousLabels()` khi trang tải xong.

### 4. Block CSS Tailwind biên dịch sẵn dài 28 KB bị kẹt trong file
- **Hiện tượng:** Dòng 906 là CSS do Tailwind CDN sinh ra lúc chạy, bị lưu cứng vào snapshot. Nó trùng lặp với CDN và có thể lệch khi đổi class.
- **Cách sửa:** Xóa block này; Tailwind CDN sinh lại khi trang tải.

### 5. Thuộc tính `width`/`height` cố định trên `<canvas>`
- **Hiện tượng:** `width="933" height="493"` và `width="478" height="340"` là kích thước của máy đã lưu file.
- **Cách sửa:** Bỏ đi; kích thước được tính lại bằng JS theo `devicePixelRatio` khi tải và khi resize.

## 🟡 Nhẹ / cải thiện

### 6. Sao chép email dùng API đã lỗi thời
- `document.execCommand('copy')` bị deprecate và luôn báo "đã sao chép" kể cả khi thất bại.
- **Sửa:** Dùng `navigator.clipboard.writeText()`, fallback sang `execCommand`, và thông báo đúng kết quả.

### 7. `localStorage` không có `try/catch`
- Ở chế độ riêng tư hoặc khi bị chặn, truy cập `localStorage` có thể ném lỗi và làm hỏng việc chuyển giao diện.
- **Sửa:** Bọc truy cập trong hàm `storage.get/set` an toàn.

### 8. Hoạt ảnh không tôn trọng `prefers-reduced-motion`
- **Sửa:** Người dùng bật "giảm chuyển động" sẽ thấy hình tĩnh, không chạy vòng `requestAnimationFrame` liên tục. Slider vẫn vẽ lại tức thì.

### 9. Thiếu null-check cho các phần tử DOM
- **Sửa:** Mọi `getElementById` quan trọng đều được kiểm tra trước khi dùng, để một phần tử thiếu không làm sập cả script.

### 10. Thiếu meta SEO và favicon
- **Sửa:** Thêm `meta description`, `theme-color`, thẻ Open Graph và favicon (∑) dạng SVG nội tuyến, tránh lỗi 404 `/favicon.ico` trên GitHub Pages.

## ⚠️ Việc còn tồn đọng (cần bạn điền)

Đây là nội dung giữ chỗ, không phải lỗi code:

- Email `mei.math@example.com`.
- 3 dự án đều có link `Live Demo` / `GitHub Source` trỏ về `https://github.com`; 4 link xã hội trỏ về trang chủ của từng dịch vụ.
- Ảnh đại diện đang là placeholder từ `placehold.co`; nên dùng ảnh trong repo (ví dụ `assets/avatar.jpg`).
- Tailwind CDN (`cdn.tailwindcss.com`) chỉ khuyến nghị cho phát triển; nếu cần hiệu năng tốt hơn, hãy build CSS bằng Tailwind CLI.
