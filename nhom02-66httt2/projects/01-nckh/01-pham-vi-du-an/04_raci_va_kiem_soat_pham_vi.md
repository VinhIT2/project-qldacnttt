# 04. Ma Trận RACI Và Cơ Chế Kiểm Soát Phạm Vi (RACI & Scope Control)

- **Tên đề tài:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu (`v1.0`)
- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`Vinh, Hoàng, Luân, My, Lập`)
- **Người phụ trách tài liệu:** Trần Đức Lập
- **Tài liệu liên kết:**
  - [`01_tong_quan_va_muc_tieu.md`](./01_tong_quan_va_muc_tieu.md)
  - [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md)
  - [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md)
  - [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md)
  - [`tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md)

---

## 1. Mục Tiêu Tài Liệu & Quy Ước Vai Trò RACI

Tài liệu này phân công trách nhiệm minh bạch cho **05 thành viên Nhóm 02** trên toàn bộ **18 gói công việc WBS cấp 3 (`1.1.1` → `1.6.2`)** đã định nghĩa tại [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md), đồng thời thiết lập cơ chế kiểm soát phạm vi bám sát bảng **MoSCoW** của dự án.

### 1.1. Quy ước ký hiệu RACI
| Ký hiệu | Vai trò | Ý nghĩa & Quy tắc áp dụng |
| :---: | :--- | :--- |
| **R** | **Responsible** *(Thực hiện)* | Người trực tiếp triển khai công việc. Mỗi gói công việc có **ít nhất 01 `R`**. |
| **A** | **Accountable** *(Chịu trách nhiệm cuối)* | Người kiểm tra, nghiệm thu và chịu trách nhiệm cuối cùng. Mỗi gói công việc chỉ có **duy nhất 01 `A`**. |
| **A/R** | **Accountable & Responsible** | Cá nhân vừa trực tiếp thực hiện chính, vừa chịu trách nhiệm phê duyệt đầu ra của gói việc đó. |
| **C** | **Consulted** *(Tham vấn)* | Người được trao đổi chuyên môn hoặc phối hợp kiểm tra giao diện dữ liệu/kỹ thuật trước khi chốt đầu ra. |
| **I** | **Informed** *(Được thông báo)* | Người được cập nhật tiến độ và kết quả sau khi gói việc hoàn thành hoặc có thay đổi. |

### 1.2. Danh sách thành viên tham gia ma trận
1. **Vinh** — Bùi Quang Vinh *(PM / Nhóm trưởng)*
2. **Hoàng** — Nguyễn Huy Hoàng *(Hạ tầng / Frontend)*
3. **Luân** — Nguyễn Hữu Luân *(BA / Data & Đánh giá)*
4. **My** — Hà Thị My *(AI SFT & Theo dõi tiến độ)*
5. **Lập** — Trần Đức Lập *(Backend / QA SymPy)*

---

## 2. Ma Trận RACI Theo Gói Công Việc WBS (`1.1.1` → `1.6.2`)

| Mã WBS | Tên gói công việc (Work Package) | DEL / Mã MoSCoW | Mức MoSCoW | Vinh | Hoàng | Luân | My | Lập |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.1.1`** | Tôn chỉ dự án, Phân tích MoSCoW, Tổng quan & Tuyên bố phạm vi | `DEL-01` (`QL01`) | **Must** | **A** | C | **R** | **R** | C |
| **`1.1.2`** | Lập WBS, Gantt/Milestones, RACI, Bảng rủi ro & Quy trình CR | `DEL-02` (`QL02–04`) | **Must** | **A/R** | C | C | C | **R** |
| **`1.1.3`** | Thiết lập Git, kiến trúc 4 khối, lưu trữ checkpoint & GPU `16GB` | `DEL-03` (`HT01–02,04`) | **Must** | **A** | **R** | I | C | C |
| **`1.2.1`** | Dữ liệu Giải tích tiếng Việt LaTeX & Chia tập sạch *(mở rộng `PV03`)* | `DEL-04` (`PV01–03,KT01–02`) | **Must** *(PV03: Should)* | C | **R** | **A/R** | C | C |
| **`1.2.2`** | Huấn luyện khởi động Cold-start SFT (`1.5B–3B` QLoRA) | `DEL-05` (`CN01,CN03`) | **Must** | **A** | C | I | **R** | I |
| **`1.2.3`** | Huấn luyện Học tăng cường GRPO với SymPy | `DEL-06` (`CN04`) | **Must** | **A/R** | I | C | C | I |
| **`1.3.1`** | Xây dựng bộ chấm SymPy & cơ chế Timeout chống treo | `DEL-07` (`CN02,HT03`) | **Must** | I | C | C | I | **A/R** |
| **`1.3.2`** | Kiểm thử bộ chấm SymPy trước khi chạy RL | `DEL-08` (`KT03`) | **Must** | **A** | C | I | I | **R** |
| **`1.3.3`** | Nghiên cứu mở rộng TIR (Sandbox) & Chấm từng bước trung gian | `DEL-09` (`CN05–06,HT07`) | **Could** | **A** | C | I | **R** | C |
| **`1.4.1`** | Giao diện Web Demo cơ bản: Nhập đề & Xem lời giải từng bước | `DEL-10` (`UI01–02`) | **Must** | I | **A/R** | C | I | C |
| **`1.4.2`** | Hiển thị công thức KaTeX/MathJax & Báo đúng/sai SymPy | `DEL-11` (`UI03–04`) | **Should** | I | **A/R** | I | C | C |
| **`1.4.3`** | Đóng gói Docker cho môi trường chạy Demo | `DEL-12` (`HT06`) | **Should** | **A** | **R** | I | I | C |
| **`1.4.4`** | Tiện ích Demo: Bài mẫu, Lịch sử, Rate limit & Tăng tốc phản hồi | `DEL-13` (`UI05–07,HT08`) | **Could** | I | **A/R** | I | C | C |
| **`1.5.1`** | Kiểm thử tích hợp toàn hệ thống (`Web ↔ Backend ↔ AI/SymPy`) | `DEL-14` (`KT04`) | **Must** | **A** | **R** | **R** | I | **R** |
| **`1.5.2`** | Đánh giá đối chứng 3 mốc (`Gốc vs. SFT vs. RL + SymPy`) & KPI | `DEL-15` (`KT05`) | **Must** | **A** | I | **R** | C | C |
| **`1.5.3`** | Nhật ký/Biểu đồ Reward curve, Phân tích lỗi & Đối chứng mở rộng | `DEL-16` (`HT05,KT06–07`) | **Should** *(KT07: Could)* | C | I | C | **R** | **A/R** |
| **`1.6.1`** | Biên bản họp nhóm, theo dõi tiến độ & Hướng dẫn sử dụng Demo | `DEL-17` (`QL06–07`) | **Should / Could** | C | C | C | **A/R** | I |
| **`1.6.2`** | Báo cáo tổng kết cuối kỳ, Slide bảo vệ & Hồ sơ nộp QLDA | `DEL-18` (`QL05`) | **Must** | **A/R** | **R** | **R** | **R** | **R** |

---

## 3. Thống Kê Phân Bổ Vai Trò & Phối Hợp Liên Khối

### 3.1. Thống kê tải công việc trên 18 gói WBS
| Thành viên | Số gói giữ `A` *(gồm `A/R`)* | Số gói trực tiếp `R` *(gồm `A/R`)* | Số gói tham vấn `C` | Số gói nhận tin `I` | Mảng trọng tâm phụ trách |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Vinh** *(PM)* | **11** | **3** | 3 | 4 | Điều phối chung, Gantt/Rủi ro/CR (`05`), Huấn luyện GRPO (`1.2.3`), Báo cáo tổng kết |
| **Hoàng** | **3** | **8** | 7 | 3 | Hạ tầng Git/GPU (`1.1.3`), Web Demo, KaTeX, Docker & Tiện ích (`1.4.1`–`1.4.4`), Kiểm thử tích hợp |
| **Luân** | **1** | **5** | 6 | 7 | Tuyên bố phạm vi (`02`), Dữ liệu & chia tập sạch (`1.2.1`), Đối chứng 3 mốc (`1.5.2`), Kiểm thử tích hợp |
| **My** | **1** | **6** | 7 | 5 | WBS (`03`), Cold-start SFT (`1.2.2`), Reward curve (`1.5.3`), Biên bản họp & Hướng dẫn Demo (`1.6.1`) |
| **Lập** | **2** | **6** | 9 | 3 | RACI (`04`), Bộ chấm SymPy + Timeout & Kiểm thử (`1.3.1`, `1.3.2`), Phân tích lỗi (`1.5.3`) |
| **Tổng cộng** | **18** *(1 `A`/gói)* | **28** | **32** | **22** | Bao phủ 100% 4 khối kiến trúc & hồ sơ QLDA CNTT |

### 3.2. Các điểm phối hợp (`C`) trọng yếu
1. **Dữ liệu (`1.2.1`) ↔ SymPy (`1.3.1`):** `Luân`, `Hoàng` thống nhất định dạng đề bài/đáp án LaTeX với `Lập` để bộ chấm SymPy bóc tách chính xác.
2. **Web Demo (`1.4.1`) ↔ AI/SymPy (`1.2.3`, `1.3.1`):** `Hoàng` thống nhất cấu trúc JSON đầu vào/đầu ra với `Vinh`, `Lập` để phát triển Web Demo song song bằng dữ liệu Mock mà không phải chờ huấn luyện xong.
3. **SFT (`1.2.2`) ↔ SymPy (`1.3.2`) ↔ GRPO (`1.2.3`):** `My`, `Lập`, `Vinh` rà soát chéo trước khi chạy RL trên GPU `16GB` để tránh lỗi format hoặc treo tiến trình.

---

## 4. Cơ Chế Kiểm Soát Phạm Vi Dự Án (Scope Control)

### 4.1. Xác minh phạm vi qua 3 Cổng kiểm soát (Stage Gates)
| Cổng kiểm soát | Điều kiện đầu vào bắt buộc | Người thực hiện (`R`) | Người phê duyệt (`A`) |
| :--- | :--- | :---: | :---: |
| **Cổng 1:** Trước khi chạy SFT (`1.2.2`) | Hoàn thiện bộ dữ liệu LaTeX (`PV01`, `PV02`, `KT01`) và chia tập sạch 0% trùng lặp (`KT02`). | Luân, Hoàng | **Vinh** |
| **Cổng 2:** Trước khi chạy GRPO (`1.2.3`) | Bộ chấm SymPy + Timeout (`CN02`, `HT03`) đạt 100% ca kiểm thử (`KT03`) và có checkpoint SFT (`CN03`). | Lập, My | **Vinh** |
| **Cổng 3:** Trước khi mở `Should / Could-Have` | Hoàn thành luồng chính Web Demo (`UI01`, `UI02`), kiểm thử tích hợp (`KT04`) và bảng đối chứng 3 mốc (`KT05`). | Toàn nhóm | **Vinh** |

### 4.2. Nguyên tắc phòng ngừa phình phạm vi (Scope Creep Prevention)
1. **Giữ chặt trần phạm vi `v1.0`:**
   - Chỉ tập trung Giải tích tiếng Việt (`1.5B–3B` QLoRA trên GPU `16GB`).
   - Từ chối mặc định các hạng mục `Won't-Have` (`PV04` môn toán khác, `PV05` đa ngôn ngữ, `CN07` pre-train/`>3B–7B`, `HT09` chịu tải cao, `UI08` đồ thị 2D/3D, `UI09` Math OCR, `UI10` Auth/Mobile/LMS, `QL08` bài báo khoa học).
2. **Cắt giảm chủ động khi trễ lịch Gantt:**
   - Trong họp tuần, `Vinh` đối chiếu tiến độ với bảng MoSCoW. Nếu thiếu GPU hoặc trễ tiến độ, kích hoạt cắt giảm **Could-Have** trước, tiếp đến **Should-Have**, giữ nguyên **Must-Have** và **Phương án dự phòng** để nghiệm thu đúng hạn.
3. **Liên kết quy trình Change Request:**
   - Mọi thay đổi gói WBS, mức MoSCoW hoặc phân công RACI phải đi qua quy trình 6 bước tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md) và cập nhật đồng bộ 3 tệp `02`, `03`, `04`.
