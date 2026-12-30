# 05. Đánh Giá Đóng Dự Án, Checklist `F01–F12` & Bảng Đóng Góp Thành Viên

- **Học phần:** Quản Lý Dự Án CNTT (`CSE392`) — Đồ án Cuối kỳ (**60%**)
- **Phụ trách biên soạn:** Bùi Quang Vinh (`VinhIT2` — PM) — [`#43`](https://github.com/VinhIT2/project-qldacnttt/issues/43), [`#44`](https://github.com/VinhIT2/project-qldacnttt/issues/44)

---

## 1. Bảng Đối Chiếu `Plan vs Actual` (4 Trục — Cập Nhật Từ Dữ Liệu GitHub Thật)

| Trục đánh giá | Kế hoạch (`Plan`) | Thực tế (`Actual`) | Chênh lệch / Nhận xét |
| :--- | :--- | :--- | :--- |
| **1. Phạm vi** *(Scope)* | `18` Issues WBS + `08` Issues `[FINAL]` + `03` Issues `risk:high` + `01` CR (`30` thẻ Project `#4`) | *Hiện tại (`2026-12-30`):* `4` WBS Done (`#18, #22, #27, #30`), `4` WBS In Progress (`#23, #25, #31, #35`), `1` CR Closed (`#21`), `1` FINAL In Progress (`#37`); *cập nhật lại số live trước khóa kho `12/01`*. | `0%` hạng mục `Won't-Have` lọt vào In-Scope. |
| **2. Tiến độ** *(Schedule)* | Hoàn thành `TH1–TH4` (`2026-12-01 → 2026-12-22`); **Sprint Final `14` ngày (`2026-12-30 → 2027-01-12`)**, khóa kho **trước buổi bảo vệ 24 giờ (`2027-01-12`)**. | `TH1–TH4` hoàn tất đúng hạn (`490f611`); *cập nhật ngày chốt `[final]` thực tế*. | Tuân thủ đường găng `M_FINAL`: `#37 → #38/#39 → #41/#42 → #43 → #44`. |
| **3. Đóng góp** *(Team)* | `5/5` thành viên có commit thực chất trên cả `task03`, `task04` và `[final]`. | `TH3`: `5/5` đạt · `TH4`: `5/5` đạt · `[final]`: *điền SHA thật sau khi cả 5 bạn push*. | Đảm bảo không có thành viên commit hình thức 1–2 dòng chữ ký. |
| **4. Chất lượng** *(Quality)* | `100%` checklist `S01–S15` (TH4) & `F01–F12` (Final); đồng nhất `Single Source of Truth` 5/5 tệp. | `TH4`: `15/15 [x]` · `Final`: *cập nhật `12/12 [x]` sau khi đủ biên bản họp thật, ảnh live & slide PDF*. | `0` sai lệch giữa Tệp `01–05` (`BAC = 47.586.000đ`, `285.00h`, `107d/69d`). |

---

## 2. Bài Học Kinh Nghiệm (`Lessons Learned`)

### 3 Điểm làm tốt
1. **Giữ vững kỷ luật nhánh Git & `Single Source of Truth`:** Làm việc 100% trên nhánh `nhom02-66httt2`, chỉ có đúng 01 thư mục `05-do-an-cuoi-ky/` (tên ASCII chuẩn) và 03 views Project `#4`; khóa duy nhất `BAC = 47.586.000 VNĐ` xuyên suốt cả EVM lẫn HSMT *(tránh lỗi lệch số liệu giữa các tệp)*.
2. **Phát hiện sớm quá tải & rủi ro đường găng:** Nhờ tách quỹ giờ khả dụng theo cửa sổ thời gian (tính cả 2 tuần thi & `Focus Factor = 0.75`), nhóm phát hiện ngay Hoàng quá tải CS3 (`143.0%`) và `D_CP` chưa nén (`107d > 69d`) để chủ động cân bằng tải & nén tiến độ trước khi vào giai đoạn code nặng.
3. **Kiểm soát chặt phạm vi & tính pháp lý:** Từ chối dứt khoát `CR-01 (#21)` Math OCR giúp bảo vệ 12 gói `Must-Have`; đối chiếu kỹ căn cứ **Luật Đấu thầu `22/2023/QH15`** & **`NĐ 214/2025/NĐ-CP`** giúp tránh trích sai điều luật khi lập HSMT.

### 3 Hạn chế & Giải pháp cải tiến
1. **Ước lượng sơ bộ ban đầu quá thấp:** Mức cũ `151.00h` chưa tính đủ công việc ẩn và độ bất định → *Cải tiến:* Chuẩn hóa sớm lên `285.00h` và kiểm tra vùng chuẩn `280–550h` ngay từ đầu.
2. **Ảnh chụp Roadmap ban đầu bị khuất cuối tháng 1–đầu tháng 2:** Chụp ở chế độ `Month` nên không thấy trọn timeline 10 tuần → *Cải tiến:* Xóa view thừa `Road map new` và luôn chuyển `Road Map` sang zoom **`Quarter`** khi chụp `roadmap_final.png`.
3. **Đơn giá dự toán giữa TH3 và Đồ án cuối kỳ khác nhau (`65k/h` vs `150k/h`):** Nếu không giải trình rõ dễ bị hiểu nhầm là mâu thuẫn → *Cải tiến:* Ghi rõ giải trình quy đổi lương thuần sang đơn giá hợp đồng đầy đủ kèm **phân tích độ nhạy** (`47,59M → 54,54M`) ngay đầu Tệp 02.

---

## 3. Minh Chứng Ảnh Chụp Live GitHub Project `#4`, Slide Bảo Vệ & Git Hygiene (`F12`)

- **Slide thuyết trình bảo vệ (12–15 trang):** *Bản `.pptx` đã tạo sẵn (`slide_bao_ve_cuoi_ky.pptx`); bản PDF **`slide_bao_ve_cuoi_ky.pdf`** sẽ xuất & bổ sung trước hạn khóa kho `2027-01-12` sau khi chèn 2 ảnh live và 5 Commit SHA thật.*
- **Ảnh Board live (`images/board_final.png`):** *Chụp MỚI trước hạn khóa kho `2027-01-12` (không dùng ảnh cũ).*
- **Ảnh Roadmap live (`images/roadmap_final.png`):** *Chụp MỚI ở view **`Road Map`** zoom **`Quarter`** trước hạn khóa kho `2027-01-12`.*

**Lệnh tự kiểm toán Git Hygiene (`F12`) trước khi khóa kho:**
```powershell
git branch                                   # Phải đang ở * nhom02-66httt2
git diff --stat origin/main                  # Không chạm tệp gốc ngoài nhom02-66httt2/
git ls-files nhom02-66httt2 | findstr /I ".zip ~$ node_modules .env"   # Kết quả rỗng = ĐẠT
```

---

## 4. Checklist Tự Kiểm Tra Trước Khi Nộp Bài (`F01–F12`)

> *Nguyên tắc trung thực: Chỉ tick `[x]` khi bằng chứng thực tế đã có mặt trong repo/GitHub!*

- [x] **F01:** Sửa đủ lỗi tồn đọng Task 01–04; số liệu `WBS (18) – PERT (285h) – CPM (107d/69d) – BAC (47.586.000 VNĐ)` đồng bộ `Single Source of Truth`.
- [x] **F02:** Đủ Milestone `M_FINAL` (`#7`), `≥ 06` Issues cuối kỳ (`#37–#44`) & `≥ 03` Issues `risk:high` (`#45–#47`), Project `#4` sạch 03 views chuẩn.
- [x] **F03:** Đủ dự toán `BAC` (gồm dự phòng `10%`), phân bổ `PV` theo 6 Milestones, **`8` chỉ số `EVM`** (`SV, CV, SPI, CPI, EAC, ETC, VAC, TCPI`) & đường cong S Mermaid.
- [x] **F04:** Risk Register `10` rủi ro (`≥ 08`), ma trận `5×5`, `Residual Risk (P'×I')`, chiến lược & Risk Owner *(chờ Lập `#39` bổ sung Trigger định lượng)*.
- [x] **F05:** Đủ 5 chỉ tiêu `ISO/IEC 25010` (gồm chống `Injection/secret scan`), bảng `RTM`, `DoD` & `08` dòng log review/test mẫu (`≥ 05`).
- [ ] **F06:** Có công thức kênh `K = 10`, Stakeholder/Comm Plan & **`02` Biên bản họp tuần thật** từ `28/12/2026` *(chờ My `#41` điền nội dung họp thật)*.
- [x] **F07:** Khung HSMT chuẩn `Luật Đấu thầu 2023` & `NĐ 214/2025/NĐ-CP`, `SLA P1–P3`, thang điểm sàn `KT1–KT5`, chấm 3 nhà thầu (`NT-A` loại `< 75`, `NT-C` trúng `94.00`, `Best Value for Money`).
- [ ] **F08:** Có bảng `Plan vs Actual` từ dữ liệu GitHub thật & Lessons Learned cụ thể *(chờ cập nhật số live ngay trước khóa kho `12/01`)*.
- [ ] **F09:** Có đủ 2 ảnh mới chụp (`board_final.png`, `roadmap_final.png`) & `slide_bao_ve_cuoi_ky.pdf`.
- [ ] **F10:** Mọi Issue cuối kỳ đi đúng luồng trạng thái, có liên kết `Refs/Closes #id`.
- [ ] **F11:** 100% thành viên có commit `[final]` **thực chất** (không chỉ sửa 1–2 dòng chữ ký).
- [x] **F12:** Không commit vào `main`, không sửa tệp gốc, không đẩy tệp rác (`~$*`, `.zip`, `node_modules`).

---

## 5. Bảng Đóng Góp Thực Chất 100% Thành Viên (`[final]`)

| STT | Họ tên | GitHub Username | Issue `#` phụ trách | Phần việc thực chất đã thực hiện | Commit SHA `[final]` |
| :-: | :--- | :--- | :---: | :--- | :---: |
| 1 | **Bùi Quang Vinh** | `VinhIT2` | `#37`, `#43`, `#44`, `#45` | Setup `M_FINAL`/Labels/Issues, nâng cấp khung `01–05`, Tệp 05, Slide PDF & ảnh live | *Điền SHA thật* |
| 2 | **Nguyễn Hữu Luân** | `HuuLuan-Nguyen` | `#38`, `#46` | Kiểm toán `BAC`/`EVM` + bảng theo dõi `W1→W10` & phân tích phục hồi (Tệp 02) | *Điền SHA thật* |
| 3 | **Trần Đức Lập** | `tranduclap` | `#39`, `#47` | Kiểm toán `Risk Register` + bảng `Trigger` định lượng & giờ dự phòng `R01–R10` (Tệp 02) | *Điền SHA thật* |
| 4 | **Hà Thị My** | `HaThiMy-206` | `#40`, `#41` | Bổ sung log review chéo mới + `02` biên bản họp thực tế (Tệp 03) | *Điền SHA thật* |
| 5 | **Nguyễn Huy Hoàng** | `Hoangde-v` | `#42` | Nhận xét chi tiết hồ sơ 3 nhà thầu `NT-A/B/C` & kiểm soát rủi ro hợp đồng (Tệp 04) | *Điền SHA thật* |
