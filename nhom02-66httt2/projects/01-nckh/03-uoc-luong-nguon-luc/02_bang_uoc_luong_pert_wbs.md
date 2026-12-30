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
4. **Công thức PERT 3 điểm (`0 < O <= M <= P`, đơn vị: giờ công `person-hours`):**

   ```text
   E     = (O + 4*M + P) / 6       (Thời lượng/Nỗ lực kỳ vọng)
   sigma = (P - O) / 6             (Độ lệch chuẩn thể hiện mức độ bất định)
   V     = sigma^2 = ((P - O) / 6)^2  (Phương sai gói công việc)
   ```

   ### Ý nghĩa thực tế của ba điểm ước lượng
   - `O` *(Optimistic)*: Số giờ khi điều kiện thuận lợi, không phát sinh lỗi đáng kể.
   - `M` *(Most Likely)*: Số giờ thường gặp nhất trong điều kiện làm việc bình thường.
   - `P` *(Pessimistic)*: Số giờ khi xảy ra rủi ro kỹ thuật, dữ liệu, tích hợp hoặc sửa lỗi.
   - Ràng buộc bắt buộc cho mọi dòng: `0 < O <= M <= P`. Giá trị `E` là effort kỳ vọng dùng để lập kế hoạch; không mặc định `E = M` hay gán `O/P = M ± 20%` máy móc.
   - **Quy tắc làm tròn & ngưỡng cảnh báo rủi ro:** Lưu tối thiểu `2` chữ số thập phân trong báo cáo Markdown (khi đồng bộ sang trường `Estimate` của GitHub Projects, làm tròn đến `0.5` giờ / `1` chữ số thập phân). Gói có `sigma >= 2.33` giờ *(tức `P - O >= 14` giờ)* được gắn cờ **`⚠️ Cao`** để theo dõi sát.

---

## 2. Bảng Ước Lượng PERT 3 Điểm Cho 100% Gói Công Việc WBS Cấp 3

|   Mã WBS    | Issue  | Tên gói công việc (gồm công việc ẩn)                                            | Phụ trách (`R`)                             |  Mức MoSCoW  | `O` (h) | `M` (h) | `P` (h) | **`E`** (h) | **`sigma`** (h) | **`V = sigma²`** (h²) | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates)                                                             |
| :---------: | :----: | :------------------------------------------------------------------------------ | :------------------------------------------ | :----------: | :-----: | :-----: | :-----: | :---------: | :-------------: | :-------------------: | :-------------: | :----------------------------------------------------------------------------------------------- |
| **`1.1.1`** | `#22`  | Tôn chỉ, MoSCoW, Tổng quan & Tuyên bố phạm vi                                   | `HuuLuan-Nguyen`, `HaThiMy-206`             |     Must     |  6.00   |  8.00   |  10.00  |  **8.00**   |      0.67       |         0.44          |      Thấp       | 3 tài liệu MD (~300 dòng), 44 mã MoSCoW, 2 buổi thống nhất phạm vi.                              |
| **`1.1.2`** | `#18`  | WBS, Gantt/Milestones, RACI, Bảng rủi ro & Quy trình CR                         | `VinhIT2`, `tranduclap`                     |     Must     |  6.00   |  8.00   |  10.00  |  **8.00**   |      0.67       |         0.44          |      Thấp       | 18 gói WBS 3 cấp, ma trận RACI 5×18, quy trình CR 6 bước và `danhsachnhom.md`.                   |
| **`1.1.3`** | `#30`  | Thiết lập Git, kiến trúc 4 khối, lưu trữ checkpoint & GPU 16GB                  | `Hoangde-v`                                 |     Must     |  5.00   |  6.00   |  7.00   |  **6.00**   |      0.33       |         0.11          |      Thấp       | Cấu hình repo Fork/nhánh, kết nối Drive/HF Hub và script kiểm tra GPU T4/P100.                   |
| **`1.2.1`** | `#27`  | Dữ liệu Giải tích tiếng Việt LaTeX & Chia tập sạch _(ẩn: lọc trùng, chuẩn hóa)_ | `HuuLuan-Nguyen`, `Hoangde-v`               | Must/Should  |  18.00  |  24.00  |  42.00  |  **26.00**  |      4.00       |         16.00         |   **⚠️ Cao**    | 400–600 bài; 3 chủ đề Giải tích; script lọc trùng 0% và chuẩn hóa LaTeX.                         |
| **`1.2.2`** | `#23`  | Huấn luyện Cold-start SFT `1.5B–3B` QLoRA _(ẩn: sửa OOM, format)_               | `HaThiMy-206`                               |     Must     |  16.00  |  22.00  |  34.00  |  **23.00**  |      3.00       |         9.00          |   **⚠️ Cao**    | QLoRA 4-bit; 2–3 epoch; chạy thử trên GPU 16GB T4/P100, lưu checkpoint.                          |
| **`1.2.3`** | `#19`  | Huấn luyện RL GRPO với SymPy _(ẩn: tinh chỉnh reward, ngắt phiên)_              | `VinhIT2`                                   |     Must     |  20.00  |  26.00  |  44.00  |  **28.00**  |      4.00       |         16.00         |   **⚠️ Cao**    | Tích hợp reward SymPy vào vòng lặp GRPO; sinh mẫu & cập nhật trọng số nhiều phiên GPU; checkpoint. |
| **`1.3.1`** | `#35`  | Xây dựng bộ chấm SymPy & cơ chế Timeout chống treo                              | `tranduclap`                                |     Must     |  15.00  |  20.00  |  31.00  |  **21.00**  |      2.67       |         7.11          |   **⚠️ Cao**    | Parser LaTeX → SymPy cho 3 chủ đề lõi + hàm `signal`/process timeout chống treo biểu thức.       |
| **`1.3.2`** | `#36`  | Kiểm thử bộ chấm SymPy trước khi chạy RL _(ẩn: viết test & bug fixing)_         | `tranduclap`                                |     Must     |  8.00   |  12.00  |  16.00  |  **12.00**  |      1.33       |         1.78          |      Thấp       | 30–40 test case biên (biểu thức tương đương, nghiệm đa trị, biểu thức timeout) & sửa lỗi.        |
| **`1.3.3`** | `#24`  | Nghiên cứu mở rộng TIR (Sandbox) & Chấm từng bước trung gian                    | `HaThiMy-206`                               |    Could     |  10.00  |  14.00  |  24.00  |  **15.00**  |      2.33       |         5.44          |   **⚠️ Cao**    | Thử nghiệm sandbox cô lập gọi SymPy và parser bước trung gian (sau Cổng 3 khi dư giờ/GPU).       |
| **`1.4.1`** | `#31`  | Giao diện Web Demo cơ bản: Nhập đề & Xem lời giải từng bước (Mock)              | `Hoangde-v`                                 |     Must     |  14.00  |  18.00  |  22.00  |  **18.00**  |      1.33       |         1.78          |      Thấp       | 2 màn hình chính; 1 API FastAPI/JSON mock phát triển song song không chờ AI.                     |
| **`1.4.2`** | `#33`  | Hiển thị công thức KaTeX/MathJax & Báo đúng/sai SymPy                           | `Hoangde-v`                                 |    Should    |  8.00   |  12.00  |  16.00  |  **12.00**  |      1.33       |         1.78          |      Thấp       | Tích hợp thư viện KaTeX, xử lý escape LaTeX và hiển thị badge trạng thái kiểm chứng.             |
| **`1.4.3`** | `#32`  | Đóng gói Docker cho môi trường chạy Demo                                        | `Hoangde-v`, `VinhIT2`                      |    Should    |  8.00   |  10.00  |  18.00  |  **11.00**  |      1.67       |         2.78          |       TB        | `Dockerfile`, `docker-compose.yml`, tối ưu image Python/SymPy và chạy thử trên máy khác.         |
| **`1.4.4`** | `#34`  | Tiện ích Demo: Bài mẫu, Lịch sử, Rate limit & Tăng tốc phản hồi                 | `Hoangde-v`, `VinhIT2`                      |    Could     |  10.00  |  14.00  |  24.00  |  **15.00**  |      2.33       |         5.44          |   **⚠️ Cao**    | CRUD lịch sử SQLite/JSON, danh sách bài mẫu chọn nhanh, middleware rate limit & cache.           |
| **`1.5.1`** | `#29`  | Kiểm thử tích hợp toàn hệ thống _(ẩn: debug lỗi giao tiếp & timeout)_           | `Hoangde-v`, `HuuLuan-Nguyen`, `tranduclap` |     Must     |  12.00  |  16.00  |  26.00  |  **17.00**  |      2.33       |         5.44          |   **⚠️ Cao**    | 15–20 kịch bản kiểm thử E2E `Web ↔ Backend ↔ AI/SymPy` + bug fixing.                             |
| **`1.5.2`** | `#28`  | Đánh giá đối chứng 3 mốc (`Gốc vs. SFT vs. RL + SymPy`) & KPI                   | `HuuLuan-Nguyen`                            |     Must     |  12.00  |  16.00  |  26.00  |  **17.00**  |      2.33       |         5.44          |   **⚠️ Cao**    | Chạy suy luận trên tập test sạch cho 3 checkpoint, tính `Pass@1` và lập bảng đối chứng.          |
| **`1.5.3`** | `#26`  | Nhật ký/Biểu đồ Reward curve, Phân tích lỗi & Đối chứng mở rộng                 | `HaThiMy-206`, `tranduclap`                 | Should/Could |  10.00  |  13.00  |  22.00  |  **14.00**  |      2.00       |         4.00          |       TB        | Trích xuất log TensorBoard/CSV vẽ biểu đồ, phân loại 3–5 nhóm lỗi sai điển hình.                 |
| **`1.6.1`** | `#25`  | Biên bản họp nhóm định kỳ _(ẩn: họp tuần)_ & Hướng dẫn Demo                     | `HaThiMy-206`                               | Should/Could |  8.00   |  12.00  |  16.00  |  **12.00**  |      1.33       |         1.78          |      Thấp       | 8–10 biên bản họp ngắn hàng tuần + bảng theo dõi tiến độ + 1 tài liệu hướng dẫn chạy Demo.       |
| **`1.6.2`** | `#20`  | Báo cáo tổng kết cuối kỳ, Slide bảo vệ & Hồ sơ nộp QLDA                         | Cả nhóm (`VinhIT2` chủ trì)                 |     Must     |  16.00  |  22.00  |  28.00  |  **22.00**  |      2.00       |         4.00          |       TB        | Báo cáo 25–35 trang; 15–20 slide bảo vệ; rà soát PR và diễn tập bảo vệ.                          |
|  **TỔNG**   | **18** | **Tổng hợp Bottom-Up (18 gói WBS Cấp 3)**                                       | —                                           |      —       | **202.00** | **273.00** | **416.00** | **`285.00`** | —               | **`88.78`**           |  **8 gói cao**  | **Khớp 100% phạm vi `v1.0` (`In-Scope`) & vùng chuẩn `280–550h` (Loại B)**                      |

---

## 3. Tổng Hợp Từ Dưới Lên (Bottom-Up) Theo WBS Cấp 2 (Milestones) & Dự Phòng Rủi Ro

> **Công thức hợp nhất độ bất định (giả định độc lập rủi ro giữa các gói):** `Tổng sigma = SQRT(SUM(V_i))` *(không cộng tuyến tính `sigma_i`)*

| Mã WBS Cấp 2 | Tên Milestone                                                    | Số gói Cấp 3 | Tổng `O`   | Tổng `M`   | Tổng `P`   | **Tổng `E` (h)**  | **Tổng phương sai `ΣV_i` (h²)** | **`Tổng sigma` (h)** | Tỷ trọng nỗ lực (%) | Nhận xét rủi ro                                         |
| :----------: | :--------------------------------------------------------------- | :----------: | :--------: | :--------: | :--------: | :---------------: | :-----------------------------: | :------------------: | :-----------------: | :------------------------------------------------------ |
|  **`1.1`**   | Quản lý dự án & Hạ tầng                                          |      3       |   17.00    |   22.00    |   27.00    |     **22.00**     |              1.00               |       **1.00**       |        7.7%         | Rủi ro thấp                                             |
|  **`1.2`**   | Dữ liệu & Huấn luyện mô hình                                     |      3       |   54.00    |   72.00    |   120.00   |     **77.00**     |              41.00              |       **6.40**       |        27.0%        | Cao nhất (`1.2.1`, `1.2.2`, `1.2.3`)                    |
|  **`1.3`**   | Kiểm chứng SymPy & Tích hợp nâng cao                             |      3       |   33.00    |   46.00    |   71.00    |     **48.00**     |              14.33              |       **3.79**       |        16.8%        | Cao (`1.3.1`, `1.3.3`)                                  |
|  **`1.4`**   | Ứng dụng Web Demo & Đóng gói                                     |      4       |   40.00    |   54.00    |   80.00    |     **56.00**     |              11.78              |       **3.43**       |        19.6%        | TB–Cao (`1.4.4`)                                        |
|  **`1.5`**   | Kiểm thử & Đánh giá đối chứng                                    |      3       |   34.00    |   45.00    |   74.00    |     **48.00**     |              14.89              |       **3.86**       |        16.8%        | Cao (`1.5.1`, `1.5.2`)                                  |
|  **`1.6`**   | Báo cáo, Theo dõi & Nghiệm thu                                   |      2       |   24.00    |   34.00    |   44.00    |     **34.00**     |              5.78               |       **2.40**       |        11.9%        | Rủi ro thấp–TB                                          |
|    **A**     | **Tổng nỗ lực cơ sở (Baseline Effort `E`)**                      |    **18**    | **202.00** | **273.00** | **416.00** | **`285.00` giờ**  |           **`88.78`**           |    **`9.42` giờ**    |     **100.0%**      | **Đạt vùng chuẩn `280–550h` của hệ thống Loại B**       |
|    **B**     | **Quỹ dự phòng rủi ro (`Contingency Reserve` — `15%` tổng `E`)** |      —       |     —      |     —      |     —      | **`42.75` giờ**   |                —                |          —           |    _Tách riêng_     | Chọn 15% (giữa chuẩn 10%–20%) để đệm rủi ro GPU/dữ liệu |
|  **A + B**   | **Tổng nỗ lực dự kiến toàn dự án (có dự phòng)**                 |    **18**    |     —      |     —      |     —      | **`327.75` giờ**  |                —                |          —           |          —          | Thấp hơn quỹ khả dụng `376.50` giờ (`87.1%`)            |

---

## 4. Phân Tích Khoảng Tin Cậy & Xác Suất Hoàn Thành Trên Đường Găng (`Z-score`)

### 4.1. Phân tích khoảng tin cậy thống kê toàn dự án
Với `E_tổng = 285.00 giờ` và `σ_tổng = √88.78 = 9.42 giờ` (đối chiếu với tổng quỹ giờ khả dụng `Available Hours = 376.50 giờ`):

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu `Available Hours` (`376.50h`) | Kết luận khả thi |
| :---: | :--- | :---: | :--- | :--- |
| `68.26%` | `E ± 1σ` | `[275.58; 294.42]` | Thấp hơn `376.50 giờ` (`78.2%` quỹ giờ) | **Đạt** |
| `95.45%` | `E ± 2σ` | `[266.16; 303.84]` | Thấp hơn `376.50 giờ` (`80.7%` quỹ giờ) | **Đạt** |
| `99.73%` | `E ± 3σ` | `[256.74; 313.26]` | Thấp hơn `376.50 giờ` (`83.2%` quỹ giờ) | **Đạt** *(vẫn dư ~`63.2h` so với quỹ `376.50h`)* |

### 4.2. Phân tích `Z-score` trên Đường găng (`Critical Path`)
Chuỗi công việc phụ thuộc dài nhất theo quan hệ `Depends on` trên GitHub Issues (`02_bang_anh_xa_wbs_issues.md`):

```text
1.1.1 (#22) → 1.2.1 (#27) → 1.2.2 (#23) → 1.2.3 (#19) → 1.5.1 (#29) → 1.6.2 (#20)
```

- **Tổng effort kỳ vọng đường găng:** `E_CP = 8.00 + 26.00 + 23.00 + 28.00 + 17.00 + 22.00 = 124.00 giờ`
- **Tổng phương sai đường găng:** `ΣV_CP = 0.44 + 16.00 + 9.00 + 16.00 + 5.44 + 4.00 = 50.88 giờ²` *(tính chính xác: `50.89 giờ²`)*
- **Độ lệch chuẩn đường găng:** `σ_CP = √50.89 = 7.13 giờ`
- **Mốc thời hạn mục tiêu (`T`):** `T = 136.00 giờ` *(tính bằng `E_CP = 124.00h` cộng ~`10%` quỹ đệm tiến độ đường găng, nằm trong quỹ giờ khả dụng `10` tuần của các thành viên tham gia đường găng)*
- **Chỉ số chuẩn hóa `Z`:** `Z = (136.00 - 124.00) / 7.13 = 1.68` → **Xác suất hoàn thành đúng hạn `P(X ≤ 136h) ≈ 95.35%`**.

---

## 5. Danh Sách 8 Gói Rủi Ro Cao (`sigma >= 2.33` Giờ) & Biện Pháp Giảm Thiểu

| Mã WBS | Issue | `P - O` (h) | `sigma` (h) | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :---: | :---: | :---: | :---: | :--- | :--- |
| **`1.2.1`** | `#27` | `24.00` | `4.00` | Dữ liệu Giải tích tiếng Việt dễ sai định dạng LaTeX hoặc trùng lặp giữa tập Train/Test. | Viết script lọc trùng tự động từ đầu; `Hoangde-v` chuyển `6.00h` sang `HuuLuan-Nguyen` để tập trung chuẩn hóa trước Cổng 1. |
| **`1.2.2`** | `#23` | `18.00` | `3.00` | Nguy cơ OOM VRAM `16GB` hoặc lỗi format `<think>...</think>` khi chạy Cold-start SFT. | Dành `2.0h` đầu test khung Unsloth/TRL trên mẫu nhỏ (`50` bài) cùng `VinhIT2`; lưu checkpoint định kỳ lên Drive/HF Hub. |
| **`1.2.3`** | `#19` | `24.00` | `4.00` | Vòng lặp RL GRPO dễ ngắt phiên Kaggle/Colab hoặc reward SymPy dao động chậm hội tụ. | Chỉ chạy sau khi qua **Cổng 2**; luân phiên tài khoản Kaggle + Colab; `HaThiMy-206` làm Backup đọc log và resume checkpoint. |
| **`1.3.1`** | `#35` | `16.00` | `2.67` | Biểu thức Giải tích phức tạp (tích phân/giới hạn) dễ làm SymPy treo vô hạn hoặc parse sai. | Bọc hàm `signal`/process timeout cứng cho mỗi phép thử; thống nhất chuẩn `\boxed{...}` với nhóm Dữ liệu ngay từ tuần 2. |
| **`1.3.3`** | `#24` | `14.00` | `2.33` | Thử nghiệm Sandbox gọi SymPy từng bước trung gian dễ phát sinh lỗi thực thi ngoài dự kiến. | Xếp mức **`Could-Have`** sau phân tích lỗi **`1.5.3`** (`2027-02-03 → 2027-02-05`); cắt giảm ngay nếu đường găng `Must-Have` bị chậm. |
| **`1.4.4`** | `#34` | `14.00` | `2.33` | Tiện ích mở rộng (Rate limit, cache, lịch sử) dễ gây quá tải cuối kỳ cho Frontend. | Xếp mức **`Could-Have`** sau **Cổng 3** và ghép cặp `Pair Work` với `VinhIT2` (`7.00h`) xử lý phần backend caching/rate limit. |
| **`1.5.1`** | `#29` | `14.00` | `2.33` | Lỗi tích hợp đầu-cuối `Web ↔ Backend ↔ AI/SymPy` và xử lý timeout khi gọi suy luận thực. | Chạy tích hợp từng khối ngay khi xong Mock API (`1.4.1`) và bộ test SymPy (`1.3.2`), chia `3` thành viên cùng kiểm thử E2E. |
| **`1.5.2`** | `#28` | `14.00` | `2.33` | Khối lượng suy luận đối chứng 3 mốc (`Gốc vs. SFT vs. RL`) tốn nhiều giờ GPU và dễ sai lệch cấu hình. | Tự động hóa script đánh giá chuẩn ngay từ mốc SFT (`1.2.2`), chạy song song trên nhiều tài khoản Kaggle khi qua Cổng 2. |

---

## 6. Tóm Tắt Nhu Cầu Nguồn Lực Phi Nhân Sự & Ghi Chú Đối Chiếu Thực Tế IT VN

*(Chi tiết định lượng chi phí VNĐ và giải trình đối chiếu thực tế thị trường IT Việt Nam xem tại [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md).)*

- **Lưu ý phạm vi giờ công (`285.00h`):** Tổng nỗ lực cơ sở **`285.00h`** (cộng `42.75h` dự phòng = `327.75h`, đạt vùng chuẩn `280–550h` của hệ thống Loại B) bao gồm đầy đủ giờ công lập trình, xử lý dữ liệu, tích hợp, kiểm thử, họp rủi ro và viết báo cáo, chưa tính `~45–65h` GPU chạy nền tự động trên Kaggle/Colab.

| Giai đoạn                | Tài nguyên tính toán / GPU                               | Phần mềm, API & Dữ liệu                                                  | Lưu trữ                                      |
| :----------------------- | :------------------------------------------------------- | :----------------------------------------------------------------------- | :------------------------------------------- |
| **`1.1` & `1.6`**        | Laptop cá nhân (5 máy)                                   | Git/GitHub, Markdown, Mermaid                                            | GitHub Repo (`< 100 MB`)                     |
| **`1.2` (`SFT & GRPO`)** | ~`35–50` giờ GPU `16GB VRAM` (Colab T4 / Kaggle P100-T4) | PyTorch, Transformers, TRL, Unsloth, Dataset ~`500` bài LaTeX (`~50 MB`) | Google Drive / HF Hub (`~15 GB` checkpoints) |
| **`1.3` (`SymPy`)**      | Laptop cá nhân                                           | Python 3.10+, SymPy, pytest                                              | GitHub Repo                                  |
| **`1.4` (`Web Demo`)**   | Laptop cá nhân (chạy Docker cục bộ)                      | FastAPI, HTML/JS, KaTeX, Docker                                          | GitHub Repo + Docker image (`~1.5 GB` local) |
| **`1.5` (`Đánh giá`)**   | ~`10–15` giờ GPU `16GB VRAM` (inference 3 mốc)           | Matplotlib/Seaborn (vẽ Reward curve), tập test sạch                      | Google Drive (`log` + bảng kết quả)          |

> _Xác nhận rà soát: HuuLuan-Nguyen — 2026-12-14._
