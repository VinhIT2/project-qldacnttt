# 01. Tổng Quan Dự Án Và Mục Tiêu Nghiên Cứu (Project Overview & Objectives)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`Vinh, Hoàng, Luân, My, Lập`)
- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu*
- **Phiên bản mục tiêu:** `v1.0` (Hệ thống nghiên cứu & thực nghiệm cốt lõi)
- **Người phụ trách tài liệu:** Nguyễn Huy Hoàng
- **Tài liệu liên kết:**
  - [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md)
  - [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md)
  - [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md)
  - [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md)
  - [`tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md)
  - [`danhsachnhom.md`](../../../danhsachnhom.md)

---

## 1. Thông Tin Chung Về Đề Tài NCKH

| Hạng mục | Nội dung xác lập cho phiên bản `v1.0` |
| :--- | :--- |
| **Tên đề tài NCKH** | **Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu** |
| **Loại hình dự án** | Nghiên cứu khoa học (NCKH) kết hợp xây dựng hệ thống thực nghiệm & ứng dụng Demo minh họa |
| **Lĩnh vực chuyên môn** | Trí tuệ nhân tạo (AI), Mô hình ngôn ngữ lớn (LLM), Học tăng cường (Reinforcement Learning) & Tính toán ký hiệu (Symbolic Computation) |
| **Ngôn ngữ & Phạm vi toán** | **Tiếng Việt** — Chuyên sâu **05 chuyên đề Giải tích (Calculus)**: Giới hạn & Tính liên tục, Đạo hàm & Vi phân, Tích phân, Chuỗi số & Chuỗi lũy thừa, Phương trình vi phân cấp 1 & cấp 2 tuyến tính hệ số hằng |
| **Mô hình nền & Hạ tầng** | LLM mã nguồn mở kích thước `1.5B – 7B` tham số (`Qwen2.5` / `Qwen3` Instruct) chạy trên `1–2 GPU` (`24GB – 48GB VRAM/GPU`) |

---

## 2. Bối Cảnh Và Bài Toán Thực Tiễn

### 2.1. Bối cảnh nghiên cứu và khoảng trống công nghệ
Trong những năm gần đây, các Mô hình ngôn ngữ lớn (LLM) đã đạt nhiều bước tiến trong suy luận từng bước (*Chain-of-Thought — CoT*). Tuy nhiên, khi áp dụng trực tiếp vào bài toán **Giải tích (Calculus) bằng tiếng Việt**, các mô hình mã nguồn mở kích thước vừa và nhỏ (`1.5B – 7B` tham số) vẫn bộc lộ nhiều hạn chế nghiêm trọng:

1. **Sai sót trong tính toán và biến đổi ký hiệu:** Mô hình dự đoán token theo xác suất nên dễ mắc lỗi biến đổi đại số, lượng giác, tính nhầm nguyên hàm/tích phân, xét sai điều kiện hội tụ của chuỗi hoặc giải nhầm phương trình vi phân.
2. **Ảo giác suy luận (*Reasoning Hallucination*) & lập luận nhảy cóc:** Mô hình có thể đưa ra kết luận cuối đúng một cách ngẫu nhiên hoặc viết chuỗi lập luận thiếu chặt chẽ, bỏ qua bước trung gian quan trọng.
3. **Nhiễu ngôn ngữ và thiếu ổn định định dạng:** Khi giải các bài toán toán học phức tạp, LLM mã nguồn mở thường bị lẫn tiếng Anh/tiếng Trung trong quá trình suy nghĩ hoặc xuất kết quả không theo cấu trúc thống nhất, gây khó khăn cho việc kiểm chứng tự động.
4. **Hạn chế của công cụ tính toán ký hiệu thuần túy:** Các hệ thống **Tính toán ký hiệu (Symbolic Computation)** như **SymPy** có độ chính xác toán học tuyệt đối khi rút gọn biểu thức, tính giới hạn, đạo hàm, tích phân hay kiểm tra nghiệm phương trình vi phân, nhưng hoàn toàn không có khả năng đọc hiểu đề bài ngôn ngữ tự nhiên tiếng Việt hay tự lập chiến lược giải toán.

### 2.2. Bài toán thực tiễn đặt ra
Từ khoảng trống trên, bài toán đặt ra cho đề tài là: **Làm thế nào để nâng cao thực chất năng lực lập luận toán Giải tích bằng tiếng Việt của một LLM mã nguồn mở (`1.5B – 7B` tham số) trong giới hạn tài nguyên phần cứng phổ thông (`1–2 GPU`, `24GB – 48GB VRAM/GPU`), sao cho lời giải vừa mạch lạc bằng tiếng Việt vừa có độ chính xác toán học kiểm chứng được?**

Để giải quyết bài toán này, nhóm đề xuất kiến trúc kết hợp **02 tầng tích hợp giữa Học tăng cường (RL) và Tính toán ký hiệu (`SymPy`)**:

1. **Khởi tạo ổn định định dạng & ngôn ngữ (`Cold-start SFT`):** Huấn luyện có giám sát khởi động trên tập dữ liệu chuỗi suy luận mẫu tiếng Việt để mô hình giữ vững tiếng Việt và xuất đầu ra theo cấu trúc cố định `<think>...</think>` và `\boxed{...}`.
2. **Tầng lõi bắt buộc — `Symbolic Verifier` cho Học tăng cường (`GRPO + SymPy`):** Dùng `LaTeX → SymPy Parser` và `Symbolic Verifier` (có giới hạn thời gian `Timeout` chống treo và `numerical fallback`) để kiểm tra tương đương toán học (sai khác hằng số `C`, biến đổi lượng giác/phân thức, $\pm\infty$/DNE, khoảng hội tụ chuỗi, thế nghiệm PTVP), từ đó cấp tín hiệu phần thưởng có thể kiểm chứng (*Verifiable Rewards*) cho thuật toán **GRPO** kết hợp **LoRA/QLoRA**.
3. **Tầng mở rộng có điều kiện — `Tool-Integrated Reasoning (TIR)` & Trình diễn:** Nghiên cứu cơ chế cho LLM chủ động sinh đoạn mã `SymPy` thực thi trong sandbox cô lập khi giải các bước biến đổi phức tạp, đi kèm đối chứng khoa học (**Baseline → Cold-start SFT → SFT + RL**) và giao diện Demo Web (`Gradio`/`Streamlit`) hiển thị lời giải chuẩn LaTeX/KaTeX.

---

## 3. Mục Tiêu Dự Án Theo Tiêu Chí SMART

Để bảo đảm tính khoa học, khả năng kiểm chứng và tiến độ trong học phần QLDACNTT, các mục tiêu của phiên bản `v1.0` được xác định theo khung **SMART** (*Specific — Measurable — Achievable — Relevant — Time-bound*):

### 3.1. Bảng tổng hợp mục tiêu SMART

| Mã MT | Mục tiêu cụ thể (Specific) | Chỉ số đo lường (Measurable) | Tính khả thi (Achievable) | Mức độ phù hợp (Relevant) | Thời hạn (Time-bound) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OBJ-01** | **Xây dựng bộ dữ liệu Giải tích tiếng Việt chuẩn hóa & sạch rò rỉ** (`REQ-01`, `REQ-02`) | **100%** bản ghi ở định dạng JSON/JSONL hợp lệ, chuẩn LaTeX, có đáp án `\boxed{...}`, bao phủ đủ **5 chuyên đề Giải tích**; tỷ lệ trùng lặp chéo (*data leakage*) giữa `Test` và `Train/Val` bằng **0%**. | Nguồn bài toán Giải tích đại học phong phú; nhóm phân công rõ ràng (`Luân`, `Hoàng`) để biên soạn, chuẩn hóa và chạy script khử trùng lặp. | Là dữ liệu nền tảng bắt buộc cho cả Cold-start SFT, GRPO và đánh giá đối chứng công bằng. | Hoàn thành và nghiệm thu tại **Cổng 1** trước khi chạy `Cold-start SFT`. |
| **OBJ-02** | **Hoàn thiện module `LaTeX → SymPy Parser` & `Symbolic Verifier` tin cậy** (`REQ-04`, `REQ-05`) | Bộ `pytest` Unit Test đạt **100% pass** trên tập ca kiểm thử chuẩn (hằng số `C`, lượng giác/phân thức, $\pm\infty$/DNE, khoảng hội tụ, thế nghiệm PTVP, **Timeout** chống treo & **numerical fallback**). | `SymPy` hỗ trợ đầy đủ phép toán Giải tích cốt lõi; tách biệt rõ trách nhiệm module và kiểm thử đơn vị độc lập (`Lập`). | Loại bỏ nhiễu phần thưởng và nguy cơ treo tiến trình khi huấn luyện RL. | Hoàn thành và nghiệm thu tại **Cổng 2** trước khi chạy `GRPO`. |
| **OBJ-03** | **Huấn luyện thành công mô hình `Cold-start SFT` & `SFT + RL (GRPO)` trong giới hạn phần cứng** (`REQ-03`, `REQ-07`, `REQ-08`) | Hoàn tất pipeline `Cold-start SFT` ổn định ngôn ngữ tiếng Việt + thẻ `<think>...</think>` + `\boxed{...}`; chạy hoàn chỉnh vòng huấn luyện `GRPO` (LoRA/QLoRA + gradient checkpointing) trên mô hình `1.5B–7B` trong **`1–2 GPU` (`24GB–48GB VRAM`)**, **0 lỗi OOM/treo**. | `GRPO` loại bỏ Critic model so với PPO, kết hợp QLoRA/LoRA phù hợp ngân sách `24GB–48GB VRAM/GPU` cùng thư viện `TRL`/`veRL`/`Unsloth`. | Trực tiếp hiện thực hóa lõi thuật toán của đề tài NCKH. | Hoàn thành trong pha lõi **Must-Have** của đồ án `v1.0`. |
| **OBJ-04** | **Đánh giá định lượng & đối chứng khoa học 3 mốc mô hình** (`REQ-10`, `REQ-11`, `REQ-12`) | Chạy đánh giá tự động trên cùng tập `Test` cố định cho **3 mốc (`Baseline → Cold-start SFT → SFT + RL`)** với đầy đủ 3 chỉ số (`Pass@1`, `Format Compliance Rate`, `SymPy Parse Rate`), ghi nhận cải thiện dương rõ rệt của `SFT + RL` so với `Baseline` và `SFT`. | Quy trình đánh giá tự động hóa bằng script Python, tái lập được toàn bộ bảng số liệu và biểu đồ reward curve. | Chứng minh giả thuyết khoa học của đề tài NCKH và cung cấp số liệu chuẩn xác cho báo cáo. | Hoàn thành trước khi đóng gói báo cáo NCKH và mở **Cổng 3**. |
| **OBJ-05** | **Mở rộng nâng cao (`TIR`, `Error Analysis`) & Giao diện Demo Web có kiểm soát** (`REQ-06`, `REQ-11`, `REQ-13`) | Triển khai sandbox `TIR` tự ngắt timeout an toàn, hoàn thành báo cáo `Ablation Study` & `Error Analysis` định tính theo 5 chuyên đề, và vận hành được **Demo Web (`Gradio`/`Streamlit`)** hiển thị lời giải LaTeX/KaTeX + kết quả SymPy. | Chỉ triển khai sau khi đã khóa xong vòng lặp **Must-Have** tại **Cổng 3**; sử dụng framework nhẹ (`Gradio`/`Streamlit`). | Tăng chiều sâu học thuật cho bài báo/báo cáo NCKH và phục vụ trình diễn trực tiếp khi bảo vệ. | Triển khai sau **Cổng 3**, hoàn tất trước buổi nghiệm thu nội bộ và nộp PR cuối kỳ. |
| **OBJ-06** | **Tuân thủ đầy đủ chuẩn quản lý dự án & nộp bài QLDACNTT** (`DEL-01`, `DEL-02`, `DEL-17`, `DEL-18`) | **100%** tài liệu QLDA (`danhsachnhom.md`, `01` → `05`), báo cáo NCKH, slide và mã nguồn nằm gọn trong `nhom02-66httt2/` trên nhánh `nhom02-66httt2`, **5/5 thành viên** có lịch sử commit hợp lệ và sẵn sàng mở Pull Request. | Quy trình Git và cấu trúc WBS/RACI/CR đã được chuẩn hóa ngay từ Nhiệm vụ 01. | Bảo đảm tính minh bạch đóng góp, kiểm soát phạm vi và đạt tiêu chuẩn nghiệm thu học phần. | Xuyên suốt các tuần thực hiện đến thời điểm nộp đồ án cuối kỳ. |

### 3.2. Nguyên tắc ưu tiên thực thi
Theo bảng phân loại MoSCoW trong [`phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md) và các cổng kiểm soát tại [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md), nhóm **bắt buộc hoàn thành 100% các mục tiêu `Must-Have` (`OBJ-01` → `OBJ-04`)** trước khi mở rộng sang các hạng mục `Should-Have` / `Could-Have` (`OBJ-05`). Các hạng mục thuộc `Won't-Have` (`REQ-15` Math OCR, `REQ-16` phân môn toán khác/đa ngôn ngữ, `REQ-17` Mobile Native/LMS, hoặc `pre-training`/`> 7B` tham số) được loại khỏi `v1.0` để bảo vệ chất lượng nghiên cứu.

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến (Expected Core Deliverables)

Dựa trên cây WBS 3 cấp (`1.1` → `1.6`) và danh mục 18 sản phẩm bàn giao (`DEL-01` → `DEL-18`), các sản phẩm cốt lõi dự kiến của đề tài `v1.0` được phân thành **04 nhóm chính**:

### 4.1. Nhóm sản phẩm Dữ liệu & Mô hình (`Must-Have`)
1. **Bộ dữ liệu Giải tích tiếng Việt chuẩn LaTeX (`DEL-04`, `DEL-05`):** Tập dữ liệu đã được làm sạch, khử trùng lặp (`0% data leakage`), phân chia tách biệt `train_sft`, `train_rl`, `val`, `test` kèm báo cáo phân bố theo 5 chuyên đề Giải tích.
2. **Tập CoT mẫu & Checkpoint `Cold-start SFT` (`DEL-06`):** Tập chuỗi lập luận tiếng Việt chuẩn `<think>...</think>` + `\boxed{...}` và checkpoint mô hình SFT làm nền tảng ổn định ngôn ngữ/format.
3. **Checkpoint mô hình `SFT + RL (GRPO + SymPy)` (`DEL-11`):** Mô hình sau huấn luyện học tăng cường bằng GRPO (LoRA/QLoRA) với tín hiệu phần thưởng xác thực từ SymPy.

### 4.2. Nhóm sản phẩm Hạ tầng Tính toán ký hiệu & Huấn luyện RL (`Must-Have`)
4. **Module `LaTeX → SymPy Parser` & `Symbolic Verifier` (`DEL-07`, `DEL-08`):** Bộ mã nguồn Python tách biểu thức, chuẩn hóa kết luận tiếng Việt và kiểm chứng tương đương toán học (có `Timeout`, `numerical fallback`) đi kèm **bộ `pytest` Unit Test** đạt 100% pass.
5. **Bộ hàm phần thưởng & Pipeline huấn luyện GRPO (`DEL-10`, `DEL-11`):** Module `reward_functions` (kết hợp *Format Reward* và *Symbolic Accuracy Reward*) và bộ script/cấu hình chạy hoàn chỉnh trên `1–2 GPU`.

### 4.3. Nhóm sản phẩm Đánh giá, Nghiên cứu mở rộng & Demo (`Must-Have` + `Should/Could-Have`)
6. **Pipeline đánh giá tự động & Bộ số liệu đối chứng (`DEL-13`, `DEL-14`, `DEL-15`):** Script đo lường `Pass@1`, `Format Compliance Rate`, `SymPy Parse Rate` trên 3 mốc (**Baseline → SFT → SFT + RL**), biểu đồ reward curve, bảng số liệu 5 chuyên đề và báo cáo `Ablation Study` / `Error Analysis`.
7. **Module Sandbox TIR & Ứng dụng Demo Web (`DEL-09`, `DEL-16` — `Should/Could-Have`):** Cơ chế LLM tự gọi SymPy trong sandbox an toàn khi suy luận (`REQ-06`) và giao diện Demo Web (`Gradio` hoặc `Streamlit`) hiển thị quá trình suy nghĩ chuẩn LaTeX/KaTeX cùng kết quả kiểm chứng SymPy (có thể bổ sung tối ưu `Quantization`/`vLLM` nếu còn thời gian).

### 4.4. Nhóm sản phẩm Quản lý dự án & Báo cáo học thuật (`Bắt buộc QLDA`)
8. **Bộ hồ sơ Quản lý dự án CNTT (`DEL-01`, `DEL-02`, `DEL-03`):** Tài liệu `01` → `05`, `phan_tich_pham_vi_moscow.md`, `danhsachnhom.md` và môi trường thực nghiệm/nhánh Git `nhom02-66httt2` đúng quy chuẩn.
9. **Báo cáo tổng kết NCKH, Slide & Kịch bản Demo (`DEL-17`, `DEL-18`):** Báo cáo nghiên cứu hoàn chỉnh khớp 100% với log thực nghiệm trên Git, slide bảo vệ và biên bản nghiệm thu nội bộ.

---

## 5. Danh Sách Các Bên Liên Quan (Stakeholders)

### 5.1. Stakeholders bên ngoài nhóm thực hiện (External Stakeholders)

| STT | Bên liên quan | Vai trò trong dự án | Mối quan tâm & Kỳ vọng chính | Mức ảnh hưởng / Quan tâm | Kênh & Tần suất tương tác |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | **TS. Đỗ Oanh Cường** | Giảng viên hướng dẫn / Chủ nhiệm học phần QLDACNTT / Người phê duyệt thay đổi Mức 3 (`CCB`) | Đảm bảo đề tài đi đúng định hướng NCKH, tuân thủ quy chuẩn Git/hồ sơ QLDA, kết quả đối chứng thực nghiệm trung thực và 5 thành viên có đóng góp rõ ràng. | Rất cao / Rất cao | Báo cáo tiến độ định kỳ trên lớp/GitHub PR; xin phê duyệt qua email/trao đổi trực tiếp khi có thay đổi Mức 3. |
| 2 | **Hội đồng đánh giá NCKH / Thẩm định đồ án** | Bên đánh giá & nghiệm thu chuyên môn cuối kỳ | Tính mới khoa học của việc kết hợp `GRPO + SymPy` trên Giải tích tiếng Việt, độ chặt chẽ của `Ablation Study`, tính tái lập của kết quả thực nghiệm. | Cao / Cao | Báo cáo tổng kết NCKH, slide thuyết trình và buổi bảo vệ đồ án. |
| 3 | **Sinh viên & Giảng viên môn Giải tích** *(Người dùng mục tiêu Demo)* | Nhóm người dùng thử nghiệm giao diện Demo (`REQ-13`) | Lời giải chi tiết bằng tiếng Việt dễ hiểu, công thức hiển thị chuẩn LaTeX/KaTeX, kết quả được kiểm chứng chính xác bởi SymPy và thời gian phản hồi hợp lý. | Trung bình / Trung bình | Dùng thử bản Demo Web (`Gradio`/`Streamlit`) ở giai đoạn hoàn thiện và nghiệm thu nội bộ. |
| 4 | **Cộng đồng mã nguồn mở (`Qwen`, `SymPy`, `TRL`/`veRL`/`Unsloth`)** | Nhà cung cấp nền tảng & thư viện kỹ thuật *(Tác nhân gián tiếp)* | Tính ổn định, giấy phép sử dụng mã nguồn mở và khả năng tương thích API của base model cũng như công cụ huấn luyện. | Trung bình / Thấp | Theo dõi tài liệu kỹ thuật, issue tracker và phiên bản thư viện cố định trong `requirements.txt`. |

### 5.2. Stakeholders nội bộ nhóm thực hiện (Nhóm 02 — Lớp `66HTTT2`)

| STT | Họ và Tên | Mã SV | Lớp | Vai trò dự án | Mảng phụ trách trọng tâm (theo WBS & RACI) | Email liên hệ |
| :-: | :--- | :---: | :---: | :--- | :--- | :--- |
| 1 | **Bùi Quang Vinh** | `2451160852` | `66HTTT2` | **Nhóm trưởng** *(PM / RL Lead)* | Điều phối chung & phê duyệt các cổng kiểm soát (`A` ở 13/18 gói WBS); Quy trình kiểm soát thay đổi (`05`); Pipeline huấn luyện **GRPO** (`1.4.2`); Tổng hợp báo cáo tổng kết. | `vinhbuidz2k6@gmail.com` |
| 2 | **Nguyễn Huy Hoàng** | `2451160781` | `66HTTT2` | **Thành viên** *(Infra / TIR / Demo)* | Tổng quan & mục tiêu (`01`); Thiết lập kho Git & môi trường GPU (`1.1.3`); Phối hợp chuẩn hóa dữ liệu (`1.2.1`); Sandbox **TIR** (`1.3.3`); **Demo Web** & tối ưu suy luận (`1.5.4`). | `Hoangbknk241@gmail.com` |
| 3 | **Nguyễn Hữu Luân** | `2451160808` | `66HTTT2` | **Thành viên** *(Data & Evaluation)* | Tuyên bố phạm vi (`02`); Thu thập, chuẩn hóa & chia tập dữ liệu `Train/Val/Test` chống rò rỉ (`1.2.1`, `1.2.2`); Pipeline đánh giá tự động & đối chứng 3 mốc (`1.5.1`). | `nguyenluan03042006@gmail.com` |
| 4 | **Hà Thị My** | `2451160812` | `66HTTT2` | **Thành viên** *(SFT & Reward)* | Xây dựng CoT mẫu & huấn luyện **Cold-start SFT** (`1.2.3`); Thiết kế bộ hàm phần thưởng (`1.4.1`, `1.4.3`); Ghi nhận nhật ký huấn luyện & bảng số liệu 5 chuyên đề (`1.5.3`). | `hamy14122006@gmail.com` |
| 5 | **Trần Đức Lập** | `2251172404` | `64KTPM2` | **Thành viên** *(Symbolic & Analysis)* | Ma trận RACI & kiểm soát phạm vi (`04`); Xây dựng `LaTeX → SymPy Parser`, `Symbolic Verifier` & bộ `pytest` Unit Test (`1.3.1`, `1.3.2`); Thực hiện `Ablation Study` & `Error Analysis` (`1.5.2`). | `lapdz1969@gmail.com` |

---

## 6. Cơ Sở Liên Kết Và Duy Trì Tài Liệu

Tài liệu này là điểm khởi đầu xác định **"Bài toán là gì và Mục tiêu cần đạt là gì"**, làm căn cứ trực tiếp cho:
- Xác định ranh giới `In-Scope` / `Out-of-Scope` và tiêu chí nghiệm thu tại [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md);
- Phân rã gói công việc WBS 3 cấp tại [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md);
- Phân công trách nhiệm `RACI` tại [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md);
- Kiểm soát mọi đề xuất điều chỉnh mục tiêu hoặc phạm vi qua quy trình Change Request tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md).
