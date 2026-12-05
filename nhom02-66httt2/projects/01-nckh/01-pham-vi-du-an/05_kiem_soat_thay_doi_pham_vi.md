# 05. Quy Trình Kiểm Soát Thay Đổi Phạm Vi Dự Án (Scope Change Control)

- **Tên đề tài NCKH:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu (`v1.0`)
- **Nhóm thực hiện:** Nhóm 02 — Lớp 66HTTT2 (Vinh, My, Luân, Lập, Hoàng)
- **Người phụ trách tài liệu:** Bùi Quang Vinh (Nhóm trưởng)
- **Tài liệu liên kết:**
  - `01_tong_quan_va_muc_tieu.md`
  - `02_tuyen_bo_pham_vi.md`
  - `03_wbs_phan_ra_cong_viec.md`
  - `04_raci_va_kiem_soat_pham_vi.md`
  - `tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`

---

## 1. Mục tiêu và Nguyên tắc kiểm soát phạm vi

Tài liệu này thiết lập quy trình chuẩn để tiếp nhận, đánh giá tác động, phê duyệt và theo dõi mọi đề xuất thay đổi phạm vi trong suốt quá trình thực hiện đề tài NCKH `v1.0`.

### Mục tiêu cốt lõi
1. **Bảo vệ Đường cơ sở phạm vi (Scope Baseline):** Đảm bảo các sản phẩm bàn giao bám sát bài toán *Giải tích tiếng Việt bằng LLM (`1.5B – 7B`) kết hợp Học tăng cường (GRPO) và Tính toán ký hiệu (SymPy)*.
2. **Phòng ngừa phình phạm vi (Scope Creep):** Ngăn chặn việc tự ý bổ sung các tính năng ngoài phạm vi làm phân tán nguồn lực nhóm hoặc vượt quá giới hạn phần cứng (`1–2 GPU`, mức `24GB – 48GB VRAM/GPU`).
3. **Đảm bảo tính đồng bộ tài liệu:** Mọi thay đổi được duyệt đều phải cập nhật nhất quán giữa `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md` và `04_raci_va_kiem_soat_pham_vi.md`.

---

## 2. Đường cơ sở phạm vi (Scope Baseline) và Ngưỡng bảo vệ theo MoSCoW

Đường cơ sở phạm vi của phiên bản `v1.0` được khóa dựa trên 3 tài liệu gốc (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`) và bảng phân loại **MoSCoW** (`REQ-01` đến `REQ-17`):

| Nhóm MoSCoW | Các hạng mục thuộc nhóm | Chính sách kiểm soát thay đổi tại `v1.0` |
| :--- | :--- | :--- |
| **M — Must-Have** *(Bắt buộc)* | `REQ-01`, `REQ-02`, `REQ-03`, `REQ-04`, `REQ-05`, `REQ-07`, `REQ-08`, `REQ-10` | **Khóa cứng:** Không được cắt bỏ. Mọi điều chỉnh giải pháp kỹ thuật không được làm mất chuỗi đối chứng *Baseline → Cold-start SFT → SFT + RL (GRPO + SymPy)* và các chỉ số `Pass@1`, `Format Compliance Rate`, `SymPy Parse Rate`. |
| **S — Should-Have** *(Nên có)* | `REQ-06` (TIR), `REQ-11` (Ablation & Error Analysis), `REQ-12` (Log/Bảng số liệu), `REQ-13` (Demo Web) | **Kiểm soát có điều kiện:** Chỉ triển khai sau khi vòng lặp **Must-Have** (đặc biệt là Unit Test của `REQ-04`, `REQ-05` và Cold-start SFT `REQ-03`) đã hoàn tất ổn định. Có thể thu hẹp mức độ chi tiết qua Change Request nếu thiếu thời gian. |
| **C — Could-Have** *(Làm thêm)* | `REQ-09` (Process Reward), `REQ-14` (`Quantization` / `vLLM`) | **Linh hoạt cắt giảm:** Được phép tạm hoãn hoặc loại khỏi `v1.0` bằng Change Request mức 2 nếu thời gian hoặc tài nguyên GPU không đáp ứng. |
| **W — Won't-Have** *(Ngoài `v1.0`)* | `REQ-15` (Math OCR), `REQ-16` (Phân môn toán khác / đa ngôn ngữ), `REQ-17` (Mobile Native / LMS) | **Từ chối mặc định trong `v1.0`:** Mọi đề xuất đưa hạng mục này vào `v1.0` đều chuyển sang backlog của `v2.0`, trừ khi có phê duyệt đặc biệt từ Giảng viên hướng dẫn. |

---

## 3. Phân loại mức độ thay đổi và Thẩm quyền phê duyệt (CCB)

| Mức độ | Đặc điểm thay đổi | Ví dụ cụ thể trong đề tài | Thẩm quyền phê duyệt |
| :--- | :--- | :--- | :--- |
| **Mức 1 — Nhỏ (Minor)** | Thay đổi chi tiết kỹ thuật nội bộ trong cùng một gói công việc WBS; **không** đổi Deliverables, **không** trễ mốc tiến độ, **không** tăng chi phí VRAM. | Tinh chỉnh prompt định dạng `<think>...</think>`; bổ sung test case cho bộ Unit Test của SymPy Verifier (`REQ-05`); chọn `Gradio` thay cho `Streamlit` ở `REQ-13`. | **Nhóm trưởng (Vinh)** và thành viên phụ trách gói WBS liên quan thống nhất phê duyệt. |
| **Mức 2 — Trung bình (Moderate)** | Bật/tắt hoặc điều chỉnh phạm vi nhóm `Should-Have` / `Could-Have`; thêm/tách gói công việc WBS cấp 3; điều chỉnh phân công trong ma trận RACI. | Kích hoạt hoặc tạm hoãn `REQ-06` (TIR) / `REQ-09` (Process Reward); đổi framework huấn luyện giữa `TRL`, `veRL`, `Unsloth`; phân bổ lại người phụ trách gói WBS. | **Hội đồng kiểm soát thay đổi cấp nhóm (5 thành viên)** họp rà soát và **Nhóm trưởng** ký duyệt trên phiếu CR. |
| **Mức 3 — Lớn (Major)** | Thay đổi mục tiêu dự án, tiêu chí nghiệm thu của `Must-Have`, vượt giới hạn `1–2 GPU` (`24GB – 48GB VRAM`), mở rộng sang `Out-of-Scope` / `Won't-Have` hoặc đổi hạn nộp. | Bổ sung bài toán Đại số tuyến tính (`REQ-16`) hoặc nhận diện ảnh (`REQ-15`); chuyển sang pre-training hoặc mô hình `> 7B` tham số; thay đổi cấu trúc sản phẩm nộp cuối kỳ. | Nhóm lập báo cáo đánh giá tác động trình **Giảng viên hướng dẫn** xem xét và phê duyệt bằng văn bản/email. |

---

## 4. Quy trình xử lý yêu cầu thay đổi phạm vi (6 bước)

```mermaid
flowchart TD
    B1["1. Đề xuất thay đổi (Lập phiếu CR-XXX)"] --> B2["2. Nhóm trưởng tiếp nhận & Sàng lọc sơ bộ"]
    B2 --> K1{"Thuộc Out-of-Scope / Won't-Have hoặc vượt giới hạn cứng?"}
    K1 -- "Có (không có lý do đặc biệt)" --> R1["Từ chối / Chuyển sang backlog v2.0"]
    K1 -- "Không" --> B3["3. Đánh giá tác động (Phạm vi, WBS, Tiến độ, VRAM, RACI)"]
    B3 --> B4{"4. Phê duyệt theo thẩm quyền (Mức 1 / 2 / 3)"}
    B4 -- "Từ chối" --> R2["Đóng CR (Trạng thái: Rejected) & Ghi Change Log"]
    B4 -- "Phê duyệt" --> B5["5. Thực thi & Cập nhật Scope Baseline (Tệp 02, 03, 04) trên Git"]
    B5 --> B6["6. Nghiệm thu thay đổi & Đóng CR (Trạng thái: Closed)"]
```

### Diễn giải chi tiết từng bước

1. **Bước 1 — Đề xuất thay đổi (Submit Change Request):**  
   Bất kỳ thành viên nào (hoặc theo góp ý của Giảng viên hướng dẫn) khi nhận thấy cần thêm, bớt hoặc điều chỉnh công việc phải điền **Phiếu yêu cầu thay đổi (`CR-XXX`)** theo mẫu ở Mục 5, nêu rõ hạng mục WBS/REQ bị ảnh hưởng và lý do kỹ thuật hoặc khoa học.
2. **Bước 2 — Tiếp nhận & Sàng lọc sơ bộ (Triage):**  
   Nhóm trưởng kiểm tra tính đầy đủ của phiếu `CR` và đối chiếu nhanh với mục **Out-of-Scope** trong `02_tuyen_bo_pham_vi.md`:
   - Nếu đề xuất rơi vào `REQ-15..17` (`Won't-Have`) hoặc đòi hỏi vượt `> 7B` tham số / pre-training từ đầu mà không có sự chấp thuận của Giảng viên, loại bỏ sớm và ghi nhận sang định hướng `v2.0`.
3. **Bước 3 — Đánh giá tác động (Impact Analysis):**  
   Thành viên đề xuất phối hợp cùng thành viên phụ trách module liên quan đánh giá tác động trên 4 chiều:
   - **Phạm vi & WBS:** Cần thêm, sửa hay hủy mã gói công việc nào trong `03_wbs_phan_ra_cong_viec.md`? Tiêu chí nghiệm thu ở `02_tuyen_bo_pham_vi.md` có thay đổi không?
   - **Tiến độ & Đường găng:** Có làm chậm các mốc phụ thuộc cứng (ví dụ hoàn thành `REQ-03` Cold-start SFT và `REQ-05` Unit Test SymPy Verifier trước khi chạy `REQ-08` GRPO) không?
   - **Tài nguyên tính toán & An toàn:** Có vượt ngân sách `24GB – 48GB VRAM/GPU` hoặc làm tăng rủi ro treo tiến trình sandbox SymPy không?
   - **Nhân lực & RACI:** Có làm thay đổi vai trò `R/A/C/I` trong `04_raci_va_kiem_soat_pham_vi.md` không?
4. **Bước 4 — Xem xét và Phê duyệt (Approve / Reject / Defer):**  
   Đưa `CR` ra cấp có thẩm quyền tương ứng (Mức 1, Mức 2 hoặc Mức 3) để ra quyết định: **Chấp thuận (Approved)**, **Hoãn sang giai đoạn sau (Deferred)** hoặc **Từ chối (Rejected)**.
5. **Bước 5 — Thực thi và Cập nhật đồng bộ Scope Baseline:**  
   Khi `CR` được duyệt, thành viên phụ trách thực hiện chỉnh sửa và **cập nhật đồng bộ trên nhánh `nhom02-66httt2`** theo đúng thứ tự:
   - Cập nhật `02_tuyen_bo_pham_vi.md` (nếu đổi Deliverables / In-Scope / Out-of-Scope / Acceptance Criteria).
   - Cập nhật `03_wbs_phan_ra_cong_viec.md` (thêm/điều chỉnh mã WBS và Từ điển WBS).
   - Cập nhật `04_raci_va_kiem_soat_pham_vi.md` (cập nhật ánh xạ RACI tương ứng).
   - Commit lên Git kèm mã `CR` (ví dụ: `docs(nhom02-66httt2): cap nhat pham vi va WBS theo CR-001`) và thông báo để cả nhóm `git pull origin nhom02-66httt2`.
6. **Bước 6 — Xác nhận và Đóng yêu cầu (Verify & Close):**  
   Nhóm trưởng kiểm tra tài liệu hoặc kết quả thực nghiệm sau điều chỉnh đã khớp tiêu chí nghiệm thu hay chưa, sau đó cập nhật trạng thái `Closed` vào **Sổ theo dõi thay đổi (Change Log)**.

---

## 5. Biểu mẫu Phiếu yêu cầu thay đổi phạm vi (Change Request Form)

Khi phát sinh nhu cầu điều chỉnh trong các tuần làm việc tiếp theo, thành viên sao chép mẫu dưới đây để trình duyệt:

```markdown
### PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI (CR-XXX)
- **Ngày đề xuất:** YYYY-MM-DD
- **Người đề xuất:** [Họ tên thành viên]
- **Mức độ thay đổi:** [ ] Mức 1 (Nhỏ)  |  [ ] Mức 2 (Trung bình)  |  [ ] Mức 3 (Lớn)
- **Tài liệu / Mã WBS / Mã REQ liên quan:** [VD: WBS 1.2.3 / REQ-06]

1. **Mô tả nội dung cần thay đổi:**
   [Nêu rõ trạng thái hiện tại theo Baseline và đề xuất thay đổi mới]
2. **Lý do đề xuất:**
   [VD: Thiếu VRAM khi thử nghiệm cấu hình X, hoặc Giảng viên góp ý bổ sung...]
3. **Đánh giá tác động:**
   - **Phạm vi & Tiêu chí nghiệm thu:** [...]
   - **Tiến độ (Số ngày ảnh hưởng):** [...]
   - **Tài nguyên phần cứng (VRAM / Thời gian chạy):** [...]
   - **Phân công RACI:** [...]
4. **Quyết định phê duyệt:**
   - **Trạng thái:** [ ] Approved  |  [ ] Deferred  |  [ ] Rejected
   - **Người phê duyệt & Ngày duyệt:** [Vinh / Nhóm 02 / GVHD — YYYY-MM-DD]
   - **Ghi chú điều kiện kèm theo (nếu có):** [...]
```

---

## 6. Sổ theo dõi thay đổi phạm vi (Change Request Log)

| Mã CR | Ngày đề xuất | Người đề xuất | Hạng mục / WBS liên quan | Tóm tắt thay đổi | Mức độ | Trạng thái | Ngày cập nhật Baseline |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: | :---: |
| `CR-000` | *(Mốc khởi tạo)* | Nhóm 02 | Toàn bộ `v1.0` | Thiết lập và khóa đường cơ sở phạm vi ban đầu cho Nhiệm vụ 01 | Baseline | `Approved` | *(Cập nhật ngày nộp Task 01)* |

*(Các phát sinh `CR-001`, `CR-002`, ... sau Nhiệm vụ 01 sẽ được ghi nối tiếp vào bảng này để phục vụ đối soát khi báo cáo đồ án).*

---

## 7. Cơ chế phòng ngừa phình phạm vi trong vận hành thực tế của nhóm

1. **Cổng kiểm soát giai đoạn (Stage Gate) theo MoSCoW:**  
   Tuyệt đối không mở nhánh code cho `REQ-06` (TIR) hoặc `REQ-13` (Demo Web) khi các thành viên chưa nghiệm thu xong `REQ-03` (Cold-start SFT), bộ Unit Test của `REQ-04` + `REQ-05` (Parser & SymPy Verifier) và kết quả đối chứng cơ bản của `REQ-08` (GRPO).
2. **Kiểm soát phạm vi qua quy trình Git của nhóm:**  
   Mỗi thành viên chỉ thao tác trên gói công việc WBS và tệp được phân công trong `04_raci_va_kiem_soat_pham_vi.md`. Mọi tệp mới nằm ngoài cấu trúc WBS đã thống nhất sẽ không được chấp nhận khi rà soát định kỳ nếu chưa có `CR` được duyệt.
3. **Rà soát phạm vi định kỳ hàng tuần:**  
   Trong buổi họp nhóm hàng tuần, Nhóm trưởng đối chiếu tiến độ thực tế (`Pass@1`, tỷ lệ tuân thủ `<think>...</think>`, mức VRAM tiêu thụ) với Scope Baseline để phát hiện sớm nguy cơ quá tải hoặc lệch mục tiêu đề tài Giải tích tiếng Việt.
