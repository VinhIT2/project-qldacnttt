# 03. Quản Lý Chất Lượng (`ISO/IEC 25010`) & Truyền Thông Dự Án

- **Học phần:** Quản Lý Dự Án CNTT (`CSE392`) — Chương 6 & Chương 8
- **Phụ trách biên soạn:** Hà Thị My (`HaThiMy-206` — MSV: `2451160812`) — [`#40`](https://github.com/VinhIT2/project-qldacnttt/issues/40), [`#41`](https://github.com/VinhIT2/project-qldacnttt/issues/41)

---

## Phần 1 — Kế Hoạch Quản Lý Chất Lượng (Chương 6)

### 1.1. 05 Chỉ tiêu chất lượng theo chuẩn `ISO/IEC 25010`

| STT | Nhóm đặc tính (`ISO/IEC 25010`) | Chỉ tiêu định lượng áp dụng cho dự án `v1.0` | Cách kiểm chứng |
| :-: | :--- | :--- | :--- |
| 1 | **Độ phù hợp chức năng** *(Functional Suitability)* | - **`100%`** ca test biên SymPy (`30–40` case) chạy đúng.<br>- `0%` trùng lặp dữ liệu Train/Test.<br>- Cải thiện **`Pass@1`** từ **`+5%` đến `+10%`** so với mốc Gốc/SFT. | Chạy `pytest` (`1.3.2`) & bảng đối chứng 3 mốc (`1.5.2`). |
| 2 | **Hiệu năng** *(Performance Efficiency)* | - Thời gian timeout cứng mỗi phép chấm SymPy **`≤ 5 giây`**.<br>- API nội bộ `FastAPI` xử lý phản hồi tối đa **`30s`**, giới hạn **`30 req/phút/IP`** (`≤ 2.048 tokens/req`). | Đo log thực nghiệm tại `1.3.1`, `1.4.4`, `1.5.1`. |
| 3 | **An toàn thông tin** *(Security)* | - `0` bí mật/token/checkpoint nặng đẩy lên Git công khai (quét `.env`, HF token định kỳ bằng `git grep`).<br>- Kiểm tra an toàn đầu vào LaTeX (chặn `Code/Command Injection` khi parse/eval SymPy), giới hạn độ dài payload & cô lập tiến trình timeout tránh treo máy chủ. | Quét repo & test đầu vào độc hại/quá tải (`1.3.1`, `1.5.1`). |
| 4 | **Tính dễ sử dụng** *(Usability)* | - Giao diện Web Demo hiển thị công thức toán rõ ràng bằng `KaTeX`, có badge trạng thái đúng/sai trực quan.<br>- Người mới đọc file hướng dẫn (`1.6.1`) chạy được Demo qua Docker trong **`≤ 5 phút`**. | Chạy thử nghiệm chéo trên máy thành viên khác (`1.4.3`, `1.6.1`). |
| 5 | **Khả năng bảo trì** *(Maintainability)* | - Tách rõ 4 khối độc lập (*Dữ liệu, Huấn luyện, Kiểm chứng SymPy, Web Demo*).<br>- Tài liệu `.md` đồng bộ 100% số liệu `WBS–PERT–CPM–BAC`; mã nguồn có comment và quy chuẩn commit `[task0x]`/`[final]`. | Review Pull Request / Git log & checklist `F01–F12`. |

### 1.2. Ma Trận Truy Vết Yêu Cầu Rút Gọn (`RTM`)

| Mã yêu cầu | Hạng mục / Mục tiêu SMART | Gói WBS (`Issue #`) | Tiêu chí `ISO/IEC 25010` | Minh chứng kiểm soát (`QC` / `Risk`) |
| :---: | :--- | :---: | :--- | :--- |
| **`REQ-01`** | Dữ liệu `400–600` bài Giải tích (`0%` trùng) | `1.2.1` (`#27`) | Chức năng, Bảo trì | `R02 (#46)`, script lọc trùng Train–Test |
| **`REQ-02`** | Cold-start SFT & RL GRPO (`Pass@1` `+5..+10%`) | `1.2.2` (`#23`), `1.2.3` (`#19`) | Chức năng, Hiệu năng | `R01 (#45)`, `R04`, `R05`, Reward curve |
| **`REQ-03`** | Bộ chấm SymPy + Timeout `≤ 5s` + chống injection | `1.3.1` (`#35`), `1.3.2` (`#36`) | Chức năng, Hiệu năng, ATTT | `R03 (#47)`, `pytest` 30–40 case biên |
| **`REQ-04`** | Web Demo `FastAPI + KaTeX + Docker` (`≤ 5` phút cài) | `1.4.1–1.4.4` (`#31–#34`) | Sử dụng, Hiệu năng, ATTT | `R06`, `R08`, kiểm thử E2E (`1.5.1`) |
| **`REQ-05`** | Hồ sơ QLDA đồng bộ `Single Source of Truth` | `1.1.x`, `1.6.x`, `M_FINAL` | Bảo trì, ATTT (`0` secret) | `QC-01 → QC-08`, Checklist `F01–F12` |

### 1.3. Definition of Done (`DoD`) — Điều kiện kéo Issue sang `Done`
Một GitHub Issue chỉ được phép kéo từ `In Review` sang **`Done`** khi thỏa mãn đủ **5 điều kiện** sau:
1. Hoàn thành **100%** tiêu chí nghiệm thu ghi trong phần mô tả Issue (không cắt bớt yêu cầu `Must-Have`).
2. Nội dung/tài liệu/mã nguồn đã được **ít nhất 01 thành viên khác review** (hoặc `VinhIT2` duyệt `A`).
3. Không còn lỗi nghiêm trọng, không chứa tệp rác (`~$*`, `.zip`, `node_modules`) và số liệu khớp chéo với các Baseline.
4. Có **commit cá nhân trên nhánh `nhom02-66httt2`** gắn mã **`Refs #<id>`** hoặc **`Closes #<id>`**.
5. Đã cập nhật đúng các trường `Status`, `Estimate`, `Start Date`, `Target Date` trên GitHub Project `#4`.

### 1.4. Nhật ký kiểm soát chất lượng / Review mẫu (`≥ 05` dòng thực tế)

| STT | Ngày | Gói / Tệp kiểm tra | Hạng mục kiểm thử / Review | Người kiểm tra | Kết quả | Ghi chú xử lý |
| :-: | :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | `2026-12-14` | `01-pham-vi-du-an/` (`#18`, `#22`) | Đối chiếu 18 gói WBS ↔ 18 Issues ↔ ma trận RACI `5×18` | `VinhIT2` | **Pass** | Khớp 100%, loại bỏ đủ 8 mã `Won't-Have`. |
| 2 | `2026-12-16` | `03-uoc-luong-nguon-luc/02` | Kiểm tra lại công thức `E`, `σ`, `V` cho 18 gói (`E = 285.00h`) | `HaThiMy-206` | **Pass** | Khớp `285.00h` & `ΣV = 88.78h²`. |
| 3 | `2026-12-19` | `03-uoc-luong-nguon-luc/01, 05` | Rà soát đủ 4 nhóm RBS & hạn mức tài nguyên `0 VNĐ` | `VinhIT2` | **Fail → Pass** | Lần 1 thiếu GPU laptop/IDE/Colab quota → đã bổ sung tại commit `28005d6`. |
| 4 | `2026-12-21` | `04-lich-bieu-va-duong-gang/01` | Kiểm tra tính hợp lệ DAG (`0` vòng lặp, 1 nút đầu, 1 nút cuối) | `HuuLuan-Nguyen` | **Pass** | Duy nhất đầu `1.1.1`, cuối `1.6.2`. |
| 5 | `2026-12-22` | `04-lich-bieu-va-duong-gang/02` | Kiểm chứng `0 ≤ FF ≤ TF` toàn bộ 18 gói & `σ_CP = 5.51d` | `tranduclap` | **Pass** | Bản Baseline TH4 ban đầu (`100` ngày chưa nén, cận găng `TF=3d`). |
| 6 | `2026-12-22` | `04-lich-bieu-va-duong-gang/04` | Kiểm tra ảnh `roadmap_baseline.png` & nhãn `critical-path` | `HaThiMy-206` | **Pass** | Bản TH4 gắn 8 Issue đường găng; bản `final` chụp zoom `Quarter`. |
| 7 | `2026-12-30` | `02_bang_anh_xa` & `04-lich-bieu` | Điều chỉnh `1.3.3 (#24)` sau `1.5.3 (#26)`, tái tính CPM & đồng bộ `#37–#47` | `VinhIT2` | **Pass** | `D_CP = 107d`, `σ_CP = 5.58d`, `9` Issue `critical-path`, Project `#4` đủ `30` Issues. |
| 8 | `2026-12-30` | Toàn repo & GitHub Project `#4` | Rà soát chéo `#19–#35`, Milestone `1.5`, view `Road map new`, chuẩn pháp lý `NĐ 214/2025` & `Single Source of Truth` | `VinhIT2` | **Fail → Pass** | Đã sửa placeholder cũ, Milestone `1.5` (`2027-02-02`), `#35` (`2026-12-15`), xóa `Road map new`, nâng cấp `01–05`. |

*(Ghi chú phân công `F11` — **`HaThiMy-206` (`#40`)**: Bổ sung thêm `2–3` dòng log review thực tế (`9, 10...`) sau khi kiểm tra chéo Tệp `02` của Luân/Lập và Tệp `04` của Hoàng.)*

---

## Phần 2 — Quản Lý Truyền Thông & Bên Liên Quan (Chương 8)

### 2.1. Độ phức tạp kênh giao tiếp
Với số lượng thành viên nhóm **`n = 5`**:
```text
K = n × (n - 1) / 2 = 5 × (5 - 1) / 2 = 10 kênh giao tiếp
```
*(Nếu tính cả Giảng viên hướng dẫn là `n = 6`, tổng số kênh lên tới `15 kênh` — vì vậy nhóm tập trung trao đổi qua 1 đầu mối là PM `VinhIT2` khi báo cáo lên giảng viên để tránh nhiễu thông tin).*

### 2.2. Sổ đăng ký Bên liên quan (`Stakeholder Register` — Ma trận `Power / Interest`)

| Bên liên quan | Vai trò | Mức Quyền lực (`Power`) | Mức Quan tâm (`Interest`) | Nhóm chiến lược | Cách thức phối hợp |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Giảng viên học phần (`CSE392`)** | Đánh giá, phản biện, nghiệm thu BTL | **Cao** | **Cao** | **Quản lý chặt** *(Manage Closely)* | Báo cáo đúng mốc TH1–TH4, nộp PR & khóa kho trước bảo vệ 24h. |
| **PM (`VinhIT2`)** | Điều phối tiến độ, duyệt `A`, chốt phạm vi | **Cao** | **Cao** | **Quản lý chặt** *(Manage Closely)* | Theo dõi Board hàng tuần, xử lý CR và rủi ro `risk:high`. |
| **Nhóm Dev / BA / QA** *(Hoàng, Luân, My, Lập)* | Trực tiếp thực hiện 18 gói WBS & đồ án cuối kỳ | **Trung bình** | **Cao** | **Giữ thông tin đầy đủ** *(Keep Informed)* | Họp định kỳ 1 buổi/tuần, trao đổi kỹ thuật trên GitHub Issues. |
| **Người dùng thử nghiệm** *(bạn học / SV)* | Dùng thử Web Demo & phản hồi giao diện KaTeX | **Thấp** | **Trung bình** | **Theo dõi định kỳ** *(Monitor)* | Mời test nhanh luồng nhập đề ở giai đoạn `1.5.1` để góp ý UI. |

### 2.3. Ma trận Truyền thông (`Communication Matrix`)

| Loại thông tin | Người gửi | Người nhận | Kênh truyền thông | Tần suất | Đầu ra lưu vết |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Cập nhật tiến độ Issue & Pull Request | Tất cả 5 TV | Cả nhóm & PM | GitHub Project `#4` / Issues | Liên tục (khi xong task) | Commit log, thẻ Kanban |
| Họp rà soát tuần, tháo gỡ vướng mắc | PM (`VinhIT2`) | Cả nhóm (`5 TV`) | Google Meet / Zalo nhóm | 1 lần / tuần | Biên bản họp (Tệp 03) |
| Báo cáo tiến độ & nộp bài TH / Final | PM (`VinhIT2`) | Giảng viên | GitHub Repo / Hệ thống LMS | Theo từng mốc bài tập | PR, Video, Slide PDF |
| Cảnh báo rủi ro `risk:high` / CR | Thành viên phát hiện | PM & Risk Owner | GitHub Issue (`risk:high`) | Ngay khi phát sinh | Issue comment & trạng thái |

### 2.4. 02 Biên bản họp định kỳ thực tế *(tính từ `2026-12-28` trở đi)*

> *`HaThiMy-206` (`#41`) cập nhật nội dung thật sau mỗi buổi họp vào khung dưới đây trước khi commit `[final]`.*

#### Biên bản họp 01 — Khởi động Đồ án Cuối kỳ (`[Điền ngày ≥ 2026-12-28]`)
- **Thành phần tham dự:** Đủ 5/5 (`Vinh, Hoàng, Luân, My, Lập`) — **Hình thức:** Trực tuyến / Trực tiếp.
- **Việc đã hoàn thành:**
  - Chốt hoàn tất TH1–TH4 (`490f611`), điều chỉnh `1.3.3` sau `1.5.3` (`22e7c99`) & dọn sạch views Project `#4`.
  - Thống nhất chuẩn hóa `BAC = 47.586.000 VNĐ` (`150.000 VNĐ/h` + dự phòng `10%`) dùng chung cho EVM và HSMT.
- **Vướng mắc gặp phải:** `[Ghi vướng mắc thực tế nếu có, vd. kiểm tra tiến độ #35/#31/#27 hoặc quota Kaggle]`.
- **Phân công tiếp theo:** `VinhIT2` khóa Baseline & điều phối; `HuuLuan-Nguyen` & `tranduclap` hoàn thiện Tệp 02 (`#38, #39`); `HaThiMy-206` hoàn thiện Tệp 03 (`#40, #41`); `Hoangde-v` hoàn thiện Tệp 04 (`#42`).

#### Biên bản họp 02 — Rà soát trước đóng dự án & Slide bảo vệ (`[Điền ngày sau buổi 1]`)
- **Thành phần tham dự:** Đủ 5/5 (`Vinh, Hoàng, Luân, My, Lập`) — **Hình thức:** Trực tuyến / Trực tiếp.
- **Việc đã hoàn thành:**
  - `[Cập nhật trạng thái thực tế của Tệp 01, 02, 03, 04 và số Issues đã kéo sang Done]`.
- **Vướng mắc gặp phải:** `[Ghi vướng mắc thực tế khi diễn tập 10–12 phút / chụp ảnh live Roadmap Zoom Quarter]`.
- **Phân công tiếp theo:** Chụp mới `board_final.png`, `roadmap_final.png`; hoàn thiện Tệp 05 (`F01–F12`); xuất `slide_bao_ve_cuoi_ky.pdf` và khóa kho **`2027-01-12`**.
