---
description: Quy tắc thiết kế Mobile First cho NateCue (Design rule)
---

# Quy tắc thiết kế Mobile First (NateCue)

Tất cả các thành phần UI và tính năng mới phải được phát triển theo tư duy **Mobile First**.

## 1. Ưu tiên hiển thị
- Các tính năng điều hướng cốt lõi (đổi ngôn ngữ, dark mode, menu chính) **PHẢI** hiển thị trên mobile. 
- Tránh sử dụng class `hidden` cho các tính năng quan trọng ở breakpoint mặc định (mobile).
- Nếu thiếu không gian, hãy tối ưu kích thước icon hoặc sử dụng icon-only thay vì ẩn hoàn toàn.

## 2. Breakpoints & Responsive
- Luôn viết CSS/Tailwind theo hướng cộng dồn: mặc định cho mobile, dùng prefix `sm:`, `md:`, `lg:` để mở rộng cho màn hình lớn.
- Ví dụ:
  ```jsx
  <div className="flex flex-col md:flex-row">...</div>
  ```

## 3. Tương tác mượt mà
- Các phần tử tương tác (button, link) phải có kích thước tối thiểu `44x44px` hoặc `h-9` / `h-10` trong Tailwind để dễ dàng chạm bằng ngón tay.
- Khoảng cách (gap/padding) trên mobile cần thông thoáng nhưng vẫn tiết kiệm diện tích.

## 4. Kiểm thử
- Luôn kiểm tra giao diện trên chế độ giả lập Mobile (iPhone SE/iPhone 12/14 Pro) trong DevTools trước khi hoàn tất công việc.
