# Thánh địa Mỹ Sơn — Quần thể Tháp B · C · D

Trang web giới thiệu quần thể tháp Chăm Mỹ Sơn bằng mô hình 3D tương tác. Người xem có thể khám phá các công trình ở Khu B, C và nhà dài D, đổi góc camera, điều chỉnh ánh sáng và mở thông tin từng di tích.

## Tính năng

- Mô hình 3D dựng bằng Three.js, với vật liệu gạch và cảnh quan được tạo trực tiếp trong trình duyệt.
- Chọn góc nhìn Flycam, Khu B, Khu C, nhà dài D1–D2 hoặc góc đi bộ.
- Xoay, thu phóng và di chuyển góc nhìn bằng chuột hoặc thao tác cảm ứng.
- Chọn ánh sáng nắng chiều, hoàng hôn hoặc bình minh.
- Bật/tắt nhãn công trình, khách tham quan minh họa và giao diện điều khiển.
- Chọn nhãn hoặc nhấp vào công trình để xem phần giới thiệu và điểm nổi bật.

## Chạy trang web

Đây là trang web tĩnh, không cần cài đặt gói dự án hay chạy bước build. Mở `index.html` bằng trình duyệt hoặc phục vụ thư mục bằng một máy chủ web tĩnh. Ví dụ, nếu máy đã cài Python:

```bash
python3 -m http.server 8000
```

Sau đó truy cập <http://localhost:8000>.

Trang tải Tailwind CSS, Three.js, OrbitControls và phông chữ từ CDN, vì vậy cần kết nối Internet để các tài nguyên này hoạt động đầy đủ.

## Điều khiển

- **Chuột:** kéo để xoay cảnh, cuộn để phóng to/thu nhỏ.
- **Điện thoại/máy tính bảng:** kéo và chụm hai ngón để điều khiển góc nhìn.
- **Thanh dưới màn hình:** chọn góc camera có sẵn.
- **Thanh trên màn hình:** đổi ánh sáng, bật/tắt nhãn hoặc khách tham quan.
- **Nhãn/công trình:** chọn để xem thông tin; dùng nút ✕ để đóng bảng thông tin.
- **Nút mắt:** ẩn hoặc hiện giao diện.

## Cấu trúc thư mục

- `index.html` — giao diện, kiểu dáng và mã Three.js tạo cảnh 3D, dữ liệu công trình cùng các tương tác.
- `script.js` — tiện ích cập nhật phần tử có ID `currentTime` bằng thời gian UTC mỗi giây. Hiện `index.html` không nhúng tệp này và cũng không có phần tử `currentTime`, nên tiện ích chưa được sử dụng trên trang.
