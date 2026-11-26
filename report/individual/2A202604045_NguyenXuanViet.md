# Báo cáo Day 14 — Nguyễn Xuân Việt — 2A202604045

- Mã học viên dùng với `--student`: `2A202604045`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất là score_thr, vì hiện tại prelabel đang tạo ra nhiều box thừa ở phía xa, ví dụ cây dễ nhầm thành car

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 56 | 7 | 8 | 27.8 |
| `best_config.json` | 13 | 13 | 7 | 20.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` thành `0.5`; `min_points` giữ `0` (ở `score_thr=0.5`, ba mức `min_points` 0, 5, 10 cho cùng chi phí 20.4).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```text
s01f03: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.3 (tốt nhất có thể 5.3)
s02f11: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 10.2 (tốt nhất có thể 6.7)
s03f48: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 10.6 (tốt nhất có thể 4.9)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
  - Số liệu theo frame, chi phí gốc → `score_thr=0.5`: `s01f03` 8.1 → 5.3; `s02f11` 7.0 → 10.2; `s03f48` 12.7 → 4.9.
  - Tổng leave-one-out là 26.1, tổng oracle là 16.9, chi phí cấu hình gốc là 27.8.
  - Nhận xét: cấu hình **không ổn định** giữa các frame. `s01f03` và `s03f48` giảm chi phí, còn `s02f11` tăng từ 7.0 lên 10.2 vì số box phải thêm tăng từ 3 lên 8. Leave-one-out chọn `score_thr=0.5` ở hai lượt nhưng chọn `score_thr=0.3`, `min_points=10` khi bỏ `s03f48`. Tổng leave-one-out 26.1 chỉ thấp hơn gốc (27.8) 1.7 và cao hơn nhiều so với oracle (16.9).
  - Lựa chọn: dùng `score_thr=0.5` cho tập B vì có tổng chi phí thấp nhất trong 15 cấu hình đã thử trên tập A. Mức tin cậy thấp: cấu hình được chọn và chấm trên cùng 3 frame, nên cần kiểm kỹ vật bị sót khi sửa tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604045/compare/s02f11.jpg)

*Frame `s02f11`: bên trái là cấu hình gốc, bên phải là `score_thr=0.5`. Số box đỏ (xóa) giảm từ 10 xuống 4, nhưng số box xanh dương (bị sót) tăng từ 3 lên 8.*

- `scripts/pp_compare.py` báo giảm 27% chi phí sửa (27.8 → 20.4) trên 3 frame tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:
  - **Về tham số: đúng trong phạm vi hai tham số đã quét.** Chỉ tăng `score_thr` lên 0.5 giảm chi phí từ 27.8 xuống 20.4 (giảm 7.4). Chỉ tăng `min_points` lên 10 giảm xuống 26.6 (giảm 1.2). Các tham số khác chưa được thử. Mục 1 chưa ghi rõ hướng thay đổi; kết quả cho thấy hướng có lợi trong lưới là tăng.
  - **Cơ chế:** xóa 56 → 13 (bớt 43 × 0.3 = 12.9), thêm 7 → 13 (tốn thêm 6 × 1.0 = 6.0), sửa 8 → 7 (bớt 1 × 0.5 = 0.5). Tổng giảm 7.4. Mục 1 chưa tính đến việc tăng ngưỡng làm mất cả box đúng.
  - **Về lý do "nhiều box thừa ở phía xa":** đúng một phần. Trong 56 box thừa của cấu hình gốc, 36 box cách LiDAR hơn 20 m (20–35 m: 25; 35–50 m: 11), còn 20 box nằm trong 20 m. Theo lớp dự đoán có 37 `Car`, 16 `Cyclist`, 3 `Pedestrian`. Số liệu này chưa xác nhận được bao nhiêu box thừa là cây bị nhận nhầm thành `Car`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604045/frames_B.txt --config d14_2A202604045/best_config.json --gt d14_2A202604045/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 47 | 13 | 3 | 28.6 |

Trên 12 frame: `pred_B.json` có 169 box, `ref_B.json` có 135 box, ghép được 122 cặp.

- Loại box tốn công sửa nhất ở tập B: **`Car`**, chiếm 14.5 / 28.6 chi phí (xóa 30, thêm 4, sửa 3). Bảng dưới tính lớp của box xóa theo dự đoán, lớp của box thêm và sửa theo nhãn tham chiếu.

| Lớp | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| `Car` | 30 | 4 | 3 | 14.5 |
| `Cyclist` | 17 | 4 | 0 | 9.1 |
| `Bus` | 0 | 2 | 0 | 2.0 |
| `Pedestrian` | 0 | 2 | 0 | 2.0 |
| `Truck` | 0 | 1 | 0 | 1.0 |

- Theo thao tác: xóa tốn 14.1 (47 × 0.3), thêm tốn 13.0 (13 × 1.0), sửa tốn 1.5 (3 × 0.5). Số box xóa nhiều hơn số box thêm khoảng 3.6 lần, nhưng chi phí của hai thao tác gần bằng nhau.
- `s05f12` có chi phí cao nhất (4.8); `s03f59` có chi phí 0.0.
- Tập B chưa được đo bằng cấu hình gốc theo cùng nhãn này, nên mục này không kết luận mức giảm trên tập B.

## 5. Giới hạn

- **Chỉ tune trên 3 frame:** kết quả không ổn định giữa các frame (leave-one-out 26.1 so với oracle 16.9), nên chưa thể suy ra mức giảm trên frame mới.
- **Lưới tìm kiếm hẹp:** chỉ quét `score_thr` và `min_points`. Giá trị 0.5 nằm ở mép lưới, chưa thử mức cao hơn, và chưa thử ngưỡng riêng theo lớp.
- **Model học trên KITTI:** không học lớp `Truck` và `Bus`; lớp xe lớn chỉ được suy ra bằng luật kích thước. Lọc theo ngưỡng không giúp tìm thêm vật mà model đã bỏ sót.
- **Chi phí sửa là công thức** (`0.3·xóa + 1.0·thêm + 0.5·sửa`), chưa phải thời gian sửa đo được.
- **Nhãn tham chiếu do một người sửa,** chưa được kiểm chéo, nên số đo phụ thuộc vào chất lượng nhãn này.