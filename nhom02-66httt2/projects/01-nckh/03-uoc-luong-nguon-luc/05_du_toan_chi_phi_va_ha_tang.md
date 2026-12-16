# 05. Dự Toán Chi Phí, Hạ Tầng Tính Toán & Tài Nguyên Dữ Liệu

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách tài liệu:** Nguyễn Huy Hoàng (`Hoangde-v` — MSV: `2451160781`)
- **Tài liệu liên kết:**
  - [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md)
  - [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md)
  - [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md)
  - [`04_checklist_kiem_tra_uoc_luong.md`](./04_checklist_kiem_tra_uoc_luong.md)

---

## 1. Định Lượng Hạ Tầng Tính Toán & Thiết Bị (RBS Nhóm 2)

| Hạng mục thiết bị / Cloud | Thông số kỹ thuật | Mục đích sử dụng trong WBS | Định lượng nhu cầu | Chi phí thực tế (VNĐ) |
| :--- | :--- | :--- | :--- | :---: |
| **Laptop cá nhân (5 máy)** | CPU i5/R5+, RAM 8–16 GB, SSD | Code Python, SymPy, Web Demo, Docker, viết hồ sơ (`1.1`, `1.3`, `1.4`, `1.6`) | 5 máy có sẵn | `0` *(tài sản sẵn có)* |
| **Kaggle GPU (Miễn phí)** | NVIDIA P100 / T4x2 (`16 GB VRAM`) | Huấn luyện Cold-start SFT (`1.2.2`), GRPO (`1.2.3`), đánh giá (`1.5.2`) | `30 giờ/tuần × 5 tài khoản` (dư đáp ứng `45–65h` GPU) | `0` |
| **Google Colab Free (Dự phòng 1)** | NVIDIA T4 (`15–16 GB VRAM`) | Chạy thử nghiệm nhanh, sinh mẫu kiểm thử, backup phiên Kaggle | ~`20–30 giờ` phân bổ luân phiên | `0` |
| **Thuê GPU ngắn hạn (Dự phòng 2)** | Vast.ai / RunPod (`RTX 3090/4090` hoặc `T4/A10`) | Chỉ kích hoạt nếu cả Kaggle & Colab đều chạm giới hạn trong tuần cuối | Dự kiến tối đa `20 giờ` (~`8.000đ/giờ`) | `160.000` *(dự phòng)* |
| **Lưu trữ Cloud (Drive / HF Hub)** | Google Drive 15 GB/tài khoản + HF Hub Free | Lưu dataset LaTeX (`~50 MB`) & checkpoint QLoRA (`~15 GB`) | `15–20 GB` | `0` |

---

## 2. Định Lượng Phần Mềm, Công Cụ & Dữ Liệu NCKH (RBS Nhóm 3)

| Thành phần | Công cụ / Nguồn sử dụng | Giấy phép / Giới hạn | Định lượng | Chi phí (VNĐ) |
| :--- | :--- | :--- | :---: | :---: |
| **Quản lý dự án & Mã nguồn** | Git, GitHub, GitHub Projects, Markdown, Mermaid | Miễn phí (Public Repo) | 5 tài khoản GitHub | `0` |
| **Khung AI & Tính toán ký hiệu** | Python 3.10+, PyTorch, Transformers, TRL, Unsloth, SymPy, pytest | Mã nguồn mở (Apache 2.0 / BSD / MIT) | Toàn bộ môi trường | `0` |
| **Web Demo & Đóng gói** | FastAPI, HTML/CSS/JS, KaTeX, SQLite, Docker Desktop | Mã nguồn mở / Miễn phí học thuật | 1 bộ ứng dụng Demo | `0` |
| **Dữ liệu Giải tích tiếng Việt** | Tự biên soạn & chuẩn hóa từ giáo trình/đề thi Giải tích mở; kiểm tra 0% trùng lặp | Hợp pháp cho mục đích học thuật NCKH | ~`400–600` bài toán (`~50 MB` JSONL) | `0` |
| **API LLM bên thứ ba (Tùy chọn)** | Không bắt buộc (dùng mô hình `1.5B–3B` tự huấn luyện); nếu cần chuẩn hóa mẫu nhỏ dùng tier miễn phí | Free tier / Không phụ thuộc API trả phí | `0` token trả phí | `0` |

---

## 3. Dự Toán Ngân Sách Tổng Hợp (RBS Nhóm 4 — Đơn Vị: VNĐ)

Để thực hành chuẩn quy trình lập dự toán CNTT, bảng dưới đây tách bạch **Chi phí trực tiếp sinh viên phải chi trả** và **Chi phí nhân công quy đổi giả định** theo mức tham khảo thực tập sinh/sinh viên NCKH (`50.000 VNĐ/giờ công`), đồng thời tách riêng dòng **Quỹ dự phòng rủi ro (15%)**:

| STT | Hạng mục chi phí | Định lượng / Cơ sở tính | Thành tiền (VNĐ) | Ghi chú |
| :-: | :--- | :--- | :---: | :--- |
| **I** | **Chi phí trực tiếp (Tiền mặt nhóm chi trả)** | | | |
| 1 | Thuê GPU ngắn hạn dự phòng (nếu hết quota Free) | Tối đa `20 giờ` × `8.000 VNĐ/giờ` | `160.000` | Chỉ chi nếu Kaggle/Colab nghẽn |
| 2 | In ấn tài liệu, bìa báo cáo bảo vệ đồ án | ~`3` bản báo cáo + phụ lục | `150.000` | Phục vụ buổi bảo vệ cuối kỳ |
| 3 | Điện, Internet bổ sung & chi phí họp/demo | Ước tính chia đều 5 thành viên | `200.000` | Chi phí vận hành tối thiểu |
| | **Tổng chi phí trực tiếp cơ sở (I)** | | **`510.000`** | **~`102.000 VNĐ/thành viên`** |
| **II** | **Chi phí nhân công quy đổi giả định (Lập dự toán CNTT)** | | | |
| 4 | Nhân lực thực hiện 18 gói WBS (`Baseline PERT E`) | `285.00 giờ công` × `65.000 VNĐ/giờ` *(Fresher IT VN)* | `18.525.000` | Quy đổi giá trị công sức sinh viên |
| **III** | **Tổng chi phí cơ sở (I + II)** | | **`19.035.000`** | |
| **IV** | **Quỹ dự phòng rủi ro (`Contingency Reserve — 15%`)** | | | |
| 5 | Dự phòng trực tiếp (`15% × I`) | `15% × 510.000` | `76.500` | Dự phòng in lại / thêm giờ GPU |
| 6 | Dự phòng nhân công quy đổi (`15% × II` = `42.75 giờ`) | `42.75 giờ` × `65.000 VNĐ/giờ` | `2.778.750` | Tách riêng, không giấu vào PERT |
| | **Tổng dự phòng rủi ro (IV)** | | **`2.855.250`** | |
| **V** | **TỔNG DỰ TOÁN DỰ ÁN (III + IV)** | | **`21.890.250`** | *(Chi phí tiền mặt thực tế: `586.500 VNĐ`)* |

---

## 4. Xác Nhận Tính Khả Thi & Đồng Bộ Số Liệu Hạ Tầng

1. **Khả năng đáp ứng phần cứng:** Mô hình `1.5B–3B` dùng QLoRA 4-bit vận hành vừa ngưỡng `16 GB VRAM` trên Kaggle P100/T4x2 (`150 giờ/tuần` cho 5 tài khoản) và Colab T4, dư đáp ứng tổng nhu cầu ước tính `45–65 giờ` GPU ở giai đoạn `1.2` (`35–50h`) và `1.5` (`10–15h`).
2. **An toàn dữ liệu & checkpoint:** Toàn bộ dataset LaTeX (`~50 MB`) và checkpoint QLoRA (`~15 GB`) được sao lưu định kỳ lên Google Drive / Hugging Face Hub để tránh mất kết quả khi phiên Kaggle/Colab ngắt giữa chừng.
3. **Tính đồng bộ ngân sách:** Tổng nỗ lực `151.00` giờ PERT `E`, quỹ dự phòng `15%` (`22.65` giờ / `1.209.000 VNĐ`) và trần chi phí tiền mặt trực tiếp `586.500 VNĐ` (~`117.300 VNĐ/thành viên`) khớp 100% với tệp `02`, `03` và `04`.

> *Xác nhận rà soát: Hoangde-v — 2026-12-14.*

---

## 5. Đối Chiếu Với Dữ Liệu Thực Tế Thị Trường IT Việt Nam (Giải Trình Đánh Giá)

1. **Giải trình quy mô giờ công `151.00h` so với khung tham chiếu `280 – 550h` (Hệ thống Loại B):**
   - `151.00h` là **giờ công thao tác trực tiếp (`hands-on`)** của 5 sinh viên, **không bao gồm `~45–65 giờ` GPU chạy nền tự động** trên Kaggle/Colab (`1.2.2`, `1.2.3`, `1.5.2`). Nếu tính cả thời gian chạy thực nghiệm GPU và `15%` quỹ dự phòng (`22.65h`), tổng nỗ lực vận hành dự án đạt **`~219–238 giờ`**, phù hợp với quỹ giờ khả dụng thực tế `219.00h` của sinh viên trong 10 tuần học.
   - Nhóm kiểm soát chặt phạm vi `v1.0` bằng cách loại bỏ hoàn toàn `Out-of-Scope` (`PV04–05`, `CN07`, `HT09`, `UI08–10`, `QL08`), sử dụng mô hình cỡ nhỏ `1.5B–3B` QLoRA và tái sử dụng thư viện mã nguồn mở có sẵn (`Unsloth/TRL`, `SymPy`, `FastAPI`, `KaTeX`) thay vì tự xây dựng từ đầu.
2. **Giải trình đơn giá nhân công quy đổi (`50.000 VNĐ/giờ`):**
   - Theo báo cáo lương IT Việt Nam (*ITviec / TopDev*, quy đổi chuẩn `176 giờ/tháng`), mức lương thuần **Fresher Developer / QA** (`7–14 triệu VNĐ/tháng`) tương đương **`40.000 – 80.000 VNĐ/giờ`**. Đơn giá `50.000 VNĐ/giờ` áp dụng trong mục 3 nằm đúng trong vùng Fresher phù hợp với trình độ sinh viên năm 3–4 (không áp đơn giá thương mại/outsourcing `$18–$40/h` hay dự toán phần mềm nội bộ theo Thông tư `04/2020/TT-BTTTT` & Quyết định `671/QĐ-BTTTT`).
3. **Kịch bản dự phòng giới hạn Free Tier (`0 VNĐ`):**
   - Nếu Kaggle/Colab hết quota hoặc nghẽn trong giai đoạn cao điểm (`1.2.3`), nhóm kích hoạt ngay khoản `160.000 VNĐ` thuê GPU ngắn hạn (`Vast.ai/RunPod`, ~`20h`) đã trích sẵn trong mục I và quỹ dự phòng `15%`. Web Demo dùng `FastAPI + HTML/JS` chạy cục bộ qua Docker nên không phụ thuộc API trả phí bên thứ ba.
