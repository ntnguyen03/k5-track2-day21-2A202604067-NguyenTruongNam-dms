# Day 21 · DMS · G03

Gói bài tập G03 gồm 3 clip dài 16 giây ở 30 fps và 12 ảnh landmark. Đầu ra dùng CVAT Community **2.74.1**, toolkit **dms_lab 1.1.0**, guideline **dms-lab-v1.1**. Mỗi lượt có 6 ZIP nhãn, gồm 3 state và 3 landmark.

| Thành viên | Đóng góp |
|---|---|
| ntnguyen03 | Hồ sơ cá nhân G03 gồm nhãn c1–c3, xuất dữ liệu từ CVAT, tự kiểm mẫu trước/sau và tổng hợp báo cáo. |

## Chạy lại kiểm tra

Từ thư mục gốc repo, dùng Python 3.10 trở lên và cài `requirements.txt`. Lệnh dưới đây dùng manifest và ZIP nhãn đã làm sạch trong gói nộp.

```powershell
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/before --out work/replay-before
python -m dms_lab check --input work/replay-before --out reports/replay-before
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/after --out work/replay-after
python -m dms_lab check --input work/replay-after --out reports/replay-after
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out work/replay-qc-summary.json
```

- `report.md` trình bày thay đổi, mẫu tự kiểm và quyết định Hold.
- `qc/agreement.json` ghi trạng thái chưa đo được cho overlap c1. Cần 2 ZIP từ một người gán độc lập trước khi chạy `compare --intersect`.
- Ba ảnh LaPa trong lượt sau đã có bộ điểm đề xuất. Phiếu QC ghi vị trí và trạng thái che khuất của các ảnh này là chưa xác nhận.
- Ảnh, video, gói đề và thông tin đăng nhập được lưu cục bộ. Nguồn và quyền sử dụng của từng clip có trong `manifest/clips.csv`.

## Kiểm công cụ

`preflight --cvat on` chạy 29 kiểm tra, 0 lỗi và 1 cảnh báo do máy dùng CVAT 2.74.1. Unit test đạt 84, bỏ qua 1 ca live. Quy trình tạo task, nạp nhãn và xuất ZIP được kiểm trực tiếp trên CVAT local với gói G03.

