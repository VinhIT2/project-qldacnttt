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

| Hạng mục thiết bị / Cloud | Thông số kỹ thuật | Mục đích sử dụng trong WBS | Định lượng nhu cầu & Giới hạn Free (`0 VNĐ`) | Phương án thay thế nếu hết quota | Chi phí thực tế (VNĐ) |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Laptop cá nhân (5 máy)** | CPU Core i5/R5+, RAM 8–16 GB, SSD, GPU tích hợp (`iGPU` — không dùng train LLM) | Code Python, SymPy, Web Demo, Docker nhẹ, viết hồ sơ (`1.1`, `1.3`, `1.4`, `1.6`) | 5 máy sẵn có (chạy tác vụ CPU/RAM cục bộ) | Chuyển toàn bộ tác vụ GPU sang Kaggle / Colab | `0` *(tài sản sẵn có)* |
| **Kaggle GPU (Miễn phí)** | NVIDIA P100 / T4x2 (`16 GB VRAM`) | Huấn luyện Cold-start SFT (`1.2.2`), GRPO (`1.2.3`), đánh giá (`1.5.2`) | Giới hạn `30 giờ/tuần/TK` × 5 tài khoản = **`150h/tuần`** (dư đáp ứng `45–65h` GPU) | Hết giờ 1 TK → xoay vòng sang TK khác hoặc Colab Free | `0` |
| **Google Colab Free (Dự phòng 1)** | NVIDIA T4 (`15–16 GB VRAM`) | Chạy thử nghiệm nhanh, sinh mẫu kiểm thử, backup phiên Kaggle | ~`20–30 giờ` luân phiên; giới hạn phiên liên tục **`~4–12 giờ`**, tự ngắt sau ~`90 phút` idle | Lưu checkpoint liên tục; nếu chạm giới hạn → Vast.ai/RunPod | `0` |
| **Thuê GPU ngắn hạn (Dự phòng 2)** | Vast.ai / RunPod (`RTX 3090/4090` hoặc `T4/A10`) | Chỉ kích hoạt nếu cả Kaggle & Colab đều chạm giới hạn trong tuần cuối | Dự kiến tối đa `20 giờ` (~`8.000đ/giờ`) | Đã trích sẵn trong ngân sách trực tiếp (`160.000đ`) | `160.000` *(dự phòng)* |
| **Hệ QTCSDL & Lưu trữ Cloud** | `SQLite` (CSDL Web Demo), `JSON/JSONL`, Google Drive (`15 GB/TK`) + HF Hub Free | Lưu lịch sử truy vấn Web, dataset LaTeX (`~50 MB`) & checkpoint QLoRA (`~15–20 GB`) | `15–20 GB` (5 TK Drive = `75 GB` + HF Hub Free) | Chia nhỏ checkpoint qua nhiều TK Drive / HF Hub | `0` |

---

## 2. Định Lượng Phần Mềm, Công Cụ & Dữ Liệu NCKH (RBS Nhóm 3)

| Thành phần | Công cụ / Nguồn sử dụng | Giấy phép / Giới hạn (Request, Token, Tốc độ) | Định lượng & Phương án thay thế | Chi phí (VNĐ) |
| :--- | :--- | :--- | :--- | :---: |
| **IDE & Quản lý mã nguồn** | `VS Code`, `Kaggle/Colab Notebook`, Git, GitHub, GitHub Projects, Markdown, Mermaid | Miễn phí / Public Repo (áp dụng `.gitignore` chặn checkpoint) | 5 tài khoản GitHub + 5 máy cài VS Code | `0` |
| **Khung AI & Tính toán ký hiệu** | Python 3.10+, PyTorch, Transformers, TRL, Unsloth, SymPy, pytest | Mã nguồn mở (`Apache 2.0 / BSD / MIT`) | Toàn bộ môi trường huấn luyện & kiểm thử | `0` |
| **Web Demo, API nội bộ & Đóng gói** | FastAPI, HTML/CSS/JS, KaTeX, SQLite, Docker Desktop | Mã nguồn mở; **API nội bộ FastAPI** giới hạn `30 req/phút/IP` (`0.5 req/s`), `<= 2.048 tokens/req`, timeout `30s` + caching | 1 bộ ứng dụng Demo chạy cục bộ qua Docker | `0` |
| **Dữ liệu Giải tích tiếng Việt** | Tự biên soạn & chuẩn hóa từ giáo trình/đề thi Giải tích mở; kiểm tra 0% trùng lặp | Hợp pháp cho mục đích học thuật NCKH | ~`400–600` bài toán (`~50 MB` JSONL) | `0` |
| **API LLM bên thứ ba (Tùy chọn)** | Không bắt buộc (dùng mô hình `1.5B–3B` tự huấn luyện); nếu cần chuẩn hóa mẫu nhỏ dùng Gemini/Groq Free tier | Free tier tham khảo: tối đa `15 RPM` (`15 req/phút`), `1.500 RPD`, `~1M TPM`; tốc độ phụ thuộc tier miễn phí | `0` token trả phí; hết quota → chuyển ngay sang script Python/SymPy cục bộ | `0` |

---

## 3. Dự Toán Ngân Sách Tổng Hợp (RBS Nhóm 4 — Đơn Vị: VNĐ)

Để thực hành chuẩn quy trình lập dự toán CNTT, bảng dưới đây tách bạch **Chi phí trực tiếp sinh viên phải chi trả** và **Chi phí nhân công quy đổi giả định** theo mức tham khảo Fresher IT Việt Nam (`65.000 VNĐ/giờ công`), đồng thời tách riêng dòng **Quỹ dự phòng rủi ro (15%)**:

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
3. **Tính đồng bộ ngân sách:** Tổng nỗ lực `285.00` giờ PERT `E`, quỹ dự phòng `15%` (`42.75` giờ / `2.855.250 VNĐ`) và trần chi phí tiền mặt trực tiếp `586.500 VNĐ` (~`117.300 VNĐ/thành viên`) khớp 100% với tệp `02`, `03` và `04`.

> *Xác nhận rà soát: Hoangde-v — 2026-12-14.*

---

## 5. Đối Chiếu Với Dữ Liệu Thực Tế Thị Trường IT Việt Nam (Giải Trình Đánh Giá)

1. **Quy mô giờ công `285.00h` đạt chuẩn vùng `280 – 550h` (Hệ thống Loại B):**
   - Sau khi chuẩn hóa lại từ mức cũ `151.00h` lên **`285.00h`** (cộng `42.75h` dự phòng = `327.75h`, chưa tính `~45–65h` GPU chạy nền trên Kaggle/Colab), ước lượng của nhóm đã nằm trọn trong vùng chấp nhận **`280 – 550 giờ`** đối với đồ án NCKH sinh viên tích hợp LLM + RL + SymPy.
   - Nhóm vẫn kiểm soát chặt phạm vi `v1.0` bằng cách loại bỏ hoàn toàn `Out-of-Scope` (`PV04–05`, `CN07`, `HT09`, `UI08–10`, `QL08`) và tái sử dụng thư viện mã nguồn mở (`Unsloth/TRL`, `SymPy`, `FastAPI`, `KaTeX`).
2. **Đơn giá nhân công quy đổi (`65.000 VNĐ/giờ`):**
   - Theo báo cáo lương IT Việt Nam (*ITviec / TopDev*, quy đổi chuẩn `176 giờ/tháng`), mức lương thuần **Fresher Developer / QA / BA** (`8–14 triệu VNĐ/tháng`) tương đương **`45.000 – 80.000 VNĐ/giờ`**. Đơn giá **`65.000 VNĐ/giờ`** nằm ngay trung tâm vùng Fresher phù hợp với năng lực sinh viên năm 3–4 (chưa cộng hệ số dự toán phần mềm nội bộ theo Thông tư `04/2020/TT-BTTTT` & Quyết định `671/QĐ-BTTTT`).
3. **Kịch bản dự phòng giới hạn Free Tier (`0 VNĐ`):**
   - Nếu Kaggle/Colab hết quota hoặc nghẽn trong giai đoạn cao điểm (`1.2.3`), nhóm kích hoạt ngay khoản `160.000 VNĐ` thuê GPU ngắn hạn (`Vast.ai/RunPod`, ~`20h`) đã trích sẵn trong mục I và quỹ dự phòng `15%`. Web Demo dùng `FastAPI + HTML/JS` chạy cục bộ qua Docker nên không phụ thuộc API trả phí bên thứ ba.
