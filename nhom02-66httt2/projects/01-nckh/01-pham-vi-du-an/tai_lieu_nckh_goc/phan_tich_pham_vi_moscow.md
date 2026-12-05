# Phân Tích Phạm Vi Đề Tài & Phân Loại Hạng Mục Theo MoSCoW (v1.0)

**Đề tài:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu  
**Phiên bản mục tiêu:** v1.0 (Hệ thống nghiên cứu & thực nghiệm cốt lõi — NCKH)

---

## Bước 01: Xác định & Phân tích phạm vi đề tài (Scope Analysis)

### 1.1. Bối cảnh và Mục tiêu
Các Mô hình ngôn ngữ lớn (LLM) hiện nay thường gặp hạn chế khi giải toán Giải tích (Calculus) bằng tiếng Việt do dễ mắc lỗi biến đổi đại số, tính sai tích phân/giới hạn, lập luận nhảy cóc (ảo giác suy luận) hoặc bị lẫn ngôn ngữ khi suy luận toán học. Trong khi đó, các hệ thống **Tính toán ký hiệu (Symbolic Computation)** như SymPy lại có khả năng tính toán chính xác tuyệt đối nhưng không tự đọc hiểu đề bài ngôn ngữ tự nhiên hay lập chiến lược giải toán.

Đề tài đặt mục tiêu nâng cao năng lực lập luận toán Giải tích tiếng Việt cho LLM thông qua hai tầng tích hợp giữa **Học tăng cường (RL)** và **Tính toán ký hiệu (SymPy)**:
1. **Tầng lõi bắt buộc (Symbolic Verifier for RL):** Dùng **SymPy** làm bộ kiểm chứng toán học chính xác nhằm tạo tín hiệu phần thưởng có thể kiểm chứng (Verifiable Rewards) trong quá trình huấn luyện Học tăng cường (kết hợp bước khởi tạo **Cold-start SFT** để cố định ngôn ngữ tiếng Việt và định dạng suy luận).
2. **Tầng nâng cao (Tool-Integrated Reasoning — TIR):** Nghiên cứu tích hợp cơ chế để LLM chủ động sinh mã gọi SymPy hỗ trợ tính toán các bước biến đổi phức tạp ngay trong chuỗi suy luận.
3. **Đánh giá định lượng & đối chứng:** Chứng minh mức độ cải thiện năng lực lập luận trên tập kiểm thử Giải tích tiếng Việt thông qua đối chứng khoa học giữa mô hình gốc (Baseline), SFT và mô hình sau huấn luyện RL + SymPy.

### 1.2. Phạm vi trong (In-Scope cho v1.0)
- **Ngôn ngữ mục tiêu:** Chỉ tập trung vào **tiếng Việt** cho `v1.0` (đề bài, chuỗi lập luận từng bước và kết luận cuối đều sử dụng tiếng Việt kết hợp công thức toán chuẩn LaTeX).
- **Phạm vi kiến thức toán học:** Tập trung chuyên sâu vào **Toán Giải tích (Calculus)**, bao gồm các chủ đề cốt lõi: Giới hạn & tính liên tục (Limits), Đạo hàm & Vi phân (Derivatives), Tích phân bất định/xác định/suy rộng cơ bản (Integrals), Chuỗi số & chuỗi lũy thừa, và Phương trình vi phân cấp 1 & cấp 2 tuyến tính hệ số hằng.
- **Mô hình nền (Base Model):** Sử dụng LLM mã nguồn mở hỗ trợ tốt tiếng Việt và toán học ở kích thước vừa/nhỏ (`1.5B – 7B` tham số, ví dụ dòng `Qwen2.5` / `Qwen3` Instruct) để phù hợp với tài nguyên GPU thực nghiệm.
- **Chiến lược huấn luyện:** Kết hợp **Cold-start SFT** (ổn định định dạng và ngôn ngữ tiếng Việt trên chuỗi suy luận mẫu) + **Học tăng cường (RL)** ưu tiên thuật toán **GRPO** (tiết kiệm VRAM hơn PPO nhờ không cần Critic model) cùng kỹ thuật LoRA/QLoRA.
- **Tính toán ký hiệu:** Sử dụng **SymPy** (Python) để trích xuất biểu thức LaTeX, xử lý chuẩn hóa và kiểm tra tính tương đương toán học (có cơ chế timeout chống treo và kiểm định độ chính xác Verifier) làm tín hiệu thưởng cho RL.
- **Đánh giá thực nghiệm:** Đo lường định lượng (`Pass@1`, tỷ lệ tuân thủ định dạng, tỷ lệ trích xuất SymPy thành công) và thực hiện phân tích lỗi chuỗi lập luận trên tập kiểm thử Giải tích tiếng Việt.

### 1.3. Phạm vi ngoài (Out-of-Scope — loại khỏi v1.0)
- **Các phân môn toán & ngôn ngữ khác:** Không làm Đại số tuyến tính, Hình học không gian, Xác suất thống kê, Tôpô hay chứng minh định lý sau đại học; chưa mở rộng sang tập kiểm thử đa ngôn ngữ hoặc tiếng Anh thuần ở `v1.0`.
- **Huấn luyện quy mô lớn:** Không tự huấn luyện mô hình từ đầu (Pre-training) và không huấn luyện các mô hình kích thước lớn (`> 7B` tham số) vượt quá năng lực VRAM thực nghiệm.
- **Đầu vào đa phương thức:** Không xử lý nhận diện ảnh chụp đề bài hoặc chữ viết tay (Math OCR); chỉ xử lý dữ liệu văn bản kết hợp công thức LaTeX.
- **Hệ thống sản phẩm thương mại:** Không xây dựng ứng dụng Mobile Native (iOS/Android), hệ thống quản trị người dùng đa vai trò hay tích hợp hệ thống LMS trường học.

### 1.4. Giả định và Ràng buộc (Assumptions & Constraints)
- **Tài nguyên tính toán:** Giới hạn trong `1–2 GPU` phổ thông (mức `24GB – 48GB VRAM/GPU`), bắt buộc dùng LoRA/QLoRA, gradient checkpointing và ưu tiên GRPO để vừa ngân sách bộ nhớ.
- **Chuẩn hóa đầu vào/đầu ra:** Mô hình phải xuất chuỗi suy luận theo cấu trúc cố định (như thẻ `<think>...</think>` và kết quả cuối trong `\boxed{...}`) để bộ phân tích tự động tách được biểu thức cho SymPy.
- **An toàn thực thi SymPy:** Mọi thao tác rút gọn/so sánh biểu thức trong vòng lặp RL và chạy mã ở chế độ TIR phải nằm trong sandbox giới hạn thời gian (timeout) để tránh treo tiến trình huấn luyện.

---

## Bước 02: Liệt kê các hạng mục công việc / yêu cầu liên quan

Các hạng mục công việc và yêu cầu kỹ thuật của đề tài được chia thành 5 nhóm:

### Nhóm A — Dữ liệu & Tiền xử lý bài toán Giải tích (tiếng Việt)
- **REQ-01:** Thu thập, biên soạn/dịch có kiểm duyệt và chuẩn hóa tập dữ liệu bài toán Giải tích tiếng Việt (Giới hạn, Đạo hàm, Tích phân, Chuỗi, Phương trình vi phân) về định dạng LaTeX chuẩn kèm đáp án gốc (`\boxed{...}`).
- **REQ-02:** Phân chia tập dữ liệu `Train (SFT / RL) / Validation / Test` hợp lý theo chuyên đề và độ khó, kiểm soát loại bỏ trùng lặp để đảm bảo không rò rỉ dữ liệu (data leakage).
- **REQ-03:** Xây dựng tập dữ liệu chuỗi suy luận mẫu tiếng Việt và chạy huấn luyện khởi động (**Cold-start SFT**) nhằm cố định ngôn ngữ tiếng Việt, ổn định định dạng `<think>...</think>` + `\boxed{...}` trước khi vào RL, đồng thời làm mốc đối chứng SFT.

### Nhóm B — Module Tính toán ký hiệu (Symbolic Computation)
- **REQ-04:** Xây dựng bộ trích xuất (`LaTeX → SymPy Parser`) chuyển đổi đáp án từ chuỗi đầu ra của LLM sang biểu thức **SymPy**, kết hợp làm sạch ký hiệu LaTeX và chuẩn hóa các kết luận tiếng Việt đặc thù (như `vô cùng`, `không tồn tại`, `hội tụ`, `phân kỳ`).
- **REQ-05:** Xây dựng **Symbolic Verifier** bằng SymPy (tích hợp **Timeout chống treo** và **kiểm tra giá trị số dự phòng**) để kiểm tra tính tương đương toán học cho các dạng Giải tích: sai khác hằng số `C` trong nguyên hàm, biến đổi lượng giác/phân thức, $\pm\infty$/DNE, khoảng hội tụ chuỗi, thế nghiệm kiểm tra PTVP; đồng thời xây dựng **bộ Unit Test** kiểm định độ chính xác của chính Verifier.
- **REQ-06:** Tích hợp cơ chế gọi công cụ (**Tool-Integrated Reasoning — TIR**) cho phép LLM tự sinh đoạn mã SymPy trong lúc suy luận, thực thi trong **sandbox cô lập có giới hạn thời gian** để tính các bước biến đổi phức tạp.

### Nhóm C — Huấn luyện Học tăng cường (Reinforcement Learning)
- **REQ-07:** Thiết kế hàm phần thưởng (Reward Function) kết hợp giữa **Format Reward** (tuân thủ thẻ `<think>...</think>`, `\boxed{...}` và ngôn ngữ tiếng Việt) và **Symbolic Accuracy Reward** (tín hiệu đúng/sai từ SymPy Verifier).
- **REQ-08:** Thiết lập và chạy pipeline huấn luyện RL ưu tiên thuật toán **GRPO** (qua `TRL` / `veRL` / `Unsloth`) với cấu hình LoRA/QLoRA tối ưu VRAM (PPO chỉ dùng làm phương án dự phòng nếu đủ tài nguyên).
- **REQ-09:** Thử nghiệm chấm điểm từng bước suy luận trung gian (**Process Reward / Reward Shaping**) thay vì chỉ chấm đáp án cuối cùng.

### Nhóm D — Đánh giá, Phân tích & Trình diễn (Evaluation & Demo)
- **REQ-10:** Xây dựng pipeline đánh giá tự động trên tập Test Giải tích tiếng Việt (đo `Pass@1`, `Format Compliance Rate`, `SymPy Parse Rate`), thực hiện đối chứng 3 mốc cốt lõi: **Baseline → Cold-start SFT → SFT + RL (GRPO + SymPy Verifier)**.
- **REQ-11:** Thực hiện **Ablation Study mở rộng** (như đối chiếu *RL + Exact String Match* để cô lập hiệu quả của SymPy Verifier, hoặc *RL + TIR* nếu triển khai `REQ-06`) và **Error Analysis** định tính trên tập mẫu đại diện (phân tích tỷ lệ lỗi bước trung gian, trường hợp *"đáp số đúng nhưng lập luận sai"*).
- **REQ-12:** Tự động ghi nhận nhật ký huấn luyện (reward curve, độ dài chuỗi suy luận) và tổng hợp bảng số liệu chi tiết theo từng chuyên đề Giải tích phục vụ viết báo cáo NCKH.
- **REQ-13:** Xây dựng giao diện Demo Web đơn giản (`Gradio` hoặc `Streamlit`) để nhập bài toán Giải tích tiếng Việt, hiển thị quá trình lập luận chuẩn LaTeX/KaTeX và kết quả kiểm chứng của SymPy.
- **REQ-14:** Tối ưu tốc độ suy luận cho giao diện Demo (`Quantization` / `vLLM` serving).

### Nhóm E — Mở rộng tương lai (Ngoài phạm vi v1.0)
- **REQ-15:** Hỗ trợ đầu vào đa phương thức (nhận diện ảnh chụp / chữ viết tay đề bài — Math OCR).
- **REQ-16:** Mở rộng sang các phân môn toán học khác (Đại số tuyến tính, Xác suất thống kê, Hình học) và đa ngôn ngữ (tiếng Anh / song ngữ).
- **REQ-17:** Đóng gói sản phẩm thương mại (ứng dụng Mobile Native iOS/Android, quản trị người dùng đa vai trò, tích hợp LMS).

---

## Bước 03: Phân loại hạng mục theo phương pháp MoSCoW

| Mức ưu tiên | Ý nghĩa cốt lõi | Nguyên tắc áp dụng cho đề tài |
| :--- | :--- | :--- |
| **M · Must-Have** | Thiếu sẽ không chạy được | Bắt buộc hoàn thành 100% để chứng minh giả thuyết khoa học ở `v1.0`. |
| **S · Should-Have** | Nên có ở phiên bản v1.0 | Tăng độ sâu đối chứng khoa học, tính thuyết phục và khả năng trình diễn. |
| **C · Could-Have** | Làm thêm khi còn dư giờ | Tối ưu sâu hơn về reward/tốc độ, có thể cắt giảm nếu thiếu thời gian hoặc GPU. |
| **W · Won't-Have** | Loại khỏi v1.0 sang v2.0 | Ngoài phạm vi Giải tích tiếng Việt và mục tiêu NCKH cốt lõi của `v1.0`. |

### 3.1. M — Must-Have (Bắt buộc phải có)
Những hạng mục khép kín vòng lặp thực nghiệm tối thiểu *"Dữ liệu tiếng Việt → Cold-start SFT → SymPy Verifier (đã kiểm định) → Huấn luyện GRPO → Đánh giá đối chứng"*:
- **REQ-01:** Tập dữ liệu Giải tích tiếng Việt chuẩn hóa LaTeX kèm đáp án gốc (`\boxed{...}`).
- **REQ-02:** Phân chia tập `Train (SFT / RL) / Validation / Test` sạch, chống rò rỉ dữ liệu.
- **REQ-03:** Huấn luyện khởi động **Cold-start SFT** bằng tiếng Việt (cố định ngôn ngữ, format suy luận và làm mốc đối chứng SFT).
- **REQ-04:** Bộ trích xuất `LaTeX → SymPy Parser` xử lý biểu thức và từ khóa kết luận tiếng Việt.
- **REQ-05:** **Symbolic Verifier** bằng SymPy (có Timeout, numerical fallback và **Unit Test** kiểm định độ tin cậy).
- **REQ-07:** Hàm phần thưởng (Format Reward + Symbolic Accuracy Reward).
- **REQ-08:** Pipeline huấn luyện RL bằng **GRPO** chạy hoàn chỉnh trên mô hình `1.5B – 7B` với LoRA/QLoRA.
- **REQ-10:** Đánh giá định lượng (`Pass@1`, `Format Rate`, `Parse Rate`) đối chứng **Baseline → SFT → SFT + RL (SymPy)**.

### 3.2. S — Should-Have (Nên có ở v1.0)
Những hạng mục giúp kết quả nghiên cứu chặt chẽ ở chuẩn bài báo/báo cáo NCKH và thuận tiện khi bảo vệ đề tài:
- **REQ-06:** **Tool-Integrated Reasoning (TIR)** — LLM tự gọi SymPy trong sandbox an toàn khi suy luận.
- **REQ-11:** **Ablation Study mở rộng** (*RL + Exact String Match*, *RL + TIR*) và **Error Analysis** đánh giá chất lượng lập luận từng bước.
- **REQ-12:** Hệ thống lưu reward curve, log thực nghiệm và xuất bảng số liệu theo từng chuyên đề Giải tích.
- **REQ-13:** Giao diện Demo Web đơn giản (`Gradio` / `Streamlit`) hiển thị lời giải tiếng Việt chuẩn LaTeX/KaTeX.

### 3.3. C — Could-Have (Làm thêm khi còn dư giờ)
Những hạng mục tối ưu chuyên sâu về thuật toán phần thưởng hoặc tốc độ suy luận khi nhóm đã hoàn tất phần cốt lõi:
- **REQ-09:** Process Reward / Reward Shaping chấm điểm từng bước biến đổi trung gian.
- **REQ-14:** Tối ưu tốc độ suy luận bằng `Quantization` / `vLLM` cho giao diện Demo.

### 3.4. W — Won't-Have (Loại khỏi v1.0, chuyển sang v2.0)
Những hạng mục nằm ngoài phạm vi Giải tích tiếng Việt hoặc thuộc định hướng thương mại hóa sản phẩm:
- **REQ-15:** Nhận diện ảnh đề bài đa phương thức (Math OCR).
- **REQ-16:** Mở rộng sang Đại số tuyến tính, Xác suất thống kê, Hình học và đa ngôn ngữ (tiếng Anh / song ngữ).
- **REQ-17:** Phát triển ứng dụng Mobile Native (iOS/Android), hệ thống tài khoản và tích hợp LMS.

---

> [!TIP]
> **Nguyên tắc vận hành v1.0:** Trước khi chạy huấn luyện GRPO (`REQ-08`), bắt buộc phải chạy xong bộ **Unit Test của Parser & Symbolic Verifier (`REQ-04`, `REQ-05`)** để đảm bảo tín hiệu phần thưởng không bị nhiễu hoặc treo tiến trình, đồng thời hoàn tất **Cold-start SFT (`REQ-03`)** để mô hình ổn định tiếng Việt và định dạng `<think>...</think>`. Chỉ mở rộng sang **TIR (`REQ-06`)** hay **Demo Web (`REQ-13`)** sau khi vòng lặp **Must-Have** đã cho kết quả đối chứng dương rõ rệt.
