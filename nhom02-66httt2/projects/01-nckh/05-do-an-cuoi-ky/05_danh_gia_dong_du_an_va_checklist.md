# 05. Đánh Giá Đóng Dự Án, Checklist `F01–F12` & Bảng Đóng Góp Thành Viên

- **Học phần:** Quản Lý Dự Án CNTT (`CSE392`) — Đồ án Cuối kỳ (**60%**)
- **Phụ trách biên soạn:** Bùi Quang Vinh (`VinhIT2` — PM) — [`#43`](https://github.com/VinhIT2/project-qldacnttt/issues/43), [`#44`](https://github.com/VinhIT2/project-qldacnttt/issues/44)

---

## 1. Bảng Đối Chiếu `Plan vs Actual` (Snapshot `2026-12-31`)

> Snapshot được đối chiếu bằng trạng thái GitHub Issues, Project `#4` và lịch sử commit của nhánh `nhom02-66httt2` ngày `2026-12-31`. Dữ liệu kỹ thuật chưa có artefact không được suy ra từ trạng thái Issue hoặc Board.

| Trục đánh giá | Kế hoạch (`Plan`) | Thực tế có thể kiểm chứng (`Actual`) | Chênh lệch / Nhận xét |
| :--- | :--- | :--- | :--- |
| **1. Phạm vi** *(Scope)* | `18` Issues WBS + `08` Issues `[FINAL]` + `03` Issues `risk:high` + `01` CR. | `6/18` WBS đã đóng (`#18, #22, #27, #30, #31, #35`), `12/18` WBS còn mở. CR `#21` đã đóng. Cả `8/8` FINAL (`#37–#44`) và `3/3` risk (`#45–#47`) còn mở. Project `#4` có `30` items với trạng thái live `18 Todo`, `5 In Progress`, `0 In Review`, `7 Done`. | Số trạng thái Issue và trạng thái Board là hai góc nhìn riêng. Trạng thái Done của Board không thay cho nghiệm thu kỹ thuật. |
| **2. Tiến độ** *(Schedule)* | Sprint Final `2026-12-30 → 2027-01-12`; khóa kho `2027-01-12`; bảo vệ `2027-01-13`. | Tại snapshot, cả `#37–#44` đều còn mở. Trạng thái Issue không chứng minh ngày bắt đầu/kết thúc thực tế. | Lịch Task 04 nêu `D_CP = 107 ngày` chưa nén, khung dự án `69 ngày`, mục tiêu `60 ngày`. Fast Tracking và Crashing mới lượng hóa `-5` và `-4` ngày, hoặc `-12` nếu tính thêm Could-Have `-3`; chưa giải thích mức giảm `47` ngày để đạt `60`. |
| **3. Đóng góp** *(Team)* | `5/5` thành viên có commit `[final]` thực chất trên nhánh nhóm. | Tại mốc cập nhật, nhánh có commit `[final]` của Vinh `d45e481` (Tệp `05` + slide), `24422a8` (Tệp `01`) và Hoàng `96510a7`. Chưa thấy commit `[final]` của Luân, Lập hoặc My trên nhánh này. | Cần từng thành viên push phần việc thực chất và ghi SHA sau khi commit. Commit Hoàng có `Closes #42` nhưng `#42` vẫn mở vì commit chưa vào nhánh mặc định. |
| **4. Chất lượng** *(Quality)* | Hoàn tất checklist `F01–F12`, thống nhất số liệu giữa Tệp `01–05` và slide. | Các Issue FINAL `#37–#44` đều còn mở, tổng `49` tiêu chí acceptance trong mô tả Issue vẫn chưa tick. PPTX 13 slide đã được rà nội dung và sửa các câu vượt quá bằng chứng; vẫn còn hai khung ảnh live. Kiểm tra cấu trúc tệp đạt, nhưng chưa render để kiểm tra tràn chữ/giao diện. | Chưa phát hành PDF final. Cần chụp hai ảnh live, kiểm tra hiển thị toàn bộ slide và cập nhật checklist theo artefact thật trước khi khóa kho. |

---

## 2. Bài Học Kinh Nghiệm (`Lessons Learned`)

### 3 Điểm làm tốt
1. **Có dấu vết quản lý truy xuất được:** Nhóm tách việc thành các Issue FINAL/RISK và làm trên nhánh `nhom02-66httt2`. Tại snapshot đã có commit `[final]` của Vinh và Hoàng để truy về phần việc cụ thể.
2. **Giữ phạm vi qua thay đổi:** CR-01 Math OCR `#21` đang đóng, nên có bằng chứng tracker cho quyết định không đưa yêu cầu đó vào phạm vi hiện tại.
3. **Phát hiện lệch lịch trước khi khóa hồ sơ:** So sánh CPM `107 ngày`, khung `69 ngày` và mục tiêu `60 ngày` cho thấy phương án nén đang thiếu phần giải trình. Vinh đã ghi rõ điểm cần xác minh vào Tệp `01` trong commit `24422a8`.

### 3 Hạn chế & Giải pháp cải tiến
1. **Số CPM chưa khớp với phương án nén:** `107 → 60 ngày` cần giảm `47 ngày`, trong khi Task 04-03 mới nêu `-5`, `-4` và phương án dự phòng `-3`. *Cải tiến:* Người phụ trách CPM/Gantt cần tính lại quan hệ phụ thuộc, đường găng sau nén và ngày kết thúc trước khi giữ `60 ngày` như kết quả.
2. **Bằng chứng chưa đủ để khóa slide và checklist:** Bản làm việc trước có khẳng định về cuộc họp/checklist chưa được xác nhận và còn khung ảnh. Nội dung slide đã được sửa để nêu rõ trạng thái chờ; snapshot hiện chỉ xác nhận buổi trao đổi ngày `2026-12-31` đã diễn ra, My còn cần xác nhận hình thức, người dự và quyết định, chưa có xác nhận buổi họp thứ hai. *Cải tiến:* Ghi biên bản theo dữ kiện người dự xác nhận, cập nhật trạng thái checklist theo artefact thật rồi mới xuất PDF.
3. **Có phụ thuộc chéo sát hạn:** FINAL-04 của My hạn `2027-01-07`, còn FINAL-06 của Hoàng hạn `2027-01-08`; vì vậy review pháp lý của My không thể đợi bản cuối hạn. *Cải tiến:* Hoàng gửi bản HSMT review được trước `2027-01-06`; Luân và Lập phối hợp trên Tệp `02` trước hạn `2027-01-04`.

---

## 3. Minh Chứng Ảnh Chụp Live GitHub Project `#4`, Slide Bảo Vệ & Git Hygiene (`F12`)

- **Slide thuyết trình bảo vệ (12–15 trang):** Bản `.pptx` có `13` slide, đã sửa nội dung về dữ liệu mô phỏng, trạng thái họp, checklist và tiến độ. Hai khung ảnh live vẫn chờ ảnh thật; kiểm tra cấu trúc tệp đạt nhưng chưa render để kiểm tra bố cục. Chưa có `slide_bao_ve_cuoi_ky.pdf` final. Chỉ xuất bản nộp sau khi chèn ảnh live, kiểm tra hiển thị và cập nhật SHA có thật.
- **Ảnh Board live (`images/board_final.png`):** Đã mở và kiểm tra trực tiếp ngày `2026-12-31`; Board có `18 Todo`, `5 In Progress`, `0 In Review`, `7 Done`. Chưa có file ảnh trong thư mục Final.
- **Ảnh Roadmap live (`images/roadmap_final.png`):** Đã mở view `Road Map` và chọn zoom `Quarter` trong phiên kiểm tra ngày `2026-12-31`. Chưa có file ảnh trong thư mục Final. Cần lưu ảnh live trước hạn khóa kho `2027-01-12`.

**Lệnh tự kiểm toán Git Hygiene (`F12`) trước khi khóa kho:**
```powershell
git branch                                   # Phải đang ở * nhom02-66httt2
git diff --stat origin/main                  # Không chạm tệp gốc ngoài nhom02-66httt2/
git ls-files nhom02-66httt2 | findstr /I ".zip ~$ node_modules .env"   # Kết quả rỗng = ĐẠT
```

---

## 4. Checklist Tự Kiểm Tra Trước Khi Nộp Bài (`F01–F12`)

> *Nguyên tắc trung thực: Chỉ tick `[x]` khi bằng chứng thực tế đã có mặt trong repo/GitHub!*

- [ ] **F01:** Tệp `01` đã có commit `24422a8` để ghi rõ dữ liệu giả định và lệch lịch. Chưa nghiệm thu baseline vì CPM `107/69/60 ngày` cần người phụ trách lịch biểu đối chiếu.
- [ ] **F02:** Các Issue `#37–#44`, risk `#45–#47` và CR `#21` tồn tại. API/UI live xác nhận Project `#4` công khai, có `30` items, ba view Table/Board/Road Map và milestone `M_FINAL`; ảnh live chưa được lưu trong repo nên minh chứng chưa hoàn tất.
- [ ] **F03:** Tệp `02` cần Luân hoàn tất/commit; chưa nghiệm thu đủ BAC, PV, EVM `W1–W10` và 8 chỉ số theo FINAL-02 `#38`.
- [ ] **F04:** Risk Register cần Lập hoàn tất/commit, gồm trigger định lượng và residual risk theo FINAL-03 `#39`.
- [ ] **F05:** Kế hoạch QA/QC và log của My cần review, commit và đối chiếu theo FINAL-04 `#40`.
- [ ] **F06:** Có công thức kênh `K = 10`, Stakeholder/Comm Plan & **`02` Biên bản họp tuần thật** từ `28/12/2026` *(chờ My `#41` điền nội dung họp thật)*.
- [ ] **F07:** Hoàng đã push bản nhận xét nhà thầu trong commit `96510a7`; còn review pháp lý của My và các kiểm tra chéo theo FINAL-06 `#42`.
- [ ] **F08:** Snapshot GitHub ngày `2026-12-31` và bài học đã được cập nhật trong tệp này. Cần làm mới tại ngày khóa kho, kiểm tra nguồn, trạng thái Board và đánh giá lại từng nhận định trước khi nghiệm thu.
- [ ] **F09:** Chưa có hai ảnh live mới và PDF final. PPTX 13 slide đã sửa nội dung nhưng còn khung ảnh; kiểm tra cấu trúc đạt, kiểm tra hiển thị toàn trang chưa hoàn tất.
- [ ] **F10:** Các Issue `#37–#44` vẫn mở tại snapshot. Chưa có trạng thái Done/Review đủ để nghiệm thu luồng đóng.
- [ ] **F11:** Nhánh có commit `[final]` của Vinh và Hoàng. Cần Luân, Lập và My push phần thực chất cùng SHA thật.
- [ ] **F12:** Chưa nghiệm thu Git Hygiene sau đợt sửa slide. Trước khi khóa kho, xác nhận `git status` sạch, chỉ giữ artefact FINAL cần nộp và không còn bản review/backup tạm.

---

## 5. Bảng Đóng Góp Thực Chất 100% Thành Viên (`[final]`)

| STT | Họ tên | GitHub Username | Issue `#` phụ trách | Phần việc thực chất đã thực hiện | Commit SHA `[final]` |
| :-: | :--- | :--- | :---: | :--- | :---: |
| 1 | **Bùi Quang Vinh** | `VinhIT2` | `#37`, `#43`, `#44`, `#45` | Đã push cập nhật baseline, snapshot Plan vs Actual và sửa nội dung slide theo bằng chứng. Ảnh live và nghiệm thu slide còn mở. | `d45e481` (Tệp `05` + slide), `24422a8` (Tệp `01`) |
| 2 | **Nguyễn Hữu Luân** | `HuuLuan-Nguyen` | `#38`, `#46` | Phần BAC/EVM của Tệp `02` cần hoàn tất và push lên nhánh nhóm. | *Chưa thấy SHA `[final]` trên nhánh* |
| 3 | **Trần Đức Lập** | `tranduclap` | `#39`, `#47` | Phần Risk Register/trigger của Tệp `02` cần hoàn tất và push lên nhánh nhóm. | *Chưa thấy SHA `[final]` trên nhánh* |
| 4 | **Hà Thị My** | `HaThiMy-206` | `#40`, `#41` | QA/QC và biên bản cần ghi theo dữ kiện review/họp thật rồi push lên nhánh nhóm. | *Chưa thấy SHA `[final]` trên nhánh* |
| 5 | **Nguyễn Huy Hoàng** | `Hoangde-v` | `#42` | Đã push nhận xét 3 nhà thầu và tình huống phạt hợp đồng trong Tệp `04`; còn review/đối chiếu để đóng task. | `96510a7` |
