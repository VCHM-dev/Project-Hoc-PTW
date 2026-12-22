# Project Rules — HTML & CSS Knowledge Base (`Project-Hoc-PTW`)

## 1. Cấu trúc & Chống trùng lặp
- **Không tạo mục gom chung** (như "Kiến thức mới" / "Hiện đại"). Luôn xếp kiến thức, bài tập và công cụ trực quan mới vào **đúng mục có sẵn** phù hợp. Chỉ tạo mục mới khi nội dung thực sự không thuộc phạm vi của bất kỳ mục nào hiện có (ví dụ: Bảng thuật ngữ chuyên ngành).
- **Chống trùng lặp khi cập nhật từ LMS:** Mục đã có thì giữ nguyên hoặc bổ sung chi tiết còn thiếu vào thẻ hiện tại; không tạo thẻ trùng lặp.

## 2. Trình bày dễ hiểu, trực quan cho người mới
- **Popup kiến thức:**
  - Viết ngắn gọn, tiếng Việt đời thường, **tách gạch đầu dòng** khi mô tả có từ 2 ý trở lên (không viết đoạn văn dài đặc chữ).
  - Luôn giữ dòng **`Dùng khi nào:`** (1 câu ứng dụng thực tế) và **`Lưu ý:`** tách riêng, in đậm nhãn đầu dòng.
  - Khi làm **chú thích thuật ngữ (inline tooltip)** trong popup, dùng biên từ an toàn `(?<![a-zA-Z0-9-])...(?![a-zA-Z0-9-])` để **không cắt đôi tên CSS ghép dấu `-`** (như `border-box`, `inline-block`, `border-radius`) và **không gạch chân trong khung Lưu ý/code**.
- **Giải phẫu cú pháp & ví dụ trực quan:**
  - Khi giải thích tên gọi chuyên ngành của các thành phần trong cú pháp (như `.btn { color: white; }` hoặc `<a href="...">...</a>`), **gom vào 1 sơ đồ tô màu chỉ rõ vị trí từng phần**, không tách rời thành nhiều dòng bảng rời rạc.
- **Công cụ học trực quan (Labs/Playgrounds):**
  - Ưu tiên tiếng Việt đơn giản, có **nút thử nhanh (presets)**, công tắc **Sai vs Đúng** khi cần minh họa lỗi thường gặp, và **giải thích bằng câu đầy đủ** (ví dụ: vì sao Selector A thắng Selector B).
- **Nội dung có tính toán:**
  - Luôn ghi rõ **công thức tính** (như `rem = px ÷ cỡ chữ html`, `% = (px ÷ rộng cha) × 100`, `content-box` vs `border-box`) kèm ví dụ số cụ thể.

## 3. Kiểm tra & Đồng bộ GitHub Pages
- Trước khi commit thay đổi vào `index.html`, kiểm tra cú pháp JavaScript trong thẻ `<script>` bằng `node` (`new Function(...)`).
- Không để chuỗi `</script>` nguyên bản bên trong chuỗi JS literal.
- Commit và đẩy lên nhánh `main` của `https://github.com/VCHM-dev/Project-Hoc-PTW`.
