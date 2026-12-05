# 02. Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`Vinh, My, Luân, Lập, Hoàng`)
- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu*
- **Phiên bản mục tiêu:** `v1.0` (Hệ thống nghiên cứu & thực nghiệm cốt lõi)
- **Người phụ trách tài liệu:** Nguyễn Hữu Luân
- **Tài liệu liên kết:**
  - [`01_tong_quan_va_muc_tieu.md`](./01_tong_quan_va_muc_tieu.md)
  - [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md)
  - [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md)
  - [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md)
  - [`tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md)

---

## 1. Mục Đích Tài Liệu & Tổng Quan Đường Cơ Sở Phạm Vi

Tài liệu **Tuyên bố phạm vi dự án (`02_tuyen_bo_pham_vi.md`)** xác lập ranh giới chính thức cho phiên bản `v1.0` của đề tài NCKH. Cùng với [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md) và [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md), tài liệu này tạo thành **Đường cơ sở phạm vi (Scope Baseline)** nhằm:

1. Liệt kê đầy đủ **Danh mục sản phẩm bàn giao (Deliverables)** ánh xạ trực tiếp với các mã WBS (`1.1.1` → `1.6.2`) và mã yêu cầu (`REQ-01` → `REQ-14`).
2. Định nghĩa rõ **Tiêu chí nghiệm thu (Acceptance Criteria)** đo lường được cho từng nhóm sản phẩm và các cổng kiểm soát kỹ thuật (Stage Gates).
3. Phân định dứt khoát ranh giới **Trong phạm vi (In-Scope)** và **Ngoài phạm vi (Out-of-Scope)** theo phân loại **MoSCoW** để phòng ngừa phình phạm vi (*Scope Creep*).
4. Ghi nhận các **Giả định (Assumptions)** và **Ràng buộc (Constraints)** làm cơ sở lập kế hoạch tiến độ, nhân lực và kiểm soát thay đổi tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md).

---

## 2. Danh Mục Sản Phẩm Bàn Giao (Deliverables)

Toàn bộ sản phẩm bàn giao của dự án `v1.0` được tổ chức theo **06 giai đoạn / hạng mục lớn** khớp với cây WBS 3 cấp (`1.1` đến `1.6`).

| Mã SP | Nhóm / Giai đoạn WBS | Sản phẩm bàn giao (Deliverable) | Mã WBS & REQ liên quan | Mức MoSCoW | Mô tả đầu ra & Định dạng bàn giao |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **DEL-01** | `1.1` Quản lý dự án & Môi trường | Hồ sơ phân tích phạm vi, tổng quan & tuyên bố phạm vi | `1.1.1` | Bắt buộc (QLDA) | Các tệp `phan_tich_pham_vi_moscow.md`, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md` đồng bộ nội dung đề tài. |
| **DEL-02** | `1.1` Quản lý dự án & Môi trường | Hồ sơ WBS, Ma trận RACI, Quy trình kiểm soát thay đổi & Danh sách nhóm | `1.1.2` | Bắt buộc (QLDA) | Các tệp `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, `05_kiem_soat_thay_doi_pham_vi.md`, `danhsachnhom.md` hoàn chỉnh trên nhánh nhóm. |
| **DEL-03** | `1.1` Quản lý dự án & Môi trường | Kho lưu trữ Git nhóm & Môi trường thực nghiệm GPU | `1.1.3` | Bắt buộc (QLDA) | Nhánh `nhom02-66httt2` đúng cấu trúc chuẩn; tệp cài đặt môi trường (`requirements.txt`/Docker/script kiểm tra GPU, PyTorch, SymPy, `TRL`/`veRL`/`Unsloth`). |
| **DEL-04** | `1.2` Dữ liệu & Cold-start SFT | Bộ dữ liệu Giải tích tiếng Việt thô chuẩn hóa LaTeX | `1.2.1` (`REQ-01`) | **Must** | Tập dữ liệu JSON/JSONL bao phủ 5 chuyên đề Giải tích, công thức chuẩn LaTeX, đáp án gốc trong `\boxed{...}` kèm tài liệu thống kê phân bố chuyên đề. |
| **DEL-05** | `1.2` Dữ liệu & Cold-start SFT | Bộ dữ liệu đã làm sạch & phân chia `Train / Val / Test` | `1.2.2` (`REQ-02`) | **Must** | Các tập tách biệt `train_sft`, `train_rl`, `val`, `test` (JSON/JSONL) đã khử trùng lặp, kèm báo cáo thống kê số lượng và kiểm tra chống rò rỉ dữ liệu (data leakage). |
| **DEL-06** | `1.2` Dữ liệu & Cold-start SFT | Tập CoT mẫu tiếng Việt & Checkpoint mô hình Cold-start SFT | `1.2.3` (`REQ-03`) | **Must** | Tập chuỗi suy luận mẫu định dạng `<think>...</think>` + `\boxed{...}`; script huấn luyện SFT (LoRA/QLoRA trên `1.5B–7B`), checkpoint Cold-start SFT và báo cáo kiểm tra ngôn ngữ & format. |
| **DEL-07** | `1.3` Module SymPy | Bộ trích xuất biểu thức `LaTeX → SymPy Parser` | `1.3.1` (`REQ-04`) | **Must** | Module Python `latex_parser` trích xuất `\boxed{...}`, làm sạch LaTeX và ánh xạ từ khóa kết luận tiếng Việt (`vô cùng`, `không tồn tại`, `hội tụ`, `phân kỳ`...) kèm bảng quy tắc chuẩn hóa. |
| **DEL-08** | `1.3` Module SymPy | Bộ kiểm chứng `Symbolic Verifier` & Bộ Unit Test | `1.3.2` (`REQ-05`) | **Must** | Module Python `symbolic_verifier` (hỗ trợ kiểm chứng sai khác hằng số `C`, lượng giác/phân thức, $\pm\infty$/DNE, khoảng hội tụ chuỗi, thế nghiệm PTVP; có Timeout và numerical fallback) + bộ `pytest` Unit Test. |
| **DEL-09** | `1.3` Module SymPy | Cơ chế tự gọi SymPy trong sandbox (`Tool-Integrated Reasoning — TIR`) | `1.3.3` (`REQ-06`) | **Should** | Module Python `tir_sandbox` cô lập có giới hạn thời gian, prompt/trajectory mẫu TIR và báo cáo thử nghiệm khả năng gọi công cụ khi suy luận. |
| **DEL-10** | `1.4` Phần thưởng & Huấn luyện RL | Bộ hàm phần thưởng (`Reward Function`) | `1.4.1` (`REQ-07`) | **Must** | Module Python `reward_functions` kết hợp **Format Reward** và **Symbolic Accuracy Reward**, kèm báo cáo kiểm thử phân bố điểm thưởng trên dữ liệu mẫu. |
| **DEL-11** | `1.4` Phần thưởng & Huấn luyện RL | Pipeline huấn luyện GRPO + LoRA/QLoRA & Checkpoint `SFT + RL` | `1.4.2` (`REQ-08`) | **Must** | Tệp cấu hình, script huấn luyện **GRPO** chạy hoàn chỉnh từ checkpoint Cold-start SFT và checkpoint mô hình `SFT + RL (GRPO + SymPy)`. |
| **DEL-12** | `1.4` Phần thưởng & Huấn luyện RL | Thử nghiệm mở rộng `Process Reward / Reward Shaping` | `1.4.3` (`REQ-09`) | **Could** | Cấu hình/script thử nghiệm chấm điểm bước trung gian và báo cáo đối chứng hiệu quả với Outcome-only Reward (nếu đủ thời gian). |
| **DEL-13** | `1.5` Đánh giá & Demo | Pipeline đánh giá tự động & Bảng đối chứng 3 mốc | `1.5.1` (`REQ-10`) | **Must** | Script đánh giá tự động trên tập `Test` và bảng số liệu đối chứng 3 mốc (**Baseline → Cold-start SFT → SFT + RL**) theo `Pass@1`, `Format Compliance Rate`, `SymPy Parse Rate`. |
| **DEL-14** | `1.5` Đánh giá & Demo | Báo cáo `Ablation Study` & `Error Analysis` định tính | `1.5.2` (`REQ-11`) | **Should** | Báo cáo thực nghiệm cô lập thành phần (*RL + Exact String Match*, *RL + TIR* nếu có) và phân tích lỗi định tính kèm ví dụ minh họa chuỗi suy luận. |
| **DEL-15** | `1.5` Đánh giá & Demo | Nhật ký huấn luyện & Bảng số liệu theo chuyên đề | `1.5.3` (`REQ-12`) | **Should** | Tập biểu đồ (reward curve, biến thiên độ dài chuỗi suy luận) và bảng số liệu CSV/Markdown phân tách theo 5 chuyên đề Giải tích. |
| **DEL-16** | `1.5` Đánh giá & Demo | Ứng dụng Demo Web & Cấu hình tối ưu suy luận | `1.5.4` (`REQ-13`, `REQ-14`) | **Should** / **Could** | Mã nguồn ứng dụng Demo (`Gradio` hoặc `Streamlit`) hiển thị quá trình `<think>` chuẩn LaTeX/KaTeX + kết quả SymPy; cấu hình `Quantization`/`vLLM` (nếu triển khai `REQ-14`). |
| **DEL-17** | `1.6` Báo cáo & Nghiệm thu | Báo cáo tổng kết NCKH & Bộ hồ sơ QLDACNTT | `1.6.1` | Bắt buộc (QLDA) | Báo cáo NCKH hoàn chỉnh (`.pdf`/`.docx`) tổng hợp cơ sở lý thuyết, kiến trúc, thực nghiệm, kết quả đối chứng và toàn bộ hồ sơ quản lý dự án trên Git. |
| **DEL-18** | `1.6` Báo cáo & Nghiệm thu | Slide bảo vệ, Kịch bản Demo & Biên bản nghiệm thu nội bộ | `1.6.2` | Bắt buộc (QLDA) | Slide thuyết trình, bộ đề toán mẫu và kịch bản Demo (kèm phương án dự phòng), biên bản nghiệm thu nội bộ và Pull Request nộp bài. |

---

## 3. Tiêu Chí Nghiệm Thu (Acceptance Criteria)

Mỗi nhóm sản phẩm bàn giao chỉ được xem là **Đạt nghiệm thu** khi thỏa mãn đồng thời các tiêu chí định lượng và định tính dưới đây:

### 3.1. Bảng tiêu chí nghiệm thu theo nhóm công việc

| Nhóm WBS / DEL | Tiêu chí nghiệm thu (Acceptance Criteria) | Phương pháp kiểm chứng |
| :--- | :--- | :--- |
| **1.1 Quản lý dự án & Hạ tầng**<br>(`DEL-01` → `DEL-03`) | 1. Đủ bộ tài liệu `danhsachnhom.md` và `01` → `05` nằm đúng vị trí trong thư mục `nhom02-66httt2/`, thông tin nhất quán giữa mục tiêu, phạm vi, WBS (18 gói cấp 3) và RACI.<br>2. Môi trường GPU thực nghiệm nhận diện thành công GPU (`24GB–48GB VRAM`), cài đặt và import không lỗi `PyTorch`, `SymPy` và thư viện huấn luyện (`TRL`/`veRL`/`Unsloth`). | Rà soát chéo tài liệu theo checklist nhóm; chạy script kiểm tra cấu hình Python/CUDA/GPU. |
| **1.2 Dữ liệu & Cold-start SFT**<br>(`DEL-04` → `DEL-06`) | 1. **100%** bản ghi dữ liệu ở định dạng JSON/JSONL hợp lệ, đề bài bằng tiếng Việt chuẩn LaTeX, bao phủ đủ **5 chuyên đề Giải tích** và có đáp án chuẩn trong `\boxed{...}`.<br>2. Tỷ lệ trùng lặp chéo (data leakage) giữa tập `Test` với `Train (SFT/RL)` và `Validation` bằng **0%** (kiểm tra cả trùng khớp chính xác và chuẩn hóa biểu thức).<br>3. Mô hình sau **Cold-start SFT (`REQ-03`)** sinh được chuỗi lập luận tiếng Việt theo đúng thẻ `<think>...</think>` + `\boxed{...}` ổn định trên tập `Validation` để làm đầu vào cho GRPO và làm mốc đối chứng SFT. | Chạy script kiểm tra schema JSON, thống kê phân bố chuyên đề, script deduplication và đánh giá tỷ lệ tuân thủ format/ngôn ngữ trên tập `Validation`. |
| **1.3 Module Tính toán ký hiệu (`SymPy`)**<br>(`DEL-07` → `DEL-09`) | 1. `latex_parser` (`REQ-04`) trích xuất chính xác biểu thức trong `\boxed{...}` và ánh xạ đúng các từ khóa kết luận tiếng Việt đặc thù (`vô cùng`, `không tồn tại`, `hội tụ`, `phân kỳ`) sang đối tượng SymPy.<br>2. Bộ `pytest` Unit Test của `symbolic_verifier` (`REQ-05`) đạt **100% pass** trên tập ca kiểm thử chuẩn bao gồm các trường hợp: sai khác hằng số `C`, biến đổi lượng giác/phân thức, $\pm\infty$/DNE, khoảng hội tụ chuỗi, thế nghiệm kiểm tra PTVP, xử lý **Timeout** chống treo và **numerical fallback**.<br>3. *(Nếu triển khai `REQ-06`)*: Sandbox TIR thực thi mã SymPy cô lập an toàn, tự ngắt khi vượt timeout mà không làm sập tiến trình gọi. | Chạy `pytest` tự động với báo cáo log đạt 100% pass; kiểm thử stress test timeout trên biểu thức phức tạp/vô hạn. |
| **1.4 Phần thưởng & Huấn luyện RL**<br>(`DEL-10` → `DEL-12`) | 1. `reward_functions` (`REQ-07`) tính điểm chính xác và nhất quán theo cả **Format Reward** (đúng `<think>...</think>`, `\boxed{...}`, tiếng Việt) và **Symbolic Accuracy Reward** (tín hiệu từ SymPy Verifier).<br>2. Pipeline **GRPO** (`REQ-08`) với LoRA/QLoRA + gradient checkpointing chạy hoàn tất vòng huấn luyện trong giới hạn phần cứng `1–2 GPU` (`24GB–48GB VRAM/GPU`), không xảy ra lỗi OOM (Out-of-Memory) hoặc treo tiến trình do SymPy.<br>3. Lưu được checkpoint mô hình `SFT + RL (GRPO + SymPy)` hợp lệ kèm log đường cong phần thưởng. | Kiểm thử đơn vị hàm thưởng trên mẫu đầu ra đúng/sai/lỗi format; kiểm tra log huấn luyện và tải lại checkpoint để suy luận thử. |
| **1.5 Đánh giá, Phân tích & Demo**<br>(`DEL-13` → `DEL-16`) | 1. Pipeline đánh giá tự động (`REQ-10`) chạy hoàn chỉnh trên cùng một tập `Test` cố định cho cả **3 mốc đối chứng** (**Baseline → Cold-start SFT → SFT + RL**) và xuất đầy đủ 3 chỉ số: `Pass@1`, `Format Compliance Rate`, `SymPy Parse Rate`.<br>2. *(Hạng mục `Should-Have` `REQ-11`, `REQ-12`, `REQ-13`)*: Hoàn thành báo cáo Ablation Study & Error Analysis kèm ví dụ định tính; xuất được biểu đồ reward curve/độ dài suy luận và bảng số liệu theo 5 chuyên đề; giao diện Demo Web (`Gradio`/`Streamlit`) khởi chạy được theo hướng dẫn, hiển thị lời giải tiếng Việt chuẩn LaTeX/KaTeX và kết quả kiểm chứng SymPy. | Chạy tái lập script đánh giá trên tập `Test`; kiểm tra file CSV/biểu đồ xuất ra; chạy thử nghiệm Demo Web trực tiếp trên bộ đề toán mẫu. |
| **1.6 Báo cáo & Nghiệm thu**<br>(`DEL-17` → `DEL-18`) | 1. Mọi số liệu, biểu đồ và ví dụ minh họa trong báo cáo NCKH và slide bảo vệ phải khớp **100%** với log và bảng kết quả thực nghiệm đã lưu trên kho Git.<br>2. Tuân thủ đầy đủ quy chuẩn nộp bài học phần QLDACNTT: toàn bộ tệp nằm trong `nhom02-66httt2/`, làm việc trên nhánh `nhom02-66httt2`, không commit file rác/checkpoint nặng vi phạm `.gitignore`, sẵn sàng mở Pull Request nộp giảng viên. | Đối chiếu chéo số liệu báo cáo với log thực nghiệm; kiểm tra `git status` và checklist mục 8 trong `README.md` gốc. |

### 3.2. Các cổng kiểm soát nghiệm thu bắt buộc (Stage Gates)

1. **Cổng 1 — Trước khi chạy Cold-start SFT (`1.2.3`):** Phải nghiệm thu xong bộ dữ liệu chuẩn hóa (`1.2.1`) và báo cáo chống rò rỉ dữ liệu sau khi chia tập `Train / Val / Test` (`1.2.2`).
2. **Cổng 2 — Trước khi chạy huấn luyện RL GRPO (`1.4.2`):** Bắt buộc nghiệm thu đạt **100% pass bộ Unit Test** của `latex_parser` + `symbolic_verifier` (`1.3.1`, `1.3.2`) và có checkpoint **Cold-start SFT (`1.2.3`)** ổn định định dạng tiếng Việt.
3. **Cổng 3 — Trước khi mở rộng sang `Should-Have` / `Could-Have`:** Chỉ mở triển khai `REQ-06` (TIR), `REQ-09` (Process Reward), `REQ-13`/`REQ-14` (Demo Web & tối ưu suy luận) sau khi vòng lặp **Must-Have** (`1.2.1 → 1.2.2 → 1.2.3 → 1.3.1 → 1.3.2 → 1.4.1 → 1.4.2 → 1.5.1`) chạy thông suốt và cho kết quả đối chứng dương.

---

## 4. Phạm Vi Trong (In-Scope) Và Phạm Vi Ngoài (Out-of-Scope)

### 4.1. Trong phạm vi phiên bản `v1.0` (In-Scope)

| Khía cạnh | Chi tiết phạm vi được bao gồm trong `v1.0` | Tham chiếu |
| :--- | :--- | :--- |
| **Ngôn ngữ mục tiêu** | Duy nhất **tiếng Việt** cho đề bài, chuỗi lập luận từng bước trong `<think>...</think>` và kết luận cuối trong `\boxed{...}` (kết hợp ký hiệu toán chuẩn LaTeX). | Mục 1.2 tài liệu MoSCoW |
| **Chuyên đề toán học** | Chuyên sâu vào **Toán Giải tích (Calculus)** với 5 chủ đề cốt lõi:<br>1. Giới hạn & Tính liên tục (*Limits*)<br>2. Đạo hàm & Vi phân (*Derivatives*)<br>3. Tích phân bất định, xác định & suy rộng cơ bản (*Integrals*)<br>4. Chuỗi số & Chuỗi lũy thừa (*Series*)<br>5. Phương trình vi phân cấp 1 & cấp 2 tuyến tính hệ số hằng (*ODEs*) | `REQ-01` |
| **Mô hình nền (Base Model)** | Sử dụng LLM mã nguồn mở hỗ trợ tốt tiếng Việt và toán học ở kích thước vừa/nhỏ **`1.5B – 7B` tham số** (ưu tiên dòng `Qwen2.5` / `Qwen3` Instruct). | Mục 1.2 tài liệu MoSCoW |
| **Phương pháp huấn luyện** | **Cold-start SFT** (cố định ngôn ngữ & format) kết hợp **Học tăng cường (RL)** dùng thuật toán **GRPO** (`TRL`/`veRL`/`Unsloth`) với kỹ thuật tiết kiệm bộ nhớ **LoRA/QLoRA** và gradient checkpointing (PPO chỉ là phương án dự phòng nếu đủ tài nguyên). | `REQ-03`, `REQ-08` |
| **Tính toán ký hiệu (SymPy)** | Xây dựng `LaTeX → SymPy Parser` + `Symbolic Verifier` (có Timeout và numerical fallback) + bộ Unit Test làm bộ chấm thưởng xác thực cho RL; mở rộng có điều kiện sang `TIR` (tự gọi SymPy trong sandbox). | `REQ-04`, `REQ-05`, `REQ-06` |
| **Đánh giá & Trình diễn** | Đánh giá định lượng tự động (`Pass@1`, `Format Compliance Rate`, `SymPy Parse Rate`) đối chứng **Baseline → SFT → SFT + RL**; mở rộng có điều kiện sang `Ablation Study`, `Error Analysis`, thống kê chuyên đề và `Demo Web` (`Gradio`/`Streamlit`). | `REQ-10` → `REQ-14` |

> **Phân tầng ưu tiên MoSCoW trong phạm vi `v1.0`:**
> - **Must-Have (Bắt buộc 100%):** `REQ-01`, `REQ-02`, `REQ-03`, `REQ-04`, `REQ-05`, `REQ-07`, `REQ-08`, `REQ-10`.
> - **Should-Have (Nên có sau khi hoàn thành Must-Have):** `REQ-06`, `REQ-11`, `REQ-12`, `REQ-13`.
> - **Could-Have (Làm thêm nếu còn dư thời gian & GPU):** `REQ-09`, `REQ-14`.

### 4.2. Ngoài phạm vi phiên bản `v1.0` (Out-of-Scope — `Won't-Have`)

Các hạng mục dưới đây **bị loại khỏi cây WBS và không thực hiện trong `v1.0`**, chuyển sang định hướng mở rộng `v2.0`:

| Mã REQ | Hạng mục ngoài phạm vi | Mô tả loại trừ cụ thể | Lý do loại trừ & Cơ chế xử lý nếu phát sinh |
| :---: | :--- | :--- | :--- |
| **REQ-15** | **Đầu vào đa phương thức (Math OCR)** | Không xây dựng chức năng nhận diện ảnh chụp đề bài, file PDF quét hoặc chữ viết tay toán học; hệ thống `v1.0` chỉ nhận đầu vào dạng **văn bản kết hợp công thức LaTeX**. | Tốn thêm chi phí dữ liệu/mô hình Vision-Language, làm phân tán khỏi mục tiêu cốt lõi về lập luận RL + SymPy. Tự động từ chối theo Bước 2 quy trình CR ở tệp `05` nếu không có phê duyệt Mức 3 của GVHD. |
| **REQ-16** | **Phân môn toán khác & Đa ngôn ngữ** | Không mở rộng sang Đại số tuyến tính, Hình học không gian, Xác suất thống kê, Tôpô, chứng minh định lý sau đại học; không đánh giá/huấn luyện cho bài toán tiếng Anh thuần hoặc đa ngôn ngữ. | Giữ độ sâu chuyên môn cho 5 chuyên đề Giải tích tiếng Việt để đảm bảo `Symbolic Verifier` đạt độ tin cậy cao trong thời gian đồ án. Chuyển backlog `v2.0`. |
| **—** | **Huấn luyện quy mô lớn (`Pre-training` / `> 7B`)** | Không tự huấn luyện mô hình ngôn ngữ từ đầu (*Pre-training*) và không fine-tune/RL các mô hình `> 7B` tham số. | Vượt quá giới hạn phần cứng thực nghiệm `1–2 GPU` (`24GB–48GB VRAM/GPU`). |
| **REQ-17** | **Đóng gói sản phẩm thương mại** | Không phát triển ứng dụng Mobile Native (`iOS`/`Android`), hệ thống đăng nhập/phân quyền người dùng đa vai trò, thanh toán hay tích hợp hệ thống quản lý học tập (**LMS**) trường học. | Dự án tập trung vào NCKH và prototype Demo phục vụ đánh giá/bảo vệ (`REQ-13`), không phải sản phẩm thương mại hóa. Chuyển backlog `v2.0`. |

---

## 5. Giả Định (Assumptions) Và Ràng Buộc (Constraints)

### 5.1. Các giả định của dự án (Assumptions)

1. **Giả định về hạ tầng phần cứng:** Nhóm được đảm bảo quyền truy cập ổn định vào tài nguyên GPU (`1–2 GPU`, `24GB–48GB VRAM/GPU`) cùng dung lượng lưu trữ đủ cho bộ dữ liệu, log thực nghiệm và các checkpoint trung gian (Baseline, Cold-start SFT, SFT + RL).
2. **Giả định về hệ sinh thái mã nguồn mở:** Các mô hình nền (`Qwen2.5`/`Qwen3` Instruct cỡ `1.5B–7B`) và các thư viện hỗ trợ (`PyTorch`, `SymPy`, `TRL`/`veRL`/`Unsloth`, `Gradio`/`Streamlit`) tương thích tốt trên môi trường thực nghiệm và không có thay đổi phá vỡ giao diện lập trình (breaking changes) trong quá trình làm đồ án.
3. **Giả định về chất lượng dữ liệu nguồn:** Nguồn bài toán Giải tích tiếng Việt thu thập/biên soạn/dịch có kiểm duyệt đủ số lượng, độ phủ đồng đều cho 5 chuyên đề và có đáp án chuẩn xác để kiểm chứng.
4. **Giả định về hiệu quả khởi tạo Cold-start SFT:** Sau giai đoạn Cold-start SFT (`REQ-03`), mô hình nền giữ được tiếng Việt mạch lạc và tuân thủ cấu trúc `<think>...</think>` + `\boxed{...}` ở mức đủ cao để thuật toán GRPO khai thác hiệu quả tín hiệu phần thưởng từ SymPy.
5. **Giả định về vận hành nhóm:** Các thành viên tuân thủ đúng phân công trong `04_raci_va_kiem_soat_pham_vi.md`, đồng bộ mã nguồn/tài liệu thường xuyên trên nhánh `nhom02-66httt2` và báo cáo sớm các vướng mắc kỹ thuật theo quy trình kiểm soát thay đổi ở `05_kiem_soat_thay_doi_pham_vi.md`.

### 5.2. Các ràng buộc bắt buộc (Constraints)

1. **Ràng buộc phần cứng & ngân sách VRAM (Cứng):**
   - Toàn bộ quá trình SFT, huấn luyện RL (GRPO) và suy luận đánh giá phải vận hành vừa trong **`1–2 GPU` mức `24GB–48GB VRAM/GPU`**.
   - Bắt buộc áp dụng **LoRA/QLoRA**, **gradient checkpointing** và ưu tiên thuật toán **GRPO** (không cần Critic model như PPO) để tiết kiệm bộ nhớ GPU.
2. **Ràng buộc chuẩn hóa đầu vào/đầu ra:**
   - Đầu vào bài toán là văn bản tiếng Việt kèm công thức chuẩn LaTeX.
   - Đầu ra của mô hình bắt buộc tuân theo cấu trúc cố định (`<think>...</think>` chứa chuỗi lập luận tiếng Việt và `\boxed{...}` chứa kết quả cuối) để `LaTeX → SymPy Parser` bóc tách tự động được.
3. **Ràng buộc an toàn thực thi SymPy:**
   - Mọi thao tác rút gọn, giải phương trình hoặc so sánh tương đương biểu thức SymPy trong vòng lặp RL (`REQ-05`, `REQ-07`) và mọi đoạn mã do LLM tự sinh trong chế độ TIR (`REQ-06`) **bắt buộc chạy trong sandbox cô lập có giới hạn thời gian (`timeout`)** kèm cơ chế kiểm tra giá trị số dự phòng (*numerical fallback*) để tránh treo hoặc sập tiến trình huấn luyện.
4. **Ràng buộc phụ thuộc kỹ thuật & thứ tự ưu tiên MoSCoW:**
   - Không chạy huấn luyện RL GRPO (`REQ-08`) nếu chưa hoàn tất Cold-start SFT (`REQ-03`) và chưa đạt 100% pass ở bộ Unit Test của Parser & Symbolic Verifier (`REQ-04`, `REQ-05`).
   - Không mở rộng sang các gói `Should-Have` / `Could-Have` khi vòng lặp `Must-Have` chưa hoàn thiện.
5. **Ràng buộc quy chuẩn học phần & quản lý cấu hình Git:**
   - Toàn bộ hồ sơ quản lý và mã nguồn của nhóm phải đặt gọn trong thư mục `nhom02-66httt2/` và commit trên nhánh riêng `nhom02-66httt2`, tuyệt đối không push trực tiếp vào `main`, không sửa tệp ngoài phạm vi nhóm và không đẩy dữ liệu nặng/tệp tạm vi phạm `.gitignore` (theo [`README.md`](../../../../README.md)).

---

## 6. Cơ Sở Tham Chiếu & Kiểm Soát Thay Đổi

Mọi đề xuất điều chỉnh danh mục Deliverables, tiêu chí nghiệm thu, ranh giới In-Scope/Out-of-Scope hoặc giả định/ràng buộc trong tài liệu này phải được lập **Phiếu yêu cầu thay đổi (`CR-XXX`)**, đánh giá tác động và cập nhật đồng bộ với `03_wbs_phan_ra_cong_viec.md` và `04_raci_va_kiem_soat_pham_vi.md` theo đúng quy trình tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md).
