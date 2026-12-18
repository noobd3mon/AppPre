# AppPre

AppPre là trang web tĩnh. Giao diện nằm trong `index.html`, còn ảnh nằm trong `assets/`.

## Chạy trên máy

1. Clone repo rồi vào thư mục `AppPre`.
2. Chạy `python3 -m http.server 4173 --bind 127.0.0.1`.
3. Mở `http://127.0.0.1:4173/` trong trình duyệt. Cần kết nối đến `cdn.tailwindcss.com`, `unpkg.com` và `cdnjs.cloudflare.com` để tải đầy đủ giao diện.

## Bộ khung ảnh Elingo

Nhánh `elingo-frames` có 323 ảnh WebP. Mở `frames.json` để tìm khung theo tên hoặc chủ đề. Trường `file` trỏ đến ảnh và `cells` mô tả vị trí các ô ảnh khi có. [Xem bộ khung nguồn](https://github.com/noobd3mon/aqua-patches/tree/elingo-frames)
