# Crossy Road Game

Đây là một bản mô phỏng đơn giản của trò chơi kiểu "Crossy Road" bằng Three.js.

## Tổng quan

- Ngôn ngữ: HTML + CSS + JavaScript
- Thư viện: three.js (được load từ CDN trong `index.html`)
- Cấu trúc chính:
  - `index.html` — trang chính, chứa canvas và các nút điều khiển
  - `script.js` — logic game (tạo scene, camera, đối tượng, điều khiển, va chạm)
  - `style.css` — kiểu dáng cho giao diện và nút

## Cách chơi

- Mục tiêu: Điều khiển con gà di chuyển qua các "lane" để tích điểm mà không bị va chạm với xe và xe tải.
- Khi gà tiến lên mỗi làn mới (forward), điểm sẽ tăng (hiển thị ở góc phải trên).
- Nếu gà chạm vào một phương tiện (car hoặc truck), màn hình kết thúc (`#end`) sẽ hiển thị — bấm "Retry" để chơi lại.

## Điều khiển

- Bàn phím: phím mũi tên
  - Mũi tên lên: di chuyển tiến
  - Mũi tên xuống: lui lại
  - Mũi tên trái / phải: sang trái / phải
- Nút trên màn hình: có 4 nút tương ứng (Forward, Left, Backward, Right)
- Nút `Retry`: đặt lại trò chơi về trạng thái ban đầu

## Cách chạy (cục bộ)

Bạn chỉ cần mở `index.html` trong trình duyệt. Một vài gợi ý:

- Mở trực tiếp (Explorer/PowerShell):

```powershell
cd "d:\Crossy-Road-Game-main"
Start-Process index.html
```

- Hoặc phục vụ qua HTTP (đề nghị để tránh một số hạn chế của trình duyệt khi tải tài nguyên):

```powershell
cd "d:\Crossy-Road-Game-main"
# Nếu có Python (3.x)
python -m http.server 8000; Start-Process http://localhost:8000
```

- Hoặc dùng extension "Live Server" trong VS Code để phục vụ dự án.

## Kiến trúc & cơ chế chính (tóm tắt)

- `Lane` — mỗi làn có loại: `field`, `forest`, `car`, `truck`.
  - `field`: bề mặt cỏ tĩnh
  - `forest`: có cây cản chướng ngại (occupiedPositions)
  - `car` / `truck`: đường có phương tiện di chuyển theo `direction` và `speed`
- Khi người chơi yêu cầu di chuyển, lệnh được ghi vào mảng `moves` và thực hiện mượt trong khoảng `stepTime` ms.
- Va chạm: nếu gà và phương tiện cùng làn có vùng chồng lên nhau theo trục X thì xem là va chạm và hiển thị màn `end`.
- Camera là Orthographic và đặt chế độ nghiêng để nhìn cảnh từ trên xuống.

## Tham số bạn có thể thay đổi nhanh trong `script.js`

- `columns` — số cột (khoảng ngang)
- `positionWidth` — kích thước mỗi ô
- `stepTime` — thời gian (ms) để thực hiện một bước
- `laneSpeeds` — mảng các tốc độ có thể dùng cho làn xe
- `vechicleColors`, `threeHeights` — tùy chỉnh màu xe và chiều cao cây

Những thay đổi ở các giá trị này sẽ ảnh hưởng trực tiếp tới trải nghiệm (khoảng cách, tốc độ, độ khó).

## Vấn đề thường gặp & khắc phục

- Màn hình đen / không hiển thị 3D: kiểm tra kết nối Internet (three.js được load từ CDN). Nếu muốn chạy offline, tải về file `three.min.js` và thay đường dẫn trong `index.html`.
- Hiệu năng kém: tắt shadow hoặc antialias trong `WebGLRenderer` (trong `script.js`) hoặc giảm số lượng đối tượng trên màn (giảm `columns` hoặc số phương tiện/làn).
- Vấn đề về chính xác va chạm: va chạm hiện tại là phép kiểm tra bounding-box theo 1 chiều (X). Nếu cần chính xác hơn, có thể dùng Raycaster hoặc bounding-box 3D.

## Mở rộng ý tưởng

- Thêm hiệu ứng âm thanh khi di chuyển / va chạm.
- Thêm các loại phương tiện mới hoặc chướng ngại vật di động khác.
- Thêm hệ thống cấp độ, tăng tốc độ theo điểm.
- Lưu điểm cao (high score) vào localStorage.

## Giấy phép

Bạn có thể sử dụng hoặc chỉnh sửa mã này cho mục đích cá nhân. Nếu cần, thêm file LICENSE (ví dụ MIT) để phân định rõ hơn.

---

Nếu bạn muốn, tôi có thể:
- Dịch README này sang tiếng Anh
- Thêm hướng dẫn nhanh để chạy bằng Node.js static server
- Hoặc cập nhật `index.html` để tải `three.js` cục bộ

Chỉ bảo tôi muốn gì tiếp theo.
