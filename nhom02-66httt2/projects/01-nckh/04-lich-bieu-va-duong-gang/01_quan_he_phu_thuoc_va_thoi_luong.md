# 01. Quan Hệ Phụ Thuộc (PDM) & Quy Đổi Thời Lượng (Duration)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách tài liệu:** Nguyễn Hữu Luân (`HuuLuan-Nguyen` — MSV: `2451160808`)
- **Phối hợp rà soát:** Bùi Quang Vinh (`VinhIT2`), Nguyễn Huy Hoàng (`Hoangde-v`)
- **Tài liệu đầu vào (TH1–TH3):**
  - [`../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [`../02-github-projects/02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md)
  - [`../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md`](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md)
  - [`../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md`](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md)
  - [`../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md`](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md)

---

## 1. Quy Ước Lịch Làm Việc & Công Thức Quy Đổi `Effort → Duration`

### 1.1. Quy ước lịch làm việc toàn dự án
- **Ngày bắt đầu dự án (`Ngày 0`):** `2026-12-01`
- **Hạn chót mục tiêu (`T_mục tiêu`):** `2027-02-07` (**10 tuần = 69 ngày lịch**, tính từ `2026-12-01` đến `2027-02-07`)
- **Lịch học & tuần thi:**
  - **08 tuần học bình thường:** Áp dụng `Focus Factor = 0.75` (từ `01_co_cau_va_nang_luc_nguon_luc.md`):
    - **Vinh (`VinhIT2`):** `11.0 × 0.75 = 8.25` giờ khả dụng/tuần
    - **Hoàng (`Hoangde-v`):** `11.5 × 0.75 = 8.625` giờ khả dụng/tuần
    - **Luân (`HuuLuan-Nguyen`):** `10.5 × 0.75 = 7.875` giờ khả dụng/tuần
    - **My (`HaThiMy-206`):** `10.5 × 0.75 = 7.875` giờ khả dụng/tuần
    - **Lập (`tranduclap`):** `10.5 × 0.75 = 7.875` giờ khả dụng/tuần
  - **02 tuần thi cuối kỳ / cận Tết (nằm trong Cửa sổ 2 `2026-12-15 → 2027-01-20`):** Mỗi thành viên giảm xuống `7.0 × 0.75 = 5.25` giờ khả dụng/tuần *(được tính giãn lịch trong Schedule Baseline ở tệp `03`)*.

### 1.2. Công thức quy đổi chuẩn (đơn vị: ngày lịch)
```text
Duration (tuần)      = E_gói / Σ(Giờ khả dụng/tuần của các thành viên trực tiếp tham gia gói đó)
Duration (ngày lịch) = ⌈ Duration (tuần) × 7 ⌉
```
- **Lưu ý quan trọng:** Nhóm sử dụng **quỹ giờ khả dụng thực tế (`7.875 – 8.625 h/tuần/người`)**, tuyệt đối **không** chia cho `8h/ngày` toàn thời gian của nhân sự full-time.
- **Quy tắc mạng PDM (DAG):**
  - Không chứa vòng lặp (Directed Acyclic Graph).
  - Không có nút mồ côi: duy nhất **1 nút khởi đầu** (`1.1.1`) và **1 nút kết thúc** (`1.6.2`).

---

## 2. Bảng Ánh Xạ Quan Hệ Phụ Thuộc (PDM) & Quy Đổi Duration (100% WBS Cấp 3)

| Mã WBS | Issue | Tên gói công việc | Phụ trách (`R`) | Effort `E` (h) | Quỹ khả dụng/tuần (`Σ h/w`) | Duration `D` (ngày) | Predecessors & Loại (`FS/SS/FF`, Lead/Lag) | Lý do phụ thuộc kỹ thuật |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **`1.1.1`** | `#22` | Tôn chỉ, MoSCoW, Tổng quan & Tuyên bố phạm vi | `HuuLuan-Nguyen`, `HaThiMy-206` | `8.00` | `15.75` | **`4`** | `—` | Gói khởi đầu dự án, chốt phạm vi `v1.0` và MoSCoW. |
| **`1.1.2`** | `#18` | WBS, Gantt/Milestones, RACI, Bảng rủi ro & Quy trình CR | `VinhIT2`, `tranduclap` | `8.00` | `16.13` | **`4`** | `1.1.1 (FS)` | Cần chốt Scope Baseline trước khi phân rã WBS và ma trận RACI. |
| **`1.1.3`** | `#30` | Thiết lập Git, kiến trúc 4 khối, lưu trữ checkpoint & GPU 16GB | `Hoangde-v` | `6.00` | `8.63` | **`5`** | `1.1.1 (FS)` | Cần thống nhất kiến trúc 4 khối trong phạm vi `v1.0` trước khi dựng repo và môi trường GPU. |
| **`1.2.1`** | `#27` | Dữ liệu Giải tích tiếng Việt LaTeX & Chia tập sạch | `HuuLuan-Nguyen`, `Hoangde-v` | `26.00` | `16.50` | **`12`** | `1.1.1 (FS)`, `1.1.3 (FS)` | Cần ranh giới chủ đề lõi (`1.1.1`) và kho lưu trữ dữ liệu Git/Drive (`1.1.3`). |
| **`1.2.2`** | `#23` | Huấn luyện Cold-start SFT `1.5B–3B` QLoRA | `HaThiMy-206` | `23.00` | `7.88` | **`21`** | `1.2.1 (FS)`, `1.1.3 (FS)` | Cần tập Train sạch chuẩn LaTeX (`1.2.1`) và GPU 16GB/kho checkpoint (`1.1.3`). |
| **`1.2.3`** | `#19` | Huấn luyện RL GRPO với SymPy | `VinhIT2` | `28.00` | `8.25` | **`24`** | `1.2.2 (FS)`, `1.3.2 (FS)` | Cần checkpoint Cold-start SFT (`1.2.2`) và bộ chấm SymPy đã qua kiểm thử Cổng 2 (`1.3.2`). |
| **`1.3.1`** | `#35` | Xây dựng bộ chấm SymPy & cơ chế Timeout chống treo | `tranduclap` | `21.00` | `7.88` | **`19`** | `1.1.3 (FS)` | Chạy song song ngay khi dựng xong môi trường Python/Git (`1.1.3`). |
| **`1.3.2`** | `#36` | Kiểm thử bộ chấm SymPy trước khi chạy RL | `tranduclap` | `12.00` | `7.88` | **`11`** | `1.3.1 (FS)` | Phải hoàn thiện code bộ chấm và cơ chế Timeout (`1.3.1`) mới chạy được bộ test biên. |
| **`1.3.3`** | `#24` | Nghiên cứu mở rộng TIR (Sandbox) & Chấm từng bước trung gian | `HaThiMy-206` | `15.00` | `7.88` | **`14`** | `1.5.3 (FS)` | Hạng mục `Could-Have`, lùi về sau phân tích lỗi `1.5.3` để chỉ thử nghiệm mở rộng khắc phục các lỗi tìm được trên bản `v1.0`. |
| **`1.4.1`** | `#31` | Giao diện Web Demo cơ bản (Mock song song) | `Hoangde-v` | `18.00` | `8.63` | **`15`** | `1.1.3 (FS)` | Phát triển song song bằng dữ liệu Mock sau khi chốt kiến trúc 4 khối và repo (`1.1.3`). |
| **`1.4.2`** | `#33` | Hiển thị công thức KaTeX/MathJax & Báo đúng/sai SymPy | `Hoangde-v` | `12.00` | `8.63` | **`10`** | `1.4.1 (FS)`, `1.5.2 (FS - 10d)` | Cần khung Web cơ bản (`1.4.1`) và bắt đầu sớm 10 ngày trước khi kết thúc đối chứng (`1.5.2`). |
| **`1.4.3`** | `#32` | Đóng gói Docker cho môi trường chạy Demo | `Hoangde-v`, `VinhIT2` | `11.00` | `16.88` | **`5`** | `1.4.1 (FS)` | Cần cấu trúc ứng dụng Web FastAPI cơ bản (`1.4.1`) để viết `Dockerfile`/`docker-compose.yml`. |
| **`1.4.4`** | `#34` | Tiện ích Demo: Bài mẫu, Lịch sử, Rate limit & Tăng tốc | `Hoangde-v`, `VinhIT2` | `15.00` | `16.88` | **`7`** | `1.4.2 (FS)` | Cần hoàn tất giao diện KaTeX & badge SymPy (`1.4.2`) trước khi bổ sung tiện ích mở rộng (`Could`). |
| **`1.5.1`** | `#29` | Kiểm thử tích hợp toàn hệ thống (E2E) | `Hoangde-v`, `HuuLuan-Nguyen`, `tranduclap` | `17.00` | `24.38` | **`5`** | `1.2.3 (FS)`, `1.3.2 (FS)`, `1.4.1 (FS)` | Cần đủ 3 thành phần thật: mô hình RL (`1.2.3`), SymPy (`1.3.2`) và Web Demo (`1.4.1`). |
| **`1.5.2`** | `#28` | Đánh giá đối chứng 3 mốc (`Gốc vs. SFT vs. RL`) & KPI | `HuuLuan-Nguyen` | `17.00` | `7.88` | **`16`** | `1.2.3 (FS)` | Cần đủ cả 3 checkpoint (sau khi xong `1.2.3`) để chạy đánh giá trên tập Test sạch. |
| **`1.5.3`** | `#26` | Nhật ký/Biểu đồ Reward curve, Phân tích lỗi & Mở rộng | `HaThiMy-206`, `tranduclap` | `14.00` | `15.75` | **`7`** | `1.2.3 (FS)`, `1.5.2 (FS)` | Cần log huấn luyện GRPO (`1.2.3`) và bảng kết quả đối chứng (`1.5.2`) để phân tích lỗi. |
| **`1.6.1`** | `#25` | Biên bản họp nhóm định kỳ & Hướng dẫn Demo | `HaThiMy-206` | `12.00` | `7.88` | **`11`** | `1.1.2 (FS)` | Khởi động họp đầu tiên song song `1.1.1` (`2026-12-01`); lịch theo dõi chính thức khóa theo WBS/Gantt (`1.1.2`, `ES = 8` trên mạng CPM). |
| **`1.6.2`** | `#20` | Báo cáo tổng kết cuối kỳ, Slide bảo vệ & Hồ sơ nộp QLDA | Cả nhóm (`VinhIT2` chủ trì) | `22.00` | `40.50` | **`4`** | `1.5.1`, `1.5.2`, `1.5.3`, `1.4.3`, `1.4.4`, `1.3.3`, `1.6.1` (`FS`) | Nút kết thúc duy nhất — tổng hợp mọi đầu ra kiểm thử, demo, nghiên cứu và biên bản. |

---

## 3. Kiểm Tra Tính Hợp Lệ Của Mạng PDM

- **Tổng số gói công việc:** `18/18` gói WBS Cấp 3 (`100% In-Scope`, `0% Won't-Have`).
- **Tổng Effort `E`:** `285.00` giờ công *(khớp 100% Task 03)*.
- **Kiểm tra chu trình & nút mồ côi:**
  - Duy nhất `01` nút bắt đầu không có Predecessor: **`1.1.1`** (`#22`).
  - Duy nhất `01` nút kết thúc không có Successor: **`1.6.2`** (`#20`).
  - Toàn bộ mạng là **DAG hợp lệ**, không có vòng lặp.

> *Xác nhận rà soát: HuuLuan-Nguyen — 2026-12-21.*
