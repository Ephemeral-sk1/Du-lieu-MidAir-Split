# Bộ dữ liệu Mid-Air đã chia theo quỹ đạo (`MidAir_Split`)

Repository này lưu trữ **1.600 ảnh RGB** (camera trái) rút từ bộ dữ liệu UAV [Mid-Air](https://midair.ulg.ac.be) (giấy phép **CC BY-NC-SA 4.0**), được chia theo quỹ đạo bay để sử dụng trong **Báo cáo Đồ án Cơ sở — Chủ đề 17: Phát hiện dữ liệu bất thường và đánh giá độ tin cậy của hệ thống thị giác UAV** (Thái Kinh Bang, MSSV: 2410200).

## Liên kết các repository cùng đồ án
- **Mã nguồn, bảng số liệu & hình ảnh báo cáo:** [Du-lieu-ket-qua-do-an](https://github.com/Ephemeral-sk1/Du-lieu-ket-qua-do-an)
- **Bộ dữ liệu 1.600 ảnh MidAir_Split:** [Du-lieu-MidAir-Split](https://github.com/Ephemeral-sk1/Du-lieu-MidAir-Split) *(repo này)*
- **Kết quả & trọng số mô hình PatchCore (4 cách chia CV):** [Ket-qua-PatchCore-CV](https://github.com/Ephemeral-sk1/Ket-qua-PatchCore-CV)

## Cấu trúc dữ liệu (100 ảnh cách đều theo thời gian / quỹ đạo)

| Thư mục | Vai trò (cách chia gốc `A_67`) | Quỹ đạo | Số ảnh |
|---|---|---|---:|
| `train/normal` | Huấn luyện (chỉ ảnh bình thường) | `sunny1` – `sunny5` (`midair1`–`5`) | 500 |
| `val/normal` | Ảnh bình thường giữ lại / hiệu chỉnh | `sunny6` (`midair6`) | 100 |
| `val/abnormal` | Bất thường (tập kiểm định) | `sunset8`, `foggy10`, `cloudy12` | 300 |
| `test/normal` | Ảnh bình thường kiểm thử | `sunny7` (`midair7`) | 100 |
| `test/abnormal_sunset` | Bất thường thời tiết — hoàng hôn | `sunset9` (`midair9`) | 100 |
| `test/abnormal_foggy` | Bất thường thời tiết — sương mù | `foggy11` (`midair11`) | 100 |
| `test/abnormal_cloudy` | Bất thường thời tiết — nhiều mây | `cloudy13` (`midair13`) | 100 |
| `test/abnormal_ple` | Bất thường đổi môi trường (`ple`) | `ple1` (thu), `ple2` (xuân), `ple3` (đông) | 300 |
| **Tổng cộng** | | **16 quỹ đạo** | **1.600** |

> **Lưu ý:** Trong thực nghiệm 4 cách chia (`cv_splits.py`), các thư mục tạm `_cv/` được sinh tự động từ 7 quỹ đạo `sunny1`–`sunny7` có sẵn ở trên nên không lưu trùng lặp trong repository này.

## Nguồn dữ liệu gốc
M. Fonder, M. Van Droogenbroeck, *Mid-Air: A multi-modal dataset for extremely low altitude drone flights*, CVPR Workshops (UAVision), 2019 — https://midair.ulg.ac.be (CC BY-NC-SA 4.0).
