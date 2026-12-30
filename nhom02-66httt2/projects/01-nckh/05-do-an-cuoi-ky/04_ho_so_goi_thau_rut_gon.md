# 04. Hồ Sơ Gói Thầu CNTT Rút Gọn (HSMT) & Chấm Thầu Mẫu

- **Học phần:** Quản Lý Dự Án CNTT (`CSE392`) — Chương 10
- **Phụ trách biên soạn:** Nguyễn Huy Hoàng (`Hoangde-v` — MSV: `2451160781`)

---

## 1. Hồ Sơ Mời Thầu Rút Gọn (4 Phần Chính)

### 1.1. Thông tin gói thầu
- **Tên gói thầu:** *Xây dựng, huấn luyện và đóng gói Web Demo hệ thống giải toán Giải tích tiếng Việt bằng LLM + RL + SymPy (`v1.0`)*
- **Chủ đầu tư / Bên mời thầu:** Khoa CNTT — Nhóm nghiên cứu đề tài `01-nckh` (`Nhóm 02 — 66HTTT2`, giả định mô phỏng mời thầu)
- **Giá gói thầu:** **`47.586.000 VNĐ`** *(Khớp 100% `BAC` tại [`02_chi_phi_evm_va_rui_ro.md`](./02_chi_phi_evm_va_rui_ro.md), đã bao gồm thuế, hạ tầng và dự phòng `10%`)*
- **Tiến độ thực hiện:** **`69` ngày lịch (`10 tuần`)** *(Khớp Schedule Baseline Task 04: `2026-12-01 → 2027-02-07`)*
- **Hình thức lựa chọn nhà thầu (Luật Đấu thầu 2023):** **Chỉ định thầu rút gọn** *(theo Điểm m Khoản 1 Điều 23 **Luật Đấu thầu 22/2023/QH15** & **Nghị định 24/2024/NĐ-CP**: hạn mức `≤ 500 triệu VNĐ` đối với gói dịch vụ tư vấn, `≤ 1 tỷ VNĐ` đối với hàng hóa/phi tư vấn thuộc dự án; lưu ý kiểm tra cập nhật nếu áp dụng nghị định sửa đổi như `NĐ 214/2025/NĐ-CP`)* **hoặc mô phỏng Đấu thầu rộng rãi qua mạng (1 giai đoạn 2 túi hồ sơ)** để thực hành chấm kết hợp *Kỹ thuật (30%) + Giá (70%)*.
- **Loại hợp đồng:** **Hợp đồng trọn gói** — phù hợp với gói phần mềm có phạm vi WBS 18 gói và tiêu chí nghiệm thu đã xác định rõ ngay từ đầu.

### 1.2. Yêu cầu năng lực & kinh nghiệm
- **Doanh thu bình quân năm:** Tối thiểu `1,5` lần giá gói thầu trong 3 năm gần nhất (`≥ 72.000.000 VNĐ/năm`, giả định quy mô nhóm/startup CNTT nhỏ).
- **Hợp đồng tương tự:** Tối thiểu **01 hợp đồng** triển khai phần mềm AI/NLP hoặc ứng dụng Web học thuật tương tự trong vòng 3 năm qua.
- **Nhân sự chủ chốt tối thiểu:**
  - `01 PM / AI Lead` (kinh nghiệm quản lý dự án & huấn luyện LLM/RL).
  - `01 Backend / SymPy Dev` (thành thạo Python, SymPy, kiểm thử đơn vị).
  - `01 Frontend / DevOps` (FastAPI, KaTeX, Docker) & `01 QA / BA` (đối chứng dữ liệu, kiểm thử E2E).

### 1.3. Yêu cầu kỹ thuật (`TOR` — Kế thừa WBS & `ISO/IEC 25010` Tệp 03)
- **Phạm vi phân hệ bắt buộc (`Must-Have`):**
  1. Dữ liệu Giải tích tiếng Việt chuẩn LaTeX (`400–600` bài, `0%` trùng Train/Test).
  2. Huấn luyện Cold-start SFT & RL GRPO trên mô hình `1.5B–3B` (QLoRA 4-bit, `16GB VRAM`).
  3. Bộ chấm ký hiệu SymPy + Timeout cứng (`≤ 5s`/bài) + vượt `100%` bộ test biên (`30–40` case).
  4. Giao diện Web Demo (`FastAPI + KaTeX + Docker`), kiểm thử E2E & đánh giá đối chứng 3 mốc (`Pass@1` tăng `+5%..+10%`).
- **Cam kết SLA / chất lượng:** Đáp ứng đủ **5 chỉ tiêu `ISO/IEC 25010`** tại Tệp 03 (API timeout `≤ 30s`, `30 req/phút/IP`, cài đặt Docker `≤ 5 phút`).

### 1.4. Điều khoản hợp đồng, Bảo đảm & Thang 100 điểm kỹ thuật
- **Thanh toán 3 đợt:**
  - Đợt 1 (`30%` giá hợp đồng): Sau khi nghiệm thu **Cổng 1** (Dữ liệu sạch `1.2.1` & Hạ tầng `1.1.3`).
  - Đợt 2 (`40%` giá hợp đồng): Sau khi nghiệm thu **Cổng 2** (Cold-start SFT `1.2.2` & Test SymPy `1.3.2`).
  - Đợt 3 (`30%` giá hợp đồng): Sau khi nghiệm thu **Cổng 3** & bàn giao trọn bộ báo cáo/Docker (`1.6.2`).
- **Bảo đảm dự thầu:** `1% – 3%` giá gói thầu (chọn **`2%` × `47.586.000` = `951.720 VNĐ`**).
- **Bảo đảm thực hiện hợp đồng:** `2% – 10%` giá hợp đồng (chọn **`5%`**, ước tính theo giá gói thầu là **`2.379.300 VNĐ`**; khi ký hợp đồng theo giá trúng thầu của `NT-C` `44.800.000 VNĐ` sẽ nộp **`5% × 44.800.000 = 2.240.000 VNĐ`**).
- **Bảo hành:** **`12 tháng`** kể từ ngày ký biên bản nghiệm thu cuối cùng.
- **Phạt chậm tiến độ:** `0.1%` giá trị phần chậm/ngày (tối đa không quá `8%` giá trị hợp đồng).
- **Thang 100 điểm kỹ thuật (Ngưỡng đạt tối thiểu: `≥ 75/100`):**
  - Giải pháp dữ liệu & chuẩn hóa LaTeX: **`20` điểm**
  - Giải pháp huấn luyện SFT/GRPO & tối ưu GPU `16GB`: **`30` điểm**
  - Kiến trúc SymPy + Timeout & kiểm thử: **`25` điểm**
  - Web Demo, Docker & cam kết SLA (`ISO/IEC 25010`): **`15` điểm**
  - Kế hoạch tiến độ & nhân sự chủ chốt: **`10` điểm**

---

## 2. Thực Hành Chấm Thầu 3 Nhà Thầu (`NT-A`, `NT-B`, `NT-C`)

**Phương pháp kết hợp:** Kỹ thuật **`30%`** + Giá **`70%`**, ngưỡng đạt kỹ thuật **`≥ 75/100`**.
```text
Đ_Giá,i = [ G_min (trong các NT đạt KT) / G_i ] × 100
Đ_TH,i  = 0.30 × Đ_KT,i + 0.70 × Đ_Giá,i
```

### 2.1. Bảng chấm điểm chi tiết

| Nhà thầu | Điểm Kỹ thuật (`Đ_KT / 100`) | Đánh giá KT (`≥ 75`) | Giá dự thầu `G_i` (VNĐ) | Điểm Giá (`Đ_Giá`) | **Điểm tổng hợp (`Đ_TH`)** | Xếp hạng / Kết luận |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`NT-A`** *(Giá rẻ nhưng kém KT)* | `68` | **Không đạt (`< 75`)** | `41.000.000` | *Loại (không tính `G_min`)* | — | **BỊ LOẠI Ở BƯỚC KỸ THUẬT** |
| **`NT-B`** | `86` | **Đạt** | `46.500.000` | `96.34` | **`93.24`** | Hạng 2 |
| **`NT-C`** | `80` | **Đạt** | **`44.800.000`** *(`G_min`)* | **`100.00`** | **`94.00`** | **HẠNG 1 — ĐỀ XUẤT TRÚNG THẦU** |

*Kiểm chứng phép tính:*
- `G_min` (chỉ xét các nhà thầu **đạt KT**: `NT-B`, `NT-C`) = **`44.800.000 VNĐ`** (`NT-A` bị loại nên **không** đưa `41.000.000` vào `G_min`).
- `NT-B`: `Đ_Giá = (44.800.000 / 46.500.000) × 100 = 96.34` → `Đ_TH = 0.30 × 86 + 0.70 × 96.34 = 25.80 + 67.44 = 93.24`.
- `NT-C`: `Đ_Giá = (44.800.000 / 44.800.000) × 100 = 100.00` → `Đ_TH = 0.30 × 80 + 0.70 × 100.00 = 24.00 + 70.00 = 94.00`.

### 2.2. Kết luận lựa chọn nhà thầu
- **Đơn vị đề xuất trúng thầu:** **`NT-C`** với giá trúng thầu **`44.800.000 VNĐ`** (tiết kiệm **`2.786.000 VNĐ` ≈ `5.85%`** so với `BAC` / giá gói thầu `47.586.000 VNĐ`).
- **Lý do:** `NT-A` tuy rẻ nhất (`41M`) nhưng thiếu phương án Timeout SymPy và kế hoạch xử lý OOM GPU `16GB` (`Đ_KT = 68 < 75`). Giữa 2 nhà thầu đạt kỹ thuật, `NT-C` cân bằng tối ưu giữa chất lượng (`80/100`) và chi phí (`44.8M`) nên đạt điểm tổng hợp cao nhất (**`94.00`**).
