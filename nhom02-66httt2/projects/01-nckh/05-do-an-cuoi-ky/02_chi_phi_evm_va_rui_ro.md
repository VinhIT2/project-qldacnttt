# 02. Dự Toán Chi Phí (`BAC`), Quản Trị Giá Trị Thu Được (`EVM`) & Sổ Đăng Ký Rủi Ro

- **Học phần:** Quản Lý Dự Án CNTT (`CSE392`) — Chương 5 & Chương 9
- **Phụ trách biên soạn:**
  - **Phần 1 & 2 (Dự toán `BAC`, phân bổ `PV` & `EVM`):** Nguyễn Hữu Luân (`HuuLuan-Nguyen` — MSV: `2451160808`) — [`#38`](https://github.com/VinhIT2/project-qldacnttt/issues/38), [`#46`](https://github.com/VinhIT2/project-qldacnttt/issues/46)
  - **Phần 3 (Sổ đăng ký rủi ro — `Risk Register`):** Trần Đức Lập (`tranduclap` — MSV: `2251172404`) — [`#39`](https://github.com/VinhIT2/project-qldacnttt/issues/39), [`#47`](https://github.com/VinhIT2/project-qldacnttt/issues/47)

---

## 1. Dự Toán Chi Phí & Ngân Sách Hoàn Thành (`BAC`)

> **Giải trình đồng bộ đơn giá với Task 03:** Ở **Task 03** (`05_du_toan_chi_phi_va_ha_tang.md`), nhóm sử dụng mức lương thuần tham khảo sinh viên **`65.000 VNĐ/h`** (cộng dự phòng `15%`). Sang **Đồ án Cuối kỳ (`CSE392`)**, để lập dự toán hợp đồng phần mềm đầy đủ (gồm lương, bảo hiểm, chi phí quản lý và lợi nhuận nhà thầu) phục vụ **EVM** và **HSMT (Tệp 04)**, nhóm chuẩn hóa sang đơn giá **`150.000 VNĐ/giờ công`** *(mức sàn trong khung `150.000 – 250.000 VNĐ/h` cho Junior/Fresher IT Việt Nam)* và quỹ dự phòng **`10%`** theo đúng yêu cầu học phần. **Tổng nỗ lực `E = 285.00 giờ công` được giữ nguyên 100%, không cộng lặp dự phòng `15%` cũ.**

### 1.1. Bảng tổng hợp `BAC`

| STT | Hạng mục chi phí | Cơ sở tính toán | Thành tiền (VNĐ) |
| :-: | :--- | :--- | :---: |
| 1 | Nhân công thực hiện 18 gói WBS (`Baseline PERT E`) | `285.00 giờ × 150.000 VNĐ/giờ` | `42.750.000` |
| 2 | Hạ tầng / Cloud dự phòng (`Vast.ai / RunPod`) | Tối đa `20 giờ × 8.000 VNĐ/giờ` | `160.000` |
| 3 | In ấn báo cáo bảo vệ, bìa & phụ lục | ~`3` bản báo cáo | `150.000` |
| 4 | Điện, Internet bổ sung & vận hành họp/demo | Chia đều 5 thành viên | `200.000` |
| **I** | **Tổng chi phí cơ sở (1 + 2 + 3 + 4)** | | **`43.260.000`** |
| **II** | **Quỹ dự phòng rủi ro (`Contingency Reserve — 10%`)** | `10% × 43.260.000` | **`4.326.000`** |
| **III** | **NGÂN SÁCH KHI HOÀN THÀNH (`BAC = I + II`)** | *Dùng chung cho EVM & HSMT (Tệp 04)* | **`47.586.000`** |

> **Phân tích độ nhạy đơn giá thị trường (tham chiếu, không đổi `BAC` khóa cứng):**
> - **Mức khóa chính thức (`150.000đ/h` đồng giá):** **`47.586.000 VNĐ`** *(Single Source of Truth cho Tệp 01–05)*.
> - **Kịch bản phân tầng theo vai trò** (`PM/AI RL 56h × 200k`, `FE/Infra 62h × 170k`, `AI SFT 61h × 170k`, `BA/Data 50h × 160k`, `BE/QA 56h × 160k` + `510k` + `10%`): **`54.538.000 VNĐ`** (`+14,6%`).
> - **Cận trên đề bài (`250.000đ/h` đồng giá):** **`78.936.000 VNĐ`**.

### 1.2. Phân bổ Giá trị kế hoạch (`PV`) theo 6 Milestones

| Mã WBS | Tên Milestone | Nỗ lực `E` (h) | Tỷ trọng (%) | **`PV` (VNĐ)** | `PV` lũy kế (VNĐ) |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **`1.1`** | Quản lý dự án & Hạ tầng | `22.00` | `7.72%` | `3.673.305` | `3.673.305` |
| **`1.2`** | Dữ liệu & Huấn luyện mô hình | `77.00` | `27.02%` | `12.856.568` | `16.529.873` |
| **`1.3`** | Kiểm chứng SymPy & Tích hợp nâng cao | `48.00` | `16.84%` | `8.014.484` | `24.544.357` |
| **`1.4`** | Ứng dụng Web Demo & Đóng gói | `56.00` | `19.65%` | `9.350.232` | `33.894.589` |
| **`1.5`** | Kiểm thử & Đánh giá đối chứng | `48.00` | `16.84%` | `8.014.484` | `41.909.073` |
| **`1.6`** | Báo cáo, Theo dõi & Nghiệm thu | `34.00` | `11.93%` | `5.676.927` | **`47.586.000`** |
| **Tổng** | **6 Milestones (`1.1 → 1.6`)** | **`285.00`** | **`100.00%`** | **`47.586.000`** | — |

> **Công thức & Quy tắc làm tròn phân bổ `PV`:**
> - Công thức phân bổ theo tỷ trọng nỗ lực: `PV_i = (E_i / 285.00) × BAC` (với `BAC = 47.586.000 VNĐ`).
> - Quy tắc làm tròn: Làm tròn đến hàng đơn vị `VNĐ` cho 5 mốc đầu (`1.1 → 1.5`), riêng mốc cuối `1.6` tính phần bù `PV_1.6 = BAC − ΣPV(1.1 → 1.5) = 5.676.927 VNĐ` (điều chỉnh `+1đ` so với `5.676.926,32`) để tổng `PV` lũy kế khớp chính xác `47.586.000 VNĐ`.

---

## 2. Bài Toán Quản Trị Giá Trị Thu Được (`EVM`) Tại Mốc Giả Lập `50%` Thời Gian

**Bối cảnh mốc kiểm tra (tuần thứ 5 / ngày thứ 35 — `2027-01-05`):**
- **`BAC`:** `47.586.000 VNĐ`
- **`PV` (Giá trị kế hoạch tại 50% thời gian):** `50% × BAC = 23.793.000 VNĐ`
- **`EV` (Giá trị thu được thực tế — hoàn thành `46%` do gói SFT `1.2.2` gặp lỗi OOM nhẹ):** `46% × BAC = 21.889.560 VNĐ`
- **`AC` (Chi phí thực tế đã bỏ ra — phát sinh thêm giờ sửa lỗi & thuê GPU thử nghiệm):** `23.500.000 VNĐ`

### 2.1. Bảng tính đầy đủ 8 chỉ số `EVM` (`6` chỉ số bắt buộc + `ETC` & `TCPI`)

| Chỉ số | Công thức | Phép tính | Kết quả | Đánh giá trạng thái |
| :---: | :--- | :--- | :---: | :--- |
| **`SV`** | `EV - PV` | `21.889.560 - 23.793.000` | **`-1.903.440 VNĐ`** | `< 0` → **Chậm tiến độ** |
| **`CV`** | `EV - AC` | `21.889.560 - 23.500.000` | **`-1.610.440 VNĐ`** | `< 0` → **Vượt chi phí** |
| **`SPI`** | `EV / PV` | `21.889.560 / 23.793.000` | **`0.92`** | `< 1.0` → Tiến độ đạt `92%` kế hoạch |
| **`CPI`** | `EV / AC` | `21.889.560 / 23.500.000` | **`0.9315`** *(`0.93147...`)* | `< 1.0` → Hiệu suất chi phí đạt `93.15%` |
| **`EAC`** | `BAC / CPI` *(chính xác)* | `47.586.000 / (21.889.560 / 23.500.000)` | **`51.086.957 VNĐ`** | Dự báo tổng chi khi kết thúc dự án *(không làm tròn trung gian)* |
| **`ETC`** | `EAC - AC` | `51.086.957 - 23.500.000` | **`27.586.957 VNĐ`** | Chi phí còn phải bỏ thêm nếu giữ hiệu suất `CPI = 0.9315` |
| **`VAC`** | `BAC - EAC` | `47.586.000 - 51.086.957` | **`-3.500.957 VNĐ`** | Dự báo **vượt ngân sách ~`3.50` triệu VNĐ** |
| **`TCPI`** | `(BAC - EV) / (BAC - AC)` | `(47.586.000 - 21.889.560) / (47.586.000 - 23.500.000)` | **`1.0669`** *(≈ **`1.07`**)* | Nửa sau phải đạt hiệu suất chi phí **`1.07`** mới kéo kịp về `BAC` |

### 2.2. Biểu đồ đường cong `PV` lũy kế (`W1 → W10`) & điểm kiểm tra `50%` (`W5`)

```mermaid
xychart-beta
    title "Đường cong PV tuyến tính (W1–W10) và Mốc giả lập EVM tại W5 (triệu VNĐ)"
    x-axis ["W1", "W2", "W3", "W4", "W5 (50%)", "W6", "W7", "W8", "W9", "W10"]
    y-axis "Giá trị lũy kế (triệu VNĐ)" 0 --> 50
    line [4.76, 9.52, 14.28, 19.03, 23.79, 28.55, 33.31, 38.07, 42.83, 47.59]
    bar [0, 0, 0, 0, 21.89, 0, 0, 0, 0, 0]
```

> *Ghi chú đọc biểu đồ:* Đường liền là **`PV` lũy kế** (`4,76 → 47,59 triệu VNĐ`). Cột tại **`W5 (50%)`** là **`EV = 21,89 triệu`** (thấp hơn `PV = 23,79 triệu` và **`AC = 23,50 triệu`** → vùng cảnh báo kép cần can thiệp).

### 2.3. Hai hành động điều chỉnh cụ thể
1. **Khắc phục tiến độ (`SPI < 0.95` — tại `W5` là `0.92`):** Giao **`HuuLuan-Nguyen` + `HaThiMy-206` + `VinhIT2`** áp dụng **Fast Tracking** cho gói `1.5.2` (chuẩn bị sẵn script đánh giá cho mốc Gốc & SFT trước khi RL `1.2.3` kết thúc, rút `-5 ngày`) và **Crashing** nhẹ bằng cách ghép cặp `HaThiMy-206` hỗ trợ `VinhIT2` chạy luân phiên 5 tài khoản Kaggle. **Tác động dự kiến:** Kéo `SPI` từ `0.92` (`W5`) lên `>= 1.00` vào `W8` và giữ đúng mốc `2027-02-07`.
2. **Kiểm soát chi phí (`CPI < 0.95` / `TCPI > 1.05` — tại `W5` là `CPI = 0.9315`, `TCPI = 1.07`):** Giao **`VinhIT2` + `Hoangde-v`** kích hoạt quy tắc MoSCoW ưu tiên toàn bộ 12 gói **Must-Have**, tạm hoãn kích hoạt các hạng mục **Could-Have** (`1.3.3`, `1.4.4`) nếu hết `W7` `CPI` vẫn dưới `0.95`. **Tác động dự kiến:** Đưa `CPI` phục hồi lên `>= 1.00` từ `W8` và kéo `EAC` về trong ngưỡng `BAC = 47.586.000 VNĐ`.

### 2.4. Bảng Theo Dõi EVM Lũy Kế Theo Từng Tuần (`W1 → W10`) & Phân Tích Phục Hồi

> **Lưu ý minh bạch:** Toàn bộ số liệu từ `W1 → W10` dưới đây là **kịch bản mô phỏng** phục vụ kiểm soát tiến độ – chi phí cho đồ án `CSE392` (trong đó `PV` tuyến tính `10% BAC/tuần` và `W5` khớp đúng mốc kiểm tra `50%` ở Mục `2.1`).

| Tuần | % Kế hoạch | `PV` lũy kế (VNĐ) | `EV` lũy kế (VNĐ) | `AC` lũy kế (VNĐ) | `SV = EV - PV` | `CV = EV - AC` | `SPI` | `CPI` | Diễn biến kịch bản |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`W1`** | `10%` | `4.758.600` | `4.758.600` | `4.758.600` | `0` | `0` | `1.00` | `1.00` | Khởi động đúng kế hoạch (`1.1.1–1.1.3`) |
| **`W2`** | `20%` | `9.517.200` | `9.517.200` | `9.517.200` | `0` | `0` | `1.00` | `1.00` | Chuẩn hóa dữ liệu & SymPy ổn định |
| **`W3`** | `30%` | `14.275.800` | `13.799.940` | `14.275.800` | `-475.860` | `-475.860` | `0.97` | `0.97` | Bắt đầu chậm nhẹ do lọc trùng LaTeX (`1.2.1`) |
| **`W4`** | `40%` | `19.034.400` | `17.606.820` | `19.000.000` | `-1.427.580` | `-1.393.180` | `0.93` | `0.93` | Cold-start SFT (`1.2.2`) gặp lỗi OOM VRAM |
| **`W5`** | **`50%`** | **`23.793.000`** | **`21.889.560`** | **`23.500.000`** | **`-1.903.440`** | **`-1.610.440`** | **`0.92`** | **`0.93`** | **Mốc kiểm tra `50%`** — kích hoạt 2 hành động |
| **`W6`** | `60%` | `28.551.600` | `27.124.020` | `28.400.000` | `-1.427.580` | `-1.275.980` | `0.95` | `0.96` | Ghép cặp GRPO & chuẩn bị script eval (`1.5.2`) |
| **`W7`** | `70%` | `33.310.200` | `32.834.340` | `33.400.000` | `-475.860` | `-565.660` | `0.99` | `0.98` | Fast Tracking phát huy tác dụng, gần kịp `PV` |
| **`W8`** | `80%` | `38.068.800` | `38.068.800` | `38.200.000` | `0` | `-131.200` | `1.00` | `1.00` | Khớp lại tiến độ `PV`; chi phí sát kế hoạch |
| **`W9`** | `90%` | `42.827.400` | `42.827.400` | `42.800.000` | `0` | `+27.400` | `1.00` | `1.00` | Hoàn tất tích hợp & đối chứng (`Cổng 3`) |
| **`W10`** | **`100%`** | **`47.586.000`** | **`47.586.000`** | **`47.426.000`** | **`0`** | **`+160.000`** | **`1.00`** | **`1.00`** | **Nghiệm thu đúng hạn, trong ngưỡng `BAC`** |

**Nhận xét xu hướng (`W1 → W10`):**
- **Giai đoạn suy giảm (`W3 → W5`):** `SPI` giảm từ `1.00` xuống `0.92` và `CPI` xuống `0.93` (`0.9315`) do lỗi OOM khi chạy SFT `1.2.2` làm phát sinh giờ debug và chậm tiến độ `4%` so với `PV`.
- **Giai đoạn phục hồi (`W6 → W10`):** Sau khi kích hoạt đồng thời Fast Tracking `1.5.2`, Crashing `1.2.3` và kiểm soát phạm vi `Could-Have` tại `W5`, cả `SPI` và `CPI` tăng đều qua từng tuần, đưa tiến độ về đúng `100%` tại `W8` và hoàn thành dự án với `AC = 47.426.000 VNĐ <= BAC` (tiết kiệm `160.000 VNĐ` chi phí thuê GPU dự phòng).

---

## 3. Sổ Đăng Ký Rủi Ro (`Risk Register` — 10 Rủi Ro Thực Tế)

**Thang chấm:** Xác suất `P` (`1–5`) × Tác động `I` (`1–5`) → Điểm rủi ro `P × I` (`15–25`: **Cao — gắn Issue `risk:high`**; `8–14`: **Trung bình**; `1–7`: **Thấp**).

| Mã | Mô tả rủi ro thực tế | Gói WBS | `P` | `I` | **`P × I`** | Mức | Chiến lược | Phòng ngừa & Ứng phó cụ thể | Risk Owner | Issue `#` |
| :-: | :--- | :---: | :-: | :-: | :-: | :-: | :---: | :--- | :--- | :---: |
| **R01** | Ngắt phiên / hết quota GPU `16GB` khi huấn luyện GRPO | `1.2.3` | 4 | 5 | **`20`** | **Cao** | **Mitigate** | **Phòng ngừa:** Luân phiên 5 TK Kaggle (`150h/tuần`) + lưu checkpoint mỗi 50 step.<br>**Ứng phó:** Chuyển Colab Free / Vast.ai (`160k`). | `VinhIT2` | [`#45`](https://github.com/VinhIT2/project-qldacnttt/issues/45) |
| **R02** | Dữ liệu Giải tích tiếng Việt lỗi định dạng LaTeX / trùng Train–Test | `1.2.1` | 4 | 4 | **`16`** | **Cao** | **Mitigate** | **Phòng ngừa:** Script lọc trùng `0%` & chuẩn hóa `\boxed{...}` từ tuần 2.<br>**Ứng phó:** Review chéo 2 TV, loại ngay mẫu lỗi trước Cổng 1. | `HuuLuan-Nguyen` | [`#46`](https://github.com/VinhIT2/project-qldacnttt/issues/46) |
| **R03** | Biểu thức Giải tích phức tạp làm bộ chấm SymPy treo vô hạn | `1.3.1` | 4 | 4 | **`16`** | **Cao** | **Mitigate** | **Phòng ngừa:** Bọc process/signal Timeout cứng `≤ 5s`/bài & 30–40 test biên.<br>**Ứng phó:** Ghi nhận lỗi timeout → chấm `0` điểm an toàn, không treo batch. | `tranduclap` | [`#47`](https://github.com/VinhIT2/project-qldacnttt/issues/47) |
| **R04** | Tràn VRAM (`OOM`) khi chạy QLoRA Cold-start SFT `1.5B–3B` | `1.2.2` | 3 | 4 | `12` | TB | **Mitigate** | Giảm batch size, bật gradient checkpointing, test trước 50 bài mẫu trong `2.0h` đầu cùng `VinhIT2`. | `HaThiMy-206` | `#23` |
| **R05** | Hàm thưởng GRPO dao động / suy giảm chất lượng sinh lời giải | `1.2.3` | 3 | 4 | `12` | TB | **Mitigate** | Theo dõi Reward curve liên tục, lưu checkpoint tốt nhất (`best_val`) và giữ mốc SFT làm phương án dự phòng. | `VinhIT2` | `#19` |
| **R06** | Thành viên quá tải cục bộ trong 2 tuần thi cuối kỳ / cận Tết | `1.4.x` | 3 | 3 | `9` | TB | **Mitigate** | Đã cân bằng tải `68%–83%` và dãn lịch `#33 (1.4.2)` sang `2027-01-11`; Pair Work `1.4.3`, `1.4.4`. | `Hoangde-v` | `#33` |
| **R07** | Phát sinh yêu cầu ngoài phạm vi (`Scope Creep`, vd. Math OCR) | `1.1.2` | 2 | 4 | `8` | TB | **Avoid** | Áp dụng chặt quy trình Change Request 6 bước; từ chối hạng mục `Won't-Have` (như `CR-01/#21`). | `VinhIT2` | `#21` |
| **R08** | Lỗi tích hợp đầu-cuối `Web ↔ FastAPI ↔ AI/SymPy` | `1.5.1` | 3 | 3 | `9` | TB | **Mitigate** | Thống nhất API Contract từ sớm với Mock API (`1.4.1`) và viết 15–20 kịch bản kiểm thử E2E. | `Hoangde-v` | `#29` |
| **R09** | Mất checkpoint hoặc file báo cáo do lỗi máy cá nhân | `1.1.3` | 2 | 4 | `8` | TB | **Transfer** | Sao lưu chéo lên Google Drive nhóm (`75GB`), HF Hub Free và quản lý mã nguồn trên GitHub. | `Hoangde-v` | `#30` |
| **R10** | Trễ tiến độ gói mở rộng `Could-Have` (`TIR Sandbox`, tiện ích UI) | `1.3.3`, `1.4.4` | 2 | 2 | `4` | Thấp | **Accept** | Chấp nhận cắt bỏ/chuyển sang `v2.0` nếu đường găng `Must-Have` chậm quá `3` ngày. | `HaThiMy-206` | `#24` |

### 3.1. Ma trận Rủi ro `5×5` & Mức rủi ro còn lại (`Residual Risk`) cho 3 rủi ro Cao

| `P \ I` | `1` (Rất thấp) | `2` (Thấp) | `3` (TB) | `4` (Cao) | `5` (Rất cao) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **`5` (Rất cao)** | — | — | — | — | — |
| **`4` (Cao)** | — | — | — | **`R02 (16)`**, **`R03 (16)`** *(🔴)* | **`R01 (20)`** *(🔴)* |
| **`3` (TB)** | — | — | `R06 (9)`, `R08 (9)` | `R04 (12)`, `R05 (12)` | — |
| **`2` (Thấp)** | — | `R10 (4)` | — | `R07 (8)`, `R09 (8)` | — |
| **`1` (Rất thấp)** | — | — | — | — | — |

| Mã RR (`risk:high`) | Issue `#` | Trước ứng phó (`P × I`) | Mục tiêu còn lại sau ứng phó (`P' × I'`) | Trạng thái kiểm soát |
| :---: | :---: | :---: | :---: | :--- |
| **`R01`** *(GPU 16GB)* | [`#45`](https://github.com/VinhIT2/project-qldacnttt/issues/45) | `4 × 5 = 20` (**Cao**) | `2 × 4 = 8` (**TB**) | Đang theo dõi trên Project `#4` |
| **`R02`** *(LaTeX / Trùng)* | [`#46`](https://github.com/VinhIT2/project-qldacnttt/issues/46) | `4 × 4 = 16` (**Cao**) | `2 × 3 = 6` (**Thấp**) | Đang theo dõi trên Project `#4` |
| **`R03`** *(SymPy Timeout)* | [`#47`](https://github.com/VinhIT2/project-qldacnttt/issues/47) | `4 × 4 = 16` (**Cao**) | `1 × 4 = 4` (**Thấp**) | Đang theo dõi trên Project `#4` |

*(Ghi chú phân công `F11` — **`tranduclap` (`#39`)**: Tự viết bổ sung **Mục `3.2. Bảng Dấu Hiệu Cảnh Báo Sớm (Trigger Định Lượng) & Nguồn Lực Dự Phòng Cho R01–R10`** ngay dưới bảng này rồi commit bằng tài khoản cá nhân kèm `Closes #39`.)*
