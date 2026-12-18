# 04. Checklist Tự Kiểm Tra Ước Lượng Nguồn Lực (15 Tiêu Chí)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách rà soát (`A`):** Bùi Quang Vinh (`VinhIT2` — Nhóm trưởng)
- **Tài liệu đối chiếu:**
  - [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md)
  - [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md)
  - [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md)
  - [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md)

---

## Bảng Tự Kiểm Tra 15 Tiêu Chí (`C01` – `C15`)

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng
- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - *Minh chứng:* Bảng 2 tại [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) ước lượng đủ **18/18 gói WBS (`1.1.1` → `1.6.2`)** khớp 1-1 với `#18`–`#36` (trừ `#21`).
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - *Minh chứng:* Đã cộng trực tiếp vào `O, M, P` và giải trình trong cột *Tên gói công việc* & *Cơ sở ước lượng* tại [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) (`1.2.1`, `1.2.2`, `1.2.3`, `1.3.2`, `1.5.1`, `1.6.1`, `1.6.2`).
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - *Minh chứng:* Mục 1 tại [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) loại trừ hoàn toàn `PV04`, `PV05`, `CN07`, `HT09`, `UI08`, `UI09` (`CR-01` `#21`), `UI10`, `QL08`.
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - *Minh chứng:* Cấu trúc RBS 4 nhóm tại Mục 1 [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md), Mục 4 [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) và toàn bộ [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md) (giờ công, giờ GPU, GB, VNĐ).

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu
- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - *Minh chứng:* Toàn bộ 18 dòng trong Bảng 2 [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) đều thỏa `0 < O <= M <= P`, tổng `E = 285.00` giờ.
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - *Minh chứng:* Cột *Cảnh báo rủi ro* tại Bảng 2 [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) gắn cờ `⚠️ Cao` cho 8 gói có `sigma >= 2.33` giờ (`1.2.1`, `1.2.2`, `1.2.3`, `1.3.1`, `1.3.3`, `1.4.4`, `1.5.1`, `1.5.2`) kèm bảng biện pháp giảm thiểu ở Mục 5.
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - *Minh chứng:* Cột *Cơ sở ước lượng* trong Bảng 2 [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) nêu rõ số lượng bài toán (~400–600), số test case (30–40), số epoch, số màn hình và số trang báo cáo.
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - *Minh chứng:* Áp dụng `Focus Factor = 0.75` tại Mục 3 [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md); tách riêng dòng `Quỹ dự phòng rủi ro 15%` (`42.75` giờ / `2.855.250 VNĐ`) tại Mục 3 [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) và Mục 3 [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md).

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực
- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - *Minh chứng:* Bảng 3.2 & 3.3 tại [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md) tách rõ 8 tuần bình thường và 2 tuần cao điểm thi/Tết, cho tổng quỹ khả dụng `376.50` giờ.
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - *Minh chứng:* Mục 2.2 tại [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md) đưa 5/5 thành viên về vùng tối ưu `68.0% – 83.0%` (chênh lệch Max–Min còn **`15.0%`**, hết quá tải cục bộ ở Cửa sổ 3).
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - *Minh chứng:* Bảng Skill Matrix (Mục 2 [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md)) và Bảng 3 SPOF/Skill Gap (Mục 3 [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md)).
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - *Minh chứng:* Mục 4 tại [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md) và [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md) (dùng luân phiên 5 tài khoản Kaggle `150h/tuần` + Colab Free, dự phòng thuê GPU ngắn hạn).

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git
- [x] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - *Minh chứng:* Đã đồng bộ tài liệu Task 02 ([`02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md), [`03_phan_cong_va_can_bang_tai.md`](../02-github-projects/03_phan_cong_va_can_bang_tai.md), tổng `285.00` giờ PERT `E`) và cập nhật trường `Estimate` / `Assignees` trên GitHub Project #4 (`https://github.com/users/VinhIT2/projects/4`).
- [x] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - *Minh chứng:* Phân công 5 tệp độc lập cho 5 thành viên (`HaThiMy-206` → tệp `01`, `HuuLuan-Nguyen` → tệp `02`, `tranduclap` → tệp `03`, `VinhIT2` → tệp `04`, `Hoangde-v` → tệp `05`); mỗi thành viên tự commit `[task03]` trên nhánh `nhom02-66httt2`.
- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - *Minh chứng:* Toàn bộ tệp nằm gọn trong `nhom02-66httt2/projects/01-nckh/03-uoc-luong-nguon-luc/`, nhánh `nhom02-66httt2`, dùng `git add nhom02-66httt2/`.

---

## Bảng Tự Kiểm Tra Chuẩn Hóa PERT (`P01` – `P10` — Task 03 PERT)

- [x] **P01.** Bao phủ 100% gói WBS Cấp 3 In-Scope (`18/18` gói), khớp 1-1 với GitHub Issues (`#18`–`#36`, trừ `#21`); không đưa Out-of-Scope vào bảng.
- [x] **P02.** Đã bao gồm đủ 6 nhóm công việc ẩn (họp & rủi ro, dữ liệu, tích hợp, kiểm thử/bug fixing, báo cáo NCKH, slide & kịch bản bảo vệ).
- [x] **P03.** 100% dòng thỏa mãn `0 < O <= M <= P`; không gán máy móc `O = M - 20%`, `P = M + 20%` cho toàn bảng.
- [x] **P04.** 100% dòng tính đúng `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6` và có cột `V = sigma^2` ở [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md).
- [x] **P05.** 100% dòng có `Basis of Estimates` định lượng, kiểm chứng được.
- [x] **P06.** Có bảng tổng hợp Bottom-Up theo từng Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học (`E_tổng = 285.00h` — đạt vùng chuẩn `280–550h`).
- [x] **P07.** Tính đúng độ lệch chuẩn hợp nhất `sigma_tổng = SQRT(SUM(V_i)) = 9.42` giờ (`SUM(V_i) = 88.78` giờ²), kèm bảng khoảng tin cậy `68.26% / 95.45% / 99.73%`.
- [x] **P08.** Tách riêng dòng `Contingency Reserve` `15%` (`42.75` giờ) và giải thích căn cứ chọn tỷ lệ.
- [x] **P09.** Đánh dấu cảnh báo và lập bảng biện pháp giảm thiểu cho 8 gói có `sigma >= 2.33` giờ (`1.2.1`, `1.2.2`, `1.2.3`, `1.3.1`, `1.3.3`, `1.4.4`, `1.5.1`, `1.5.2`).
- [x] **P10.** Giá trị `E` khớp với bảng phân chia `285.00h` sau cân bằng tại [`03_danh_gia_va_can_bang_nguon_luc.md`](./03_danh_gia_va_can_bang_nguon_luc.md) (5/5 thành viên `68.0% – 83.0%`, chênh `15.0%`).
- [x] **Nâng cao (`Z-score`):** Đã tính xong `E_CP = 124.00h`, `ΣV_CP = 50.89h²`, `σ_CP = 7.13h`, chốt `T = 136.00h` → `Z = 1.68` (`P(X ≤ 136h) ≈ 95.35%`).
