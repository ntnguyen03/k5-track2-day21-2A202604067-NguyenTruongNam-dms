# Báo cáo Day 21 · G03

## Dữ liệu và kết quả xuất

G03 dùng 3 clip c1–c3 và 12 ảnh theo manifest của lớp. Ba clip có cùng kích thước 640 × 480, dài 16 giây, CFR 30 fps. Clip c2 là ảnh xám tổng hợp. Ba ảnh LaPa dùng theo giấy phép giảng dạy và chọn mặt theo tâm được ghi trong gói lớp.

| Chỉ số | Trước | Sau |
|---|---:|---:|
| ZIP nhãn từ CVAT | 6 | 6 |
| Frame state chuẩn hóa | 1.440 | 1.440 |
| Ảnh có face và landmark | 9 | 12 |
| Điểm landmark chuẩn hóa | 450 | 600 |
| Event đầy đủ / chưa đủ do chạm biên | 3 / 2 | 3 / 2 |
| Blocker / error / cờ cần rà tự động | 0 / 0 / 3 | 0 / 0 / 3 |

Cả hai lượt có 1.429 frame quan sát được và 11 frame outside của c2 (f53–63). Bộ kiểm tra ghi hai cờ về đoạn nhắm mắt chạm biên và một cờ về số điểm mắt nhìn thấy thấp. Ba cờ được xem và ghi bằng chứng trong phiếu review. Một lỗi visibility được phát hiện khi tự kiểm hình và đã sửa sau lượt đầu.

## Ca khó và cách xử lý

- **c1, f18–33 và f71–85.** Cả hai đoạn đều có mắt nhắm. Đoạn đầu dài 16 frame, đủ ngưỡng > 0,5 giây. Đoạn sau dài 15 frame, giữ state `closed` và event `false`. Tại f188–193, mắt trái theo ảnh đóng và mắt phải mở, nên `eye=unknown` với lý do `asymmetric`.
- **c1 f466–479 và c3 f472–479.** Hai đoạn có 14 và 8 frame và đều kết thúc ở biên clip. Giữ `pending` với `partial_event`. Hai đoạn này không được tính vào ba event đủ ngưỡng.
- **c2, f99–128.** Điện thoại xuất hiện cùng hướng nhìn xuống về phía thiết bị. Đoạn dài 30 frame được ghi là event phone. Ở f206–230, đầu cúi nhưng không thấy bằng chứng nhìn điện thoại, nên `gaze=other`.
- **c3, f178 và f319.** Ở f178, tay che mắt trái. Giữ `occluded` vì có căn cứ ước lượng từ frame trước khi bị che. Ở f319, p12 nằm trên khẩu trang (vị trí lượt đầu x320, y271). Chuyển sang `outside` với lý do `mask`; bộ chuẩn hóa để trống tọa độ của p12 sau sửa.

## QC trước và sau

| Tầng | Mẫu tự kiểm | Lỗi trước | Lỗi sau |
|---|---:|---:|---:|
| Trạng thái theo frame | 12 frame | 0/12 | 0/12 |
| Visibility điểm landmark | 20 điểm ở 4 anchor | 1/20 (5%) | 0/20 |
| Event đã xuất | 5 đoạn, gồm 2 pending | 0/5 | 0/5 |

Mẫu kiểm visibility gồm f191 của c1 và f178, f233, f319 của c3. Mỗi ảnh chọn 5 điểm. Mẫu event kiểm ngưỡng, biên và tình trạng pending của các đoạn đã xuất. Mẫu này chưa đo bỏ sót event, sai số vị trí điểm hoặc chất lượng của cả tập.

**Quyết định trước/sau · Hold.** Chưa có người gán độc lập c1, nên chưa đo đồng thuận hoặc phân xử. Ba ảnh LaPa ở lượt sau có 150 điểm đề xuất từ MediaPipe Face Landmarker chạy cục bộ. Chúng còn cần xác nhận vị trí và độ thấy được trên CVAT, đặc biệt ảnh quay nghiêng và ảnh bị che. Phiếu QC chưa đưa các điểm này vào mẫu tính tỷ lệ lỗi.

