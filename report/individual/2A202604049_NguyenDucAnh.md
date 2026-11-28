# Báo cáo Day 14 — Nguyen Duc Anh — 2A202604049

> Báo cáo cá nhân theo template Day 14.

- Mã học viên dùng với `--student`: `2A202604049`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất trước sweep: min_points (dự đoán này không được kết quả ủng hộ)
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều
- Đối chiếu sau sweep: `score_thr=0.4` mới là cấu hình giảm công sửa tốt nhất; `min_points` không giúp cải thiện kết quả.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 38 | 4 | 2 | 16.4 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604049/compare/s01f20.jpg)

- `scripts/pp_compare.py` báo giảm 34.1% công sửa trên tập A (từ 16.4 xuống 10.8).
- Dự đoán ở mục 1 đúng một phần: BEV tập A có nhiều box thừa (cấu hình gốc: xóa 38, thêm 4, sửa 2), nhưng `min_points` không giúp giảm công sửa. Tăng `score_thr` lên 0.4 giảm số box cần xóa còn 11; số box cần thêm tăng lên 7, số cần sửa giảm còn 1. Tổng chi phí giảm từ 16.4 xuống 10.8 (34.1%). Cấu hình tốt nhất dùng `score_thr=0.4`, `min_points=0`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Tập A chỉ có 3 frame tune nên cấu hình tốt trên A có thể không tổng quát sang 12 frame B.
- Model được huấn luyện trên KITTI, không có lớp Truck/Bus nên có thể bỏ sót hoặc phân loại nhầm các xe này trong dữ liệu VF.
- Chi phí sửa là công thức trọng số xóa/thêm/sửa, không phải thời gian thao tác thực tế trên CVAT.






