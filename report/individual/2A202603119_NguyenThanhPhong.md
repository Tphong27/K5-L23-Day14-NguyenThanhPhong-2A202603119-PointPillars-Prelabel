# Báo cáo Day 14 — Nguyễn Thanh Phong — 2A202603119

- Mã học viên dùng với `--student`: `119`
- `seed_tag` trong `frames_A.txt`: `393590736f`
- Tập A có dùng AI hỗ trợ gợi ý chỉnh cuboid. Tập B có dùng AI hỗ trợ gợi ý một số thao tác xóa, sửa, thêm cuboid qua CVAT local; sau đó tôi tiếp tục rà và sửa nhãn trên CVAT trước khi xuất `ref_B.json`.

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi dự đoán giảm công sửa nhiều nhất là **`score_thr`**: tăng từ giá trị gốc `0.1` lên khoảng **`0.4`**. Tôi dự đoán giữ `min_points=0` sẽ tốt hơn việc chỉ tăng ngưỡng số điểm.
- Trên ba frame A, pre-label tạo 78 hộp, trong khi nhãn tham chiếu sau chỉnh có 47 hộp. Khi đối chiếu ảnh BEV và camera, tôi thấy nhiều hộp thừa ở cây, bụi, xe đạp và vật ven đường; một số hộp thừa vẫn chứa nhiều điểm LiDAR. Vì vậy, tăng `min_points` có thể không loại được các hộp này. Các hộp bị loại thường có score thấp hơn hộp được giữ, nên tôi dự đoán `score_thr≈0.4` sẽ giảm số hộp phải xóa và giảm tổng công sửa. Rủi ro là vài xe xa hoặc bị che có score thấp sẽ bị lọc nhầm, khiến số hộp phải thêm tăng; kết quả sweep sẽ cho biết mức đánh đổi thực tế.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |  35 |    4 |   1 |    15,0 |
| `best_config.json` |  13 |    7 |   1 |    11,4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` lên `0.4`; `min_points` từ `0` lên `10`. Các tham số còn lại giữ theo cấu hình gốc.
- Leave-one-out (chọn cấu hình trên hai frame còn lại, chấm trên frame bỏ ra):
  - `s01f27`: chọn `score_thr=0.3`, `min_points=10` → chi phí `4,4` (tốt nhất có thể trên frame này: `2,6`).
  - `s02f27`: chọn `score_thr=0.5`, `min_points=0` → chi phí `6,7` (tốt nhất có thể: `4,4`).
  - `s04f16`: chọn `score_thr=0.4`, `min_points=10` → chi phí `2,9` (tốt nhất có thể: `2,3`).
- Cấu hình chưa ổn định giữa các frame: ba lần leave-one-out lần lượt chọn 0.3/10, 0.5/0 và 0.4/10. Tôi vẫn chọn score_thr=0.4, min_points=10 vì cấu hình này có tổng chi phí thấp nhất trên tập A: 11,4 so với 15,0 của cấu hình gốc. Nó cải thiện hai trong ba frame, nhưng s02f27 tăng từ 5,0 lên 5,3. Vì chỉ tune trên ba frame, tôi không xem mức giảm này là bảo đảm cho mọi cảnh khác.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và đã tune trên s01f27](../../d14_119/compare/s01f27.jpg)

- `scripts/pp_compare.py` báo chi phí tập A giảm từ `15,0` xuống `11,4`, tương đương **24%**. Trên `s01f27`, chi phí giảm từ `5,9` xuống `3,2`; trên `s02f27`, tăng từ `5,0` lên `5,3`; trên `s04f16`, giảm từ `4,1` xuống `2,9`.
- Số hộp cần xóa giảm từ `35` xuống `13`; số hộp cần thêm tăng từ `4` lên `7`; số hộp cần sửa giữ ở `1`.
- Dự đoán ở mục 1 đúng một phần. Tăng `score_thr` lên `0.4` giúp giảm hộp thừa: số hộp cần xóa giảm từ 35 xuống 13. Tuy nhiên, dự đoán giữ `min_points=0` không đúng; ở cùng `score_thr=0.4`, đặt `min_points=10` giảm chi phí từ 11,7 xuống 11,4. Số hộp phải thêm tăng từ 4 lên 7, còn số hộp phải sửa giữ ở 1. Lợi ích từ việc giảm 22 hộp cần xóa (6,6 điểm) lớn hơn chi phí của 3 hộp cần thêm (3,0 điểm), nên tổng chi phí giảm từ 15,0 xuống 11,4 (24%). Ảnh `s01f27` cho thấy số hộp thừa giảm từ 13 xuống 4.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_119/frames_B.txt --config d14_119/best_config.json --gt d14_119/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
| 118 |    8 |  12 |    49,4 |

- Box thừa cần xóa là nhóm tốn công sửa nhất: `118 × 0,3 = 35,4` điểm, chiếm khoảng `72%` tổng chi phí `49,4`. Trong 12 frame, `s01f00` có chi phí cao nhất (`7,9`), gồm `8` hộp xóa, `4` hộp thêm và `3` hộp sửa.

## 5. Giới hạn

- Chỉ có 3 frame A để tune. Kết quả leave-one-out chọn ba cấu hình khác nhau, nên cấu hình tốt nhất trên tập A có thể không ổn định khi chuyển sang frame khác.
- Model học trên KITTI không dự đoán trực tiếp lớp `Truck`/`Bus`; bước hậu xử lý phải suy ra từ kích thước, còn các đối tượng bị che hoặc ở xa vẫn có thể bị bỏ sót.
- Chi phí `0,3 × xóa + 1,0 × thêm + 0,5 × sửa` là thước đo quy ước, không phải thời gian thao tác thực tế trên CVAT. QA mặt đường cũng có thể sai; ở `s02f35`, một xe thật vẫn bị báo đáy cao hơn mặt đường hơn 11 m do phép ước lượng bất thường.
