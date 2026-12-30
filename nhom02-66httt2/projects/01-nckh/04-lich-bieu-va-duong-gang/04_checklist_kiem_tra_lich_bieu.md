# 04. Checklist Tự Kiểm Tra Lịch Biểu & Đường Găng (`S01–S15`)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách rà soát:** Hà Thị My (`HaThiMy-206` — MSV: `2451160812`) & Cả nhóm xác nhận

---

## Bảng Tự Kiểm Tra 15 Tiêu Chí (`S01–S15`)

### Nhóm A — Quy đổi Duration và Mạng phụ thuộc
- [x] **S01.** 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi `Effort -> Duration` và bảng CPM; không chứa Out-of-Scope.
  - *Minh chứng:* Đủ `18/18` gói (`1.1.1` → `1.6.2`) tại [`01_quan_he_phu_thuoc_va_thoi_luong.md`](./01_quan_he_phu_thuoc_va_thoi_luong.md) và [`02_mang_cong_viec_va_duong_gang_cpm.md`](./02_mang_cong_viec_va_duong_gang_cpm.md); `0% Won't-Have`.
- [x] **S02.** Công thức quy đổi `Effort E` (Task 03) sang `Duration` sử dụng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày` toàn thời gian).
  - *Minh chứng:* Mục 1.2 tệp `01_quan_he_phu_thuoc_va_thoi_luong.md` (`7.875 – 8.625 h/tuần/người`, đã nhân `Focus Factor = 0.75`).
- [x] **S03.** Đã tính đến ảnh hưởng của lịch thi/tuần bận khi quy đổi `Duration` và xếp lịch.
  - *Minh chứng:* Mục 1.1 tệp `01_quan_he_phu_thuoc_va_thoi_luong.md` (02 tuần thi `5.25 h/tuần` nằm trong Cửa sổ 2 `2026-12-15 → 2027-01-20`).
- [x] **S04.** Mọi quan hệ phụ thuộc (`FS/SS/FF/SF`, Lead/Lag) đều có giải trình lý do kỹ thuật hợp lý; mạng là DAG (không vòng lặp, không nút mồ côi).
  - *Minh chứng:* Cột *Lý do phụ thuộc kỹ thuật* tại tệp `01`; duy nhất 1 nút đầu (`1.1.1`) và 1 nút cuối (`1.6.2`).

### Nhóm B — Độ chính xác của CPM và PERT–CPM
- [x] **S05.** Duyệt xuôi (`ES, EF`) tính đúng 100% cho toàn bộ các gói công việc.
  - *Minh chứng:* Bảng CPM mục 1 tệp [`02_mang_cong_viec_va_duong_gang_cpm.md`](./02_mang_cong_viec_va_duong_gang_cpm.md) (`EF_1.6.2 = 107 ngày`).
- [x] **S06.** Duyệt ngược (`LS, LF`) tính đúng 100% cho toàn bộ các gói công việc.
  - *Minh chứng:* Bảng CPM mục 1 tệp `02` (`LS_1.1.1 = 0`).
- [x] **S07.** Tính đúng `Total Float` và `Free Float` (`FF_i <= TF_i` ở mọi gói).
  - *Minh chứng:* Đã kiểm tra bằng script tự động trên cả 18/18 gói trong bảng CPM tệp `02`.
- [x] **S08.** Xác định đúng chuỗi Đường găng (`TF = 0`) liên tục từ đầu đến cuối dự án và tô nổi bật trên sơ đồ Mermaid PDM.
  - *Minh chứng:* Chuỗi `1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.2.3 → 1.5.2 → 1.5.3 → 1.3.3 → 1.6.2` tô viền đỏ đậm tại mục 2 tệp `02`.
- [x] **S09.** Tính đúng `D_CP`, `σ_CP = √(Σσ²_(D,i))` và xác suất hoàn thành đúng hạn `P(X <= T)` qua `Z-score`.
  - *Minh chứng:* Mục 3 tệp `02` (`D_CP = 107`, `σ_CP = 5.58`, `Z = -6.81` trước nén; nén về `60 ngày` đạt `Z = +1.61 ≈ 94.63%`).

### Nhóm C — Biểu đồ Gantt và Nén tiến độ
- [x] **S10.** Biểu đồ Gantt (Mermaid) khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM/Đường găng.
  - *Minh chứng:* Mục 1 tệp [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](./03_bieu_do_gantt_va_toi_uu_tien_do.md).
- [x] **S11.** Phương án nén tiến độ (`Fast Tracking` & `Crashing`) tác động đúng vào gói trên đường găng, có phân tích rủi ro rework, tải nguồn lực và kiểm tra đường găng mới.
  - *Minh chứng:* Mục 2 tệp `03` (Fast Tracking `1.5.2` `-5d`, Crashing `1.2.3` `-4d`, cảnh báo nhánh cận găng `1.3.1 → 1.3.2` `TF = 3d`).
- [x] **S12.** Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp với các mốc Milestone.
  - *Minh chứng:* Mục 3 tệp `03` (`2026-12-01 → 2027-02-07`, 10 tuần).

### Nhóm D — Đồng bộ GitHub Projects và Kỷ luật Git
- [x] **S13.** 100% Issues trên GitHub Projects khớp `Start Date`, `Target Date` với Schedule Baseline; các gói găng đã gắn label `critical-path`; có ảnh `images/roadmap_baseline.png`.
  - *Minh chứng:* Đã có ảnh `images/roadmap_baseline.png` (`219 KB`) và gắn nhãn `critical-path` cho 9 Issue đường găng (sau khi đẩy `1.3.3` về sau `1.5.3`) trên Project #4.
- [x] **S14.** 100% thành viên tự tham gia xây dựng/rà soát phần lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]` từ tài khoản GitHub cá nhân.
  - *Minh chứng:* Đã đủ 5/5 thành viên (`VinhIT2`, `HuuLuan-Nguyen`, `Hoangde-v`, `tranduclap`, `HaThiMy-206`) có commit `[task04]` trên nhánh `nhom02-66httt2`.
- [x] **S15.** Không commit vào `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác.
  - *Minh chứng:* Mọi thay đổi thực hiện trên nhánh `nhom02-66httt2`, chỉ tạo trong `nhom02-66httt2/projects/01-nckh/04-lich-bieu-va-duong-gang/`.

  > *Xác nhận rà soát: HaThiMy-206 — 2026-12-22.*

---

## Đối Chiếu Checklist Nộp Bài TH4 Của Giảng Viên (3 Mục)

| STT | Mục yêu cầu trên hệ thống nộp bài | Minh chứng tương ứng trong repo |
| :---: | :--- | :--- |
| **01** | Xác định danh sách công việc, thời gian thực hiện và mối quan hệ giữa các công việc trong dự án | [`01_quan_he_phu_thuoc_va_thoi_luong.md`](./01_quan_he_phu_thuoc_va_thoi_luong.md) |
| **02** | Vẽ sơ đồ mạng công việc thể hiện trình tự các công việc | Mục 2 (`Mermaid flowchart LR`) tại [`02_mang_cong_viec_va_duong_gang_cpm.md`](./02_mang_cong_viec_va_duong_gang_cpm.md) |
| **03** | Áp dụng phương pháp CPM để xác định đường găng và tổng thời gian thực hiện dự án | Mục 1 & Mục 3 tại [`02_mang_cong_viec_va_duong_gang_cpm.md`](./02_mang_cong_viec_va_duong_gang_cpm.md) & [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](./03_bieu_do_gantt_va_toi_uu_tien_do.md) |
