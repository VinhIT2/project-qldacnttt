# 01. Cấu Hình GitHub Project & Chuẩn Hóa Quy Trình Theo Dõi (Task 02)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách tài liệu:** Nguyễn Huy Hoàng (`Hoangde-v`)
- **Tài liệu liên kết:**
  - [`02_bang_anh_xa_wbs_issues.md`](./02_bang_anh_xa_wbs_issues.md)
  - [`03_phan_cong_va_can_bang_tai.md`](./03_phan_cong_va_can_bang_tai.md)
  - [`../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [`../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md`](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)

---

## 1. Thông Tin Liên Kết GitHub Repository & GitHub Project

| Thành phần | Địa chỉ truy cập / Giá trị cấu hình | Ghi chú vận hành |
| :--- | :--- | :--- |
| **Kho lưu trữ (Fork nhóm)** | `https://github.com/VinhIT2/project-qldacnttt` | Nhánh làm việc duy nhất: `nhom02-66httt2` |
| **Danh sách GitHub Issues** | `https://github.com/VinhIT2/project-qldacnttt/issues` | Chứa 18 Issues WBS (`1.1.1` → `1.6.2`) + `CR-01` |
| **GitHub Project (Public)** | `https://github.com/users/VinhIT2/projects/4` | Chế độ công khai (`Public`), 5 thành viên có quyền `Write` |
| **Thành viên cộng tác (`5/5`)** | `VinhIT2`, `Hoangde-v`, `HuuLuan-Nguyen`, `HaThiMy-206`, `tranduclap` | Mỗi thành viên tự tạo/cập nhật thẻ và bình luận xác nhận |

---

## 2. Cấu Hình Milestones (6 Giai Đoạn WBS Cấp 2)

Toàn bộ 18 gói công việc trong cây WBS được gom vào **06 Milestones** tương ứng với 6 giai đoạn thực hiện. Riêng yêu cầu thay đổi `[CR-01]` *(ngoài phạm vi `v1.0`)* **không gắn Milestone WBS** để bảo toàn Đường cơ sở phạm vi (*Scope Baseline*).

| STT | Tên Milestone | Phạm vi gói WBS | Thời gian dự kiến | Mục tiêu / Cổng kiểm soát |
| :-: | :--- | :---: | :---: | :--- |
| 1 | `1.1 Quản lý dự án & Hạ tầng` | `1.1.1` → `1.1.3` | `2026-12-01` → `2026-12-14` | Khóa Scope Baseline, RACI, nhánh Git & môi trường GPU `16GB` |
| 2 | `1.2 Dữ liệu & Huấn luyện mô hình` | `1.2.1` → `1.2.3` | `2026-12-15` → `2027-01-20` | Bộ dữ liệu sạch (**Cổng 1**), Cold-start SFT và RL (`GRPO + SymPy`) |
| 3 | `1.3 Kiểm chứng SymPy & Tích hợp nâng cao` | `1.3.1` → `1.3.3` | `2026-12-15` → `2027-02-05` | Bộ kiểm chứng SymPy đạt 100% Unit Test (**Cổng 2**); mở rộng `1.3.3` sau `1.5.3` |
| 4 | `1.4 Ứng dụng Web Demo & Đóng gói` | `1.4.1` → `1.4.4` | `2026-12-15` → `2027-02-03` | Giao diện Web Mock song song, KaTeX/SymPy, Docker & tiện ích Demo |
| 5 | `1.5 Kiểm thử & Đánh giá đối chứng` | `1.5.1` → `1.5.3` | `2027-01-21` → `2027-02-02` | Kiểm thử tích hợp, đối chứng 3 mốc KPI (**Cổng 3**), Reward curve & Error Analysis |
| 6 | `1.6 Báo cáo, Theo dõi & Nghiệm thu` | `1.6.1` → `1.6.2` | `2026-12-01` → `2027-02-07` | Biên bản họp định kỳ, hướng dẫn Demo, báo cáo cuối kỳ & Pull Request |
| 7 | `M_FINAL - Đồ án Cuối kỳ CSE392` | `FINAL-01` → `08`, `RISK-01` → `03` | `2026-12-30` → `2027-01-13` | Khóa 3 Baseline, BAC/EVM, Risk, ISO 25010/Comm, HSMT, Slide PDF & khóa kho (`2027-01-12`) |

---

## 3. Cấu Hình Nhãn (Labels) Trên GitHub Issues

| Nhóm nhãn | Tên Label | Ý nghĩa & Quy tắc gắn nhãn |
| :--- | :--- | :--- |
| **Loại công việc (`type:*`)** | `type:docs` | Tài liệu quản lý dự án, biên bản họp, báo cáo tổng kết, slide bảo vệ |
| | `type:design` | Thiết kế kiến trúc 4 khối, hạ tầng Git/GPU, đóng gói Docker |
| | `type:research` | Thu thập/chuẩn hóa dữ liệu, phân tích lỗi, thử nghiệm nghiên cứu mở rộng |
| | `type:dev` | Lập trình huấn luyện AI (SFT/RL), module SymPy, giao diện Web Demo |
| | `type:test` | Kiểm thử đơn vị SymPy, kiểm thử tích hợp hệ thống, đánh giá đối chứng KPI |
| | `type:change-request` | Phiếu đề xuất thay đổi phạm vi (`CR-XXX`) |
| **Mức độ ưu tiên (`priority:*`)** | `priority:high` | Hạng mục ưu tiên cao — thuộc nhóm **`Must-Have`** khóa cứng |
| | `priority:medium` | Hạng mục ưu tiên trung bình — thuộc nhóm **`Should-Have`** |
| | `priority:low` | Hạng mục ưu tiên thấp — thuộc nhóm **`Could-Have`** hoặc `CR` từ chối |
| **Kiểm soát phạm vi** | `out-of-scope` | Hạng mục ngoài phạm vi `v1.0` (`Won't-Have`), đóng và chuyển sang `v2.0` |

---

## 4. Cấu Hình Custom Fields & Views Trên GitHub Project

### 4.1. Danh sách trường dữ liệu (Custom Fields)

| Tên Field | Kiểu dữ liệu | Giá trị cấu hình / Đơn vị | Mục đích sử dụng |
| :--- | :--- | :--- | :--- |
| **`Status`** | Single Select | `Todo`, `In Progress`, `In Review`, `Done` | Theo dõi vòng đời thực hiện và duyệt (`A`) cho từng thẻ |
| **`Phase`** | Single Select | `GĐ1 - Khởi tạo & Phạm vi`, `GĐ2 - Dữ liệu & Huấn luyện`, `GĐ3 - Kiểm chứng SymPy`, `GĐ4 - Web Demo & Đóng gói`, `GĐ5 - Kiểm thử & Đánh giá`, `GĐ6 - Báo cáo & Nghiệm thu`, `Kiểm soát thay đổi` | Phân nhóm công việc theo 6 giai đoạn dự án + luồng CR |
| **`Priority`** | Single Select | `High`, `Medium`, `Low` | Ánh xạ mức ưu tiên MoSCoW (`Must` / `Should` / `Could`) |
| **`Estimate`** | Number | Đơn vị: **giờ công** *(tổng `285.0` giờ PERT `E` cho 18 WBS + `1` giờ `CR-01`)* | Đo lường và đánh giá cân bằng tải giữa 5 thành viên |
| **`Start Date`** | Date | Định dạng `YYYY-MM-DD` | Mốc bắt đầu triển khai gói công việc trên Roadmap |
| **`Target Date`** | Date | Định dạng `YYYY-MM-DD` | Hạn hoàn thành mục tiêu phục vụ kiểm soát tiến độ |

### 4.2. Cấu hình 03 chế độ xem (Views)

1. **View 1 — `Table View` (Bảng tổng hợp):** Hiển thị đầy đủ 18 gói WBS + `CR-01` theo các cột `Title`, `Assignees`, `Status`, `Milestone`, `Labels`, `Phase`, `Priority`, `Estimate`, `Start Date`, `Target Date`.
2. **View 2 — `Board View` (Bảng Kanban):** Chia cột theo `Status` (`Todo` → `In Progress` → `In Review` → `Done`) để theo dõi luồng công việc hàng tuần và mô phỏng quy trình kiểm duyệt (`In Review` → `Done`).
3. **View 3 — `Roadmap View` (Biểu đồ tiến độ):** Trực quan hóa thanh thời gian từ `Start Date` đến `Target Date`, nhóm theo `Phase` để kiểm tra thứ tự phụ thuộc trước/sau các Cổng kiểm soát.

---

## 5. Mẫu Issue Template Chuẩn 5 Mục

Mỗi Issue WBS trên kho lưu trữ phải tuân thủ đầy đủ cấu trúc 5 mục sau để bảo đảm truy vết 1-1 từ tài liệu WBS/RACI lên GitHub Project:

```markdown
### 1. Mã WBS & Giai đoạn
- **Mã WBS:** `[WBS-x.y.z]`
- **Giai đoạn (Milestone):** `<Tên Milestone>`
- **Mức MoSCoW:** `Must / Should / Could` (`<Mã hạng mục>`)

### 2. Mô tả công việc
<Mô tả cụ thể phạm vi kỹ thuật, đầu vào và phương pháp thực hiện.>

### 3. Sản phẩm đầu ra (Deliverable)
- `DEL-XX`: <Tên sản phẩm bàn giao tương ứng trong tài liệu phạm vi>

### 4. Phụ thuộc công việc
- `Depends on #<id>` (hoặc `Không có`)

### 5. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] <Tiêu chí kiểm chứng 1>
- [ ] <Tiêu chí kiểm chứng 2>
```

---

## 6. Minh Chứng Giao Diện GitHub Project (Ảnh Chụp 3 Views & Vòng Đời Issue)

*(Các tệp ảnh chụp màn hình được lưu trong thư mục `./images/` của `02-github-projects/`)*.

### 6.1. Giao diện Table View
![Table View - GitHub Project](./images/table_view.png)

### 6.2. Giao diện Board View (Kanban)
![Board View - GitHub Project](./images/board_view.png)

### 6.3. Giao diện Roadmap View (Timeline)
![Roadmap View - GitHub Project](./images/roadmap_view.png)

### 6.4. Minh họa vòng đời Issue (`In Review` / Duyệt `Done` / Kiểm soát `CR-01`)
![Issue Review Sample](./images/issue_review_sample.png)
