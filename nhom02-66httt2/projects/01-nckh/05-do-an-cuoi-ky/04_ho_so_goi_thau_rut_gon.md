# 04. Hồ Sơ Gói Thầu CNTT Rút Gọn (HSMT) & Chấm Thầu Mẫu

- **Học phần:** Quản Lý Dự Án CNTT (`CSE392`) — Chương 10
- **Phụ trách biên soạn:** Nguyễn Huy Hoàng (`Hoangde-v` — MSV: `2451160781`) — [`#42`](https://github.com/VinhIT2/project-qldacnttt/issues/42)
- **Tài liệu đối chiếu:** `18` gói WBS (Task 01), `69d` / `107d` CPM (Task 04), **`BAC = 47.586.000 VNĐ`** ([`02_chi_phi_evm_va_rui_ro.md`](./02_chi_phi_evm_va_rui_ro.md)), `ISO/IEC 25010` ([`03_chat_luong_va_truyen_thong.md`](./03_chat_luong_va_truyen_thong.md))

---

## Phần 1 — Hồ Sơ Mời Thầu Rút Gọn (4 Phần Chính)

### 1.1. Thông tin gói thầu

| Hạng mục | Nội dung quy định |
| :--- | :--- |
| **Tên gói thầu** | *Xây dựng, huấn luyện và đóng gói Web Demo hệ thống giải toán Giải tích tiếng Việt bằng LLM + RL + SymPy (`v1.0`)* |
| **Mã gói thầu (mô phỏng)** | `GT-NCKH-2026-02` |
| **Chủ đầu tư / Bên mời thầu** | Khoa CNTT — Nhóm nghiên cứu đề tài `01-nckh` (`Nhóm 02 — 66HTTT2`, giả định mô phỏng mời thầu) |
| **Giá gói thầu (`BAC`)** | **`47.586.000 VNĐ`** *(Bằng chữ: Bốn mươi bảy triệu năm trăm tám mươi sáu nghìn đồng chẵn — khớp 100% `BAC` tại Tệp 02, đã gồm hạ tầng & dự phòng `10%`)* |
| **Tiến độ thực hiện** | **`69` ngày lịch (`10 tuần`)** *(Khớp Schedule Baseline Task 04: `2026-12-01 → 2027-02-07`; đường găng chưa nén `107` ngày)* |
| **Hình thức lựa chọn nhà thầu** | **Thực tế pháp lý:** Chỉ định thầu rút gọn *(Điểm m Khoản 1 Điều 23 **Luật Đấu thầu `22/2023/QH15`** & hạn mức mới tại **Khoản 4 Điều 78 Nghị định `214/2025/NĐ-CP`**)*<br>**Mô phỏng thực hành Ch. 10:** Đấu thầu rộng rãi qua mạng — **1 giai đoạn, 2 túi hồ sơ** *(để xét loại kỹ thuật trước khi mở túi giá)* |
| **Phương thức đánh giá** | Kết hợp **Kỹ thuật (`30%`) + Giá (`70%`)**, ngưỡng đạt kỹ thuật **`≥ 75/100` điểm** (kèm điểm sàn từng tiêu chí `KT1–KT4`) |
| **Loại hợp đồng** | **Hợp đồng trọn gói** *(Khoản 1 Điều 64 **Luật Đấu thầu `22/2023/QH15`**)* |

> **Giải trình căn cứ pháp lý (tránh nhầm lẫn điều khoản):**
> - Theo **Điểm m Khoản 1 Điều 23 Luật Đấu thầu `22/2023/QH15`** (văn bản gốc): gói tư vấn thuộc dự án `≤ 500 triệu VNĐ`, gói phi tư vấn/hàng hóa/xây lắp `≤ 1 tỷ VNĐ` được phép chỉ định thầu.
> - Theo **Khoản 4 Điều 78 Nghị định `214/2025/NĐ-CP`** (quy định hạn mức cập nhật mới): gói tư vấn thuộc dự án **`≤ 800 triệu VNĐ`**, gói phi tư vấn/hàng hóa/xây lắp/hỗn hợp thuộc dự án **`≤ 2 tỷ VNĐ`**, gói thuộc dự toán mua sắm không hình thành dự án **`≤ 500 triệu VNĐ`** được áp dụng chỉ định thầu rút gọn.
> - Với giá gói thầu **`47.586.000 VNĐ`**, thực tế đủ điều kiện chỉ định thầu rút gọn; tuy nhiên trong khuôn khổ môn học, nhóm **mô phỏng quy trình Đấu thầu rộng rãi qua mạng (1 giai đoạn 2 túi hồ sơ)** để thực hành khách quan việc **loại nhà thầu yếu kỹ thuật trước khi xét `G_min`** và chấm đủ 3 nhà thầu.
> - **Chọn Hợp đồng trọn gói** vì phạm vi `18` gói WBS Cấp 3 (`In-Scope` / `Out-of-Scope`) và 3 Cổng kiểm soát đã khóa cứng, giúp bảo vệ trần `BAC` (`47.586.000 VNĐ`).

#### Các mốc bàn giao chính (khớp Schedule Baseline Task 04)

| Mốc | Giai đoạn WBS | Hạn Baseline (`Project #4`) | Sản phẩm bàn giao chính |
| :---: | :--- | :---: | :--- |
| **Cổng 1** | `1.1` & `1.2.1` | `2026-12-28` | Hạ tầng GPU/Git, `400–600` bài Giải tích chuẩn LaTeX (`0%` trùng Train–Test) |
| **Cổng 2** | `1.2.2` & `1.3.1–1.3.2` | `2027-01-04` | Cold-start SFT checkpoint & bộ chấm SymPy (`100%` test biên, timeout `≤ 5s`) |
| **Cổng 3** | `1.2.3`, `1.4`, `1.5` | `2027-01-29` *(đánh giá đến `02-02`)* | Mô hình GRPO (`Pass@1` `+5%..+10%`), Web Demo Docker & đối chứng 3 mốc |
| **Bàn giao** | `1.3.3` & `1.6.2` | `2027-02-07` | Thử nghiệm mở rộng `Could-Have` (nếu còn đệm), báo cáo, HDSD & nghiệm thu |

### 1.2. Yêu cầu năng lực & kinh nghiệm (`Đạt / Không đạt`)

| Nhóm tiêu chí | Yêu cầu tối thiểu (`Đạt`) | Hồ sơ chứng minh |
| :--- | :--- | :--- |
| **1. Tư cách hợp lệ** | Đăng ký hoạt động hợp pháp lĩnh vực CNTT/phần mềm; không bị cấm thầu. | Giấy ĐKDN, bản cam kết |
| **2. Doanh thu bình quân** | Doanh thu bình quân `3` năm gần nhất **`≥ 72.000.000 VNĐ/năm`** (`~1,5×` giá gói thầu). | Báo cáo tài chính / xác nhận thuế |
| **3. Hợp đồng tương tự** | Tối thiểu **`01` hợp đồng** AI/NLP hoặc Web học thuật tương đương trong `3` năm gần đây (`≥ 30.000.000 VNĐ`). | Hợp đồng & biên bản nghiệm thu |
| **4. Nhân sự chủ chốt** | Đủ **`04` vị trí** dưới đây *(không kiêm nhiệm `AI Lead` với `QA`)*. | CV, bằng cấp & cam kết huy động |

| Vị trí nhân sự | SL | Yêu cầu tối thiểu |
| :--- | :-: | :--- |
| **Project Manager (`PM`)** | 01 | ĐH CNTT/HTTT; `≥ 2` năm quản lý dự án phần mềm/Agile (`PMP/PSM` là lợi thế). |
| **AI / RL Engineer** | 01 | ĐH CNTT/KHMT/AI; thành thạo `PyTorch`, `QLoRA 4-bit`, `SFT/GRPO` trên GPU `16GB VRAM`. |
| **Backend / SymPy Dev** | 01 | ĐH/CĐ CNTT; thành thạo `Python`, `SymPy`, `pytest`, kiểm soát timeout & bảo mật đầu vào. |
| **Frontend / DevOps / QA** | 01 | ĐH/CĐ CNTT; thành thạo `FastAPI`, `KaTeX`, `Docker` & kiểm thử tích hợp E2E. |

### 1.3. Yêu cầu kỹ thuật (`TOR` — Kế thừa WBS & `ISO/IEC 25010` Tệp 03)

- **Phạm vi chức năng bắt buộc (`Must-Have`):**
  1. Dữ liệu Giải tích tiếng Việt chuẩn LaTeX (`400–600` bài, `0%` trùng Train/Test).
  2. Huấn luyện Cold-start SFT & RL GRPO trên mô hình `1.5B–3B` (QLoRA 4-bit, `16GB VRAM`).
  3. Bộ chấm ký hiệu SymPy + Timeout cứng (`≤ 5s`/bài) + vượt `100%` bộ test biên (`30–40` case).
  4. Giao diện Web Demo (`FastAPI + KaTeX + Docker`), kiểm thử E2E & đánh giá đối chứng 3 mốc (`Pass@1` tăng `+5%..+10%`).
- **Cam kết mức dịch vụ (`SLA`) & chất lượng (đồng bộ Tệp 03):**

| Chỉ số `SLA` | Ngưỡng cam kết tối thiểu | Phương pháp đo |
| :--- | :--- | :--- |
| **Thời gian timeout SymPy** | **`≤ 5 giây/bài`** (không treo batch) | Log `pytest` (`30–40` case biên) |
| **API Web Demo (`FastAPI`)** | Timeout `≤ 30s`, `30 req/phút/IP`, `≤ 2.048 tokens/req` | Kiểm thử tải cơ bản & log API |
| **Triển khai & Bảo mật** | Cài đặt Docker **`≤ 5 phút`**; `0` secret trong Git; chặn injection LaTeX | Test máy sạch & `git grep` |
| **Độ sẵn sàng Demo (`Uptime`)** | **`≥ 99,0%`** trong đợt nghiệm thu & bảo hành | Uptime monitor / log container |
| **Xử lý sự cố bảo hành (`12` tháng)** | - **`P1` (Sập hệ thống/mất dữ liệu):** phản hồi **`≤ 2h`**, khắc phục **`≤ 8h`**<br>- **`P2` (Lỗi SymPy/AI chính):** phản hồi **`≤ 4h`**, khắc phục **`≤ 24h`**<br>- **`P3` (Lỗi UI/nhỏ):** phản hồi **`≤ 1` ngày làm việc**, khắc phục **`≤ 5` ngày** | Ticket / GitHub Issue log |

### 1.4. Điều khoản hợp đồng, Bảo đảm & Thang 100 điểm kỹ thuật

| Điều khoản | Quy định HSMT | Giá trị trên `BAC` (`47.586.000 đ`) | Giá trị theo `NT-C` trúng thầu (`44.800.000 đ`) |
| :--- | :--- | :--- | :--- |
| **Thanh toán 3 đợt** | - **Đợt 1 (`30%`):** Nghiệm thu **Cổng 1** (`1.2.1`, `1.1.3`)<br>- **Đợt 2 (`40%`):** Nghiệm thu **Cổng 2** (`1.2.2`, `1.3.2`)<br>- **Đợt 3 (`30%`):** Nghiệm thu **Cổng 3** & bàn giao Docker/báo cáo | - Đợt 1: `14.275.800 VNĐ`<br>- Đợt 2: `19.034.400 VNĐ`<br>- Đợt 3: `14.275.800 VNĐ` | - Đợt 1: **`13.440.000 VNĐ`**<br>- Đợt 2: **`17.920.000 VNĐ`**<br>- Đợt 3: **`13.440.000 VNĐ`** |
| **Bảo đảm dự thầu** *(1%–3%)* | Chọn **`2%` giá gói thầu** (hiệu lực `30` ngày) | **`951.720 VNĐ`** | *(Hoàn trả sau trao thầu)* |
| **Bảo đảm thực hiện HĐ** *(2%–10%)* | Chọn **`5%` giá hợp đồng trúng thầu** | `2.379.300 VNĐ` *(ước tính)* | **`2.240.000 VNĐ`** *(nộp khi ký HĐ)* |
| **Bảo hành** | **`12 tháng`** kể từ ngày ký biên bản nghiệm thu cuối | Miễn phí theo SLA `P1–P3` | Miễn phí theo SLA `P1–P3` |
| **Phạt chậm tiến độ** | **`0,1%`/ngày** giá trị phần chậm; trần tối đa **`8%`** *(Điều 301 Luật Thương mại 2005)*; chậm `> 15` ngày trên đường găng có quyền chấm dứt HĐ | `47.586 đ/ngày` · trần **`3.806.880 đ`** | `44.800 đ/ngày` · trần **`3.584.000 đ`** |

#### Thang 100 điểm kỹ thuật (Ngưỡng đạt: **`≥ 75/100`** và đạt sàn từng tiêu chí `KT1–KT4`)

| Mã | Tiêu chí đánh giá kỹ thuật | Điểm tối đa | Điểm sàn yêu cầu |
| :---: | :--- | :---: | :---: |
| **`KT1`** | Giải pháp dữ liệu & chuẩn hóa LaTeX (`0%` trùng Train–Test) | `20` | `≥ 12` |
| **`KT2`** | Giải pháp huấn luyện SFT/GRPO & tối ưu GPU `16GB` | `30` | `≥ 20` |
| **`KT3`** | Kiến trúc SymPy + Timeout cứng & kiểm thử biên | `25` | `≥ 15` |
| **`KT4`** | Web Demo, Docker & cam kết `SLA` (`ISO/IEC 25010`) | `15` | `≥ 9` |
| **`KT5`** | Kế hoạch tiến độ `69` ngày & nhân sự chủ chốt | `10` | — |
| | **TỔNG CỘNG** | **`100`** | **`≥ 75`** |

---

## Phần 2 — Thực Hành Chấm Thầu 3 Nhà Thầu (`NT-A`, `NT-B`, `NT-C`)

**Công thức kết hợp:** Kỹ thuật **`30%`** + Giá **`70%`**, ngưỡng đạt kỹ thuật **`≥ 75/100`** (*nhà thầu bị loại ở bước kỹ thuật **không** được đưa vào `G_min`*).
```text
Đ_Giá,i = [ G_min (trong các NT đạt KT) / G_i ] × 100
Đ_TH,i  = 0.30 × Đ_KT,i + 0.70 × Đ_Giá,i
```

### 2.1. Hồ sơ tóm tắt & Bảng chấm kỹ thuật chi tiết (`100` điểm)

| Mã tiêu chí | Tiêu chí (Tối đa / Sàn) | **`NT-A`** *(Giá rẻ — `41.0M`)* | **`NT-B`** *(KT mạnh — `46.5M`)* | **`NT-C`** *(Cân bằng — `44.8M`)* |
| :---: | :--- | :---: | :---: | :---: |
| **`KT1`** | Dữ liệu & LaTeX (`20` / sàn `12`) | `15` | `17` | `16` |
| **`KT2`** | SFT/GRPO & GPU `16GB` (`30` / sàn `20`) | **`19`** ❌ *(trượt sàn)* | `26` | `24` |
| **`KT3`** | SymPy + Timeout & Test (`25` / sàn `15`) | **`14`** ❌ *(trượt sàn)* | `22` | `20` |
| **`KT4`** | Web Demo, Docker & SLA (`15` / sàn `9`) | `12` | `13` | `12` |
| **`KT5`** | Tiến độ & nhân sự (`10`) | `8` | `8` | `8` |
| | **TỔNG `Đ_KT` (`/100`)** | **`68`** | **`86`** | **`80`** |
| | **Kết luận kỹ thuật (`≥ 75`)** | **KHÔNG ĐẠT (LOẠI)** | **ĐẠT** | **ĐẠT** |

### 2.2. Bảng điểm giá & Tổng hợp xếp hạng

| Nhà thầu | Giá dự thầu `G_i` (VNĐ) | `Đ_KT` | Đạt KT? | `Đ_Giá` | `0.30 × Đ_KT` | `0.70 × Đ_Giá` | **`Đ_TH`** | Xếp hạng / Kết luận |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`NT-A`** | `41.000.000` | `68` | **Loại** | *Không xét* | — | — | — | **Bị loại ở bước kỹ thuật** *(không tính `G_min`)* |
| **`NT-B`** | `46.500.000` | `86` | Đạt | `96.34` | `25.80` | `67.44` | **`93.24`** | Hạng 2 |
| **`NT-C`** | **`44.800.000`** *(`G_min`)* | `80` | Đạt | **`100.00`** | `24.00` | `70.00` | **`94.00`** | **HẠNG 1 — ĐỀ XUẤT TRÚNG THẦU** |

*Kiểm chứng phép tính:*
- `G_min` (chỉ xét `NT-B`, `NT-C`) = **`44.800.000 VNĐ`** (`NT-A` bị loại nên **không** đưa `41.000.000` vào `G_min`).
- `NT-B`: `Đ_Giá = (44.800.000 / 46.500.000) × 100 = 96.3441` → `Đ_TH = 25.80 + 67.44 = 93.24`.
- `NT-C`: `Đ_Giá = 100.00` → `Đ_TH = 24.00 + 70.00 = 94.00`.

### 2.3. Kết luận lựa chọn nhà thầu (`Best Value for Money`)
- **Đơn vị đề xuất trúng thầu:** **`NT-C`** — giá trúng thầu **`44.800.000 VNĐ`** (tiết kiệm **`2.786.000 VNĐ` ≈ `5.85%`** so với `BAC = 47.586.000 VNĐ`).
- **So sánh `NT-C` vs `NT-B`:** `NT-B` cao hơn `NT-C` `6` điểm kỹ thuật (`+1,80` điểm quy đổi ở trọng số `30%`), nhưng giá cao hơn **`1.700.000 VNĐ`** (`+3,66%`, thua `-2,56` điểm quy đổi ở trọng số `70%`). Tổng chênh lệch: **`-1,80 + 2,56 = +0,76` điểm** nghiêng về **`NT-C`** — đạt **giá trị tối ưu nhất trên mỗi đồng chi phí (*Best Value for Money*)** trong khi vẫn đáp ứng đủ yêu cầu kỹ thuật cốt lõi (`80/100`).
- **Vì sao loại `NT-A`:** Dù rẻ nhất (`41M`), `NT-A` thiếu phương án Timeout cứng SymPy (`KT3: 14 < 15`) và không có chiến lược chống OOM QLoRA trên GPU `16GB` (`KT2: 19 < 20`), dễ gây treo hệ thống và phát sinh chi phí sửa lỗi (*rework*) lớn.

### 2.4. Nhận Xét Chi Tiết Từng Nhà Thầu & Kiểm Soát Rủi Ro Hợp Đồng

#### A. Đánh giá điểm mạnh, điểm yếu và rủi ro triển khai của 03 nhà thầu

* **Nhà thầu NT-A (Điểm KT: `68/100` — Loại | Giá dự thầu: `41.000.000 VNĐ`):**
  * **Điểm mạnh:** Chào giá thấp nhất trong 3 đơn vị (thấp hơn `BAC` khoảng `13,8%`), phù hợp nếu chủ đầu tư chỉ ưu tiên cắt giảm chi phí ngắn hạn.
  * **Điểm yếu & Rủi ro:** Không đạt ngưỡng điểm sàn kỹ thuật (`68 < 75`), đặc biệt thiếu giải pháp **Timeout cứng cho SymPy** và phương án xử lý **OOM trên GPU 16GB** (`R01`, `R03`). Nếu chọn NT-A chỉ vì giá rẻ, dự án đối mặt nguy cơ treo tiến trình kiểm thử, tràn VRAM phải huấn luyện lại nhiều lần và phát sinh chi phí khắc phục vượt xa phần chênh lệch `3.800.000 VNĐ` so với NT-C. Do không đạt kỹ thuật, giá `41.000.000 VNĐ` tuyệt đối không được đưa vào làm `G_min`.

* **Nhà thầu NT-B (Điểm KT: `86/100` — Hạng 2 | Giá dự thầu: `46.500.000 VNĐ` | Tổng hợp: `93.24`):**
  * **Điểm mạnh:** Hồ sơ kỹ thuật mạnh nhất nhóm (`86/100`), kinh nghiệm triển khai hệ thống AI/Web vững vàng, đáp ứng tốt các yêu cầu khắt khe về `SLA P1–P3` và kiểm soát lỗi mô hình.
  * **Điểm yếu & Rủi ro:** Giá chào thầu cao hơn NT-C `1.700.000 VNĐ` (sát mức `BAC = 47.586.000 VNĐ`), làm giảm biên độ dự phòng tài chính của chủ đầu tư. Trong khi đó, các tiêu chí kỹ thuật vượt trội của NT-B nằm ngoài phạm vi tối thiểu của `v1.0`, dẫn đến hiệu quả chi phí thấp hơn (`93.24 < 94.00`).

* **Nhà thầu NT-C (Điểm KT: `80/100` — Trúng thầu | Giá dự thầu: `44.800.000 VNĐ` | Tổng hợp: `94.00`):**
  * **Điểm mạnh:** Cân bằng tốt nhất giữa năng lực kỹ thuật đạt chuẩn (`80 ≥ 75`) và chi phí cạnh tranh (giảm `5,85%` so với `BAC`, giữ vai trò `G_min` để tính điểm giá). Thắng thầu thuyết phục theo nguyên tắc *Best Value for Money* (hơn NT-B `+0,76` điểm tổng hợp) và đáp ứng đầy đủ cam kết `SLA P1–P3`, thanh toán theo 3 mốc `30/40/30`.
  * **Điểm yếu & Rủi ro cần kiểm soát:** Điểm kỹ thuật ở mức khá (`80`, thấp hơn NT-B `6` điểm), do đó chủ đầu tư cần siết chặt nghiệm thu ở **Cổng 2** (kiểm thử tích hợp & timeout SymPy ≤ 5s) và giám sát chặt rủi ro trượt tiến độ trên đường găng thay vì chỉ dựa vào cam kết trên giấy.

#### B. Tình huống giả lập xử lý vi phạm tiến độ hợp đồng (Cổng 2)

Giả sử nhà thầu trúng thầu **NT-C** chậm bàn giao **Cổng 2** mất **`10 ngày`** so với mốc cam kết trong hợp đồng (không thuộc trường hợp bất khả kháng):

1. **Xử lý phạt vi phạm (`Điều 301 Luật Thương mại 2005`):**
   * Mức phạt áp dụng theo ngày chậm trên giá trị hợp đồng (`44.800.000 VNĐ`): **`10 × 44.800 VNĐ = 448.000 VNĐ`**.
   * Số tiền này nằm hoàn toàn trong **trần phạt tối đa `8%` = `3.584.000 VNĐ`**, được khấu trừ trực tiếp vào đợt thanh toán tiếp theo (`40%` Cổng 2).
2. **Ngưỡng kích hoạt đơn phương chấm dứt hợp đồng:**
   * Nếu thời gian chậm **vượt `15 ngày`** trên đường găng (làm vỡ mốc bảo vệ/triển khai tổng thể) và NT-C không có phương án *Crashing / Fast Tracking* khả thi được chủ đầu tư chấp thuận, chủ đầu tư có quyền **đơn phương chấm dứt hợp đồng**, đồng thời **tịch thu bảo đảm thực hiện hợp đồng (`2.240.000 VNĐ` — tương đương `5%` giá trị hợp đồng)** để chuyển sang đàm phán với nhà thầu xếp hạng 2 (**NT-B**).
