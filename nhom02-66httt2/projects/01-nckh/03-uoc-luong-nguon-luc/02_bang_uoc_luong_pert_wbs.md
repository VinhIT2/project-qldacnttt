# 02. Bảng Ước Lượng Nguồn Lực Theo Phương Pháp Bottom-Up & PERT (100% WBS Cấp 3)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** _Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu_ (`v1.0`)
- **Người phụ trách tài liệu:** Nguyễn Hữu Luân (`HuuLuan-Nguyen` — MSV: `2451160808`)
- **Tài liệu liên kết:**
  - [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md)
  - [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md)
  - [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md)
  - [`../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [`../02-github-projects/02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md)

---

## 1. Quy Tắc & Công Thức Ước Lượng Áp Dụng

1. **Độ bao phủ 100% WBS Cấp 3 (In-Scope):** Ước lượng đủ **18/18 gói công việc** (`1.1.1` → `1.6.2`) ánh xạ 1-1 với **18 GitHub Issues** (`#18`–`#36`, trừ `#21`).
2. **Loại trừ hoàn toàn Out-of-Scope (`Won't-Have`):** Tuyệt đối không đưa các hạng mục `PV04`, `PV05`, `CN07`, `HT09`, `UI08`, `UI09` (`CR-01` — `#21`), `UI10`, `QL08` vào bảng ước lượng.
3. **Bao gồm đầy đủ công việc ẩn:** Các hoạt động dễ bị bỏ quên như họp nhóm định kỳ (`1.6.1`), thu thập/làm sạch dữ liệu (`1.2.1`), viết unit test & sửa lỗi (`1.3.2`, `1.5.1`), viết báo cáo & chuẩn bị slide (`1.6.2`) đã được tính trực tiếp vào `O, M, P` của từng gói WBS tương ứng.
4. **Công thức PERT 3 điểm (`O <= M <= P`, đơn vị: giờ công `person-hours`):**

   ```text
   E     = (O + 4*M + P) / 6       (Thời lượng/Nỗ lực kỳ vọng)
   sigma = (P - O) / 6             (Độ lệch chuẩn thể hiện mức độ bất định)
   ```

   - **Ngưỡng cảnh báo rủi ro tiến độ:** Gói công việc có `sigma >= 1.50` giờ _(tức `P - O >= 9` giờ)_ được gắn cờ **`⚠️ Rủi ro cao`** để theo dõi sát.

---

## 2. Bảng Ước Lượng PERT 3 Điểm Cho 100% Gói Công Việc WBS Cấp 3

|   Mã WBS    | Issue  | Tên gói công việc (gồm công việc ẩn)                                            |  Mức MoSCoW  | `O` (giờ) | `M` (giờ) | `P` (giờ) | **`E`** (giờ) | **`sigma`** (giờ) | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates)                                                             |
| :---------: | :----: | :------------------------------------------------------------------------------ | :----------: | :-------: | :-------: | :-------: | :-----------: | :---------------: | :-------------: | :----------------------------------------------------------------------------------------------- |
| **`1.1.1`** | `#22`  | Tôn chỉ, MoSCoW, Tổng quan & Tuyên bố phạm vi                                   |     Must     |    4.0    |    6.0    |    8.0    |    **6.0**    |       0.67        |      Thấp       | 3 tài liệu MD (~300 dòng), 44 mã MoSCoW, 2 buổi thống nhất phạm vi.                              |
| **`1.1.2`** | `#18`  | WBS, Gantt/Milestones, RACI, Bảng rủi ro & Quy trình CR                         |     Must     |    4.0    |    6.0    |    8.0    |    **6.0**    |       0.67        |      Thấp       | 18 gói WBS 3 cấp, ma trận RACI 5×18, quy trình CR 6 bước và `danhsachnhom.md`.                   |
| **`1.1.3`** | `#30`  | Thiết lập Git, kiến trúc 4 khối, lưu trữ checkpoint & GPU 16GB                  |     Must     |    3.0    |    4.0    |    5.0    |    **4.0**    |       0.33        |      Thấp       | Cấu hình repo Fork/nhánh, kết nối Drive/HF Hub và script kiểm tra GPU T4/P100.                   |
| **`1.2.1`** | `#27`  | Dữ liệu Giải tích tiếng Việt LaTeX & Chia tập sạch _(ẩn: lọc trùng, chuẩn hóa)_ | Must/Should  |    9.0    |   12.0    |   21.0    |   **13.0**    |       2.00        |   **⚠️ Cao**    | Biên soạn & chuẩn hóa ~400–600 bài (Giới hạn, Đạo hàm, Tích phân), viết script lọc trùng 0%.     |
| **`1.2.2`** | `#23`  | Huấn luyện Cold-start SFT `1.5B–3B` QLoRA _(ẩn: sửa OOM, format)_               |     Must     |    8.0    |   10.0    |   18.0    |   **11.0**    |       1.67        |   **⚠️ Cao**    | Cấu hình QLoRA 4-bit, chạy thử nghiệm & train 2–3 epoch trên T4 16GB, lưu checkpoint.            |
| **`1.2.3`** | `#19`  | Huấn luyện RL GRPO với SymPy _(ẩn: tinh chỉnh reward, ngắt phiên)_              |     Must     |    9.0    |   12.0    |   21.0    |   **13.0**    |       2.00        |   **⚠️ Cao**    | Tích hợp reward SymPy vào vòng lặp GRPO, sinh mẫu & cập nhật trọng số nhiều phiên GPU.           |
| **`1.3.1`** | `#35`  | Xây dựng bộ chấm SymPy & cơ chế Timeout chống treo                              |     Must     |    8.0    |   10.0    |   18.0    |   **11.0**    |       1.67        |   **⚠️ Cao**    | Viết parser LaTeX → SymPy cho 3 chủ đề lõi + hàm `signal`/process timeout chống treo biểu thức.  |
| **`1.3.2`** | `#36`  | Kiểm thử bộ chấm SymPy trước khi chạy RL _(ẩn: viết test & bug fixing)_         |     Must     |    4.0    |    6.0    |    8.0    |    **6.0**    |       0.67        |      Thấp       | Xây dựng ~30–40 test case biên (biểu thức tương đương, nghiệm đa trị, biểu thức treo) & sửa lỗi. |
| **`1.3.3`** | `#24`  | Nghiên cứu mở rộng TIR (Sandbox) & Chấm từng bước trung gian                    |    Could     |    6.0    |    8.0    |   16.0    |    **9.0**    |       1.67        |   **⚠️ Cao**    | Thử nghiệm sandbox cô lập gọi SymPy và parser bước trung gian (chỉ làm khi dư quỹ giờ/GPU).      |
| **`1.4.1`** | `#31`  | Giao diện Web Demo cơ bản: Nhập đề & Xem lời giải từng bước (Mock)              |     Must     |    8.0    |   10.0    |   12.0    |   **10.0**    |       0.67        |      Thấp       | 2 màn hình chính + API FastAPI/JSON Mock, phát triển song song không chờ AI.                     |
| **`1.4.2`** | `#33`  | Hiển thị công thức KaTeX/MathJax & Báo đúng/sai SymPy                           |    Should    |    4.0    |    6.0    |    8.0    |    **6.0**    |       0.67        |      Thấp       | Tích hợp thư viện KaTeX, xử lý escape LaTeX và hiển thị badge trạng thái kiểm chứng.             |
| **`1.4.3`** | `#32`  | Đóng gói Docker cho môi trường chạy Demo                                        |    Should    |    4.0    |    5.0    |    9.0    |    **5.5**    |       0.83        |       TB        | Viết `Dockerfile`, `docker-compose.yml`, tối ưu image Python/SymPy và chạy thử trên máy khác.    |
| **`1.4.4`** | `#34`  | Tiện ích Demo: Bài mẫu, Lịch sử, Rate limit & Tăng tốc phản hồi                 |    Could     |    6.0    |    8.0    |   16.0    |    **9.0**    |       1.67        |   **⚠️ Cao**    | CRUD lịch sử SQLite/JSON, danh sách bài mẫu chọn nhanh, middleware rate limit & cache.           |
| **`1.5.1`** | `#29`  | Kiểm thử tích hợp toàn hệ thống _(ẩn: debug lỗi giao tiếp & timeout)_           |     Must     |    6.0    |    8.0    |   13.0    |    **8.5**    |       1.17        |       TB        | Kiểm thử luồng E2E `Web ↔ Backend ↔ AI/SymPy` với 15–20 kịch bản thực tế + bug fixing.           |
| **`1.5.2`** | `#28`  | Đánh giá đối chứng 3 mốc (`Gốc vs. SFT vs. RL + SymPy`) & KPI                   |     Must     |    6.0    |    8.0    |   13.0    |    **8.5**    |       1.17        |       TB        | Chạy suy luận trên tập test sạch cho 3 checkpoint, tính `Pass@1` và lập bảng đối chứng.          |
| **`1.5.3`** | `#26`  | Nhật ký/Biểu đồ Reward curve, Phân tích lỗi & Đối chứng mở rộng                 | Should/Could |    4.0    |    6.0    |   11.0    |    **6.5**    |       1.17        |       TB        | Trích xuất log TensorBoard/CSV vẽ biểu đồ, phân loại 3–5 nhóm lỗi sai điển hình.                 |
| **`1.6.1`** | `#25`  | Biên bản họp nhóm định kỳ _(ẩn: họp tuần)_ & Hướng dẫn Demo                     | Should/Could |    4.0    |    6.0    |    8.0    |    **6.0**    |       0.67        |      Thấp       | ~8–10 biên bản họp ngắn hàng tuần + bảng theo dõi tiến độ + 1 tài liệu hướng dẫn chạy Demo.      |
| **`1.6.2`** | `#20`  | Báo cáo tổng kết cuối kỳ, Slide bảo vệ & Hồ sơ nộp QLDA                         |     Must     |    9.0    |   12.0    |   15.0    |   **12.0**    |       1.00        |       TB        | Tổng hợp báo cáo cuối kỳ (~25–35 trang), 15–20 slide bảo vệ, rà soát PR và diễn tập trình bày.   |
|  **TỔNG**   | **18** | **Tổng hợp Bottom-Up (18 gói WBS Cấp 3)**                                       |      —       | **106.0** | **143.0** | **228.0** |  **`151.0`**  |         —         |  **6 gói cao**  | **Khớp 100% phạm vi `v1.0` (`In-Scope`)**                                                        |

---

## 3. Tổng Hợp Từ Dưới Lên (Bottom-Up) Theo WBS Cấp 2 (Milestones) & Dự Phòng Rủi Ro

> **Công thức hợp nhất độ bất định (giả định độc lập rủi ro giữa các gói):** `Tổng sigma = SQRT(SUM(sigma^2))`

| Mã WBS Cấp 2 | Tên Milestone                                                    | Số gói Cấp 3 | Tổng `O`  | Tổng `M`  | Tổng `P`  | **Tổng `E` (giờ)** | **`Tổng sigma` (giờ)** | Tỷ trọng nỗ lực (%) | Nhận xét rủi ro                                         |
| :----------: | :--------------------------------------------------------------- | :----------: | :-------: | :-------: | :-------: | :----------------: | :--------------------: | :-----------------: | :------------------------------------------------------ |
|  **`1.1`**   | Quản lý dự án & Hạ tầng                                          |      3       |   11.0    |   16.0    |   21.0    |      **16.0**      |        **1.00**        |        10.6%        | Rủi ro thấp                                             |
|  **`1.2`**   | Dữ liệu & Huấn luyện mô hình                                     |      3       |   26.0    |   34.0    |   60.0    |      **37.0**      |        **3.28**        |        24.5%        | Cao nhất (`1.2.1`, `1.2.2`, `1.2.3`)                    |
|  **`1.3`**   | Kiểm chứng SymPy & Tích hợp nâng cao                             |      3       |   18.0    |   24.0    |   42.0    |      **26.0**      |        **2.45**        |        17.2%        | Cao (`1.3.1`, `1.3.3`)                                  |
|  **`1.4`**   | Ứng dụng Web Demo & Đóng gói                                     |      4       |   22.0    |   29.0    |   45.0    |      **30.5**      |        **2.09**        |        20.2%        | TB–Cao (`1.4.4`)                                        |
|  **`1.5`**   | Kiểm thử & Đánh giá đối chứng                                    |      3       |   16.0    |   22.0    |   37.0    |      **23.5**      |        **2.02**        |        15.6%        | Trung bình                                              |
|  **`1.6`**   | Báo cáo, Theo dõi & Nghiệm thu                                   |      2       |   13.0    |   18.0    |   23.0    |      **18.0**      |        **1.20**        |        11.9%        | Rủi ro thấp–TB                                          |
|    **A**     | **Tổng nỗ lực cơ sở (Baseline Effort `E`)**                      |    **18**    | **106.0** | **143.0** | **228.0** |  **`151.0` giờ**   |     **`5.26` giờ**     |     **100.0%**      | **Ghi rõ 6 gói `sigma >= 1.67`**                        |
|    **B**     | **Quỹ dự phòng rủi ro (`Contingency Reserve` — `15%` tổng `E`)** |      —       |     —     |     —     |     —     |  **`22.65` giờ**   |           —            |    _Tách riêng_     | Chọn 15% (giữa chuẩn 10%–20%) để đệm rủi ro GPU/dữ liệu |
|  **A + B**   | **Tổng nỗ lực dự kiến toàn dự án (có dự phòng)**                 |    **18**    |     —     |     —     |     —     |  **`173.65` giờ**  |           —            |          —          |                                                         |

## 4. Tóm Tắt Nhu Cầu Nguồn Lực Phi Nhân Sự Theo Giai Đoạn

_(Chi tiết định lượng chi phí VNĐ xem tại [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md).)_

| Giai đoạn                | Tài nguyên tính toán / GPU                               | Phần mềm, API & Dữ liệu                                                  | Lưu trữ                                      |
| :----------------------- | :------------------------------------------------------- | :----------------------------------------------------------------------- | :------------------------------------------- |
| **`1.1` & `1.6`**        | Laptop cá nhân (5 máy)                                   | Git/GitHub, Markdown, Mermaid                                            | GitHub Repo (`< 100 MB`)                     |
| **`1.2` (`SFT & GRPO`)** | ~`35–50` giờ GPU `16GB VRAM` (Colab T4 / Kaggle P100-T4) | PyTorch, Transformers, TRL, Unsloth, Dataset ~`500` bài LaTeX (`~50 MB`) | Google Drive / HF Hub (`~15 GB` checkpoints) |
| **`1.3` (`SymPy`)**      | Laptop cá nhân                                           | Python 3.10+, SymPy, pytest                                              | GitHub Repo                                  |
| **`1.4` (`Web Demo`)**   | Laptop cá nhân (chạy Docker cục bộ)                      | FastAPI, HTML/JS, KaTeX, Docker                                          | GitHub Repo + Docker image (`~1.5 GB` local) |
| **`1.5` (`Đánh giá`)**   | ~`10–15` giờ GPU `16GB VRAM` (inference 3 mốc)           | Matplotlib/Seaborn (vẽ Reward curve), tập test sạch                      | Google Drive (`log` + bảng kết quả)          |

> _Xác nhận rà soát: HuuLuan-Nguyen — 2026-12-14._
