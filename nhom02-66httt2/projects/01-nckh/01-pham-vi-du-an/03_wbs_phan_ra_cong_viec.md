# 03. Phân Rã Cấu Trúc Công Việc (WBS — Work Breakdown Structure)

- **Tên đề tài NCKH:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu (`v1.0`)
- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`Vinh, Hoàng, Luân, My, Lập`)
- **Người phụ trách tài liệu:** Hà Thị My *(MSV: `2451160812` — Lớp `66HTTT2`)*
- **Tài liệu liên kết:**
  - [`01_tong_quan_va_muc_tieu.md`](./01_tong_quan_va_muc_tieu.md)
  - [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md)
  - [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md)
  - [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md)
  - [`tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md)

---

## 1. Mục tiêu & Quy ước cấu trúc WBS 3 cấp

Tài liệu này phân rã toàn bộ phạm vi phiên bản `v1.0` đã chốt tại [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md) thành **18 gói công việc (Work Packages)** để làm cơ sở lập lịch trình, gán trách nhiệm **RACI** tại [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md) và kiểm soát thay đổi tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md).

### Nguyên tắc xây dựng
1. **Cấu trúc 3 cấp chuẩn:**
   - **Cấp 1 (`1`):** Toàn bộ dự án NCKH `v1.0` & hồ sơ học phần QLDACNTT.
   - **Cấp 2 (`1.1` → `1.6`):** **06 giai đoạn / hạng mục lớn** (Quản lý & Hạ tầng; Dữ liệu & SFT; Module SymPy; Phần thưởng & RL; Đánh giá & Demo; Báo cáo & Nghiệm thu).
   - **Cấp 3 (`1.1.1` → `1.6.2`):** **18 gói công việc (Work Packages)** ánh xạ 1-1 với **18 sản phẩm bàn giao (`DEL-01` → `DEL-18`)**.
2. **Quy tắc 100% (100% Rule):** Bao phủ toàn bộ hạng mục `In-Scope` (`REQ-01` → `REQ-14`) và nghĩa vụ quản lý dự án; **loại trừ hoàn toàn** các hạng mục `Out-of-Scope / Won't-Have` (`REQ-15` Math OCR, `REQ-16` phân môn toán khác/đa ngôn ngữ, `REQ-17` Mobile Native/LMS, Pre-training/`> 7B` tham số).
3. **Phân tầng ưu tiên MoSCoW:** Phân biệt rõ gói **Bắt buộc (`Must-Have` / QLDA)** phải hoàn thành 100% với các gói **Mở rộng có điều kiện (`Should-Have`, `Could-Have`)** chỉ kích hoạt sau khi vượt qua các Cổng kiểm soát (Stage Gates).

---

## 2. Sơ đồ cây WBS 3 cấp

### 2.1. Sơ đồ trực quan (Mermaid)

```mermaid
flowchart TD
    P["1. Dự án NCKH: LLM Giải tích tiếng Việt với RL & SymPy (v1.0)"]

    P --> G1["1.1 Quản lý dự án & Môi trường"]
    P --> G2["1.2 Dữ liệu & Cold-start SFT"]
    P --> G3["1.3 Module SymPy"]
    P --> G4["1.4 Phần thưởng & Huấn luyện RL"]
    P --> G5["1.5 Đánh giá & Demo"]
    P --> G6["1.6 Báo cáo & Nghiệm thu"]

    G1 --> W111["1.1.1 Phân tích & Tuyên bố phạm vi (DEL-01)"]
    G1 --> W112["1.1.2 WBS, RACI, Kiểm soát CR & DS nhóm (DEL-02)"]
    G1 --> W113["1.1.3 Git nhóm & Môi trường GPU (DEL-03)"]

    G2 --> W121["1.2.1 Thu thập & Chuẩn hóa LaTeX (DEL-04 / REQ-01)"]
    G2 --> W122["1.2.2 Làm sạch & Chia Train/Val/Test (DEL-05 / REQ-02)"]
    G2 --> W123["1.2.3 CoT mẫu & Cold-start SFT (DEL-06 / REQ-03)"]

    G3 --> W131["1.3.1 LaTeX -> SymPy Parser (DEL-07 / REQ-04)"]
    G3 --> W132["1.3.2 Symbolic Verifier & Unit Test (DEL-08 / REQ-05)"]
    G3 --> W133["1.3.3 Tích hợp TIR Sandbox (DEL-09 / REQ-06)"]

    G4 --> W141["1.4.1 Bộ hàm phần thưởng Reward (DEL-10 / REQ-07)"]
    G4 --> W142["1.4.2 Pipeline GRPO + LoRA/QLoRA (DEL-11 / REQ-08)"]
    G4 --> W143["1.4.3 Process Reward / Shaping (DEL-12 / REQ-09)"]

    G5 --> W151["1.5.1 Đánh giá tự động & Đối chứng 3 mốc (DEL-13 / REQ-10)"]
    G5 --> W152["1.5.2 Ablation Study & Error Analysis (DEL-14 / REQ-11)"]
    G5 --> W153["1.5.3 Nhật ký & Bảng số liệu 5 chuyên đề (DEL-15 / REQ-12)"]
    G5 --> W154["1.5.4 Demo Web & Tối ưu suy luận (DEL-16 / REQ-13,14)"]

    G6 --> W161["1.6.1 Báo cáo NCKH & Hồ sơ QLDACNTT (DEL-17)"]
    G6 --> W162["1.6.2 Slide bảo vệ, Kịch bản Demo & Nghiệm thu (DEL-18)"]
```

### 2.2. Cấu trúc phân cấp dạng cây (Text Tree)

```text
1. Dự án NCKH: Nâng cao năng lực lập luận toán Giải tích của LLM bằng RL & SymPy (v1.0)
├── 1.1 Quản lý dự án & Môi trường
│   ├── 1.1.1 Phân tích phạm vi, tổng quan mục tiêu & tuyên bố phạm vi (01, 02, moscow) [DEL-01 | Bắt buộc]
│   ├── 1.1.2 Xây dựng WBS, Ma trận RACI, Quy trình kiểm soát thay đổi & Danh sách nhóm (03, 04, 05) [DEL-02 | Bắt buộc]
│   └── 1.1.3 Thiết lập kho Git nhóm (nhom02-66httt2) & Môi trường thực nghiệm GPU [DEL-03 | Bắt buộc]
├── 1.2 Dữ liệu & Cold-start SFT
│   ├── 1.2.1 Thu thập, biên soạn & chuẩn hóa bộ dữ liệu Giải tích tiếng Việt LaTeX [DEL-04 / REQ-01 | Must]
│   ├── 1.2.2 Làm sạch, khử trùng lặp & chia tập Train (SFT/RL) / Val / Test [DEL-05 / REQ-02 | Must]
│   └── 1.2.3 Xây dựng tập CoT mẫu tiếng Việt & Huấn luyện khởi động Cold-start SFT [DEL-06 / REQ-03 | Must]
├── 1.3 Module Tính toán ký hiệu (SymPy)
│   ├── 1.3.1 Xây dựng bộ trích xuất LaTeX -> SymPy Parser & từ khóa tiếng Việt [DEL-07 / REQ-04 | Must]
│   ├── 1.3.2 Xây dựng Symbolic Verifier (Timeout, fallback) & Bộ pytest Unit Test [DEL-08 / REQ-05 | Must]
│   └── 1.3.3 Tích hợp cơ chế tự gọi SymPy trong sandbox (TIR) [DEL-09 / REQ-06 | Should]
├── 1.4 Phần thưởng & Huấn luyện RL
│   ├── 1.4.1 Thiết kế & kiểm thử bộ hàm phần thưởng (Format + Symbolic Accuracy) [DEL-10 / REQ-07 | Must]
│   ├── 1.4.2 Thiết lập & chạy pipeline huấn luyện RL GRPO + LoRA/QLoRA [DEL-11 / REQ-08 | Must]
│   └── 1.4.3 Thử nghiệm mở rộng Process Reward / Reward Shaping [DEL-12 / REQ-09 | Could]
├── 1.5 Đánh giá, Phân tích & Demo
│   ├── 1.5.1 Xây dựng pipeline đánh giá tự động & Đối chứng 3 mốc (Baseline -> SFT -> SFT+RL) [DEL-13 / REQ-10 | Must]
│   ├── 1.5.2 Thực hiện Ablation Study & Error Analysis định tính chuỗi suy luận [DEL-14 / REQ-11 | Should]
│   ├── 1.5.3 Ghi nhận nhật ký huấn luyện (reward curve) & Bảng số liệu 5 chuyên đề [DEL-15 / REQ-12 | Should]
│   └── 1.5.4 Xây dựng Demo Web (Gradio/Streamlit) & Tối ưu Quantization/vLLM [DEL-16 / REQ-13, 14 | Should/Could]
└── 1.6 Báo cáo & Nghiệm thu
    ├── 1.6.1 Tổng hợp Báo cáo NCKH & Bộ hồ sơ quản lý dự án QLDACNTT [DEL-17 | Bắt buộc]
    └── 1.6.2 Chuẩn bị Slide bảo vệ, Kịch bản Demo & Biên bản nghiệm thu nội bộ [DEL-18 | Bắt buộc]
```

---

## 3. Bảng phân rã WBS 3 cấp & Ánh xạ Sản phẩm bàn giao

| Cấp 1 | Cấp 2 (Giai đoạn) | Cấp 3 (Mã WBS) | Tên gói công việc (Work Package) | DEL / REQ | Mức MoSCoW | Cổng kiểm soát |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: |
| `1` | `1.1` Quản lý dự án & Môi trường | **`1.1.1`** | Phân tích phạm vi, tổng quan mục tiêu & tuyên bố phạm vi (`01`, `02`, `moscow`) | `DEL-01` | Bắt buộc | Nền tảng Task 01 |
| `1` | `1.1` Quản lý dự án & Môi trường | **`1.1.2`** | Xây dựng WBS, Ma trận RACI, Quy trình kiểm soát thay đổi & Danh sách nhóm (`03`, `04`, `05`) | `DEL-02` | Bắt buộc | Nền tảng Task 01 |
| `1` | `1.1` Quản lý dự án & Môi trường | **`1.1.3`** | Thiết lập kho Git nhóm (`nhom02-66httt2`) & Môi trường thực nghiệm GPU | `DEL-03` | Bắt buộc | Trước pha dữ liệu/code |
| `1` | `1.2` Dữ liệu & Cold-start SFT | **`1.2.1`** | Thu thập, biên soạn & chuẩn hóa bộ dữ liệu Giải tích tiếng Việt LaTeX | `DEL-04` / `REQ-01` | **Must** | Đầu vào Cổng 1 |
| `1` | `1.2` Dữ liệu & Cold-start SFT | **`1.2.2`** | Làm sạch, khử trùng lặp & chia tập `Train (SFT/RL) / Val / Test` | `DEL-05` / `REQ-02` | **Must** | Đóng **Cổng 1** |
| `1` | `1.2` Dữ liệu & Cold-start SFT | **`1.2.3`** | Xây dựng tập CoT mẫu tiếng Việt & Huấn luyện khởi động `Cold-start SFT` | `DEL-06` / `REQ-03` | **Must** | Đóng **Cổng 2** |
| `1` | `1.3` Module SymPy | **`1.3.1`** | Xây dựng bộ trích xuất `LaTeX → SymPy Parser` & từ khóa tiếng Việt | `DEL-07` / `REQ-04` | **Must** | Đầu vào Cổng 2 |
| `1` | `1.3` Module SymPy | **`1.3.2`** | Xây dựng `Symbolic Verifier` (Timeout, fallback) & Bộ `pytest` Unit Test | `DEL-08` / `REQ-05` | **Must** | Đóng **Cổng 2** |
| `1` | `1.3` Module SymPy | **`1.3.3`** | Tích hợp cơ chế tự gọi SymPy trong sandbox (`TIR`) | `DEL-09` / `REQ-06` | **Should** | Sau **Cổng 3** |
| `1` | `1.4` Phần thưởng & Huấn luyện RL | **`1.4.1`** | Thiết kế & kiểm thử bộ hàm phần thưởng (`Format + Symbolic Accuracy`) | `DEL-10` / `REQ-07` | **Must** | Trước `1.4.2` |
| `1` | `1.4` Phần thưởng & Huấn luyện RL | **`1.4.2`** | Thiết lập & chạy pipeline huấn luyện RL `GRPO + LoRA/QLoRA` | `DEL-11` / `REQ-08` | **Must** | Đầu vào Cổng 3 |
| `1` | `1.4` Phần thưởng & Huấn luyện RL | **`1.4.3`** | Thử nghiệm mở rộng `Process Reward / Reward Shaping` | `DEL-12` / `REQ-09` | **Could** | Sau **Cổng 3** |
| `1` | `1.5` Đánh giá & Demo | **`1.5.1`** | Xây dựng pipeline đánh giá tự động & Đối chứng 3 mốc (`Baseline → SFT → SFT+RL`) | `DEL-13` / `REQ-10` | **Must** | Đóng **Cổng 3** |
| `1` | `1.5` Đánh giá & Demo | **`1.5.2`** | Thực hiện `Ablation Study` & `Error Analysis` định tính chuỗi suy luận | `DEL-14` / `REQ-11` | **Should** | Sau **Cổng 3** |
| `1` | `1.5` Đánh giá & Demo | **`1.5.3`** | Ghi nhận nhật ký huấn luyện (`reward curve`) & Bảng số liệu 5 chuyên đề | `DEL-15` / `REQ-12` | **Should** | Sau **Cổng 3** |
| `1` | `1.5` Đánh giá & Demo | **`1.5.4`** | Xây dựng Demo Web (`Gradio/Streamlit`) & Tối ưu `Quantization/vLLM` | `DEL-16` / `REQ-13, 14` | **Should/Could** | Sau **Cổng 3** |
| `1` | `1.6` Báo cáo & Nghiệm thu | **`1.6.1`** | Tổng hợp Báo cáo NCKH & Bộ hồ sơ quản lý dự án QLDACNTT | `DEL-17` | Bắt buộc | Kết thúc dự án |
| `1` | `1.6` Báo cáo & Nghiệm thu | **`1.6.2`** | Chuẩn bị Slide bảo vệ, Kịch bản Demo & Biên bản nghiệm thu nội bộ | `DEL-18` | Bắt buộc | Nghiệm thu cuối |

---

## 4. Từ điển WBS (WBS Dictionary)

Bảng dưới đây mô tả chi tiết phạm vi công việc, đầu vào/phụ thuộc, đầu ra và tiêu chí hoàn thành cho từng gói trong **18 Work Packages** (`1.1.1` → `1.6.2`):

| Mã WBS | Tên gói công việc | Mô tả phạm vi công việc | Đầu ra bàn giao (Deliverables) | Tiêu chí hoàn thành / Phụ trách (`A` / `R`) |
| :---: | :--- | :--- | :--- | :--- |
| **`1.1.1`** | Phân tích phạm vi, tổng quan mục tiêu & tuyên bố phạm vi | Phân tích bài toán NCKH theo MoSCoW; viết mục tiêu SMART, danh sách Stakeholders; xác lập danh mục Deliverables, Acceptance Criteria, ranh giới `In-Scope / Out-of-Scope`, giả định và ràng buộc cho `v1.0`. | - `phan_tich_pham_vi_moscow.md`<br>- `01_tong_quan_va_muc_tieu.md`<br>- `02_tuyen_bo_pham_vi.md` | Thống nhất mục tiêu và phạm vi `v1.0`; khớp 18 `DEL` và 3 Stage Gates.<br>**`A`:** Vinh · **`R`:** Luân, My |
| **`1.1.2`** | Xây dựng WBS, Ma trận RACI, Quy trình kiểm soát thay đổi & Danh sách nhóm | Phân rã WBS 3 cấp và Từ điển WBS; ánh xạ 5 thành viên vào 18 gói WBS theo ma trận RACI; thiết lập quy trình Change Request 6 bước & 3 cấp CCB; hoàn thiện `danhsachnhom.md`. | - `03_wbs_phan_ra_cong_viec.md`<br>- `04_raci_va_kiem_soat_pham_vi.md`<br>- `05_kiem_soat_thay_doi_pham_vi.md`<br>- `danhsachnhom.md` | Đủ 18 mã WBS khớp 1-1 với RACI; đủ thông tin 5 thành viên.<br>**`A`:** Vinh · **`R`:** Vinh, My, Lập |
| **`1.1.3`** | Thiết lập kho Git nhóm & Môi trường thực nghiệm GPU | Thiết lập nhánh `nhom02-66httt2`, phân quyền Collaborator cho 5 thành viên; cài đặt môi trường Python/CUDA cho `1–2 GPU` (`24GB–48GB VRAM`), `PyTorch`, `SymPy` và framework `TRL`/`veRL`/`Unsloth`. | - Nhánh Git `nhom02-66httt2` chuẩn hóa<br>- `requirements.txt` / cấu hình môi trường & script test GPU | 5 thành viên pull/push được; script kiểm tra nhận GPU, CUDA và import thư viện không lỗi.<br>**`A`:** Vinh · **`R`:** Hoàng |
| **`1.2.1`** | Thu thập, biên soạn & chuẩn hóa bộ dữ liệu Giải tích tiếng Việt LaTeX | Thu thập, biên soạn/dịch có kiểm duyệt bài toán Giải tích tiếng Việt thuộc 5 chuyên đề (Giới hạn, Đạo hàm, Tích phân, Chuỗi số/lũy thừa, PTVP cấp 1–2 hệ số hằng); chuẩn hóa đề bài LaTeX và đáp án trong `\boxed{...}` *(phối hợp chặt chẽ với `1.3.1`)*. | - Bộ dữ liệu JSON/JSONL Giải tích tiếng Việt chuẩn LaTeX (`DEL-04`)<br>- Bảng thống kê phân bố 5 chuyên đề | 100% mẫu hợp lệ JSON/JSONL, đủ 5 chuyên đề, có đáp án chuẩn `\boxed{...}`.<br>**`A`:** Luân · **`R`:** Luân, Hoàng |
| **`1.2.2`** | Làm sạch, khử trùng lặp & chia tập `Train (SFT/RL) / Val / Test` | Kiểm tra chất lượng, loại bỏ mẫu lỗi/trùng lặp (cả trùng chuỗi và trùng biểu thức chuẩn hóa) và chia tách tập `train_sft`, `train_rl`, `val`, `test` theo chuyên đề & độ khó. *Phụ thuộc `1.2.1`.* | - Các tệp `train_sft`, `train_rl`, `val`, `test` (JSON/JSONL)<br>- Báo cáo kiểm tra chống rò rỉ dữ liệu (`DEL-05`) | Đạt **0% data leakage** giữa `Test` với `Train/Val` (**Đóng Cổng 1**).<br>**`A`:** Vinh · **`R`:** Luân |
| **`1.2.3`** | Xây dựng tập CoT mẫu tiếng Việt & Huấn luyện khởi động `Cold-start SFT` | Biên soạn chuỗi suy luận mẫu tiếng Việt theo chuẩn `<think>...</think>` + `\boxed{...}`; chạy huấn luyện Cold-start SFT (LoRA/QLoRA trên model `1.5B–7B`) để cố định ngôn ngữ, định dạng và tạo mốc đối chứng SFT. *Phụ thuộc `1.1.3`, `1.2.2`.* | - Tập dữ liệu CoT mẫu tiếng Việt<br>- Script & cấu hình SFT<br>- Checkpoint `Cold-start SFT` & báo cáo kiểm tra format/ngôn ngữ (`DEL-06`) | Checkpoint SFT sinh chuỗi suy luận tiếng Việt đúng `<think>...</think>` + `\boxed{...}` ổn định trên `Val`.<br>**`A`:** Vinh · **`R`:** My |
| **`1.3.1`** | Xây dựng bộ trích xuất `LaTeX → SymPy Parser` & từ khóa tiếng Việt | Xây dựng module Python `latex_parser` trích xuất biểu thức từ `\boxed{...}`, làm sạch ký hiệu LaTeX và ánh xạ các kết luận tiếng Việt đặc thù (`vô cùng`, `không tồn tại`, `hội tụ`, `phân kỳ`...) sang đối tượng SymPy. | - Module `latex_parser` (`DEL-07`)<br>- Bảng quy tắc chuẩn hóa LaTeX & từ khóa tiếng Việt | Bóc tách chính xác biểu thức trong `\boxed{...}` và từ khóa tiếng Việt trên bộ mẫu chuẩn.<br>**`A/R`:** Lập |
| **`1.3.2`** | Xây dựng `Symbolic Verifier` & Bộ `pytest` Unit Test | Xây dựng module `symbolic_verifier` kiểm chứng tương đương Giải tích (sai khác hằng số `C`, lượng giác/phân thức, $\pm\infty$/DNE, khoảng hội tụ chuỗi, thế nghiệm PTVP), tích hợp **Timeout chống treo**, **numerical fallback** và viết bộ `pytest` Unit Test. *Phụ thuộc `1.3.1`.* | - Module `symbolic_verifier` (`DEL-08`)<br>- Bộ `pytest` Unit Test & báo cáo kết quả chạy test | Bộ `pytest` Unit Test của Parser + Verifier đạt **100% pass**, không treo ở biểu thức khó (**Đóng Cổng 2** cùng `1.2.3`).<br>**`A`:** Vinh · **`R`:** Lập |
| **`1.3.3`** | Tích hợp cơ chế tự gọi SymPy trong sandbox (`TIR`) | *(Should-Have)* Thiết kế cơ chế **Tool-Integrated Reasoning** cho phép LLM tự sinh đoạn mã SymPy trong lúc suy luận và thực thi trong **sandbox cô lập có giới hạn thời gian**. *Chỉ triển khai sau Cổng 3.* | - Module `tir_sandbox` (`DEL-09`)<br>- Prompt/trajectory mẫu TIR & báo cáo thử nghiệm | Sandbox cô lập ngắt đúng khi vượt timeout, không làm sập tiến trình huấn luyện/suy luận.<br>**`A`:** Vinh · **`R`:** Hoàng |
| **`1.4.1`** | Thiết kế & kiểm thử bộ hàm phần thưởng (`Format + Symbolic Accuracy`) | Xây dựng module `reward_functions` kết hợp **Format Reward** (thẻ `<think>...</think>`, `\boxed{...}`, tiếng Việt) và **Symbolic Accuracy Reward** (tín hiệu đúng/sai từ `symbolic_verifier`). *Phụ thuộc `1.2.3`, `1.3.2`.* | - Module `reward_functions` (`DEL-10`)<br>- Báo cáo kiểm thử phân bố điểm thưởng trên đầu ra mẫu | Phân biệt nhất quán mẫu đúng/sai/lỗi format; xử lý an toàn trường hợp timeout hoặc lỗi parse.<br>**`A/R`:** My |
| **`1.4.2`** | Thiết lập & chạy pipeline huấn luyện RL `GRPO + LoRA/QLoRA` | Thiết lập và chạy pipeline huấn luyện RL bằng thuật toán **GRPO** (từ checkpoint Cold-start SFT) với LoRA/QLoRA và gradient checkpointing trên `1–2 GPU` (`24GB–48GB VRAM`), dùng `reward_functions`. *Phụ thuộc Cổng 2 & `1.4.1`.* | - Script & file cấu hình huấn luyện GRPO<br>- Checkpoint mô hình `SFT + RL (GRPO + SymPy)` (`DEL-11`) | Hoàn tất huấn luyện không OOM, không treo bởi SymPy; tải lại checkpoint suy luận được.<br>**`A/R`:** Vinh |
| **`1.4.3`** | Thử nghiệm mở rộng `Process Reward / Reward Shaping` | *(Could-Have)* Thử nghiệm chấm điểm từng bước biến đổi trung gian thay vì chỉ chấm đáp án cuối cùng; đối chiếu với Outcome-only Reward. *Chỉ làm sau Cổng 3 nếu còn thời gian/GPU.* | - Cấu hình/script thử nghiệm Process Reward<br>- Báo cáo so sánh hiệu quả (`DEL-12`) | Có số liệu so sánh rõ ràng giữa Process Reward và Outcome-only Reward trên tập kiểm thử.<br>**`A`:** Vinh · **`R`:** My |
| **`1.5.1`** | Xây dựng pipeline đánh giá tự động & Đối chứng 3 mốc | Viết pipeline đánh giá tự động trên tập `Test` cố định cho **3 mốc**: **Baseline → Cold-start SFT → SFT + RL (SymPy)**; đo `Pass@1`, `Format Compliance Rate`, `SymPy Parse Rate`. *Phụ thuộc `1.2.2`, `1.2.3`, `1.3.2`, `1.4.2`.* | - Script đánh giá tự động<br>- Bảng số liệu đối chứng 3 mốc (`DEL-13`) | Xuất đủ 3 chỉ số cho cả 3 mốc, tái lập được kết quả và chứng minh cải thiện dương (**Đóng Cổng 3**).<br>**`A`:** Vinh · **`R`:** Luân |
| **`1.5.2`** | Thực hiện `Ablation Study` & `Error Analysis` định tính | *(Should-Have)* Chạy đối chứng cô lập thành phần (*RL + Exact String Match*, *RL + TIR* nếu có `1.3.3`) và phân tích lỗi định tính trên mẫu đại diện (lỗi bước trung gian, *"đáp số đúng nhưng lập luận sai"*). *Phụ thuộc `1.5.1`.* | - Báo cáo `Ablation Study` & `Error Analysis` kèm ví dụ chuỗi suy luận (`DEL-14`) | Chỉ ra rõ tác động của SymPy Verifier và phân loại tỷ lệ lỗi lập luận cụ thể.<br>**`A/R`:** Lập |
| **`1.5.3`** | Ghi nhận nhật ký huấn luyện & Bảng số liệu 5 chuyên đề | *(Should-Have)* Lưu và trực quan hóa log huấn luyện (reward curve, độ dài chuỗi suy luận) và tổng hợp bảng kết quả chi tiết theo từng chuyên đề Giải tích phục vụ báo cáo NCKH. *Phụ thuộc `1.4.2`, `1.5.1`.* | - Tập biểu đồ (`reward curve`, độ dài suy luận)<br>- Bảng số liệu CSV/Markdown theo 5 chuyên đề (`DEL-15`) | Đủ biểu đồ và bảng phân tách 5 chuyên đề khớp 100% với log huấn luyện/đánh giá.<br>**`A`:** Vinh · **`R`:** My |
| **`1.5.4`** | Xây dựng Demo Web & Tối ưu suy luận | *(Should-Have / Could-Have)* Xây dựng giao diện Demo (`Gradio` hoặc `Streamlit`) nhập đề Giải tích tiếng Việt, hiển thị `<think>` chuẩn LaTeX/KaTeX và kết quả kiểm chứng SymPy; tích hợp `Quantization`/`vLLM` nếu triển khai `REQ-14`. *Sau Cổng 3.* | - Mã nguồn Demo Web & hướng dẫn chạy (`DEL-16`)<br>- Cấu hình tối ưu tốc độ suy luận (nếu làm `REQ-14`) | Giao diện khởi chạy thành công, render chuẩn LaTeX/KaTeX và hiển thị kết quả SymPy.<br>**`A/R`:** Hoàng |
| **`1.6.1`** | Tổng hợp Báo cáo NCKH & Bộ hồ sơ quản lý dự án QLDACNTT | Hoàn thiện báo cáo tổng kết NCKH (cơ sở lý thuyết, phương pháp, kiến trúc, thực nghiệm đối chứng) và đồng bộ toàn bộ hồ sơ quản lý dự án trong `nhom02-66httt2/`. *Phụ thuộc giai đoạn `1.5`.* | - Báo cáo NCKH hoàn chỉnh (`.pdf`/`.docx`)<br>- Bộ hồ sơ QLDACNTT đầy đủ trên Git (`DEL-17`) | Mọi số liệu báo cáo khớp 100% với log thực nghiệm; tuân thủ checklist cấu trúc Git nhóm.<br>**`A/R`:** Vinh · **`R`:** Cả nhóm |
| **`1.6.2`** | Chuẩn bị Slide bảo vệ, Kịch bản Demo & Biên bản nghiệm thu nội bộ | Thiết kế slide thuyết trình bảo vệ đề tài, chuẩn bị bộ đề toán mẫu và kịch bản Demo (kèm phương án dự phòng), lập biên bản nghiệm thu nội bộ và mở Pull Request nộp bài. *Phụ thuộc `1.6.1`.* | - Slide bảo vệ & Kịch bản Demo<br>- Biên bản nghiệm thu nội bộ & Pull Request nộp giảng viên (`DEL-18`) | Hoàn tất chạy thử thuyết trình/demo không lỗi; PR nộp đúng quy chuẩn học phần.<br>**`A`:** Vinh · **`R`:** Hoàng, My |

---

## 5. Trình tự phụ thuộc kỹ thuật & Cơ chế cập nhật WBS

### 5.1. Luồng phụ thuộc theo các Cổng kiểm soát (Stage Gates)
1. **Nhánh Dữ liệu (`1.2.1` → `1.2.2` → Cổng 1 → `1.2.3`)** và **Nhánh SymPy (`1.3.1` → `1.3.2`)** có thể triển khai song song ngay sau khi hoàn tất giai đoạn `1.1`, nhưng phải trao đổi giao diện chuẩn `\boxed{...}` và từ khóa tiếng Việt giữa `1.2.1` và `1.3.1`.
2. **Đóng Cổng 2** là điều kiện bắt buộc trước khi vào `1.4.1` → `1.4.2`: phải xong cả `Cold-start SFT` (`1.2.3`) và **100% pass** `pytest` Unit Test của `latex_parser` + `symbolic_verifier` (`1.3.2`).
3. **Đóng Cổng 3** là điều kiện kích hoạt các gói mở rộng: chỉ chạy `1.3.3` (TIR), `1.4.3` (Process Reward), `1.5.2`–`1.5.4` sau khi vòng lặp **Must-Have** (`1.2.1 → 1.5.1`) cho kết quả đối chứng dương rõ rệt.

### 5.2. Nguyên tắc thay đổi WBS
Mọi đề xuất thêm mới, tách nhỏ, gộp hoặc cắt giảm gói công việc WBS (`1.1.1` → `1.6.2`) đều phải lập **Phiếu yêu cầu thay đổi (`CR-XXX`)** và cập nhật đồng bộ cùng [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md) và [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md) theo đúng quy trình tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md).
