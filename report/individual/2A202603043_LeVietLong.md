# Báo cáo Day 14 — Lê Việt Long — 2A202603043

- Mã học viên: `043`
- Seed: `AC-_MUFc`
- Seed_tag: 393590736f

## 1. Dự đoán trước sweep (bước 5b)

[Giữ nguyên nội dung dự đoán đã commit và push trước khi chạy sweep.]

## 2. Tập A: sửa tay và tune

Tập A gồm 3 frame: `s01f59`, `s04f56` và `s05f13`.

Sau khi kiểm tra và chỉnh sửa các cuboid trên CVAT, tập A có tổng cộng 49 cuboid tham chiếu.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 43 | 3 | 24 | 27.9 |
| best_config.json | 23 | 3 | 24 | 21.9 |

### Tham số đã thay đổi

- `score_thr`: 0.1 → 0.3.
- `min_points`: giữ nguyên bằng 0.

### Kết quả Parameter Sweep

| score_thr | min_points = 0 | min_points = 5 | min_points = 10 |
|---:|---:|---:|---:|
| 0.1 | 27.9 | 27.3 | 27.3 |
| 0.2 | 26.1 | 25.5 | 25.5 |
| 0.3 | 21.9 | 21.9 | 21.9 |
| 0.4 | 22.0 | 22.0 | 22.0 |
| 0.5 | 21.9 | 21.9 | 21.9 |

### Kết quả Leave-one-out

- `s01f59`: score_thr = 0.3, min_points = 0 → chi phí 10.8 (tốt nhất có thể 9.3).
- `s04f56`: score_thr = 0.5, min_points = 0 → chi phí 3.3 (tốt nhất có thể 3.1).
- `s05f13`: score_thr = 0.5, min_points = 0 → chi phí 9.3 (tốt nhất có thể 8.0).

Cấu hình được lựa chọn chưa hoàn toàn ổn định giữa các lượt leave-one-out. Ngưỡng tin cậy thay đổi giữa 0.3 và 0.5 tùy theo các frame được sử dụng để tune.

Cấu hình 0.3 và 0.5 đều có tổng chi phí 21.9. Tuy nhiên, cấu hình 0.3 chỉ bỏ sót 3 đối tượng, trong khi cấu hình 0.5 bỏ sót 10 đối tượng. Cấu hình được script lựa chọn là score_thr = 0.3 và min_points = 0.

## 3. So sánh trước và sau tune

![So sánh frame s01f59](../../d14_043/compare/s01f59.jpg)

![So sánh frame s04f56](../../d14_043/compare/s04f56.jpg)

![So sánh frame s05f13](../../d14_043/compare/s05f13.jpg)

| Frame | Chi phí gốc | Chi phí sau tune | Mức giảm |
|---|---:|---:|---:|
| s01f59 | 14.1 | 10.8 | 23.40% |
| s04f56 | 5.8 | 3.1 | 46.55% |
| s05f13 | 8.0 | 8.0 | 0% |
| Tổng | 27.9 | 21.9 | 21.51% |

Kết quả từ pp_compare.py ghi nhận chi phí sửa giảm khoảng 22% trên 3 frame tập A.

### Đối chiếu với dự đoán trước sweep

[Học viên tự kết luận dự đoán đúng hay sai và giải thích dựa trên số lượng box xóa, thêm và sửa trước/sau sweep.]

## 4. Tập B

Sử dụng cấu hình trong best_config.json để tạo pre-label cho 12 frame tập B. Sau đó kiểm tra và chỉnh sửa các cuboid trên CVAT, xuất nhãn tham chiếu và đo chi phí sửa.

### Kết quả tổng hợp

| Chỉ số | Giá trị |
|---|---:|
| Số frame | 12 |
| Box dự đoán | 314 |
| Box tham chiếu (GT) | 154 |
| Box ghép khớp | 131 |
| Xóa | 183 |
| Thêm | 23 |
| Sửa | 51 |
| Tổng chi phí | 103.4 |

### Kết quả chi tiết từng frame

| Frame | Dự đoán | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|
| s01f00 | 29 | 10 | 5 | 9 | 12.5 |
| s01f29 | 22 | 14 | 1 | 2 | 6.2 |
| s01f47 | 29 | 15 | 0 | 6 | 7.5 |
| s02f10 | 28 | 14 | 0 | 4 | 6.2 |
| s02f30 | 16 | 5 | 0 | 4 | 3.5 |
| s02f52 | 27 | 20 | 0 | 5 | 8.5 |
| s03f10 | 17 | 5 | 3 | 4 | 6.5 |
| s03f34 | 24 | 22 | 3 | 2 | 10.6 |
| s03f51 | 34 | 23 | 1 | 3 | 9.4 |
| s05f03 | 32 | 21 | 1 | 5 | 9.8 |
| s05f21 | 31 | 24 | 2 | 4 | 11.2 |
| s05f44 | 25 | 10 | 7 | 3 | 11.5 |
| Tổng | 314 | 183 | 23 | 51 | 103.4 |

### Phân tích chi phí sửa nhãn

Công thức:

`Cost = 0.3 × Delete + 1.0 × Add + 0.5 × Edit`

Áp dụng cho tập B:

`Cost = 0.3 × 183 + 23 + 0.5 × 51 = 103.4`

Trong đó:

- Chi phí xóa: 54.9 điểm (53.09%).
- Chi phí thêm: 23 điểm (22.24%).
- Chi phí sửa: 25.5 điểm (24.66%).

Box thừa là nhóm lỗi chiếm nhiều chi phí nhất trên tập B. Frame s05f21 có số box cần xóa nhiều nhất (24 box), trong khi s05f44 có số đối tượng bị bỏ sót nhiều nhất (7 box).

Chi phí sửa trung bình là 8.62 điểm/frame.

## 5. Giới hạn

- Tập A chỉ gồm 3 frame nên chưa đủ đại diện cho toàn bộ dữ liệu VF. Kết quả leave-one-out cho thấy cấu hình tối ưu còn phụ thuộc vào từng frame.
- PointPillars được huấn luyện trên KITTI, có sự khác biệt về đặc điểm dữ liệu so với VF. Mô hình gốc cũng không có lớp Truck và Bus riêng.
- Tăng ngưỡng tin cậy có thể giảm box thừa nhưng cũng có nguy cơ loại bỏ các đối tượng thật.
- Chi phí sửa được tính bằng công thức quy ước, không phải thời gian thao tác thực tế của người gán nhãn.
- Mức giảm khoảng 22% chỉ được xác nhận trên tập A. Chưa thể khẳng định mức giảm tương ứng trên tập B vì chưa thực hiện phép so sánh với cấu hình gốc trên tập này.
- Các nhãn do AI tạo vẫn cần được con người kiểm tra và chỉnh sửa trước khi sử dụng làm dữ liệu huấn luyện.