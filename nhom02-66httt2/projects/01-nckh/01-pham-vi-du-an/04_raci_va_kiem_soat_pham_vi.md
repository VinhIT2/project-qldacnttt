# 04. Ma Trận RACI Và Cơ Chế Kiểm Soát Phạm Vi (RACI & Scope Control)

- **Tên đề tài NCKH:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu (`v1.0`)
- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`Vinh, Hoàng, Luân, My, Lập`)
- **Người phụ trách tài liệu:** Trần Đức Lập
- **Tài liệu liên kết:**
  - [`01_tong_quan_va_muc_tieu.md`](./01_tong_quan_va_muc_tieu.md)
  - [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md)
  - [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md)
  - [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md)
  - [`tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md)

---

## 1. Mục tiêu tài liệu & Quy ước vai trò RACI

Tài liệu này xác lập phân công trách nhiệm minh bạch cho **05 thành viên Nhóm 02** trên toàn bộ **18 gói công việc WBS cấp 3 (`1.1.1` → `1.6.2`)** đã định nghĩa tại [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md) và [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md), đồng thời quy định cơ chế vận hành kiểm soát phạm vi trong quá trình thực hiện đề tài `v1.0`.

### 1.1. Quy ước ký hiệu RACI
| Ký hiệu | Vai trò | Ý nghĩa & Quy tắc áp dụng |
| :---: | :--- | :--- |
| **R** | **Responsible** *(Thực hiện)* | Người trực tiếp triển khai công việc (soạn tài liệu, chuẩn bị dữ liệu, viết code, chạy thực nghiệm). Mỗi gói công việc có **ít nhất 01 `R`**. |
| **A** | **Accountable** *(Chịu trách nhiệm cuối cùng)* | Người kiểm tra chất lượng đầu ra, nghiệm thu và chịu trách nhiệm cuối cùng cho gói việc. Mỗi gói công việc chỉ có **duy nhất 01 `A`**. |
| **A/R** | **Accountable & Responsible** | Cá nhân vừa trực tiếp thực hiện chính, vừa chịu trách nhiệm phê duyệt/chốt đầu ra cuối cùng của gói việc đó. |
| **C** | **Consulted** *(Tham vấn)* | Người được hỏi ý kiến chuyên môn hoặc phối hợp kiểm tra giao diện kỹ thuật trước khi hoàn thiện đầu ra (trao đổi 2 chiều). |
| **I** | **Informed** *(Được thông báo)* | Người được cập nhật tiến độ và kết quả sau khi gói việc hoàn thành hoặc có thay đổi (thông tin 1 chiều). |

### 1.2. Danh sách thành viên tham gia ma trận
1. **Vinh** — Bùi Quang Vinh *(Nhóm trưởng)*
2. **Hoàng** — Nguyễn Huy Hoàng *(Thành viên)*
3. **Luân** — Nguyễn Hữu Luân *(Thành viên)*
4. **My** — Hà Thị My *(Thành viên)*
5. **Lập** — Trần Đức Lập *(Thành viên)*

---

## 2. Ma trận RACI theo gói công việc WBS (`1.1.1` → `1.6.2`)

> **Lưu ý đồng bộ:** Ma trận dưới đây ánh xạ trực tiếp theo **18 gói WBS cấp 3** và **18 sản phẩm bàn giao (`DEL-01` → `DEL-18`)** trong `02_tuyen_bo_pham_vi.md`. Mọi điều chỉnh phân công nhân sự hoặc thêm/bớt gói WBS phát sinh trong các tuần sau sẽ được cập nhật thông qua quy trình Change Request tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md).

| Mã WBS | Tên gói công việc (Work Package) | DEL / REQ liên quan | Mức MoSCoW | Vinh | Hoàng | Luân | My | Lập |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.1.1`** | Phân tích phạm vi, tổng quan mục tiêu & tuyên bố phạm vi (`01`, `02`, `moscow`) | `DEL-01` | Bắt buộc | **A** | C | **R** | **R** | C |
| **`1.1.2`** | Xây dựng WBS, Ma trận RACI, Quy trình kiểm soát thay đổi & Danh sách nhóm (`03`, `04`, `05`) | `DEL-02` | Bắt buộc | **A/R** | C | C | C | **R** |
| **`1.1.3`** | Thiết lập kho Git nhóm (`nhom02-66httt2`) & Môi trường thực nghiệm GPU | `DEL-03` | Bắt buộc | **A** | **R** | I | C | C |
| **`1.2.1`** | Thu thập, biên soạn & chuẩn hóa bộ dữ liệu Giải tích tiếng Việt LaTeX | `DEL-04` / `REQ-01` | **Must** | C | **R** | **A/R** | C | C |
| **`1.2.2`** | Làm sạch, khử trùng lặp & chia tập `Train (SFT/RL) / Val / Test` | `DEL-05` / `REQ-02` | **Must** | **A** | C | **R** | I | I |
| **`1.2.3`** | Xây dựng tập CoT mẫu tiếng Việt & Huấn luyện khởi động `Cold-start SFT` | `DEL-06` / `REQ-03` | **Must** | **A** | C | C | **R** | I |
| **`1.3.1`** | Xây dựng bộ trích xuất `LaTeX → SymPy Parser` & từ khóa tiếng Việt | `DEL-07` / `REQ-04` | **Must** | I | C | C | I | **A/R** |
| **`1.3.2`** | Xây dựng `Symbolic Verifier` (Timeout, fallback) & Bộ `pytest` Unit Test | `DEL-08` / `REQ-05` | **Must** | **A** | C | C | I | **R** |
| **`1.3.3`** | Tích hợp cơ chế tự gọi SymPy trong sandbox (`TIR`) | `DEL-09` / `REQ-06` | **Should** | **A** | **R** | I | C | C |
| **`1.4.1`** | Thiết kế & kiểm thử bộ hàm phần thưởng (`Format + Symbolic Accuracy`) | `DEL-10` / `REQ-07` | **Must** | C | I | I | **A/R** | C |
| **`1.4.2`** | Thiết lập & chạy pipeline huấn luyện RL `GRPO + LoRA/QLoRA` | `DEL-11` / `REQ-08` | **Must** | **A/R** | C | I | C | I |
| **`1.4.3`** | Thử nghiệm mở rộng `Process Reward / Reward Shaping` | `DEL-12` / `REQ-09` | **Could** | **A** | C | I | **R** | C |
| **`1.5.1`** | Xây dựng pipeline đánh giá tự động & Đối chứng 3 mốc (`Baseline → SFT → SFT+RL`) | `DEL-13` / `REQ-10` | **Must** | **A** | I | **R** | C | C |
| **`1.5.2`** | Thực hiện `Ablation Study` & `Error Analysis` định tính chuỗi suy luận | `DEL-14` / `REQ-11` | **Should** | C | I | C | C | **A/R** |
| **`1.5.3`** | Ghi nhận nhật ký huấn luyện (`reward curve`) & Bảng số liệu 5 chuyên đề | `DEL-15` / `REQ-12` | **Should** | **A** | I | C | **R** | I |
| **`1.5.4`** | Xây dựng Demo Web (`Gradio/Streamlit`) & Tối ưu `Quantization/vLLM` | `DEL-16` / `REQ-13, 14` | **Should/Could** | I | **A/R** | I | I | C |
| **`1.6.1`** | Tổng hợp Báo cáo NCKH & Bộ hồ sơ quản lý dự án QLDACNTT | `DEL-17` | Bắt buộc | **A/R** | **R** | **R** | **R** | **R** |
| **`1.6.2`** | Chuẩn bị Slide bảo vệ, Kịch bản Demo & Biên bản nghiệm thu nội bộ | `DEL-18` | Bắt buộc | **A** | **R** | C | **R** | C |

---

## 3. Phân tích cân bằng tải công việc & Phối hợp liên module

### 3.1. Thống kê phân bổ vai trò trên 18 gói WBS
| Thành viên | Số gói giữ `A` *(gồm `A/R`)* | Số gói trực tiếp `R` *(gồm `A/R`)* | Số gói tham vấn `C` | Số gói nhận tin `I` | Mảng trọng tâm phụ trách |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Vinh** *(NT)* | **13** | **3** | 3 | 2 | Điều phối chung, Quy trình CR (`05`), Pipeline `GRPO` (`1.4.2`), Báo cáo tổng kết |
| **Hoàng** | **1** | **6** | 8 | 4 | Hạ tầng GPU (`1.1.3`), Dữ liệu (`1.2.1`), Sandbox `TIR` (`1.3.3`), Demo Web & tối ưu (`1.5.4`) |
| **Luân** | **1** | **5** | 7 | 6 | Tuyên bố phạm vi (`02`), Chuẩn hóa & chia dữ liệu (`1.2.1`, `1.2.2`), Đánh giá 3 mốc (`1.5.1`) |
| **My** | **1** | **7** | 7 | 4 | CoT & `Cold-start SFT` (`1.2.3`), Hàm phần thưởng (`1.4.1`, `1.4.3`), Log/Biểu đồ (`1.5.3`) |
| **Lập** | **2** | **5** | 9 | 4 | Ma trận RACI & Kiểm soát phạm vi (`04`), Module `SymPy` & Unit Test (`1.3.1`, `1.3.2`), `Ablation & Error Analysis` (`1.5.2`) |
| **Tổng cộng** | **18** *(1 `A`/gói)* | **26** | **34** | **20** | Bao phủ 100% đường găng kỹ thuật và hồ sơ QLDA |

### 3.2. Các điểm giao diện kỹ thuật cần tham vấn (`C`) chặt chẽ
1. **Dữ liệu (`1.2.1`) ↔ Parser (`1.3.1`):** Người làm dữ liệu (`Luân`, `Hoàng`) phải tham vấn người làm `LaTeX → SymPy Parser` (`Lập`) để thống nhất chuẩn `\boxed{...}` và từ khóa kết luận tiếng Việt ngay từ đầu, tránh sai lệch khi bóc tách đáp án.
2. **Cold-start SFT (`1.2.3`) ↔ Reward Function (`1.4.1`) ↔ Verifier (`1.3.2`):** `My` và `Lập` rà soát chéo đầu ra `<think>...</think>` và mã trả về của SymPy để đảm bảo tín hiệu thưởng không bị sụp đổ hoặc treo vòng lặp `GRPO` (`1.4.2`).
3. **Evaluation (`1.5.1`) ↔ Error Analysis (`1.5.2`):** `Luân` xuất log lỗi tập `Test` cho `Lập` phân tích định tính theo 5 chuyên đề Giải tích.

---

## 4. Cơ chế Kiểm soát Phạm vi Dự án (Scope Control)

Để đảm bảo các sản phẩm bàn giao đi đúng **Đường cơ sở phạm vi (Scope Baseline)** và không trượt sang các hạng mục ngoài phạm vi, nhóm áp dụng **03 lớp kiểm soát** phối hợp trực tiếp với quy trình thay đổi tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md):

### 4.1. Xác minh phạm vi qua 3 Cổng kiểm soát (Validate Scope — Stage Gates)
Trước khi chuyển pha kỹ thuật, người giữ vai trò **`A`** của cổng tương ứng phải nghiệm thu đầy đủ tiêu chí tại Mục 3.2 của `02_tuyen_bo_pham_vi.md`:

| Cổng kiểm soát | Điều kiện đầu vào bắt buộc (Gate Criteria) | Người thực hiện (`R`) | Người phê duyệt cổng (`A`) |
| :--- | :--- | :---: | :---: |
| **Cổng 1:** Trước khi chạy `Cold-start SFT` (`1.2.3`) | Nghiệm thu xong dữ liệu LaTeX (`1.2.1`) và báo cáo `0% data leakage` sau khi chia tập (`1.2.2`). | Luân, Hoàng | **Vinh** |
| **Cổng 2:** Trước khi chạy `GRPO` (`1.4.2`) | Đạt **100% pass** bộ `pytest` Unit Test của `latex_parser` + `symbolic_verifier` (`1.3.1`, `1.3.2`) và có checkpoint `Cold-start SFT` (`1.2.3`) ổn định định dạng. | Lập, My | **Vinh** |
| **Cổng 3:** Trước khi mở `Should/Could-Have` | Vòng lặp **Must-Have** (`1.2.1 → 1.5.1`) chạy thông suốt, không OOM và có kết quả đối chứng dương rõ rệt trước khi làm `TIR` (`1.3.3`), `Process Reward` (`1.4.3`) hoặc `Demo Web` (`1.5.4`). | Toàn nhóm | **Vinh** |

### 4.2. Nguyên tắc phòng ngừa phình phạm vi (Scope Creep Prevention)
1. **Bảo vệ ranh giới `In-Scope` / `Out-of-Scope`:**
   - Giữ chặt phạm vi **5 chuyên đề Giải tích tiếng Việt** và mô hình kích thước **`1.5B – 7B`** trong ngân sách **`1–2 GPU` (`24GB–48GB VRAM/GPU`)**.
   - Các đề xuất thuộc `Won't-Have` (`REQ-15` Math OCR, `REQ-16` phân môn toán khác/đa ngôn ngữ, `REQ-17` Mobile Native/LMS, hoặc pre-training/`> 7B`) bị từ chối mặc định khỏi `v1.0` theo Bước 2 của tệp `05`.
2. **Kiểm soát cấu hình qua Git (`nhom02-66httt2`):**
   - Mỗi thành viên chỉ tạo và chỉnh sửa tệp thuộc gói WBS mà mình giữ vai trò `R` hoặc `A/R`.
   - Không merge hoặc chấp nhận code/tài liệu nằm ngoài 18 gói WBS đã duyệt nếu chưa có phiếu Change Request (`CR-XXX`) hợp lệ.
3. **Rà soát chênh lệch phạm vi định kỳ hàng tuần:**
   - Trong buổi họp tuần, **Vinh** đối chiếu tiến độ thực tế với `Scope Baseline`. Nếu phát hiện nguy cơ trễ mốc (ví dụ: không đủ thời gian làm `1.3.3` TIR hoặc `1.4.3` Process Reward), nhóm kích hoạt đánh giá tác động và lập phiếu `CR` cắt giảm/hoãn hạng mục `Could-Have` hoặc `Should-Have` kịp thời để bảo vệ nhóm `Must-Have`.

### 4.3. Liên kết sang Quy trình Kiểm soát Thay đổi Phạm vi (Change Control)
Mọi yêu cầu thêm, sửa, tách hoặc cắt giảm gói công việc WBS, thay đổi tiêu chí nghiệm thu hoặc điều chỉnh vai trò `R/A` trong ma trận ở Mục 2 **không được phép tự ý sửa trực tiếp**, mà phải đi qua **Quy trình 6 bước (`CR-XXX`)** và **3 cấp thẩm quyền CCB** quy định tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md):
- **Mức 1 (Nhỏ):** Tinh chỉnh kỹ thuật nội bộ trong cùng 1 gói WBS → `Vinh` và người giữ `R` của gói đó duyệt.
- **Mức 2 (Trung bình):** Bật/tắt gói `Should/Could-Have`, đổi phân công RACI hoặc tách gói WBS → Hội đồng 5 thành viên rà soát, `Vinh` ký duyệt trên phiếu `CR`.
- **Mức 3 (Lớn):** Đổi tiêu chí `Must-Have`, vượt trần VRAM hoặc chạm `Out-of-Scope` → Lập báo cáo tác động trình **Giảng viên hướng dẫn (TS. Đỗ Oanh Cường)** phê duyệt.
- Sau khi `CR` được duyệt, thực hiện **cập nhật đồng bộ 3 tệp** (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`) và ghi vào Sổ theo dõi thay đổi tại tệp `05`.
