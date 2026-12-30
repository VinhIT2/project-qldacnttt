# Phân Công Công Việc & Đánh Giá Cân Bằng Tải (Task 02)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu
- **Liên kết GitHub Project:** https://github.com/users/VinhIT2/projects/4

---

## (a) Bảng Thống Kê & Đánh Giá Cân Bằng Tải (5 Thành Viên)

Dựa trên bảng phân rã 18 gói công việc WBS (`1.1.1` → `1.6.2`) và chỉ số ước lượng thời gian (`Estimate` — đơn vị: giờ công), khối lượng công việc của các thành viên trong nhóm `nhom02-66httt2` được thống kê như sau:

| STT | Thành viên | Tài khoản GitHub | Vai trò chính | Các gói WBS phụ trách chính (`R`) | Các gói WBS phối hợp | Tổng số gói tham gia | Tổng giờ `Estimate` quy đổi | Tỷ trọng tải (%) |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| 1 | **Bùi Quang Vinh** | `VinhIT2` | PM / RL Lead | `1.1.2`, `1.2.3`, `1.6.2` *(chủ trì)* *(+ `CR-01`)* | `1.4.3`, `1.4.4` *(Pair Work)* | 5 *(+1 CR)* | `56.0` giờ *(+1h CR)* | 19.6% |
| 2 | **Nguyễn Huy Hoàng** | `Hoangde-v` | Hạ tầng / Frontend | `1.1.3`, `1.4.1`, `1.4.2`, `1.4.3`, `1.4.4` | `1.2.1`, `1.5.1`, `1.6.2` | 8 | `62.0` giờ | 21.8% |
| 3 | **Nguyễn Hữu Luân** | `HuuLuan-Nguyen` | BA / Data & Đánh giá | `1.1.1`, `1.2.1`, `1.5.2` | `1.5.1`, `1.6.2` | 5 | `50.0` giờ | 17.5% |
| 4 | **Hà Thị My** | `HaThiMy-206` | AI (SFT) & Theo dõi | `1.2.2`, `1.3.3`, `1.6.1` | `1.1.1`, `1.5.3`, `1.6.2` | 6 | `61.0` giờ | 21.4% |
| 5 | **Trần Đức Lập** | `tranduclap` | Backend / QA (SymPy) | `1.3.1`, `1.3.2`, `1.5.3` | `1.1.2`, `1.5.1`, `1.6.2` | 6 | `56.0` giờ | 19.6% |
| **Tổng** | **Cả nhóm (5/5)** | — | — | **18 gói WBS (`1.1.1` → `1.6.2`)** | — | — | **`285.0` giờ** | **100%** |

> *Ghi chú tính toán:* Tổng giờ `Estimate` của toàn bộ 18 gói WBS sau khi đồng bộ với kết quả PERT (`E`) và cân bằng tải tại **Task 03** (`03-uoc-luong-nguon-luc/`) là **285.0 giờ** (chưa tính 1 giờ xử lý `CR-01` và quỹ dự phòng rủi ro `42.75` giờ tách riêng).

### Nhận xét và Đánh giá cân bằng tải:
1. **Phân bổ đồng đều và hợp lý theo năng lực:** Tỷ trọng khối lượng công việc giữa 5 thành viên dao động trong khoảng từ **17.5% đến 21.8%** (trung bình ~57.0 giờ/người), toàn bộ 5/5 thành viên đạt trạng thái **Tối ưu (`68.0% – 83.0%` `Available Hours`)** sau khi cân bằng tải ở Task 03.
2. **Tách biệt rõ ràng các luồng công việc song song:**
   - **Giai đoạn đầu (`Dec 2026`):** Nhóm chia 3 mũi nhọn chạy song song gồm Dữ liệu (`1.2.1` — Luân, Hoàng), Bộ kiểm chứng SymPy (`1.3.1` — Lập) và Giao diện Web Mock (`1.4.1` — Hoàng), giúp rút ngắn thời gian chờ đợi phụ thuộc.
   - **Giai đoạn giữa (`Jan 2027`):** Tập trung nguồn lực AI (`1.2.2` — My, `1.2.3` — Vinh) và kiểm thử đối chứng (`1.5.1`, `1.5.2`).
3. **Kiểm soát rủi ro quá tải bằng ưu tiên MoSCoW:** Các hạng mục thuộc nhóm **Could-Have** có khối lượng lớn (`1.4.4` — `15.0h` ghép cặp Vinh `7.0h`, Hoàng `8.0h` xếp `Jan 29 – Feb 3, 2027`; `1.3.3` — `15.0h` của My đẩy về **sau phân tích lỗi `1.5.3`**, xếp `Feb 3 – Feb 5, 2027`) và chỉ triển khai sau khi hoàn tất toàn bộ 12 gói **Must-Have** cốt lõi.

---

## (b) Báo Cáo Xử Lý Change Request (`CR-01`) & Mô Phỏng Vòng Đời Issue

### 1. Kết quả mô phỏng vòng đời hoàn chỉnh trên 02 Issue khởi đầu
Nhóm đã thực hiện đầy đủ 4 bước vòng đời (`Todo → In Progress → In Review → Done`) gắn với commit trên nhánh `nhom02-66httt2`:

| Issue | Gói WBS | Người thực hiện (`R`) | Commit tham chiếu (`Refs #<id>`) | Người duyệt (`A`) | Trạng thái cuối |
| :--- | :--- | :--- | :--- | :--- | :---: |
| [#22](https://github.com/VinhIT2/project-qldacnttt/issues/22) | `1.1.1` Tôn chỉ dự án, MoSCoW, Tổng quan & Tuyên bố phạm vi | `HuuLuan-Nguyen` | `6629360` (`Refs #22`) | `VinhIT2` | `Done` *(Closed)* |
| [#18](https://github.com/VinhIT2/project-qldacnttt/issues/18) | `1.1.2` Lập WBS, Gantt/Milestones, RACI, Rủi ro & Quy trình CR | `tranduclap`, `VinhIT2` | `9e00dcd` (`Refs #18, #35, #36`) | `VinhIT2` | `Done` *(Closed)* |

### 2. Kết quả xử lý tình huống Change Request (`CR-01`)
- **Issue:** [#21 — `[CR-01] Đề xuất bổ sung chức năng nhận diện ảnh đề bài (Math OCR - UI09)`](https://github.com/VinhIT2/project-qldacnttt/issues/21)
- **Phân tích tác động:** Hạng mục `UI09` (Math OCR) nằm trong danh sách **`Won't-Have` (`Out-of-Scope`)** của phiên bản `v1.0`, làm tăng ~2–3 tuần tiến độ và vượt ngân sách phần cứng GPU `16GB VRAM`.
- **Quyết định xử lý:** Nhóm trưởng (`VinhIT2`) **Từ chối (`Rejected`)** đưa vào `v1.0`, chuyển sang backlog `v2.0`, gắn đủ nhãn `type:change-request` + `out-of-scope`, ghi rõ lý do trong bình luận và đóng ở trạng thái **`Close as not planned`**.
