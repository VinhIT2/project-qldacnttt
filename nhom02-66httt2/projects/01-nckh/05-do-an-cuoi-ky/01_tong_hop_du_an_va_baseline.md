# 01. Tổng Hợp Dự Án & Khóa 3 Đường Cơ Sở (Baseline)

- **Học phần:** Quản Lý Dự Án CNTT (`CSE392`) — Đồ án Cuối kỳ (**60%** điểm kết thúc học phần)
- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Kho lưu trữ / Nhánh:** `https://github.com/VinhIT2/project-qldacnttt` (`nhom02-66httt2`)
- **GitHub Project:** `https://github.com/users/VinhIT2/projects/4` *(đã chuẩn hóa đúng 03 views: `Table`, `Board`, `Road Map`)*
- **Milestone cuối kỳ:** `M_FINAL - Đồ án Cuối kỳ CSE392` (`#7`, hạn khóa kho `2027-01-12`, bảo vệ `2027-01-13`)
- **Phụ trách biên soạn:** Bùi Quang Vinh (`VinhIT2` — PM / AI RL Lead) — [`#37`](https://github.com/VinhIT2/project-qldacnttt/issues/37)

## Quy Ước Dữ Liệu Cho Đồ Án Quản Lý

Đồ án CSE392 tập trung vào lập kế hoạch và quản lý dự án. Các chỉ tiêu mô hình, dữ liệu, GPU, kiểm thử SymPy và Web Demo trong hồ sơ là mục tiêu hoặc giả định của kịch bản quản lý. Nhóm không khẳng định đã chạy huấn luyện hay kiểm thử kỹ thuật nếu chưa có artefact xác nhận.

Trong các bảng `Plan vs Actual`, `Actual` được dùng cho trạng thái quản lý có thể kiểm chứng từ GitHub, commit, tài liệu và biên bản thật tại ngày chốt. Chỉ số kỹ thuật chưa có bằng chứng phải ghi rõ là giả định/mô phỏng, không trộn với actual. Tài nguyên GPU miễn phí cũng là ước lượng lập kế hoạch, không phải quota đã được bảo đảm.

---

## 1. Project Charter Rút Gọn (1 Trang)

### 1.1. Thông tin định danh & Bài toán
- **Tên đề tài:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`).
- **Bài toán thực tiễn:** Các mô hình ngôn ngữ lớn (LLM) cỡ nhỏ (`1.5B–3B`) thường giải sai biến đổi đại số và tạo lời giải ảo giác với toán Giải tích tiếng Việt. Nhóm xây dựng hệ thống kết hợp **Cold-start SFT + Học tăng cường GRPO** với bộ kiểm chứng ký hiệu **SymPy** (có cơ chế Timeout chống treo) và giao diện **Web Demo** trực quan hóa công thức bằng `KaTeX`.
- **Ràng buộc chính:**
  - **Thời gian:** `10 tuần` (`2026-12-01 → 2027-02-07`, `69` ngày lịch), gồm `02 tuần` thi cuối kỳ/cận Tết.
  - **Phần cứng:** GPU Cloud miễn phí `16GB VRAM` (Kaggle `150h/tuần` cho 5 TK + Colab T4), dự phòng Vast.ai/RunPod tối đa `20h`.
  - **Phạm vi:** Tuyệt đối loại trừ `Won't-Have` (`PV04–05`, `CN07`, `HT09`, `UI08–10`, `QL08`, `CR-01/#21`).

### 1.2. Ba (03) Mục tiêu SMART

| Mã | Mục tiêu cụ thể (`Specific`) | Chỉ số đo lường (`Measurable`) | Tính khả thi & Phù hợp (`Achievable & Relevant`) | Thời hạn (`Time-bound`) |
| :---: | :--- | :--- | :--- | :---: |
| **SMART-1** *(Dữ liệu)* | Xây dựng bộ dữ liệu toán Giải tích tiếng Việt chuẩn LaTeX cho 3 chủ đề lõi (*Giới hạn, Đạo hàm, Tích phân*). | **`400–600` bài**, **`0%` trùng lặp** giữa tập Train và Test, đúng định dạng `\boxed{...}`. | Nguồn đề chuẩn học thuật + script lọc trùng tự động của `BA/Data` (`Luân`). | Trước **Cổng 1 (`2026-12-28`)** |
| **SMART-2** *(AI/SymPy)* | Huấn luyện mô hình `1.5B–3B` bằng Cold-start SFT + RL GRPO tích hợp bộ chấm ký hiệu SymPy. | Cải thiện **`Pass@1` từ `+5%` đến `+10%`** so với mốc Gốc/SFT; SymPy vượt **`100%`** bộ test biên (`30–40` case), timeout cứng `≤ 5s`. | Áp dụng QLoRA 4-bit trên GPU `16GB VRAM` miễn phí (5 TK Kaggle = `150h/tuần`). | Trước **Cổng 3 (`2027-01-29`)** |
| **SMART-3** *(Sản phẩm & QLDA)* | Đóng gói Web Demo E2E và hoàn tất toàn bộ hồ sơ QLDA (Task 01–04 + Đồ án cuối kỳ CSE392). | `FastAPI + KaTeX + Docker` chạy thông suốt (`≤ 5` phút cài đặt); tiền mặt thực chi **`≤ 586.500 VNĐ`**; `BAC = 47.586.000 VNĐ` đồng nhất 5/5 tệp. | Tận dụng mã nguồn mở & kiểm soát chặt `18` gói WBS trên GitHub Project `#4`. | Khóa kho **`2027-01-12`** / Nghiệm thu NCKH **`2027-02-07`** |

### 1.3. Tech Stack Chuẩn Đã Khóa (`Single Tech Stack`)

| Lớp kiến trúc | Công nghệ / Công cụ chuẩn đã khóa | Ghi chú ràng buộc & dự phòng |
| :--- | :--- | :--- |
| **Mô hình & Huấn luyện AI** | LLM `1.5B–3B` (QLoRA 4-bit), `Unsloth` / `HuggingFace TRL` (`SFT`, `GRPO`) | Chạy trên `Kaggle` (`150h/tuần`/5 TK) + `Colab Free T4`; dự phòng `Vast.ai/RunPod` (`20h`). |
| **Kiểm chứng ký hiệu** | `Python`, **`SymPy`**, `pytest` | Bọc tiến trình timeout cứng `≤ 5s`/bài, kiểm tra an toàn đầu vào LaTeX (chặn code injection). |
| **Backend & Web Demo** | `FastAPI`, `HTML/CSS/JS` + **`KaTeX`**, `Docker` | Rate limit `30 req/phút/IP`, API timeout `≤ 30s` (`≤ 2.048 tokens/req`). |
| **Quản trị & Cộng tác** | `Git`, `GitHub Issues/Projects #4`, `Markdown`, `Mermaid`, `Drive (75GB)` | Nhánh duy nhất `nhom02-66httt2`; cấm đẩy tệp nặng/checkpoint/`.env` lên Git. |

### 1.4. Thành viên & Phân vai (`PM / BA / Dev / QA`)

| STT | Họ tên | MSV | Lớp | GitHub | Vai trò chính |
| :-: | :--- | :---: | :---: | :--- | :--- |
| 1 | **Bùi Quang Vinh** | `2451160856` | `66HTTT2` | `VinhIT2` | **PM / AI RL Lead** |
| 2 | **Nguyễn Huy Hoàng** | `2451160781` | `66HTTT2` | `Hoangde-v` | **Hạ tầng / Frontend (Dev)** |
| 3 | **Nguyễn Hữu Luân** | `2451160808` | `66HTTT2` | `HuuLuan-Nguyen` | **BA / Data & Đánh giá** |
| 4 | **Hà Thị My** | `2451160812` | `66HTTT2` | `HaThiMy-206` | **AI SFT & Theo dõi tiến độ** |
| 5 | **Trần Đức Lập** | `2251172404` | `64KTPM2` | `tranduclap` | **Backend / QA (SymPy)** |

---

## 2. Tóm Tắt 3 Đường Cơ Sở (Baseline) Kế Thừa Từ Task 01–04

| Đường cơ sở | Chỉ số khóa cứng (Baseline) | Nguồn đối chiếu trong Repo |
| :--- | :--- | :--- |
| **1. Scope Baseline** *(Phạm vi — Task 01 & 02)* | - **18/18 gói WBS Cấp 3 (`In-Scope`)** trải trên 6 Milestones (`1.1 → 1.6`), ánh xạ 1-1 với **18 GitHub Issues** (`#18–#36`, trừ `#21`).<br>- **`Out-of-Scope` (`Won't-Have`):** Loại bỏ 8 mã (`PV04–05`, `CN07`, `HT09`, `UI08–10`, `QL08`); **`CR-01 (#21)`** Math OCR đã **Từ chối (`Close as not planned`)**. | [`../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)<br>[`../02-github-projects/02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md) |
| **2. Resource Baseline** *(Nguồn lực — Task 03)* | - **Tổng PERT Effort:** **`E = 285.00 giờ công`** (`σ_tổng = 9.42h`, `ΣV = 88.78h²`, `Contingency TH3 = 15% / 42.75h`).<br>- **Quỹ giờ khả dụng:** **`376.50 giờ`** (`Focus Factor = 0.75`).<br>- **Utilization sau cân bằng tải:** **`68.0% – 83.0%`** (chênh lệch Max–Min **`15.0% <= 20%`**, `0` người quá tải).<br>- **Skill Matrix:** Chuẩn sinh viên `2–4` (mức `5` là Chuyên gia), `0` SPOF hở. | [`../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md`](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md)<br>[`../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md`](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md)<br>[`../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md`](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) |
| **3. Schedule Baseline** *(Lịch biểu — Task 04)* | - **Khung thời gian Baseline:** `2026-12-01 → 2027-02-07` (**10 tuần = 69 ngày lịch**).<br>- **Mạng CPM chưa nén:** **`D_CP = 107 ngày`** (`1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.2.3 → 1.5.2 → 1.5.3 → 1.3.3 → 1.6.2`), **`σ_CP = 5.58 ngày`**.<br>- **Cận găng:** `1.3.1 → 1.3.2` (`TF = 3 ngày`).<br>- **`Z-score`:** Trước nén `Z = -6.81` (`≈ 0%`); mục tiêu nén về `60 ngày` đạt **`Z = +1.61` (`≈ 94.63%`)**. | [`../04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md`](../04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md)<br>[`../04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md`](../04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md)<br>[`../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md`](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) |

> **Điểm cần đối chiếu trước khi gọi lịch là baseline đã nén:** Task 04 nêu kịch bản `D_CP = 60 ngày`, trong khi phương án được lượng hóa ở Tệp 04-03 chỉ rút `5 + 4 = 9 ngày` khi kết hợp Fast Tracking và Crashing (`12 ngày` nếu cộng thêm phương án hoãn Could-Have `-3 ngày`). Các phương án này chưa chứng minh được mức rút `47 ngày` từ `107` xuống `60`, cũng chưa giải thích đủ cách các gói trên Gantt hoàn tất trong khung `69 ngày`. Vì vậy `107 ngày` là kết quả CPM chưa nén được kế thừa; `60 ngày` và `94.63%` hiện là kịch bản mục tiêu cần người phụ trách lịch biểu xác minh, chưa được dùng như một kết quả nén đã đạt.

### 2.1. Hộp Kiểm Toán `Single Source of Truth` (Đồng Nhất 5/5 Tệp Cuối Kỳ)

| Thông số khóa cứng | Giá trị chuẩn duy nhất | Tệp `01` | Tệp `02` | Tệp `03` | Tệp `04` | Tệp `05` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Số gói WBS Cấp 3 (`In-Scope`) | **`18` gói** | ✅ | ✅ | ✅ | ✅ | ✅ |
| Tổng nỗ lực PERT (`E`) | **`285.00 giờ`** | ✅ | ✅ | ✅ | — *(theo gói)* | ✅ |
| Thời lượng CPM / Khung Baseline | **`107d` chưa nén / `69d` (`10 tuần`)** | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ngân sách hoàn thành (`BAC`) | **`47.586.000 VNĐ`** *(dự phòng `10%`)* | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kênh truyền thông (`n = 5`) | **`K = 10` kênh** | — | — | ✅ | — | ✅ |
| Thẻ GitHub Project `#4` | **`30` thẻ** (`18 WBS + 1 CR + 11 Final`) | ✅ | ✅ | ✅ | — | ✅ |

---

## 3. Nhật Ký Sửa Lỗi Tồn Đọng Từ Task 01–04

| STT | Tệp / Hạng mục bị phản biện | Mô tả lỗi tồn đọng cũ | Cách khắc phục & Đồng bộ | Commit SHA |
| :-: | :--- | :--- | :--- | :---: |
| 1 | `03-uoc-luong-nguon-luc/` (`02`, `03`, `04`) | Ngưỡng cảnh báo rủi ro không thống nhất; `E` cũ `151.00h` quá thấp so với vùng chuẩn Loại B (`280–550h`); Hoàng quá tải CS3 (`143.0%`). | Nâng & chuẩn hóa `E = 285.00h`, thống nhất ngưỡng `σ >= 2.33h` (8 gói cao), dãn lịch `#33 (1.4.2)` sang `2027-01-11` → CS3 Hoàng còn **`85.0%`**. | `e0d34bb`, `b0cb35f`, `81bfa22` |
| 2 | `03-uoc-luong-nguon-luc/` (`01`, `05`) | Thiếu GPU/VRAM laptop cá nhân, tên IDE, hạn mức phiên Colab Free & thông số Rate Limit API theo chuẩn RBS 4 nhóm. | Bổ sung `iGPU laptop`, `VS Code`, `FastAPI 30 req/phút/IP`, `Free API <= 15 RPM`, giới hạn phiên Colab Free `4–12h` và phương án dự phòng. | `28005d6` |
| 3 | `03-uoc-luong-nguon-luc/` (`01`, `03`) | Một số kỹ năng sinh viên tự chấm mức `5` (mức dành cho Chuyên gia / Senior). | Điều chỉnh toàn bộ bảng Skill Matrix về mức thực tế **`2–4`** cho sinh viên (giữ mức `5` làm mốc tham chiếu trần); cập nhật phân tích SPOF. | `27cacfb` |
| 4 | `04-lich-bieu-va-duong-gang/` (`01`–`04`) | Bổ sung đầy đủ quy đổi `Effort → Duration` (cả 2 tuần thi), sơ đồ PDM Mermaid, tính `Z-score`, ảnh `roadmap_baseline.png` & nhãn `critical-path`. | Hoàn tất đủ 4 tệp `.md`, ảnh `roadmap_baseline.png` và 5/5 commit `[task04]`. | `ff8f970` → `490f611` |
| 5 | `04-lich-bieu-va-duong-gang/` (`01`–`03`) & `02_bang_anh_xa_wbs_issues.md` | Còn ghi chú thừa trên ảnh Roadmap; gói `1.3.3 (#24)` chạy song song với `1.5.3 (#26)` cùng ngày & cùng giao `HaThiMy-206`. | Xóa ghi chú thừa; đẩy `1.3.3` (`2027-02-03 → 2027-02-05`) sang **sau `1.5.3`** (`2027-01-30 → 2027-02-02`), cập nhật lại CPM (`D_CP = 107d`, `σ_CP = 5.58d`, thêm `#26` vào đường găng) & đổi hạn Milestone `1.3` sang `2027-02-05`. | `a81ee0c`, `22e7c99` |
| 6 | GitHub Issues `#19–#35`, Milestone `1.5`, Project `#4` & views | Còn placeholder `Depends on #<id ...>`; `#24` ghi cũ `1.5.2`; Milestone `1.5` lệch `2027-02-04`; `#35` lệch `Start 2026-12-12`; `#23/#25/#37` chưa `In Progress`; dư view `Road map new`. | Sửa sạch phụ thuộc Issues `#19–#35`; đổi Milestone `1.5` → `2027-02-02`; `#35` Start → `2026-12-15`; kéo `#23/#25/#37` → `In Progress`; xóa view thừa `Road map new` (còn đúng 3 views chuẩn). | `63703da` *(+ thao tác Project #4)* |
