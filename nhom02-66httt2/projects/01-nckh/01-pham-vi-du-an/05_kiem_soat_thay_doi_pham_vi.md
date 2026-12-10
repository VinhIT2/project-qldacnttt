# 05. Quy Trình Kiểm Soát Thay Đổi Phạm Vi Dự Án (Scope Change Control)

- **Tên đề tài:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu (`v1.0`)
- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`Vinh, My, Luân, Lập, Hoàng`)
- **Người phụ trách tài liệu:** Bùi Quang Vinh *(Nhóm trưởng)*
- **Tài liệu liên kết:**
  - [`01_tong_quan_va_muc_tieu.md`](./01_tong_quan_va_muc_tieu.md)
  - [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md)
  - [`03_wbs_phan_ra_cong_viec.md`](./03_wbs_phan_ra_cong_viec.md)
  - [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md)
  - [`tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md)

---

## 1. Mục Tiêu Và Nguyên Tắc Kiểm Soát Phạm Vi

Tài liệu này thiết lập quy trình chuẩn để tiếp nhận, đánh giá tác động lên lịch Gantt/tài nguyên, phê duyệt và theo dõi mọi đề xuất thay đổi phạm vi trong suốt quá trình thực hiện dự án `v1.0` (MVP bàn giao cuối môn QLDA CNTT).

### Mục tiêu cốt lõi
1. **Bảo vệ Đường cơ sở phạm vi (Scope Baseline):** Đảm bảo sản phẩm bàn giao bám sát mục tiêu *hệ thống Web giải toán Giải tích tiếng Việt từng bước bằng LLM (`1.5B–3B` QLoRA) + RL (GRPO) + SymPy* và bộ hồ sơ QLDA CNTT.
2. **Phòng ngừa phình phạm vi (Scope Creep):** Ngăn chặn việc tự ý thêm tính năng ngoài phạm vi hoặc vượt giới hạn phần cứng (`~16GB VRAM`, thời lượng 1 học kỳ).
3. **Đảm bảo tính đồng bộ tài liệu:** Mọi thay đổi được duyệt phải cập nhật nhất quán vào bảng MoSCoW (`phan_tich_pham_vi_moscow.md`), lịch Gantt và 3 tệp `02`, `03`, `04`.

---

## 2. Đường Cơ Sở Phạm Vi Theo Bảng MoSCoW

Đường cơ sở phạm vi `v1.0` được khóa theo 6 nhóm hạng mục trong [`phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md):

| Nhóm MoSCoW | Các mã hạng mục thuộc nhóm | Chính sách kiểm soát thay đổi tại `v1.0` |
| :--- | :--- | :--- |
| **M — Must-Have** *(Bắt buộc)* | `PV01–02`, `CN01–04`, `HT01–04`, `UI01–02`, `KT01–05`, `QL01–05` | **Khóa cứng:** Không được cắt bỏ. Đảm bảo luồng chính Web Demo (*Nhập đề → Giải từng bước → Hiển thị kết quả*), mô hình `1.5B–3B` (SFT + GRPO + SymPy) và đối chứng 3 mốc. *(Nếu RL không tăng `Pass@1` như kỳ vọng do giới hạn GPU/dữ liệu, kích hoạt Phương án dự phòng bằng kết quả tốt nhất + SymPy + phân tích nguyên nhân).* |
| **S — Should-Have** *(Nên có)* | `PV03` (Chuỗi số, PTVP), `HT05` (Reward curve), `HT06` (Docker), `UI03` (KaTeX), `UI04` (Báo đúng/sai bài mẫu), `KT06` (Phân tích lỗi), `QL06` (Biên bản họp) | **Kiểm soát có điều kiện:** Chỉ triển khai sau khi hoàn thành nhóm **Must-Have** (trừ `QL06` duy trì hàng tuần). Được phép thu hẹp hoặc cắt giảm bằng Change Request Mức 2 nếu trễ lịch Gantt hoặc thiếu GPU. |
| **C — Could-Have** *(Có thể có)* | `CN05` (TIR), `CN06` (Chấm từng bước), `HT07` (Sandbox TIR), `HT08` (Tăng tốc phản hồi), `UI05` (Bài mẫu), `UI06` (Lịch sử), `UI07` (Rate limit), `KT07` (Đối chứng mở rộng), `QL07` (Hướng dẫn Demo) | **Ưu tiên cắt giảm đầu tiên:** Chỉ làm khi còn dư thời gian và GPU; cắt bỏ ngay khi có nguy cơ trễ mốc bàn giao. |
| **W — Won't-Have** *(Ngoài `v1.0`)* | `PV04` (Môn toán khác), `PV05` (Đa ngôn ngữ), `CN07` (Pre-train / `>3B–7B`), `HT09` (Chịu tải cao), `UI08` (Đồ thị 2D/3D), `UI09` (Math OCR), `UI10` (Auth/Mobile/LMS), `QL08` (Bài báo khoa học) | **Từ chối mặc định trong `v1.0`:** Chuyển sang phiên bản `v2.0` để tránh trễ hạn; chỉ ngoại lệ nếu có phê duyệt Mức 3 của Giảng viên hướng dẫn. |

---

## 3. Phân Loại Mức Độ Thay Đổi Và Thẩm Quyền Phê Duyệt (CCB)

| Mức độ | Đặc điểm thay đổi | Ví dụ cụ thể trong dự án | Thẩm quyền phê duyệt |
| :--- | :--- | :--- | :--- |
| **Mức 1 — Nhỏ (Minor)** | Tinh chỉnh kỹ thuật nội bộ trong cùng 1 gói WBS; **không** đổi Deliverables, **không** trễ lịch Gantt, **không** vượt `16GB VRAM`. | Sửa mẫu dữ liệu Mock cho Web Demo (`UI01`, `UI02`); bổ sung ca kiểm thử cho bộ chấm SymPy (`KT03`); tinh chỉnh giao diện KaTeX (`UI03`). | **Nhóm trưởng (Vinh)** và thành viên giữ `R` của gói WBS liên quan thống nhất duyệt. |
| **Mức 2 — Trung bình (Moderate)** | Bật/tắt hoặc cắt giảm hạng mục **Should-Have / Could-Have**; điều chỉnh lịch Gantt nội bộ; đổi phân công RACI hoặc tách gói WBS. | Cắt giảm `CN05` (TIR) / `UI06` (Lưu lịch sử) khi thiếu thời gian; tạm hoãn `PV03` (Chuỗi số, PTVP) để dồn sức cho 3 chủ đề lõi; điều chuyển nhân sự giữa các gói WBS. | **Cả nhóm (5 thành viên)** họp đánh giá tác động lên lịch Gantt và **Nhóm trưởng (Vinh)** ký duyệt phiếu `CR`. |
| **Mức 3 — Lớn (Major)** | Thay đổi mục tiêu/KPI **Must-Have**, vượt trần `16GB VRAM` (`CN07`), mở rộng sang **Won't-Have**, hoặc thay đổi sản phẩm nộp cuối môn. | Kích hoạt **Phương án dự phòng** cho KPI `Pass@1`; bổ sung môn Đại số tuyến tính (`PV04`) hoặc Math OCR (`UI09`); dùng mô hình `> 3B–7B` (`CN07`). | Nhóm lập báo cáo đánh giá tác động trình **Giảng viên hướng dẫn (TS. Đỗ Oanh Cường)** phê duyệt. |

---

## 4. Quy Trình Xử Lý Yêu Cầu Thay Đổi Phạm Vi (6 Bước)

```mermaid
flowchart TD
    B1["1. Đề xuất thay đổi (Lập phiếu CR-XXX)"] --> B2["2. Nhóm trưởng tiếp nhận & Sàng lọc sơ bộ"]
    B2 --> K1{"Thuộc Won't-Have hoặc vượt giới hạn 16GB / 1 học kỳ?"}
    K1 -- "Có (không có lý do đặc biệt)" --> R1["Từ chối / Chuyển sang v2.0"]
    K1 -- "Không" --> B3["3. Đánh giá tác động (MoSCoW, Gantt, VRAM, RACI)"]
    B3 --> B4{"4. Phê duyệt theo thẩm quyền (Mức 1 / 2 / 3)"}
    B4 -- "Từ chối" --> R2["Đóng CR (Rejected) & Ghi Change Log"]
    B4 -- "Phê duyệt" --> B5["5. Thực thi & Cập nhật MoSCoW, Gantt, Tệp 02-03-04 trên Git"]
    B5 --> B6["6. Nghiệm thu thay đổi & Đóng CR (Closed)"]
```

### Diễn giải chi tiết từng bước
1. **Bước 1 — Đề xuất thay đổi:** Thành viên lập **Phiếu yêu cầu thay đổi (`CR-XXX`)** theo mẫu ở Mục 5, ghi rõ mã MoSCoW / WBS liên quan và lý do.
2. **Bước 2 — Sàng lọc sơ bộ:** Nhóm trưởng đối chiếu với bảng MoSCoW. Nếu đề xuất rơi vào **Won't-Have** (`PV04–05`, `CN07`, `HT09`, `UI08–10`, `QL08`) mà không có yêu cầu đặc biệt từ Giảng viên, loại bỏ sớm và ghi nhận sang `v2.0`.
3. **Bước 3 — Đánh giá tác động:** Đánh giá trên 4 khía cạnh:
   - **Phạm vi & MoSCoW:** Có làm đổi mức ưu tiên hoặc ảnh hưởng nhóm `Must-Have` không?
   - **Tiến độ & Lịch Gantt:** Có làm trễ các Cổng kiểm soát (`Cổng 1`, `Cổng 2`, `Cổng 3`) hay hạn nộp cuối kỳ không?
   - **Tài nguyên GPU:** Có vượt mức `16GB VRAM` hoặc giới hạn thời gian phiên chạy không?
   - **Nhân lực & RACI:** Có làm quá tải thành viên nào trong `04_raci_va_kiem_soat_pham_vi.md` không?
4. **Bước 4 — Phê duyệt:** Trình cấp có thẩm quyền (Mức 1, 2 hoặc 3) ra quyết định: `Approved`, `Deferred` hoặc `Rejected`.
5. **Bước 5 — Thực thi & Cập nhật đồng bộ:** Khi `CR` được duyệt, cập nhật đồng bộ bảng MoSCoW (`phan_tich_pham_vi_moscow.md`), lịch Gantt và các tệp `02`, `03`, `04` trên nhánh `nhom02-66httt2`, kèm commit ghi rõ mã `CR` (ví dụ: `docs(nhom02-66httt2): cap nhat pham vi theo CR-001`).
6. **Bước 6 — Xác nhận & Đóng CR:** Nhóm trưởng kiểm tra kết quả sau điều chỉnh và cập nhật trạng thái `Closed` vào Sổ theo dõi thay đổi ở Mục 6.

---

## 5. Biểu Mẫu Phiếu Yêu Cầu Thay Đổi (Change Request Form)

```markdown
### PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI (CR-XXX)
- **Ngày đề xuất:** YYYY-MM-DD
- **Người đề xuất:** [Họ tên thành viên]
- **Mức độ thay đổi:** [ ] Mức 1 (Nhỏ)  |  [ ] Mức 2 (Trung bình)  |  [ ] Mức 3 (Lớn)
- **Mã WBS / Mã MoSCoW liên quan:** [VD: WBS 1.2.1 / PV03]

1. **Mô tả nội dung cần thay đổi:**
   [Nêu rõ trạng thái hiện tại và đề xuất thay đổi mới]
2. **Lý do đề xuất:**
   [VD: Thiếu thời gian GPU 16GB, trễ lịch Gantt, hoặc góp ý của Giảng viên...]
3. **Đánh giá tác động:**
   - **Phạm vi & Mức MoSCoW:** [...]
   - **Tiến độ (Lịch Gantt / Số ngày ảnh hưởng):** [...]
   - **Tài nguyên GPU (VRAM / Thời gian phiên):** [...]
   - **Phân công RACI:** [...]
4. **Quyết định phê duyệt:**
   - **Trạng thái:** [ ] Approved  |  [ ] Deferred  |  [ ] Rejected
   - **Người phê duyệt & Ngày duyệt:** [Vinh / Nhóm 02 / GVHD — YYYY-MM-DD]
   - **Ghi chú điều kiện kèm theo (nếu có):** [...]
```

---

## 6. Sổ Theo Dõi Thay Đổi Phạm Vi (Change Request Log)

| Mã CR | Ngày đề xuất | Người đề xuất | Hạng mục / WBS liên quan | Tóm tắt thay đổi | Mức độ | Trạng thái | Ngày cập nhật |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: | :---: |
| `CR-000` | *(Mốc khởi tạo)* | Nhóm 02 | Toàn bộ `v1.0` | Thiết lập và khóa đường cơ sở phạm vi theo bảng MoSCoW mới (`PV`, `CN`, `HT`, `UI`, `KT`, `QL`) cho MVP môn QLDA CNTT | Baseline | `Approved` | `2026-12-10` |

---

## 7. Cơ Chế Vận Hành Thực Tế Chống Trễ Hạn

1. **Thứ tự ưu tiên nghiêm ngặt:** Hoàn thành toàn bộ nhóm **Must-Have** (`PV01–02`, `CN01–04`, `HT01–04`, `UI01–02`, `KT01–05`, `QL01–05`) trước khi mở **Should-Have** và **Could-Have**.
2. **Làm song song Web Demo:** Nhóm UI/Web (`1.4.1`) triển khai giao diện song song bằng dữ liệu Mock để không bị nghẽn theo tiến độ huấn luyện AI.
3. **Cắt giảm chủ động khi trễ lịch Gantt:** Trong họp tuần (`QL06`), nếu phát hiện nguy cơ thiếu GPU hoặc trễ mốc, ưu tiên cắt **Could-Have** trước, sau đó đến **Should-Have**, giữ nguyên **Must-Have** và **Phương án dự phòng** để đảm bảo nghiệm thu đúng hạn.
