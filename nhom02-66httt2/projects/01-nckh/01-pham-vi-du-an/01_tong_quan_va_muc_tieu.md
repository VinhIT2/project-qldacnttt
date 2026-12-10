# 01. Tổng Quan Dự Án Và Mục Tiêu (Project Overview & Objectives)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`Vinh, Hoàng, Luân, My, Lập`)
- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cường
- **Đề tài:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu*
- **Phiên bản mục tiêu:** `v1.0` (MVP bàn giao cuối môn học)
- **Người phụ trách tài liệu:** Nguyễn Huy Hoàng
- **Tài liệu liên kết:**
  - [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md)
  - [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md)
  - [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md)
  - [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md)
  - [`tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md)
  - [`danhsachnhom.md`](../../../danhsachnhom.md)

---

## 1. Thông Tin Chung Về Dự Án

| Hạng mục | Nội dung xác lập cho phiên bản `v1.0` |
| :--- | :--- |
| **Tên đề tài** | **Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu** |
| **Loại hình dự án** | Dự án Quản lý CNTT: xây dựng hệ thống Web Demo giải toán Giải tích tiếng Việt tích hợp mô hình AI (RL + SymPy) kèm bộ hồ sơ quản lý dự án |
| **Ngôn ngữ & Chủ đề** | **Tiếng Việt**, công thức chuẩn **LaTeX** (`PV01`). Cốt lõi: **Giới hạn, Đạo hàm, Tích phân** (`PV02` — *Must*); mở rộng ưu tiên sau: **Chuỗi số, Phương trình vi phân cơ bản** (`PV03` — *Should*) |
| **Mô hình & Tài nguyên** | LLM mã nguồn mở cỡ nhỏ **`1.5B`, tối đa `3B` tham số** với QLoRA (`CN01`) chạy trên GPU miễn phí/thuê ngắn hạn khoảng **`16GB VRAM`** (`HT01`) |
| **Người dùng mục tiêu** | Sinh viên học Giải tích; Giảng viên đánh giá đồ án môn Quản lý dự án CNTT |
| **Kiến trúc hệ thống** | Tách 4 khối rõ ràng: **Dữ liệu — Huấn luyện — Kiểm chứng — Demo** (`HT02`) |

---

## 2. Vấn Đề, Mục Tiêu & Tiêu Chí Thành Công

### 2.1. Vấn đề đặt ra
Các Mô hình ngôn ngữ lớn (LLM) hiện nay khi giải toán Giải tích tiếng Việt thường gặp ba hạn chế chính: tính toán sai hoặc nhầm bước biến đổi, bỏ qua bước trung gian, và bị lẫn ngôn ngữ (tiếng Anh/tiếng Trung). Trong khi đó, công cụ tính toán ký hiệu như **SymPy** kiểm chứng đúng/sai chính xác nhưng không tự đọc hiểu đề bài tiếng Việt.

### 2.2. Mục tiêu dự án & Tiêu chí nghiệm thu (KPI)
- **Mục tiêu tổng quát:** Xây dựng hệ thống Web giải toán Giải tích tiếng Việt từng bước; nâng cao độ chính xác lập luận của LLM bằng Học tăng cường (RL — thuật toán GRPO) kết hợp bộ chấm SymPy để kiểm chứng đúng/sai.
- **Tiêu chí nghiệm thu (KPI):**
  1. Luồng chính (*Nhập đề → Giải từng bước → Hiển thị kết quả*) trên ứng dụng Web Demo chạy thông suốt.
  2. Độ chính xác (`Pass@1`) sau huấn luyện RL kỳ vọng tăng tối thiểu **+5% đến +10%** so với mô hình gốc trên tập kiểm thử Giải tích tiếng Việt.
  3. Hoàn thiện đầy đủ bộ hồ sơ quản lý dự án (Charter, WBS, Gantt, RACI, Quản lý rủi ro, Slide bảo vệ).
- **Phương án dự phòng:** Nếu RL chưa tăng độ chính xác như kỳ vọng do giới hạn GPU hoặc dữ liệu, nhóm sử dụng kết quả tốt nhất đạt được (từ SFT/RL) kết hợp bộ kiểm chứng SymPy và báo cáo phân tích nguyên nhân cụ thể để vẫn nghiệm thu đúng hạn.

---

## 3. Mục Tiêu Dự Án Theo Tiêu Chí SMART

| Mã MT | Mục tiêu cụ thể (Specific) | Chỉ số đo lường (Measurable) | Tính khả thi (Achievable) | Mức độ phù hợp (Relevant) | Thời hạn (Time-bound) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OBJ-01** | **Hoàn thiện bộ dữ liệu Giải tích tiếng Việt & chia tập sạch** (`KT01`, `KT02`, `PV01`, `PV02`) | Bộ dữ liệu JSON/JSONL chuẩn LaTeX có đáp án chuẩn, bao phủ 3 chủ đề lõi (*Giới hạn, Đạo hàm, Tích phân*); tỷ lệ trùng lặp giữa tập Huấn luyện và Kiểm thử bằng **0%**. | Nguồn bài toán Giải tích phổ biến; phân công rõ ràng (`Luân`, `Hoàng`) để biên soạn và làm sạch. | Đầu vào bắt buộc cho cả huấn luyện mô hình và đánh giá công bằng. | Hoàn thành tại **Cổng 1** trước khi chạy SFT. |
| **OBJ-02** | **Hoàn thiện bộ chấm SymPy & cơ chế Timeout được kiểm thử** (`CN02`, `HT03`, `KT03`) | Bộ chấm SymPy tích hợp Timeout chống treo và **đạt 100% pass** các ca kiểm thử chuẩn trước khi đưa vào huấn luyện RL. | SymPy hỗ trợ tốt các dạng Giải tích cốt lõi; tách khối độc lập để `Lập` xây dựng và kiểm thử. | Đảm bảo tín hiệu thưởng RL không bị nhiễu hoặc làm treo hệ thống. | Hoàn thành tại **Cổng 2** trước khi chạy RL. |
| **OBJ-03** | **Huấn luyện thành công mô hình SFT & GRPO trong giới hạn `16GB VRAM`** (`CN01`, `CN03`, `CN04`, `HT01`) | Hoàn tất khởi động SFT (cố định tiếng Việt & định dạng) và huấn luyện GRPO trên mô hình `1.5B–3B` (QLoRA) với lưu checkpoint định kỳ, không sập phiên GPU. | Sử dụng mô hình `1.5B–3B` với QLoRA phù hợp hoàn toàn với GPU `16GB VRAM`. | Hiện thực hóa lõi công nghệ của đề tài trong đúng giới hạn tài nguyên. | Hoàn thành trong pha **Must-Have** của `v1.0`. |
| **OBJ-04** | **Xây dựng Web Demo chạy thông suốt luồng chính & Kiểm thử tích hợp** (`UI01`, `UI02`, `KT04`) | Giao diện Web cho phép nhập đề (văn bản/LaTeX) và hiển thị lời giải từng bước tiếng Việt; kiểm thử tích hợp *Web ↔ Backend ↔ AI/SymPy* không lỗi. | Nhóm UI (`Hoàng`) phát triển song song bằng dữ liệu giả lập (Mock) để không chờ nhóm AI. | Sản phẩm trực quan bắt buộc để trình diễn và nghiệm thu cuối kỳ. | Hoàn thành tích hợp trước khi bảo vệ đồ án. |
| **OBJ-05** | **Đánh giá đối chứng đạt KPI & hoàn thiện các hạng mục `Should-Have`** (`KT05`, `HT05`, `HT06`, `UI03`, `UI04`, `KT06`) | Có bảng đối chứng *Mô hình gốc vs. SFT vs. RL + SymPy* (`Pass@1` kỳ vọng tăng `+5%..+10%`), biểu đồ reward curve, KaTeX, báo đúng/sai bài mẫu và Docker đóng gói. | Các phần `Should-Have` (`PV03`, `HT05`, `HT06`, `UI03`, `UI04`, `KT06`) chỉ triển khai sau khi xong `Must-Have`. | Tăng tính thuyết phục khi báo cáo và trải nghiệm khi bảo vệ đồ án. | Triển khai sau khi khóa xong nhóm **Must-Have**. |
| **OBJ-06** | **Tuân thủ đầy đủ chuẩn Quản lý dự án CNTT** (`QL01` → `QL06`) | Đủ bộ hồ sơ (Charter, WBS, Gantt, RACI, Rủi ro, Biên bản họp, Báo cáo, Slide) trong `nhom02-66httt2/`, **5/5 thành viên** có đóng góp minh bạch trên Git. | Quy trình Git, WBS, RACI và kiểm soát thay đổi được chốt từ đầu học kỳ. | Đáp ứng trực tiếp yêu cầu nghiệm thu môn học QLDA CNTT. | Xuyên suốt 1 học kỳ đến hạn nộp cuối kỳ. |

---

## 4. Sản Phẩm Bàn Giao Chính (Core Deliverables)

Dựa trên bảng phân loại MoSCoW và cây WBS 3 cấp (`1.1` → `1.6`), các sản phẩm của phiên bản `v1.0` gồm **04 nhóm**:

1. **Bộ hồ sơ Quản lý dự án CNTT (`Must-Have` — `QL01` → `QL05`):** Tôn chỉ dự án, phân tích MoSCoW, Tuyên bố phạm vi, WBS & Gantt/Milestones, Ma trận RACI, Bảng quản lý rủi ro, Quy trình kiểm soát thay đổi, Báo cáo tổng kết và Slide bảo vệ *(kèm Biên bản họp nhóm `QL06` — Should, Hướng dẫn Demo `QL07` — Could)*.
2. **Dữ liệu & Mô hình AI đã huấn luyện (`Must-Have` — `KT01`, `KT02`, `CN01` → `CN04`):** Bộ dữ liệu Giải tích tiếng Việt đã chia tập sạch; mô hình `1.5B–3B` sau huấn luyện SFT và RL (GRPO) kèm kho lưu trữ checkpoint (`HT04`).
3. **Bộ kiểm chứng SymPy & Kết quả thực nghiệm (`Must-Have` — `CN02`, `HT03`, `KT03`, `KT05`):** Bộ chấm SymPy có Timeout và bộ test kiểm định; bảng số liệu đối chứng *Mô hình gốc vs. SFT vs. RL + SymPy* *(kèm biểu đồ reward curve `HT05`, phân tích lỗi `KT06` — Should)*.
4. **Ứng dụng Web Demo (`Must-Have` — `UI01`, `UI02`, `KT04`):** Giao diện Web nhập đề, hiển thị lời giải từng bước tiếng Việt và kiểm thử tích hợp thông suốt *(kèm KaTeX `UI03`, báo đúng/sai bài mẫu `UI04`, Docker `HT06` — Should; bài mẫu, lịch sử, rate limit, tăng tốc — Could)*.

---

## 5. Danh Sách Các Bên Liên Quan (Stakeholders)

### 5.1. Stakeholders bên ngoài nhóm thực hiện
| STT | Bên liên quan | Vai trò | Mối quan tâm & Kỳ vọng chính | Mức ảnh hưởng / Quan tâm | Kênh tương tác |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | **TS. Đỗ Oanh Cường** | Giảng viên hướng dẫn / Chủ nhiệm học phần QLDACNTT / Phê duyệt thay đổi Mức 3 (`CCB`) | Đề tài đi đúng hướng QLDA CNTT, quản lý phạm vi/rủi ro chặt chẽ, sản phẩm MVP chạy thông suốt và 5 thành viên đóng góp minh bạch. | Rất cao / Rất cao | Trao đổi trên lớp, GitHub PR; phê duyệt trực tiếp/email với thay đổi Mức 3. |
| 2 | **Sinh viên học Giải tích** | Người dùng thử nghiệm bản Demo (`v1.0`) | Nhập đề dễ dàng, lời giải từng bước bằng tiếng Việt dễ hiểu, công thức rõ ràng và có kiểm chứng đúng/sai. | Trung bình / Trung bình | Dùng thử giao diện Web Demo khi nghiệm thu. |

### 5.2. Stakeholders nội bộ nhóm thực hiện (Nhóm 02 — Lớp `66HTTT2`)
| STT | Họ và Tên | Mã SV | Lớp | Vai trò dự án | Mảng phụ trách trọng tâm (theo WBS & RACI) | Email liên hệ |
| :-: | :--- | :---: | :---: | :--- | :--- | :--- |
| 1 | **Bùi Quang Vinh** | `2451160852` | `66HTTT2` | **PM / Nhóm trưởng** *(AI/RL Lead)* | Điều phối chung, Gantt/Rủi ro & Kiểm soát thay đổi (`05`); Huấn luyện **GRPO** (`1.2.3`); Tổng hợp báo cáo tổng kết (`1.6.2`). | `vinhbuidz2k6@gmail.com` |
| 2 | **Nguyễn Huy Hoàng** | `2451160781` | `66HTTT2` | **Hạ tầng / Frontend** | Tổng quan (`01`); Git, lưu trữ & GPU (`1.1.3`); Giao diện **Web Demo**, KaTeX & Docker (`1.4.1`–`1.4.4`). | `Hoangbknk241@gmail.com` |
| 3 | **Nguyễn Hữu Luân** | `2451160808` | `66HTTT2` | **BA / Data & Đánh giá** | Tuyên bố phạm vi (`02`); Dữ liệu Giải tích & chia tập sạch (`1.2.1`); Kiểm thử tích hợp & Đánh giá đối chứng (`1.5.1`, `1.5.2`). | `nguyenluan03042006@gmail.com` |
| 4 | **Hà Thị My** | `2451160812` | `66HTTT2` | **AI (SFT) & Theo dõi** | WBS (`03`); Huấn luyện **Cold-start SFT** (`1.2.2`); Nhật ký/Biểu đồ huấn luyện (`1.5.3`); Biên bản họp & Hướng dẫn Demo (`1.6.1`). | `hamy14122006@gmail.com` |
| 5 | **Trần Đức Lập** | `2251172404` | `64KTPM2` | **Backend / QA (SymPy)** | Ma trận RACI (`04`); Bộ chấm **SymPy + Timeout** & Kiểm thử SymPy (`1.3.1`, `1.3.2`); Phân tích lỗi (`1.5.3`). | `lapdz1969@gmail.com` |

---

## 6. Nguyên Tắc Liên Kết Tài Liệu
Tài liệu này xác lập mục tiêu, KPI và các bên liên quan, làm căn cứ trực tiếp cho:
- Ranh giới `In-Scope` / `Out-of-Scope` và tiêu chí nghiệm thu tại [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md);
- Phân rã gói công việc WBS 3 cấp tại [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md);
- Ma trận trách nhiệm `RACI` tại [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md);
- Quy trình kiểm soát thay đổi phạm vi tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md).
