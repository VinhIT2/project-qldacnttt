# 01. Cơ Cấu Nguồn Lực (RBS), Ma Trận Kỹ Năng & Năng Lực Thực Tế

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách tài liệu:** Hà Thị My (`HaThiMy-206` — MSV: `2451160812`)
- **Tài liệu liên kết:**
  - [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md)
  - [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md)
  - [`04_checklist_kiem_tra_uoc_luong.md`](./04_checklist_kiem_tra_uoc_luong.md)
  - [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md)
  - [`../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [`../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md`](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)

---

## 1. Cấu Trúc Phân Rã Nguồn Lực (RBS — Resource Breakdown Structure)

Toàn bộ nguồn lực phục vụ phiên bản `v1.0` được phân loại đầy đủ thành **04 nhóm chuẩn** với đơn vị đo thống nhất:

```text
RBS — Nguồn lực Dự án Giải toán Giải tích tiếng Việt (v1.0)
├── 1. Nhân lực (Human Resources) [Đơn vị: giờ công / person-hours]
│   ├── PM / AI RL Lead (Bùi Quang Vinh — VinhIT2)
│   ├── Hạ tầng / Frontend & Docker (Nguyễn Huy Hoàng — Hoangde-v)
│   ├── BA / Data & Đánh giá đối chứng (Nguyễn Hữu Luân — HuuLuan-Nguyen)
│   ├── AI SFT & Theo dõi tiến độ (Hà Thị My — HaThiMy-206)
│   └── Backend / QA SymPy (Trần Đức Lập — tranduclap)
├── 2. Hạ tầng tính toán & Thiết bị (Hardware / Compute) [Đơn vị: giờ GPU / GB RAM / GB Storage]
│   ├── 05 Laptop cá nhân (CPU Core i5/Ryzen 5+, RAM 8–16 GB, SSD, iGPU tích hợp — không dùng train LLM cục bộ)
│   ├── GPU Cloud miễn phí: Kaggle P100/T4x2 (16 GB VRAM, 30h/tuần × 5 TK = 150h/tuần) & Google Colab Free T4 (15–16 GB VRAM, phiên ~4–12h)
│   ├── GPU thuê ngắn hạn dự phòng (Vast.ai / RunPod nếu cả Kaggle & Colab chạm giới hạn)
│   └── Hệ QTCSDL & Lưu trữ: SQLite (Web Demo), JSON/JSONL (Dataset), Google Drive (15 GB/TK) + Hugging Face Hub (Free)
├── 3. Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data) [Đơn vị: tài khoản / GB / RPM / số lượng]
│   ├── IDE & Quản lý mã nguồn: VS Code, Kaggle/Colab Notebook, Git, GitHub, GitHub Projects, Markdown, Mermaid
│   ├── Khung AI & Tính toán ký hiệu: Python 3.10+, PyTorch, Transformers, TRL, Unsloth (QLoRA), SymPy, pytest
│   ├── Web Demo, API & Đóng gói: FastAPI (Rate Limit 30 req/phút/IP, <= 2.048 tokens/req), HTML/CSS/JS, KaTeX, Docker
│   ├── API LLM ngoài (tùy chọn): Free tier (<= 15 RPM / 1.500 RPD), 0 token trả phí; hết quota chuyển hoàn toàn sang script cục bộ
│   └── Dữ liệu NCKH: Tập bài toán Giải tích tiếng Việt chuẩn LaTeX (~400–600 bài, ~50–100 MB JSON/JSONL, nguồn học liệu mở hợp pháp)
└── 4. Ngân sách & Dự phòng (Budget & Contingency) [Đơn vị: VNĐ]
    ├── Chi phí trực tiếp: Thuê GPU dự phòng (nếu vượt quota miễn phí), điện/internet/in ấn tài liệu bảo vệ
    ├── Chi phí nhân công quy đổi giả định (thực hành lập dự toán CNTT theo vai trò)
    └── Quỹ dự phòng rủi ro ước lượng (Contingency Reserve: 15% tổng nỗ lực/chi phí)
```

---

## 2. Ma Trận Kỹ Năng Thành Viên (Skill Matrix — Thang 1–5)

**Quy ước thang điểm năng lực (1–5):**
- `1`: Mới biết khái niệm, cần hướng dẫn chi tiết.
- `2`: Biết cơ bản, làm được tác vụ đơn giản khi có mẫu.
- `3`: Thành thạo mức trung bình, tự triển khai được các gói công việc chuẩn.
- `4`: Khá/Giỏi, xử lý tốt lỗi phát sinh và tối ưu được giải pháp.
- `5`: Rất thành thạo, có thể dẫn dắt và hỗ trợ (`Pair Work` / `Review`) thành viên khác.

| STT | Thành viên (`GitHub`) | Vai trò chính | Python & PyTorch | LLM SFT / GRPO (QLoRA) | SymPy & Toán Giải tích | Dữ liệu LaTeX & Đánh giá | Frontend / KaTeX / Docker | Quản lý dự án & Báo cáo | Điểm TB |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **Bùi Quang Vinh** (`VinhIT2`) | PM / AI RL Lead | 4 | 4 | 3 | 3 | 3 | 5 | **3.67** |
| 2 | **Nguyễn Huy Hoàng** (`Hoangde-v`) | Hạ tầng / Frontend | 3 | 2 | 3 | 3 | 5 | 3 | **3.17** |
| 3 | **Nguyễn Hữu Luân** (`HuuLuan-Nguyen`) | BA / Data & Đánh giá | 3 | 2 | 4 | 5 | 2 | 4 | **3.33** |
| 4 | **Hà Thị My** (`HaThiMy-206`) | AI SFT & Theo dõi | 4 | 3 | 3 | 4 | 2 | 4 | **3.33** |
| 5 | **Trần Đức Lập** (`tranduclap`) | Backend / QA SymPy | 4 | 2 | 5 | 3 | 3 | 3 | **3.33** |

> *Ghi chú sử dụng:* Bảng Skill Matrix này là căn cứ trực tiếp để nhận diện **Skill Gap** và **Single Point of Failure (SPOF)** trong tệp [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md).

---

## 3. Quỹ Thời Gian Khả Dụng Thực Tế (Available Hours)

### 3.1. Giả định lịch học & hệ số hiệu suất (`Focus Factor`)
- **Khung thời gian toàn dự án:** `2026-12-01` → `2027-02-07` (**10 tuần**).
  - **08 tuần học bình thường:** Mỗi sinh viên trừ lịch học chính khóa, làm bài tập các môn khác và sinh hoạt cá nhân, còn quỹ giờ thô dành cho NCKH/QLDA từ `10.5 – 11.5` giờ/tuần (~`1.5h/ngày`).
  - **02 tuần cao điểm thi cuối kỳ / cận Tết:** Giảm quỹ giờ thô xuống còn `7.0` giờ/tuần.
- **Hệ số hiệu suất thực tế (`Focus Factor`):** Áp dụng **`0.75`** *(nằm trong chuẩn `0.70 – 0.80`)* để phản ánh thời gian chuyển đổi ngữ cảnh, đọc tài liệu, họp phát sinh và gián đoạn kỹ thuật.
- **Công thức tính:**
  ```text
  Quỹ giờ thô (Gross Hours)            = (Số tuần bình thường × Giờ/tuần) + (Số tuần thi × Giờ/tuần)
  Quỹ giờ khả dụng (Available Hours)   = Gross Hours × Focus_Factor (0.75)
  ```

### 3.2. Bảng quỹ giờ khả dụng toàn dự án theo từng thành viên

| Thành viên | Tuần bình thường (8 tuần) | Tuần thi / cao điểm (2 tuần) | Tổng giờ thô (Gross) | Focus Factor | **Quỹ giờ khả dụng (`Available Hours`)** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Bùi Quang Vinh** (`VinhIT2`) | `8 × 11.0h = 88.0h` | `2 × 7.0h = 14.0h` | `102.0h` | `0.75` | **`76.50` giờ** |
| **Nguyễn Huy Hoàng** (`Hoangde-v`) | `8 × 11.5h = 92.0h` | `2 × 7.0h = 14.0h` | `106.0h` | `0.75` | **`79.50` giờ** |
| **Nguyễn Hữu Luân** (`HuuLuan-Nguyen`) | `8 × 10.5h = 84.0h` | `2 × 7.0h = 14.0h` | `98.0h` | `0.75` | **`73.50` giờ** |
| **Hà Thị My** (`HaThiMy-206`) | `8 × 10.5h = 84.0h` | `2 × 7.0h = 14.0h` | `98.0h` | `0.75` | **`73.50` giờ** |
| **Trần Đức Lập** (`tranduclap`) | `8 × 10.5h = 84.0h` | `2 × 7.0h = 14.0h` | `98.0h` | `0.75` | **`73.50` giờ** |
| **Tổng cả nhóm** | **`432.0h`** | **`70.0h`** | **`502.0h`** | **`0.75`** | **`376.50` giờ** |

### 3.3. Phân bổ quỹ giờ khả dụng theo 3 giai đoạn lớn (theo dòng thời gian Gantt)
Để đánh giá chính xác điểm nghẽn cục bộ (không chỉ cộng dồn cuối kỳ), quỹ giờ khả dụng được chia theo 3 cửa sổ thời gian thực tế (trong đó các Milestone `1.2`, `1.3`, `1.4` chạy song song từ `2026-12-15` đến `2027-01-28`):

| Giai đoạn thời gian | Số tuần | Các Milestone diễn ra | Vinh | Hoàng | Luân | My | Lập | Tổng nhóm |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Cửa sổ 1:** `2026-12-01 → 2026-12-14` | 2 tuần | `1.1` + một phần `1.6.1` | `16.50h` | `17.25h` | `15.75h` | `15.75h` | `15.75h` | **`81.00h`** |
| **Cửa sổ 2:** `2026-12-15 → 2027-01-20` *(có 2 tuần thi)* | 5 tuần | `1.2` + `1.3.1–1.3.2` + `1.4.1, 1.4.3` + `1.6.1` | `35.25h` | `36.38h` | `34.13h` | `34.13h` | `34.13h` | **`174.02h`** |
| **Cửa sổ 3:** `2027-01-21 → 2027-02-07` | 3 tuần | `1.3.3` + `1.4.2, 1.4.4` + `1.5` + `1.6` | `24.75h` | `25.87h` | `23.62h` | `23.62h` | `23.62h` | **`121.48h`** |
| **Tổng cộng** | **10 tuần** | **Toàn bộ 6 Milestones (`1.1` → `1.6`)** | **`76.50h`** | **`79.50h`** | **`73.50h`** | **`73.50h`** | **`73.50h`** | **`376.50h`** |

---

## 4. Tổng Hợp Hạ Tầng & Công Cụ Hiện Có Của Nhóm

| Hạng mục | Thực trạng sẵn có | Giới hạn & Phương án thay thế (`0 VNĐ`) | Mức độ đáp ứng cho `v1.0` |
| :--- | :--- | :--- | :--- |
| **Máy tính cá nhân (5 máy)** | 5 laptop Windows 10/11 (CPU Core i5/Ryzen 5+, RAM 8–16 GB, SSD, GPU tích hợp iGPU). | Không dùng train LLM nặng trên laptop; chỉ chạy code Python, SymPy, Web UI và Docker nhẹ. | Đạt 100% cho lập trình, chuẩn bị dữ liệu và demo UI. |
| **Tài nguyên GPU (`16GB VRAM`)** | Kaggle Free (P100/T4x2 `16GB VRAM`, `30h/tuần/TK`) & Google Colab Free (T4 `15–16GB VRAM`). | Kaggle: luân phiên 5 tài khoản (`150h/tuần`). Colab Free: giới hạn phiên liên tục ~`4–12h`, ngắt khi idle ~`90 phút` → lưu checkpoint lên Drive/HF Hub; nếu nghẽn cả hai → thuê Vast.ai/RunPod (`160.000 VNĐ`). | Đạt 100% cho QLoRA `1.5B–3B`. |
| **IDE, CSDL & Lưu trữ** | IDE: VS Code, Kaggle/Colab Notebook; CSDL: SQLite, JSONL; Lưu trữ: GitHub, Drive (`15GB/TK`), HF Hub Free. | Hết dung lượng Drive 1 TK → chia đều 5 TK (`75GB` tổng); áp dụng `.gitignore` không đẩy checkpoint nặng lên Git. | Đạt 100% an toàn dữ liệu và mã nguồn. |

> *Xác nhận rà soát: HaThiMy-206 — 2026-12-14.*
