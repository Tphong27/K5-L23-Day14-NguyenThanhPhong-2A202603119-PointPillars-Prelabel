# Báo cáo Day 14 — Nguyễn Thanh Phong — 2A202603119

- Mã học viên dùng với `--student`: `119`
- `seed_tag` trong `frames_A.txt`: `393590736f`
- Tập A có sử dụng công cụ AI hỗ trợ gợi ý chỉnh cuboid trên CVAT; các nhãn này cần được tôi kiểm tra lại trước khi nộp.

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi dự đoán giảm công sửa nhiều nhất là **`score_thr`**: tăng từ giá trị gốc `0.1` lên khoảng **`0.4`**. Tôi dự đoán giữ `min_points=0` sẽ tốt hơn việc chỉ tăng ngưỡng số điểm.
- Trên ba frame A, pre-label tạo 78 hộp, trong khi nhãn tham chiếu sau chỉnh có 47 hộp. Khi đối chiếu ảnh BEV và camera, tôi thấy nhiều hộp thừa ở cây, bụi, xe đạp và vật ven đường; một số hộp thừa vẫn chứa nhiều điểm LiDAR. Vì vậy, tăng `min_points` có thể không loại được các hộp này. Các hộp bị loại thường có score thấp hơn hộp được giữ, nên tôi dự đoán `score_thr≈0.4` sẽ giảm số hộp phải xóa và giảm tổng công sửa. Rủi ro là vài xe xa hoặc bị che có score thấp sẽ bị lọc nhầm, khiến số hộp phải thêm tăng; kết quả sweep sẽ cho biết mức đánh đổi thực tế.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |     |      |     |         |
| `best_config.json` |     |      |     |         |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|     |      |     |         |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
