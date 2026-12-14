# 03. Đánh Giá Nguồn Lực, Phân Tích Rủi Ro Kỹ Năng & Cân Bằng Tải

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách tài liệu:** Trần Đức Lập (`tranduclap` — MSV: `2251172404`)
- **Tài liệu liên kết:**
  - [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md)
  - [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md)
  - [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md)
  - [`04_checklist_kiem_tra_uoc_luong.md`](./04_checklist_kiem_tra_uoc_luong.md)

---

## 1. Đối Chiếu Nhu Cầu (`E`) Với Năng Lực (`Available Hours`) Trước Cân Bằng

Dữ liệu đầu vào lấy từ [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md) (quỹ giờ khả dụng đã trừ lịch học/thi và nhân `Focus Factor = 0.75`) và [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) (tổng `E = 151.0` giờ).

### 1.1. Mức độ sử dụng nhân lực (`Utilization %`) toàn dự án — Trước điều chỉnh

| Thành viên (`GitHub`) | Các gói WBS tham gia (`R` / phối hợp) | Tổng `E` được giao | `Available Hours` | `Utilization (%)` | Trạng thái |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Bùi Quang Vinh** (`VinhIT2`) | `1.1.2` (3.0), `1.2.3` (13.0), `1.6.2` (4.0) | `20.0h` | `45.0h` | **44.4%** | Dư tải (`< 60%`) |
| **Nguyễn Huy Hoàng** (`Hoangde-v`) | `1.1.3` (4.0), `1.2.1` (5.0), `1.4.1` (10.0), `1.4.2` (6.0), `1.4.3` (5.5), `1.4.4` (9.0), `1.5.1` (3.0), `1.6.2` (2.0) | `44.5h` | `48.0h` | **92.7%** | Cận biên (`86%–100%`) |
| **Nguyễn Hữu Luân** (`HuuLuan-Nguyen`) | `1.1.1` (3.0), `1.2.1` (8.0), `1.5.1` (2.5), `1.5.2` (8.5), `1.6.2` (2.0) | `24.0h` | `42.0h` | **57.1%** | Dư tải (`< 60%`) |
| **Hà Thị My** (`HaThiMy-206`) | `1.1.1` (3.0), `1.2.2` (11.0), `1.3.3` (9.0), `1.5.3` (3.0), `1.6.1` (6.0), `1.6.2` (2.0) | `34.0h` | `42.0h` | **81.0%** | Tối ưu (`60%–85%`) |
| **Trần Đức Lập** (`tranduclap`) | `1.1.2` (3.0), `1.3.1` (11.0), `1.3.2` (6.0), `1.5.1` (3.0), `1.5.3` (3.5), `1.6.2` (2.0) | `28.5h` | `42.0h` | **67.9%** | Tối ưu (`60%–85%`) |
| **Tổng / Chênh lệch** | **18 gói WBS (`1.1.1` → `1.6.2`)** | **`151.0h`** | **`219.0h`** | **Chênh lệch: `48.3%`** | **⚠️ Cần cân bằng** |

### 1.2. Phát hiện quá tải cục bộ theo cửa sổ thời gian (Milestone)
Khi bóc tách theo 3 cửa sổ thời gian từ [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md), phát hiện điểm quá tải nghiêm trọng ở **Cửa sổ 3 (`2027-01-21 → 2027-02-07`)**:
- **Nguyễn Huy Hoàng (`Hoangde-v`):** Quỹ khả dụng Cửa sổ 3 là `15.75h`, nhưng tổng giờ giao trong giai đoạn này lên tới `6.0 (1.4.2) + 9.0 (1.4.4) + 3.0 (1.5.1) + 2.0 (1.6.2) = 20.0h` → **`Utilization = 127.0%` (Quá tải `> 100%`)**.
- Trong khi đó, **Bùi Quang Vinh (`VinhIT2`)** ở Cửa sổ 3 mới dùng `4.0h / 14.62h` (`27.4%`) và ở Cửa sổ 2 mới dùng `13.0h / 20.63h` (`63.0%`).

---

## 2. Phương Án Cân Bằng Tải Nguồn Lực (Resource Leveling & Smoothing)

### 2.1. Các hành động điều chỉnh cụ thể
1. **San tải dữ liệu `1.2.1` (Cửa sổ 2):** Chuyển `3.0h` công việc chuẩn hóa LaTeX & kiểm tra trùng lặp từ `Hoangde-v` (`5.0h → 2.0h`) sang `HuuLuan-Nguyen` (`8.0h → 11.0h`) để Hoàng tập trung hoàn thành Web Mock `1.4.1` đúng hạn.
2. **Ghép cặp (`Pair Work`) cho `1.4.3` Docker & `1.4.4` Tiện ích Backend (Cửa sổ 2–3):** `VinhIT2` (đang dư tải `44.4%`) nhận phụ trách phần cấu hình `Dockerfile` backend (`1.4.3`: Vinh `4.0h`, Hoàng `1.5h`) và phần Rate limit / API caching (`1.4.4`: Vinh `4.0h`, Hoàng `5.0h`).
3. **Điều phối tải viết Báo cáo tổng kết `1.6.2` (Cửa sổ 3):** `VinhIT2` (`4.0h → 5.0h`) và `HuuLuan-Nguyen` (`2.0h → 3.0h`) gánh phần tổng hợp báo cáo & số liệu; giảm tải cho `Hoangde-v` (`2.0h → 1.0h`), `HaThiMy-206` (`2.0h → 1.5h`), `tranduclap` (`2.0h → 1.5h`).

### 2.2. Bảng so sánh Trước – Sau điều chỉnh (`Utilization %`)

| Thành viên | `Available Hours` | Trước điều chỉnh (`E` / `Util %`) | **Sau điều chỉnh (`E` / `Util %`)** | Trạng thái sau điều chỉnh |
| :--- | :---: | :---: | :---: | :--- |
| **Bùi Quang Vinh** (`VinhIT2`) | `45.0h` | `20.0h` (`44.4%`) | **`29.0h` (`64.4%`)** | Tối ưu (`60%–85%`) |
| **Nguyễn Huy Hoàng** (`Hoangde-v`) | `48.0h` | `44.5h` (`92.7%` — *Cửa sổ 3: 127%*) | **`32.5h` (`67.7%` — *Cửa sổ 3: 95.2%*)** | Tối ưu (`60%–85%`), hết quá tải |
| **Nguyễn Hữu Luân** (`HuuLuan-Nguyen`) | `42.0h` | `24.0h` (`57.1%`) | **`28.0h` (`66.7%`)** | Tối ưu (`60%–85%`) |
| **Hà Thị My** (`HaThiMy-206`) | `42.0h` | `34.0h` (`81.0%`) | **`33.5h` (`79.8%`)** | Tối ưu (`60%–85%`) |
| **Trần Đức Lập** (`tranduclap`) | `42.0h` | `28.5h` (`67.9%`) | **`28.0h` (`66.7%`)** | Tối ưu (`60%–85%`) |
| **Tổng / Chênh lệch Max–Min** | **`219.0h`** | **`151.0h` / Chênh `48.3%`** | **`151.0h` / Chênh `15.4%`** | **Đạt chuẩn `<= 20%` & `0` quá tải** |

*(Nếu kích hoạt toàn bộ Quỹ dự phòng `22.65h` chia đều ~`4.5h/người`, mức sử dụng của 5 thành viên tăng lên `74.4% – 90.5%`, vẫn hoàn toàn `<= 100%`.)*

### 2.3. Chi tiết điều chuyển cân bằng tải (Mục 10.2–10.3 TH3)

| Gói WBS (Issue) | Nguyên nhân | Kỹ thuật xử lý | Người chuyển → Người nhận mới | Giờ điều chuyển | Ngày thay đổi |
| :---: | :--- | :--- | :--- | :---: | :---: |
| `1.2.1` (`#27`) | `Hoangde-v` trùng tải với `1.4.1` Web Mock | Resource Smoothing | `Hoangde-v` → `HuuLuan-Nguyen` | `3.0h` | `2026-12-14` |
| `1.4.3` (`#32`) | `Hoangde-v` cận biên (`92.7%`) | Resource Smoothing | `Hoangde-v` → `VinhIT2` | `4.0h` | `2026-12-14` |
| `1.4.4` (`#34`) | `Hoangde-v` quá tải Cửa sổ 3 (`127.0%`) | Resource Smoothing | `Hoangde-v` → `VinhIT2` | `4.0h` | `2026-12-14` |
| `1.6.2` (`#20`) | San đều tải tổng hợp báo cáo cuối kỳ | Resource Smoothing | `Hoangde-v` (`-1.0h`), `HaThiMy-206` (`-0.5h`), `tranduclap` (`-0.5h`) → `VinhIT2` (`+1.0h`), `HuuLuan-Nguyen` (`+1.0h`) | `2.0h` | `2026-12-14` |

---

## 3. Phân Tích Khoảng Trống Kỹ Năng (Skill Gap) & Điểm Nghẽn Đơn Điểm (SPOF)

Dựa trên bảng **Skill Matrix** tại [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md):

| Vấn đề nhận diện | Gói WBS ảnh hưởng | Mô tả rủi ro cụ thể | Biện pháp khắc phục (`Pair Work` / `Backup` / Đào tạo) |
| :--- | :--- | :--- | :--- |
| **SPOF 1:** Chỉ có `VinhIT2` (điểm `4`) chuyên sâu RL GRPO | `1.2.3` (`#19`) | Nếu Vinh bận lịch thi hoặc gặp lỗi kẹt reward, không có người thay thế trực tiếp. | Chỉ định **`HaThiMy-206`** (điểm SFT `3`, Python `4`) làm **Backup**, tham gia `Pair Work` đọc log và chạy lại script checkpoint từ `1.2.2`. |
| **SPOF 2:** Chỉ có `tranduclap` (điểm `5`) phụ trách chính SymPy | `1.3.1` (`#35`), `1.3.2` (`#36`) | Nếu Lập gặp ca biểu thức Giải tích khó gây treo parser sẽ chậm **Cổng 2**. | Chỉ định **`HuuLuan-Nguyen`** (điểm Toán `4`) rà soát công thức LaTeX đầu vào; **`VinhIT2`** review cơ chế Timeout trước Cổng 2. |
| **SPOF 3:** `Hoangde-v` (điểm `5`) ôm toàn bộ khối Web & Docker | `1.4.1`–`1.4.4` | Dễ quá tải cuối kỳ nếu UI + Docker + tích hợp dồn cùng lúc. | Đã chuyển phần Docker backend (`1.4.3`) & Rate limit (`1.4.4`) sang `Pair Work` với **`VinhIT2`** (điểm Frontend/Docker `3`). |
| **Skill Gap 1:** Chưa có kinh nghiệm xử lý OOM trên GPU `16GB` khi chạy QLoRA + GRPO | `1.2.2`, `1.2.3` | `HaThiMy-206` (điểm LLM `3`) có thể mất nhiều giờ debug VRAM/batch size. | Dành `2.0h` đầu của `1.2.2` để test khung Unsloth/TRL chuẩn trên mẫu nhỏ (`50` bài) cùng `VinhIT2` trước khi train toàn tập. |

---

## 4. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu & Ngân Sách (5 Câu Hỏi TH3)

1. **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?** Có — bộ dữ liệu ~`400–600` bài Giải tích tiếng Việt được tự biên soạn và chuẩn hóa từ học liệu/giáo trình mở phục vụ học thuật, không vi phạm bản quyền thương mại (xem [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md)).
2. **Số bản ghi đã gán nhãn có phù hợp thời gian không?** Có — với ~`400–600` bài (3 chủ đề lõi), quỹ `13.0h` của `HuuLuan-Nguyen` (`11.0h`) và `Hoangde-v` (`2.0h`) kết hợp script lọc trùng tự động hoàn toàn khả thi trong cửa sổ `2026-12-15 → 2026-12-28` (Issue `#27`).
3. **GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?** Có — mô hình `1.5B–3B` dùng QLoRA 4-bit vừa vặn GPU `16GB VRAM` (Kaggle P100/T4x2 & Colab T4); 5 laptop cá nhân đủ RAM 8–16 GB để code SymPy, Web Demo và Docker (xem [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md)).
4. **API/Hosting có nằm trong ngân sách không?** Có — nhóm không bắt buộc dùng API trả phí; tổng chi phí tiền mặt trực tiếp tối đa `586.500 VNĐ` (đã gồm dự phòng 15%), tương đương `~117.000 VNĐ/sinh viên` (xem [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md)).
5. **Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?** Luân phiên `5` tài khoản Kaggle (`150h/tuần` toàn nhóm) + Google Colab Free; phương án dự phòng cuối là thuê GPU ngắn hạn Vast.ai/RunPod (~`8.000đ/giờ`, tối đa `20h` từ quỹ dự phòng) và lưu checkpoint thường xuyên lên Google Drive/HF Hub.

---

## 5. Kế Hoạch Đồng Bộ Lại GitHub Projects (Task 02 ↔ Task 03)

Sau khi chốt bảng PERT và cân bằng tải, nhóm cập nhật đồng bộ lên **GitHub Project #4** (`https://github.com/users/VinhIT2/projects/4`) và tệp [`02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md):
1. **Cập nhật trường `Estimate`:** Chuyển từ tổng `142` giờ (sơ bộ Task 02) sang **`151.0` giờ** theo giá trị `E` của PERT (cụ thể tăng các gói có rủi ro cao: `1.2.1`: `12→13`, `1.2.2`: `10→11`, `1.2.3`: `12→13`, `1.3.1`: `10→11`, `1.3.3`: `8→9`, `1.4.3`: `5→5.5`, `1.4.4`: `8→9`, `1.5.1`: `8→8.5`, `1.5.2`: `8→8.5`, `1.5.3`: `6→6.5`, `1.6.1`: `5→6`, `1.6.2`: `10→12`).
2. **Cập nhật `Assignees` & `Target Date`:** Bổ sung `VinhIT2` vào Issue `#32` (`1.4.3`) và `#34` (`1.4.4`) theo phương án `Pair Work` sau cân bằng tải; giữ nguyên mốc đóng **Cổng 1, 2, 3** và hạn cuối `2027-02-07`.

> *Xác nhận rà soát: tranduclap — 2026-12-14.*
