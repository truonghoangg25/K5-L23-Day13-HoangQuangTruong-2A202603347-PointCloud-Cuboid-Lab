# Báo cáo Day 13 — Hoàng Quang Trường, 2A202603347

## 1. Kết luận trước

- MSSV: 2A202603347.
- Task CVAT: `D13-2A202603347`.
- Hệ điều hành: Windows 11, WSL2 Ubuntu.
- CVAT Server: 2.74.1.
- CVAT SDK: 2.83.0.
- Trình duyệt: Chrome.
- Danh sách 10 frame: s01f15, s01f37, s02f33, s02f51, s03f22, s03f58, s04f08, s04f56, s05f12, s05f44.

Task hiện có 94 cuboid trên 10 frame. Frame ít cuboid nhất: s01f37, s03f58 (4 cuboid/frame).

Phiếu tự kiểm ghi nhận 93/94 cuboid có cảnh báo. Có 94 cuboid có length nhỏ hơn width và 6 cuboid có tâm cách LiDAR trên 50 m. Cần đối chiếu trực tiếp hướng cuboid và sự tương thích giữa CVAT Server với SDK trước khi kết luận nguyên nhân.

Chưa ghi nhận nguyên nhân cụ thể khiến frame này có ít hộp nhất. Quy trình tạo cuboid, xuất bảng A và tự kiểm đã thực hiện thành công. Hướng yaw và quy ước chiều dài, chiều rộng vẫn cần xác minh.

| Class | Số cuboid |
| --- | ---: |
| Car | 87 |
| Truck | 4 |
| Bus | 2 |
| Pedestrian | 1 |
| Cyclist | 0 |

| Frame | Số cuboid | Mức yêu cầu |
| --- | ---: | ---: |
| s01f15 | 6 | 8 |
| s01f37 | 4 | 5 |
| s02f33 | 7 | 5 |
| s02f51 | 5 | 5 |
| s03f22 | 13 | 5 |
| s03f58 | 4 | 5 |
| s04f08 | 18 | 5 |
| s04f56 | 9 | 5 |
| s05f12 | 12 | 5 |
| s05f44 | 16 | 5 |

**Cách sử dụng CVAT 3D:**

- Quan sát toàn cảnh bằng Perspective, xoay, dời và phóng to hoặc thu nhỏ point cloud.
- Tạo cuboid dạng Shape, đặt hộp bằng nháy đúp, chỉnh tâm và kích thước trong Top, Side và Front.
- Bật Cuboid orientation để kiểm tra hướng; dùng preview để đối chiếu cuboid trên ảnh camera.

## 2. Đọc frame (Bước 2)

Ảnh: `t1-s01f15-3d`, `t1-s01f15-top`, `t1-s01f37-3d`, `t1-s01f37-top`.

Hệ tọa độ VF: +X hướng trái, +Y hướng sau, +Z hướng lên; phía trước xe là −Y.

| Frame | Phía trước trên ảnh; +X, +Y | Mặt đường | Vật xa nhất đọc được | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
| --- | --- | --- | --- | --- | --- | --- |
| s01f15 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận |
| s01f37 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận |

Về nguyên lý, camera cung cấp màu sắc, đặc điểm bề mặt và chi tiết nhận dạng trực quan; LiDAR cung cấp khoảng cách vật lý, tọa độ 3D và phân bố hình học. Chưa ghi nhận đầy đủ các ví dụ cụ thể từ hai frame để đối chiếu.

### Tám frame lướt

| Frame | Phía trước ở cạnh nào của ảnh | Điều lạ |
| --- | --- | --- |
| s02f33 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận |
| s02f51 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận |
| s03f22 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận |
| s03f58 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận |
| s04f08 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận |
| s04f56 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận |
| s05f12 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận |
| s05f44 | Chưa ghi nhận kết quả đối chiếu thực tế | Chưa ghi nhận |

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ảnh: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật | Frame, idx | Class | Yaw đúng hướng? | Đáy chạm đường? | Kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
| --- | --- | --- | --- | --- | --- | --- |
| (a) Xe con gần | s01f15 #1 | Car | Chưa ghi nhận kết quả đối chiếu thực tế | Gần mức mặt đường tham chiếu | Chưa ghi nhận | 1.925 × 4.782 × 1.712 m; cần đối chiếu loại vật thực tế |
| (b) Xe buýt hoặc xe tải | s04f08 #10 | Truck | Chưa ghi nhận kết quả đối chiếu thực tế | Thấp hơn mức tham chiếu; cần kiểm tra khả năng chìm | Chưa ghi nhận | 2.523 × 6.824 × 3.627 m; cần đối chiếu loại vật thực tế |
| (c) Người đi bộ hoặc xe hai bánh | s03f22 #12 | Pedestrian | Chưa ghi nhận kết quả đối chiếu thực tế | Thấp hơn mức tham chiếu; cần kiểm tra khả năng chìm | Chưa ghi nhận | 0.984 × 1.292 × 1.576 m; cần đối chiếu loại vật thực tế |

Kết quả hiệu chuẩn cá nhân: chưa có thông tin xác nhận.

Chưa lập danh sách riêng các vật thể bị bỏ qua do thiếu căn cứ.

## 4. Bốn hiện tượng chất lượng (Bước 4)

| Hiện tượng | Frame / ảnh / nguồn | Nguyên nhân (giả thuyết) | Dấu hiệu quan sát | Hệ quả theo guideline |
| --- | --- | --- | --- | --- |
| Bóng che | `t4-1-bong-che.png`; frame và nguồn chưa được ghi nhận | Vật cản có thể chắn tia LiDAR | Chưa ghi nhận | Kiểm occluded và phần hình học có thể suy luận |
| Thưa ở xa | `t4-2-thua-o-xa.png`; frame và nguồn chưa được ghi nhận | Mật độ điểm có thể giảm theo khoảng cách | Chưa ghi nhận | Áp dụng quy tắc 15–20% và LOW_VISIBILITY |
| Phản xạ thấp | `t4-3-phan-xa-thap.png`; frame và nguồn chưa được ghi nhận | Có thể liên quan đến vật liệu hoặc góc tới | Chưa ghi nhận | Không khẳng định nguyên nhân nếu thiếu bằng chứng |
| Điểm lạ | `t4-4-diem-la.png`; frame và nguồn chưa được ghi nhận | Có thể do nhiễu hoặc phản xạ | Chưa ghi nhận | Không gán điểm lạ thành vật thể |

## 5. Số từ cuboid của tôi (Bước 5)

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r | yaw_deg | Nhận xét |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| s01f15 #1 (Car) | -1.122 m | 1.712 m | -1.978 m | 3.61 m | 3.781 m | 0.0° | Gần mức mặt đường tham chiếu |
| s04f08 #10 (Truck) | -0.391 m | 3.627 m | -2.205 m | 19.96 m | 19.965 m | 176.7° | Thấp hơn mức tham chiếu; cần kiểm tra khả năng chìm |
| s03f22 #12 (Pedestrian) | -1.337 m | 1.576 m | -2.125 m | 42.24 m | 42.261 m | 170.7° | Thấp hơn mức tham chiếu; cần kiểm tra khả năng chìm |

### (a) Khoảng cách gần nhất và xa nhất

- Gần nhất: s01f15 #1 (Car), dist_m = 3.61 m; r = 3.781 m.
- Xa nhất: s03f22 #11 (Car), dist_m = 59.34 m; r = 59.344 m.

### (b) Đối chiếu kích thước

- Car s01f15 #1 (Car): 1.925 × 4.782 × 1.712 m.
- Pedestrian s03f22 #12 (Pedestrian): 0.984 × 1.292 × 1.576 m.

Kích thước xuất từ Bảng A cần được đối chiếu với bảng 4.3. Cảnh báo đảo chiều dài và chiều rộng chưa được xác minh nguyên nhân.

Các kích thước ngoài khoảng tham chiếu cần được đối chiếu với hình học thực tế và hướng cuboid. Hiện tượng length < width xuất hiện hàng loạt, nhưng nguyên nhân chưa được xác minh.

### (c) Hướng yaw

Theo hệ VF, xe cùng chiều phía trước có yaw gần 270°, xe ngược chiều có yaw gần 90°.

Theo quy ước hệ tọa độ VF, xe hướng về phía trước có yaw tham chiếu 270°, xe hướng ngược lại có yaw tham chiếu 90°. Chưa xác nhận đầy đủ hướng thực tế của các xe được chọn.

### Mật độ theo khoảng cách

| Cuboid (frame, idx, class) | dist_m | Số điểm (points_in) |
| --- | ---: | ---: |
| s04f56 #1 (Car) | 5.94 m | 4147 |
| s03f58 #3 (Car) | 14.82 m | 749 |
| s03f22 #9 (Car) | 24.86 m | 434 |
| s04f56 #6 (Car) | 40.65 m | 114 |

Trong hai mẫu đã chọn, khoảng cách tăng 6.84 lần, số điểm thay đổi từ 4147 xuống/lên 114 điểm.
Số điểm mẫu xa bằng 2.7% số điểm mẫu gần.

Tham chiếu slide: 1968 điểm ở 0–10 m; 718 ở 10–20 m; 214 ở 20–30 m; 72 ở 30–40 m; 19 ở 60–80 m.

Số điểm còn phụ thuộc vào kích thước cuboid, che khuất và hình học của vật thể; không chỉ phụ thuộc khoảng cách.

### Tự kiểm và chỉnh sửa

- Số cuboid có cảnh báo: 93/94.
- Cuboid có length < width: 94.
- Cảnh báo không đồng nghĩa với lỗi ground truth và không trực tiếp tính điểm.
- Cuboid đã sửa thứ nhất: chưa ghi nhận frame, idx và nội dung sửa.
- Cuboid đã sửa thứ hai: chưa ghi nhận frame, idx và nội dung sửa.
- Các cảnh báo còn lại được giữ trong phiếu tự kiểm. Nguyên nhân cụ thể cần được xác minh trước khi kết luận.

 và kết quả đối chiếu.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

### (a) Ý nghĩa của nhãn

Nhãn 3D đo bằng mét để mô hình học được vị trí, kích thước vật lý và hướng của vật thể trong không gian thực thay vì chỉ học tọa độ pixel.

Vật thưa điểm cần quy tắc riêng để hạn chế nhãn thiếu căn cứ, tránh đưa sai lệch hình học và thông tin không đáng tin vào dữ liệu huấn luyện.

### (b) Sử dụng AI

- Công cụ: ChatGPT.
- Nội dung: tìm hiểu hướng dẫn Lab 13, thiết lập môi trường, sử dụng CVAT, giải thích guideline và hỗ trợ chuẩn hóa báo cáo.
- Cách sử dụng: hỗ trợ tạo lệnh Ubuntu, tính toán và trình bày số liệu từ các file do script gốc của lab xuất ra.

### (c) Điều còn chưa chắc

Sự khác biệt phiên bản CVAT Server và SDK, quy ước length/width và hướng yaw cần được xác minh thêm. Cảnh báo tự kiểm không đủ để kết luận toàn bộ cuboid sai.

### Giới hạn của báo cáo

Báo cáo trình bày kết quả thực hành cá nhân và các số liệu
đã xuất từ công cụ. Một số nhận xét định tính, kết quả hiệu chuẩn
và nội dung đối chiếu trực tiếp với ảnh chưa được ghi nhận đầy đủ.
Không đưa ra kết luận chắc chắn khi chưa có đủ bằng chứng.
