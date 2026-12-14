# 03. Đánh Giá Nguồn Lực Và Kế Hoạch Cân Bằng Tải (Resource Assessment & Leveling)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách tài liệu:** Trần Đức Lập (`tranduclap` — MSV: `2251172404`)
- **Tài liệu liên kết:**
  - [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md)
  - [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md)
  - [`04_checklist_kiem_tra_uoc_luong.md`](./04_checklist_kiem_tra_uoc_luong.md)
  - [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md)
  - [`../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md`](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [`../02-github-projects/03_phan_cong_va_can_bang_tai.md`](../02-github-projects/03_phan_cong_va_can_bang_tai.md)

---

## 1. Tổng Hợp Nhu Cầu (Demand) Và Quỹ Năng Lực Cung Ứng (Capacity)

### 1.1. Tổng hợp nhu cầu nỗ lực theo PERT (`Demand`)
Theo [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md), tổng nỗ lực kỳ vọng (`E`) của toàn bộ **18 gói WBS Cấp 3** (`1.1.1` → `1.6.2`) là **`151.0` giờ công** (tách riêng **Quỹ dự phòng rủi ro `15%`** = **`22.65` giờ**; tổng dự kiến có dự phòng là `173.65` giờ). Các hạng mục `Won't-Have` (`CR-01` `#21`) bị loại hoàn toàn khỏi kế hoạch thực thi.

### 1.2. Quỹ giờ khả dụng thực tế (`Available Hours — Capacity`)
Thời gian thực hiện dự án kéo dài **10 tuần** (`2026-12-01` → `2027-02-07`), gồm **08 tuần học bình thường** và **02 tuần cao điểm thi cuối kỳ / giáp Tết**, đã trừ lịch học chính khóa và lịch bận cá nhân, áp dụng hệ số hiệu suất thực tế **`Focus Factor = 0.75`**:

$$\text{Available Hours} = \left(8 \times H_{\text{tuần thường}} + 2 \times H_{\text{tuần cao điểm}}\right) \times 0.75$$

| Thành viên (`GitHub`) | Vai trò chính | Giờ rảnh tuần thường (8 tuần) | Giờ rảnh tuần cao điểm (2 tuần) | Tổng giờ thô (10 tuần) | `Focus Factor` | **Quỹ giờ khả dụng (`Available Hours`)** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Bùi Quang Vinh** (`VinhIT2`) | PM / AI RL Lead | `6.0` giờ/tuần | `4.0` giờ/tuần | `56.0` giờ | `0.75` | **`42.0` giờ** |
| **Nguyễn Huy Hoàng** (`Hoangde-v`) | Hạ tầng / Frontend | `7.0` giờ/tuần | `4.0` giờ/tuần | `64.0` giờ | `0.75` | **`48.0` giờ** |
| **Nguyễn Hữu Luân** (`HuuLuan-Nguyen`) | BA / Data & Đánh giá | `6.5` giờ/tuần | `3.0` giờ/tuần | `58.0` giờ | `0.75` | **`43.5` giờ** |
| **Hà Thị My** (`HaThiMy-206`) | AI SFT & Theo dõi | `6.0` giờ/tuần | `4.0` giờ/tuần | `56.0` giờ | `0.75` | **`42.0` giờ** |
| **Trần Đức Lập** (`tranduclap`) | Backend / QA SymPy | `6.5` giờ/tuần | `3.0` giờ/tuần | `58.0` giờ | `0.75` | **`43.5` giờ** |
| **Tổng cả nhóm (5/5)** | — | — | — | **`292.0` giờ** | **`0.75`** | **`219.0` giờ** |

---

## 2. Đánh Giá Cân Bằng Tải (`Utilization %`) & Phương Án Điều Chỉnh

### 2.1. Phân tích tải trước điều chỉnh (phát hiện mất cân bằng & quá tải cục bộ)
Theo phân công RACI gốc trước khi cân bằng tải:
1. **Lệch tải toàn dự án (`Max – Min = 38.9%`):**
   - **Nguyễn Huy Hoàng (`Hoangde-v`)** gánh trọn toàn bộ 4 gói Web Demo & Docker (`1.4.1`–`1.4.4`: `30.5h`) cùng hạ tầng (`1.1.3`), dữ liệu (`1.2.1`) và kiểm thử/báo cáo → tổng **`41.5` giờ**, đạt **`86.5%`** (rơi vào ngưỡng **Cận biên / Rủi ro cao `86%–100%`**).
   - Ngược lại, **Bùi Quang Vinh (`VinhIT2`)** ở trạng thái ban đầu chỉ nhận `1.1.2`, `1.2.3`, `1.6.2` = **`20.0` giờ**, đạt **`47.6%`** (**Dư tải `< 60%`**).
2. **Quá tải cục bộ tại Cửa sổ 3 (`2027-01-21` → `2027-02-07` — Giai đoạn nước rút & thi/Tết):**
   - Trong khoảng ~2.5 tuần cuối, hàng loạt gói khối Web Demo & Tích hợp (`1.4.2` `6.0h`, `1.4.4` `9.0h`, `1.5.1` `2.0h`, `1.6.2` `2.5h`) dồn cùng lúc lên **Hoàng** (`~19.5` giờ thực tế trong khi quỹ giờ khả dụng của Hoàng ở cửa sổ 2.5 tuần cao điểm chỉ đạt `~11.5–13.5` giờ → **`Utilization > 140%`**, **quá tải cục bộ nghiêm trọng**).

### 2.2. Biện pháp cân bằng nguồn lực đã áp dụng
Nhóm thực hiện kết hợp 2 kỹ thuật **Resource Smoothing** và **Resource Leveling**:
1. **Chia sẻ tải bằng Pair Work (`Resource Smoothing`):** Bổ sung **Bùi Quang Vinh (`VinhIT2`)** tham gia **Pair Work** trực tiếp cùng **Hoàng (`Hoangde-v`)** ở hai gói **`1.4.3`** (Docker: Vinh đảm nhận `3.0h` / `5.5h`) và **`1.4.4`** (Tiện ích Demo: Vinh đảm nhận `6.0h` / `9.0h`), chuyển tổng **`9.0` giờ** từ Hoàng sang Vinh.
2. **Giãn tiến độ theo cổng MoSCoW (`Resource Leveling`):** Khóa cứng thứ tự triển khai nhóm **Must-Have** trước; toàn bộ các gói **Should / Could-Have** có tải lớn (`1.3.3` `9.0h`, `1.4.2` `6.0h`, `1.4.4` `9.0h`, `1.5.3` `6.5h`) chỉ kích hoạt **sau ngày `2027-01-21`** (sau Cổng 3), tránh dồn việc chồng chéo trong giai đoạn huấn luyện AI.

### 2.3. Bảng phân bổ giờ `E` chi tiết theo từng gói WBS sau điều chỉnh

| Mã WBS | Issue | Giờ `E` | Vinh | Hoàng | Luân | My | Lập | Ghi chú phân bổ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `1.1.1` | `#22` | `6.0` | — | — | `4.0` | `2.0` | — | Luân chủ trì `02`, My phối hợp `01` |
| `1.1.2` | `#18` | `6.0` | `3.0` | — | — | — | `3.0` | Vinh (`05` + `danhsachnhom`), Lập (`04`) |
| `1.1.3` | `#30` | `4.0` | — | `4.0` | — | — | — | Hoàng phụ trách Git/GPU |
| `1.2.1` | `#27` | `13.0` | — | `2.5` | `10.5` | — | — | Luân chính dữ liệu, Hoàng phối hợp chuẩn hóa |
| `1.2.2` | `#23` | `11.0` | — | — | — | `11.0` | — | My huấn luyện Cold-start SFT |
| `1.2.3` | `#19` | `13.0` | `13.0` | — | — | — | — | Vinh huấn luyện RL GRPO |
| `1.3.1` | `#35` | `11.0` | — | — | — | — | `11.0` | Lập xây dựng bộ chấm SymPy + Timeout |
| `1.3.2` | `#36` | `6.0` | — | — | — | — | `6.0` | Lập viết & chạy Unit Test SymPy |
| `1.3.3` | `#24` | `9.0` | — | — | — | `9.0` | — | My nghiên cứu mở rộng TIR *(Could)* |
| `1.4.1` | `#31` | `10.0` | — | `10.0` | — | — | — | Hoàng làm Web Demo cơ bản (Mock) |
| `1.4.2` | `#33` | `6.0` | — | `6.0` | — | — | — | Hoàng tích hợp KaTeX & báo đúng/sai |
| `1.4.3` | `#32` | `5.5` | `3.0` | `2.5` | — | — | — | **Pair Work:** Hoàng + Vinh đóng gói Docker |
| `1.4.4` | `#34` | `9.0` | `6.0` | `3.0` | — | — | — | **Pair Work:** Vinh + Hoàng làm tiện ích Demo |
| `1.5.1` | `#29` | `8.5` | — | `2.0` | `3.0` | — | `3.5` | Kiểm thử tích hợp 3 khối Web–AI–SymPy |
| `1.5.2` | `#28` | `8.5` | — | — | `8.5` | — | — | Luân chạy đánh giá đối chứng 3 mốc KPI |
| `1.5.3` | `#26` | `6.5` | — | — | — | `4.0` | `2.5` | My xuất Reward curve, Lập phân tích lỗi |
| `1.6.1` | `#25` | `6.0` | — | — | — | `6.0` | — | My ghi biên bản họp tuần & hướng dẫn Demo |
| `1.6.2` | `#20` | `12.0` | `4.0` | `2.5` | `2.0` | `1.5` | `2.0` | Cả nhóm tổng kết, Vinh chủ trì PR & Slide |
| **Tổng** | **18** | **`151.0`** | **`29.0`** | **`32.5`** | **`28.0`** | **`33.5`** | **`28.0`** | **Khớp 100% bảng cân bằng tải Task 02** |

### 2.4. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh (`Utilization %`)

| Thành viên (`GitHub`) | `Available Hours` | Nhu cầu Trước điều chỉnh | `Utilization` Trước | Trạng thái Trước | Nhu cầu Sau điều chỉnh | `Utilization` Sau | Tỷ trọng tải (%) | Trạng thái Sau |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bùi Quang Vinh** (`VinhIT2`) | `42.0` | `20.0` giờ | `47.6%` | Dư tải (`< 60%`) | **`29.0` giờ** | **`69.0%`** | `19.2%` | **Tối ưu (`60%–85%`)** |
| **Nguyễn Huy Hoàng** (`Hoangde-v`) | `48.0` | `41.5` giờ | `86.5%` | Cận biên *(quá tải Cửa sổ 3)* | **`32.5` giờ** | **`67.7%`** | `21.5%` | **Tối ưu (`60%–85%`)** |
| **Nguyễn Hữu Luân** (`HuuLuan-Nguyen`) | `43.5` | `28.0` giờ | `64.4%` | Tối ưu | **`28.0` giờ** | **`64.4%`** | `18.5%` | **Tối ưu (`60%–85%`)** |
| **Hà Thị My** (`HaThiMy-206`) | `42.0` | `33.5` giờ | `79.8%` | Tối ưu | **`33.5` giờ** | **`79.8%`** | `22.2%` | **Tối ưu (`60%–85%`)** |
| **Trần Đức Lập** (`tranduclap`) | `43.5` | `28.0` giờ | `64.4%` | Tối ưu | **`28.0` giờ** | **`64.4%`** | `18.5%` | **Tối ưu (`60%–85%`)** |
| **Tổng / Đánh giá chung** | **`219.0`** | **`151.0` giờ** | **Chênh: `38.9%`** | Có lệch tải & quá tải cục bộ | **`151.0` giờ** | **Chênh: `15.4%`** | **`100.0%`** | **5/5 đạt vùng Tối ưu (`<= 20%`)** |

> **Kết luận cân bằng tải:** Sau điều chỉnh, toàn bộ **5/5 thành viên** đều nằm gọn trong ngưỡng tối ưu **`64.4% – 79.8%`** (tổng sử dụng trung bình toàn nhóm đạt `151.0 / 219.0 = 68.9%`, còn dư `68.0` giờ đệm tự nhiên cho quỹ dự phòng rủi ro `22.65` giờ), chênh lệch Max–Min giảm từ **`38.9%`** xuống còn **`15.4%`** (đạt tiêu chí `<= 20%`) và xóa bỏ hoàn toàn tình trạng quá tải cục bộ ở Cửa sổ 3.

---

## 3. Phân Tích Khoảng Trống Kỹ Năng (Skill Gap) & Điểm Nghẽn Đơn Điểm (SPOF)

Dựa trên bảng năng lực kỹ thuật (thang `1–5`) tại `01_co_cau_va_nang_luc_nguon_luc.md`, nhóm nhận diện các **Skill Gap** và **Single Point of Failure (SPOF)** trọng yếu kèm phương án xử lý cụ thể:

| Mã rủi ro | Gói WBS liên quan | Phân loại | Mô tả chi tiết vấn đề | Mức độ | Biện pháp khắc phục & Người dự phòng (`Backup`) |
| :---: | :---: | :---: | :--- | :---: | :--- |
| **SG-01** | `1.2.3` (`#19`) | **SPOF + Skill Gap** | Huấn luyện **RL GRPO** kết hợp `QLoRA` trên GPU `16GB VRAM` chỉ có **Vinh** làm chính; rủi ro OOM hoặc bất ổn định reward dễ làm tắc Cổng 3. | **Cao** | Bố trí **My** (người làm SFT `1.2.2`) làm `Backup`, đồng bộ cấu hình LoRA & prompt từ `1.2.2`; dành trước `2–3` giờ trong quỹ `1.2.3` thử nghiệm batch size nhỏ (`gradient_accumulation`). |
| **SG-02** | `1.3.1`, `1.3.2` (`#35`, `#36`) | **SPOF + Skill Gap** | Chỉ có **Lập** xây dựng `LaTeX → SymPy Parser` và cơ chế `Timeout` đa tiến trình (`multiprocessing`/`signal`); nếu lỗi parser hoặc treo SymPy sẽ chặn **Cổng 2**. | **Cao** | Thiết kế bộ Unit Test `30–40` ca biên (`1.3.2`) ngay trước khi tích hợp RL; chỉ định **Luân** (nắm chuẩn dữ liệu LaTeX) và **Hoàng** làm `Consulted / Backup` review code parser & fallback số học. |
| **SG-03** | `1.4.1`, `1.4.2`, `1.4.3` (`#31`–`#33`) | **SPOF** | Toàn bộ giao diện Web Demo (`FastAPI` + `KaTeX`) và `Docker` trước đây phụ thuộc duy nhất vào **Hoàng**. | **Trung bình** | Đã triển khai **Pair Work** với **Vinh** trên `1.4.3` (Docker) và `1.4.4` (Tiện ích); khóa chuẩn API JSON Mock từ đầu để **Lập** hỗ trợ kiểm thử tích hợp (`1.5.1`). |
| **SG-04** | `1.2.1`, `1.5.2` (`#27`, `#28`) | **Skill Gap** | Chuẩn hóa ~`400–600` bài Giải tích tiếng Việt (`LaTeX`) dễ phát sinh lỗi ký hiệu hoặc trùng lặp chéo giữa `Train` và `Test`. | **Trung bình** | Kết hợp **Luân + Hoàng** làm dữ liệu; viết script tự động kiểm tra trùng lặp (`0% data leakage`) và nhờ **Lập** chạy test thử trực tiếp qua `SymPy Parser` trước khi đóng **Cổng 1**. |
| **SG-05** | `1.2.2` (`#23`) | **SPOF** | Khởi tạo **Cold-start SFT** do **My** phụ trách chính; nếu mô hình bị lẫn ngôn ngữ hoặc sai thẻ `<think>` sẽ ảnh hưởng trực tiếp `GRPO`. | **Trung bình** | **Vinh** giữ vai trò `A` rà soát checkpoint SFT trên tập Validation tại **Cổng 2**, dùng chung template prompt với `1.2.3`. |

---

## 4. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

### 4.1. Tính khả thi về Dữ liệu (`1.2.1` — `13.0` giờ)
* **Nguồn dữ liệu:** Thu thập và biên soạn từ nguồn giáo trình, bài tập Giải tích đại học phổ biến (hoàn toàn hợp pháp, dùng cho nghiên cứu học thuật nội bộ), quy mô mục tiêu `400–600` bài thuộc 3 chủ đề lõi (*Giới hạn, Đạo hàm, Tích phân*).
* **Khả thi thực hiện:** Với 2 người thực hiện (`Luân` `10.5h` + `Hoàng` `2.5h`) cùng công cụ hỗ trợ chuẩn hóa LaTeX và script lọc trùng tự động, mục tiêu `0% data leakage` trước ngày `2026-12-28` là **hoàn toàn khả thi**.

### 4.2. Tính khả thi về Hạ tầng tính toán & GPU (`16GB VRAM`)
* **Nhu cầu ước tính:** Tổng thời gian chạy GPU cho `Cold-start SFT` (`1.2.2`), `GRPO` (`1.2.3`) và `Inference/Eval` (`1.5.2`) khoảng **`45–65` giờ GPU `16GB VRAM`**.
* **Phương án vận hành miễn phí:** Sử dụng mô hình cỡ `1.5B – 3B` với `QLoRA 4-bit` + `gradient checkpointing` vừa khít giới hạn `16GB VRAM` (T4/P100). Nhóm luân phiên sử dụng **5 tài khoản Kaggle** (`5 × 30 giờ/tuần = 150 giờ/tuần`) kết hợp **Google Colab Free** và đồng bộ checkpoint sau mỗi epoch lên Google Drive / Hugging Face Hub để tránh mất dữ liệu khi ngắt phiên.
* **Kết luận:** Dư sức đáp ứng nhu cầu `45–65` giờ GPU mà không bị nghẽn tài nguyên.

### 4.3. Tính khả thi về Ngân sách & Dự phòng (`Budget & Contingency`)
* **Chi phí trực tiếp mặc định:** **`0 VNĐ`** nhờ tận dụng 100% công cụ mã nguồn mở (`PyTorch`, `Transformers`, `TRL/Unsloth`, `SymPy`, `FastAPI`, `KaTeX`, `Docker`) và hạn mức GPU miễn phí từ Kaggle/Colab.
* **Phương án dự phòng tài chính:** Theo [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md) và [`04_checklist_kiem_tra_uoc_luong.md`](./04_checklist_kiem_tra_uoc_luong.md), nhóm dự trù riêng **Quỹ dự phòng rủi ro `15%`** (tương đương **`1.209.000 VNĐ`** quy đổi / quỹ dự phòng thuê GPU ngắn hạn ~`240.000 VNĐ/thành viên` nếu kích hoạt thuê `Colab Pro` hoặc `RunPod/Vast.ai` khi Kaggle quá tải hàng chờ). Mức dự phòng này hoàn toàn nằm trong khả năng chi trả của sinh viên.

---

## 5. Đồng Bộ Kế Hoạch Lên GitHub Project #4

Sau khi hoàn tất cân bằng tải ở Task 03, các trường dữ liệu trên [**GitHub Project #4**](https://github.com/users/VinhIT2/projects/4) và bảng [`02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md) đã được kiểm tra đồng bộ khớp 100%:
1. **`Assignees`:** Đã bổ sung `VinhIT2` phối hợp (`Pair Work`) cùng `Hoangde-v` trên Issue **`#32` (`1.4.3`)** và **`#34` (`1.4.4`)**.
2. **`Estimate`:** Cập nhật toàn bộ 18 Issues theo giá trị `E` của bảng PERT tại `02_bang_uoc_luong_pert_wbs.md` (tổng **`151.0` giờ**, gồm `#35 = 11.0h`, `#36 = 6.0h`, `#29 = 8.5h`, `#26 = 6.5h`...).
3. **`Start Date` / `Target Date`:** Tuân thủ mốc khóa **Cổng 1 (`2026-12-28`)**, **Cổng 2 (`2027-01-08`)**, **Cổng 3 (`2027-01-29`)** và đẩy các gói `Should / Could-Have` (`#24`, `#33`, `#34`, `#26`) sang sau ngày `2027-01-21`.

> *Xác nhận rà soát: tranduclap — 2026-12-14.*
