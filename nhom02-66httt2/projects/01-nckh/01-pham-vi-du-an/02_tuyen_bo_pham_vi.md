# 02. Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`Vinh, My, Luân, Lập, Hoàng`)
- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Đề tài:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu*
- **Phiên bản mục tiêu:** `v1.0` (MVP bàn giao cuối môn học)
- **Người phụ trách tài liệu:** Nguyễn Hữu Luân
- **Tài liệu liên kết:**
  - [`01_tong_quan_va_muc_tieu.md`](./01_tong_quan_va_muc_tieu.md)
  - [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md)
  - [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md)
  - [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md)
  - [`tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md)

---

## 1. Mục Đích Tài Liệu & Đường Cơ Sở Phạm Vi

Tài liệu **Tuyên bố phạm vi dự án (`02_tuyen_bo_pham_vi.md`)** khóa ranh giới chính thức cho phiên bản `v1.0` dựa trên bảng phân loại MoSCoW tại [`phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md). Cùng với [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md) và [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md), tài liệu này tạo thành **Đường cơ sở phạm vi (Scope Baseline)** nhằm:

1. Liệt kê **18 sản phẩm bàn giao (`DEL-01` → `DEL-18`)** ánh xạ trực tiếp với 18 gói WBS và các mã MoSCoW (`PV`, `CN`, `HT`, `UI`, `KT`, `QL`).
2. Xác định **Tiêu chí nghiệm thu (Acceptance Criteria)** và các **Cổng kiểm soát (Stage Gates)** kèm phương án dự phòng.
3. Phân định dứt khoát **Trong phạm vi (`In-Scope`)** và **Ngoài phạm vi (`Out-of-Scope` / `Won't-Have`)** để chống phình phạm vi (*Scope Creep*).
4. Ghi nhận **Giả định** và **Ràng buộc quản lý dự án** (nhân lực, học kỳ, GPU `16GB`).

---

## 2. Danh Mục Sản Phẩm Bàn Giao (Deliverables)

Toàn bộ sản phẩm bàn giao của phiên bản `v1.0` được tổ chức theo **06 giai đoạn WBS** (`1.1` → `1.6`):

| Mã SP | Nhóm / Giai đoạn WBS | Sản phẩm bàn giao (Deliverable) | Mã WBS & MoSCoW | Mức ưu tiên | Mô tả đầu ra & Định dạng bàn giao |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **DEL-01** | `1.1` Quản lý dự án & Hạ tầng | Tôn chỉ dự án, Phân tích MoSCoW, Tổng quan & Tuyên bố phạm vi | `1.1.1` (`QL01`) | **Must** | Các tệp `phan_tich_pham_vi_moscow.md`, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md` đồng bộ mục tiêu MVP `v1.0`. |
| **DEL-02** | `1.1` Quản lý dự án & Hạ tầng | WBS, Lịch Gantt/Milestones, RACI, Bảng rủi ro & Quy trình thay đổi | `1.1.2` (`QL02`, `QL03`, `QL04`) | **Must** | Các tệp `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, `05_kiem_soat_thay_doi_pham_vi.md`, `danhsachnhom.md`, lịch Gantt và bảng rủi ro. |
| **DEL-03** | `1.1` Quản lý dự án & Hạ tầng | Hạ tầng Git, Kho lưu trữ checkpoint & Môi trường GPU `16GB` | `1.1.3` (`HT01`, `HT02`, `HT04`) | **Must** | Nhánh Git `nhom02-66httt2`, cấu trúc 4 khối (*Dữ liệu, Huấn luyện, Kiểm chứng, Demo*), kho lưu trữ dữ liệu/checkpoint và môi trường GPU `16GB`. |
| **DEL-04** | `1.2` Dữ liệu & Huấn luyện | Bộ dữ liệu Giải tích tiếng Việt chuẩn hóa & Phân chia tập sạch | `1.2.1` (`PV01`, `PV02`, `KT01`, `KT02`, `PV03`) | **Must** *(mở rộng `PV03`: Should)* | Dữ liệu tiếng Việt, công thức LaTeX có đáp án chuẩn cho 3 chủ đề lõi (*Giới hạn, Đạo hàm, Tích phân*), chia tập Huấn luyện / Kiểm thử sạch, không trùng lặp *(thêm Chuỗi số & PTVP nếu ở pha Should)*. |
| **DEL-05** | `1.2` Dữ liệu & Huấn luyện | Mô hình khởi động Cold-start SFT (`1.5B–3B` QLoRA) | `1.2.2` (`CN01`, `CN03`) | **Must** | Script huấn luyện SFT và checkpoint mô hình `1.5B–3B` ổn định tiếng Việt và định dạng trả lời. |
| **DEL-06** | `1.2` Dữ liệu & Huấn luyện | Mô hình sau huấn luyện Học tăng cường GRPO | `1.2.3` (`CN04`) | **Must** | Script/cấu hình huấn luyện GRPO dùng phần thưởng từ SymPy và checkpoint mô hình đã huấn luyện. |
| **DEL-07** | `1.3` Kiểm chứng SymPy | Bộ chấm SymPy & Cơ chế Timeout chống treo | `1.3.1` (`CN02`, `HT03`) | **Must** | Module SymPy kiểm tra đáp án đúng/sai và cơ chế Timeout tự ngắt khi gặp biểu thức phức tạp. |
| **DEL-08** | `1.3` Kiểm chứng SymPy | Bộ kiểm thử đơn vị cho bộ chấm SymPy | `1.3.2` (`KT03`) | **Must** | Bộ test kiểm định độ chính xác của bộ chấm SymPy trên các dạng bài Giải tích trước khi chạy RL. |
| **DEL-09** | `1.3` Kiểm chứng SymPy | Nghiên cứu mở rộng TIR (Sandbox) & Chấm từng bước trung gian | `1.3.3` (`CN05`, `CN06`, `HT07`) | **Could** | Cơ chế LLM tự gọi SymPy trong sandbox cô lập và thử nghiệm chấm điểm bước trung gian *(chỉ làm khi dư thời gian/GPU)*. |
| **DEL-10** | `1.4` Ứng dụng Web Demo | Ứng dụng Web Demo cơ bản (Nhập đề & Hiển thị lời giải) | `1.4.1` (`UI01`, `UI02`) | **Must** | Giao diện Web đơn giản cho phép nhập đề (văn bản/LaTeX) và xem lời giải từng bước tiếng Việt *(có thể phát triển song song bằng dữ liệu Mock)*. |
| **DEL-11** | `1.4` Ứng dụng Web Demo | Hiển thị công thức KaTeX/MathJax & Báo đúng/sai bài mẫu | `1.4.2` (`UI03`, `UI04`) | **Should** | Tích hợp hiển thị công thức toán chuẩn đẹp và đối chiếu đúng/sai bài mẫu (hoặc kiểm tra ngược dạng hỗ trợ). |
| **DEL-12** | `1.4` Ứng dụng Web Demo | Đóng gói Docker cho môi trường chạy Demo | `1.4.3` (`HT06`) | **Should** | `Dockerfile` / `docker-compose` giúp dựng và chạy lại bản Demo ổn định trên máy khác. |
| **DEL-13** | `1.4` Ứng dụng Web Demo | Tiện ích mở rộng Demo & Tăng tốc phản hồi | `1.4.4` (`UI05`, `UI06`, `UI07`, `HT08`) | **Could** | Danh sách bài mẫu chọn nhanh, lưu lịch sử kèm DB đơn giản, giới hạn lượt hỏi (Rate limit) và tối ưu tốc độ phản hồi. |
| **DEL-14** | `1.5` Kiểm thử & Đánh giá | Báo cáo kiểm thử tích hợp toàn hệ thống | `1.5.1` (`KT04`) | **Must** | Kết quả kiểm thử luồng đầu-cuối *Web ↔ Backend ↔ AI/SymPy* chạy ổn định, không lỗi khi bảo vệ. |
| **DEL-15** | `1.5` Kiểm thử & Đánh giá | Bảng đánh giá đối chứng 3 mốc (`Gốc vs. SFT vs. RL + SymPy`) | `1.5.2` (`KT05`) | **Must** | Số liệu `Pass@1` đối chứng 3 mốc trên tập kiểm thử sạch để kết luận mức đạt KPI (`+5%..+10%`) hoặc kích hoạt phương án dự phòng. |
| **DEL-16** | `1.5` Kiểm thử & Đánh giá | Nhật ký/Biểu đồ Reward curve & Phân tích lỗi | `1.5.3` (`HT05`, `KT06`, `KT07`) | **Should** *(mở rộng `KT07`: Could)* | Biểu đồ quá trình huấn luyện, báo cáo phân tích các dạng lỗi hay mắc *(và thí nghiệm đối chứng mở rộng nếu dư thời gian)*. |
| **DEL-17** | `1.6` Báo cáo & Nghiệm thu | Biên bản họp nhóm, theo dõi tiến độ & Hướng dẫn sử dụng Demo | `1.6.1` (`QL06`, `QL07`) | **Should / Could** | Biên bản họp định kỳ, bảng theo dõi tiến độ (`QL06` — *Should*) và tài liệu hướng dẫn chạy Demo (`QL07` — *Could*). |
| **DEL-18** | `1.6` Báo cáo & Nghiệm thu | Báo cáo tổng kết cuối kỳ & Slide bảo vệ | `1.6.2` (`QL05`) | **Must** | Báo cáo tổng kết môn QLDA CNTT, Slide thuyết trình, biên bản nghiệm thu nội bộ và Pull Request nộp bài. |

---

## 3. Tiêu Chí Nghiệm Thu & Các Cổng Kiểm Soát

### 3.1. Tiêu chí nghiệm thu (Acceptance Criteria)
1. **Nhóm Quản lý dự án (`DEL-01`, `DEL-02`, `DEL-18`):** Đầy đủ bộ hồ sơ QLDA CNTT (Charter, MoSCoW, WBS, Gantt, RACI, Bảng rủi ro, Quy trình thay đổi, Báo cáo, Slide) nằm gọn trong `nhom02-66httt2/`, thông tin nhất quán 100%, 5 thành viên có lịch sử đóng góp rõ ràng.
2. **Nhóm Dữ liệu & Huấn luyện (`DEL-03` → `DEL-06`):** Tập Huấn luyện và Kiểm thử tách biệt hoàn toàn (không trùng lặp); mô hình `1.5B–3B` (QLoRA) hoàn tất SFT và GRPO trên GPU `16GB` với checkpoint được lưu trữ an toàn.
3. **Nhóm Kiểm chứng SymPy (`DEL-07`, `DEL-08`):** Bộ chấm SymPy hoạt động đúng trên các dạng Giới hạn, Đạo hàm, Tích phân, có Timeout chống treo và vượt qua 100% ca kiểm thử trước khi chạy RL.
4. **Nhóm Web Demo & Đánh giá (`DEL-10`, `DEL-14`, `DEL-15`):**
   - Luồng chính (*Nhập đề → Giải từng bước → Hiển thị kết quả*) chạy thông suốt qua kiểm thử tích hợp `Web ↔ Backend ↔ AI/SymPy`.
   - Có bảng đối chứng *Mô hình gốc vs. SFT vs. RL + SymPy* với kỳ vọng `Pass@1` tăng **+5% đến +10%**. Trường hợp chưa đạt mức tăng kỳ vọng do giới hạn GPU/dữ liệu, áp dụng **Phương án dự phòng**: dùng kết quả tốt nhất đạt được kết hợp SymPy và báo cáo phân tích nguyên nhân cụ thể để nghiệm thu đúng hạn.

### 3.2. Các cổng kiểm soát kỹ thuật (Stage Gates)
1. **Cổng 1 (Dữ liệu sạch):** Hoàn thành bộ dữ liệu và chia tập sạch (`1.2.1` — `KT01`, `KT02`) trước khi huấn luyện SFT (`1.2.2`).
2. **Cổng 2 (Bộ chấm SymPy tin cậy):** Hoàn thành bộ chấm SymPy + Timeout và kiểm thử đạt chuẩn (`1.3.1`, `1.3.2` — `CN02`, `HT03`, `KT03`) cùng checkpoint SFT (`1.2.2`) trước khi chạy RL GRPO (`1.2.3`).
3. **Cổng 3 (Khóa xong `Must-Have`):** Hoàn thành luồng chính Web Demo (`1.4.1`), kiểm thử tích hợp (`1.5.1`) và đối chứng 3 mốc (`1.5.2`) trước khi mở rộng sang **Should-Have** và **Could-Have**. *(Riêng giao diện Web `1.4.1` được phát triển song song ngay từ đầu bằng dữ liệu Mock để không bị chờ nhóm AI).*

---

## 4. Ranh Giới Phạm Vi: Trong Phạm Vi (`In-Scope`) & Ngoài Phạm Vi (`Out-of-Scope`)

### 4.1. Trong phạm vi phiên bản `v1.0` (`In-Scope`)
- **Kiến thức & Ngôn ngữ:** Giải các bài toán **Giải tích tiếng Việt**, công thức LaTeX (`PV01`). Lõi bắt buộc: *Giới hạn, Đạo hàm, Tích phân* (`PV02`); mở rộng ưu tiên sau: *Chuỗi số, PTVP cơ bản* (`PV03`).
- **Mô hình & Huấn luyện:** LLM mã nguồn mở cỡ nhỏ (`1.5B`, tối đa `3B` tham số với QLoRA) phù hợp GPU `16GB` (`CN01`); áp dụng Cold-start SFT (`CN03`) và GRPO (`CN04`) với bộ chấm SymPy (`CN02`) có Timeout (`HT03`).
- **Ứng dụng Web Demo:** Giao diện Web đơn giản cho phép nhập đề (văn bản/LaTeX) và xem lời giải từng bước tiếng Việt (`UI01`, `UI02`). Bài mẫu có sẵn đáp án thì SymPy đối chiếu trực tiếp; đề tự nhập thì kiểm tra ngược dạng hỗ trợ hoặc ghi nhận *"Chưa thể kiểm chứng tự động"* (`UI04`).
- **Hồ sơ QLDA CNTT:** Đầy đủ Charter, MoSCoW, WBS/Gantt, RACI, Bảng rủi ro, Quy trình thay đổi, Báo cáo và Slide (`QL01`–`QL06`).

### 4.2. Ngoài phạm vi phiên bản `v1.0` (`Out-of-Scope` — `Won't-Have`)
Các hạng mục sau **không thực hiện trong `v1.0`**, chuyển sang định hướng `v2.0`:

| Mã | Hạng mục loại trừ | Mô tả cụ thể | Lý do loại trừ |
| :---: | :--- | :--- | :--- |
| **`PV04`** | **Môn toán khác** | Không làm Đại số tuyến tính, Xác suất thống kê, Hình học. | Phạm vi quá rộng so với 1 học kỳ. |
| **`PV05`** | **Hỗ trợ đa ngôn ngữ** | Không hỗ trợ tiếng Anh thuần hoặc song ngữ. | Không thuộc mục tiêu `v1.0`. |
| **`CN07`** | **Huấn luyện quy mô lớn** | Không tự huấn luyện từ đầu (Pre-training) và không dùng mô hình `> 3B–7B` tham số. | Vượt quá tài nguyên GPU `16GB` của nhóm sinh viên. |
| **`HT09`** | **Hạ tầng chịu tải cao** | Không thiết kế hệ thống chịu tải nhiều người dùng đồng thời. | Chưa phải sản phẩm thương mại hóa. |
| **`UI08`** | **Vẽ đồ thị 2D/3D** | Không xây dựng đồ thị tương tác 2D/3D nặng. | Tốn công sức UI, không phải trọng tâm đề tài. |
| **`UI09`** | **Nhận diện ảnh / chữ viết tay** | Không làm Math OCR cho ảnh chụp hay chữ viết tay. | Là một bài toán thị giác máy tính riêng biệt. |
| **`UI10`** | **Tính năng thương mại** | Không làm đăng nhập/phân quyền, thanh toán, Mobile App (iOS/Android), tích hợp LMS. | Không phục vụ mục tiêu học thuật của `v1.0`. |
| **`QL08`** | **Công bố bài báo khoa học** | Không viết và gửi xuất bản bài báo khoa học. | Vượt ngoài yêu cầu của môn học QLDA CNTT. |

---

## 5. Giả Định (Assumptions) Và Ràng Buộc (Constraints)

### 5.1. Giả định
1. Nhóm tiếp cận được GPU miễn phí hoặc thuê ngắn hạn mức `16GB VRAM` đủ chạy thử nghiệm `1.5B–3B` QLoRA.
2. Nguồn bài toán Giải tích tiếng Việt có sẵn đáp án chuẩn để xây dựng tập Huấn luyện và Kiểm thử.
3. Nhóm UI/Web và nhóm AI/SymPy phối hợp tốt thông qua dữ liệu giả lập (Mock) và quy ước giao diện dữ liệu chung.

### 5.2. Ràng buộc quản lý dự án (Cứng)
1. **Thời gian & Nhân lực:** Thực hiện gói gọn trong **1 học kỳ** bởi **5 sinh viên** (phân vai PM/BA, Data/AI, Hạ tầng/Backend, Frontend/QA).
2. **Tài nguyên GPU:** GPU khoảng `16GB VRAM` có giới hạn thời gian phiên chạy, bắt buộc tối ưu bộ nhớ và lưu checkpoint thường xuyên (`HT01`, `HT04`).
3. **Thứ tự ưu tiên & Cắt giảm:** Hoàn thành toàn bộ **Must-Have** rồi mới đến **Should-Have**, **Could-Have**. Nếu trễ lịch Gantt hoặc thiếu GPU, cắt **Could-Have** trước rồi đến **Should-Have**, giữ nguyên **Must-Have** để đảm bảo nghiệm thu đúng hạn.
4. **Quy chuẩn Git môn học:** Toàn bộ tệp nằm trong `nhom02-66httt2/` trên nhánh `nhom02-66httt2`, không đẩy trực tiếp lên `main` và không commit file checkpoint nặng vi phạm `.gitignore`.

---

## 6. Cơ Sở Kiểm Soát Thay Đổi
Mọi đề xuất thêm/bớt hạng mục, thay đổi mức MoSCoW hoặc điều chỉnh lịch Gantt phải đi qua quy trình Change Request tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md) và cập nhật đồng bộ sang [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md) và [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md).
