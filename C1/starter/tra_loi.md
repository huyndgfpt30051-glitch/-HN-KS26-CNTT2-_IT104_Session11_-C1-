# Trả lời bài C1 — Xưởng gốm Đất Nung 

## 1. Khắc phục thu nhỏ trang và tràn ngang trên điện thoại
- **Nguyên nhân:** Thiếu thẻ `<meta name="viewport">` trong `<head>` khiến trình duyệt di động giả lập khung nhìn desktop rồi thu nhỏ toàn trang, dẫn đến chữ li ti và phải cuộn ngang.
- **Cách sửa:** Thêm đúng một thẻ chuẩn của môn vào `<head>` của `index.html`:
html
  <meta name="viewport" content="width=device-width, initial-scale=1.0">