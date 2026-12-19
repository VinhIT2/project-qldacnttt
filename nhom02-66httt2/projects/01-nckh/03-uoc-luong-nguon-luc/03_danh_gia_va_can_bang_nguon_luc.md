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

Dữ liệu đầu vào lấy từ [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md) (quỹ giờ khả dụng đã trừ lịch học/thi và nhân `Focus Factor = 0.75`, tổng `376.50` giờ) và [`02_bang_uoc_luong_pert_wbs.md`](./02_bang_uoc_luong_pert_wbs.md) (tổng `E = 285.00` giờ).

### 1.1. Mức độ sử dụng nhân lực (`Utilization %`) toàn dự án — Trước điều chỉnh

| Thành viên (`GitHub`) | Các gói WBS tham gia (`R` / phối hợp) | Tổng `E` được giao | `Available Hours` | `Utilization (%)` | Trạng thái |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Bùi Quang Vinh** (`VinhIT2`) | `1.1.2` (4.0), `1.2.3` (28.0), `1.6.2` (8.0) | `40.00h` | `76.50h` | **52.3%** | Dư tải (`< 60%`) |
| **Nguyễn Huy Hoàng** (`Hoangde-v`) | `1.1.3` (6.0), `1.2.1` (12.0), `1.4.1` (18.0), `1.4.2` (12.0), `1.4.3` (11.0), `1.4.4` (15.0), `1.5.1` (6.0), `1.6.2` (4.0) | `84.00h` | `79.50h` | **105.7%** | **⚠️ Quá tải (`> 100%`)** |
| **Nguyễn Hữu Luân** (`HuuLuan-Nguyen`) | `1.1.1` (4.0), `1.2.1` (14.0), `1.5.1` (5.0), `1.5.2` (17.0), `1.6.2` (3.0) | `43.00h` | `73.50h` | **58.5%** | Dư tải (`< 60%`) |
| **Hà Thị My** (`HaThiMy-206`) | `1.1.1` (4.0), `1.2.2` (23.0), `1.3.3` (15.0), `1.5.3` (7.0), `1.6.1` (12.0), `1.6.2` (3.5) | `64.50h` | `73.50h` | **87.8%** | Cận biên (`86%–100%`) |
| **Trần Đức Lập** (`tranduclap`) | `1.1.2` (4.0), `1.3.1` (21.0), `1.3.2` (12.0), `1.5.1` (6.0), `1.5.3` (7.0), `1.6.2` (3.5) | `53.50h` | `73.50h` | **72.8%** | Tối ưu (`60%–85%`) |
| **Tổng / Chênh lệch** | **18 gói WBS (`1.1.1` → `1.6.2`)** | **`285.00h`** | **`376.50h`** | **Chênh lệch: `53.4%`** | **⚠️ Cần cân bằng** |

### 1.2. Phát hiện quá tải cục bộ theo cửa sổ thời gian (Milestone)
Khi bóc tách theo 3 cửa sổ thời gian từ [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md), phát hiện điểm quá tải nghiêm trọng ở **Cửa sổ 3 (`2027-01-21 → 2027-02-07`)**:
- **Nguyễn Huy Hoàng (`Hoangde-v`):** Quỹ khả dụng Cửa sổ 3 là `25.87h`, nhưng tổng giờ giao trong giai đoạn này lên tới `12.0 (1.4.2) + 15.0 (1.4.4) + 6.0 (1.5.1) + 4.0 (1.6.2) = 37.00h` → **`Utilization = 143.0%` (Quá tải `> 100%`)**.
- Trong khi đó, **Bùi Quang Vinh (`VinhIT2`)** ở Cửa sổ 3 mới dùng `8.00h / 24.75h` (`32.3%`).

---

## 2. Phương Án Cân Bằng Tải Nguồn Lực (Resource Leveling & Smoothing)

### 2.1. Các hành động điều chỉnh cụ thể
1. **San tải dữ liệu `1.2.1` (Cửa sổ 2):** Chuyển `6.00h` công việc chuẩn hóa LaTeX & kiểm tra trùng lặp từ `Hoangde-v` (`12.0h → 6.0h`) sang `HuuLuan-Nguyen` (`14.0h → 20.0h`) để Hoàng tập trung hoàn thành Web Mock `1.4.1` đúng hạn.
2. **Ghép cặp (`Pair Work`) cho `1.4.3` Docker & `1.4.4` Tiện ích Backend (Cửa sổ 2–3):** `VinhIT2` (đang dư tải `52.3%`) nhận phụ trách phần cấu hình `Dockerfile` backend (`1.4.3`: Vinh `7.0h`, Hoàng `4.0h`) và phần Rate limit / API caching (`1.4.4`: Vinh `7.0h`, Hoàng `8.0h`).
3. **Điều phối tải `1.5.3`, `1.6.2` & dãn lịch `1.4.2` (Resource Leveling CS3):** Chuyển `3.00h` phân tích lỗi ở `1.5.3` từ `HaThiMy-206` (`7.0h → 4.0h`) sang `tranduclap` (`7.0h → 10.0h`); ở `1.6.2`, `VinhIT2` (`8.0h → 10.0h`) và `HuuLuan-Nguyen` (`3.0h → 4.0h`) gánh thêm phần tổng hợp báo cáo để giảm tải cho `Hoangde-v` (`4.0h → 2.0h`), `HaThiMy-206` (`3.5h → 3.0h`), `tranduclap` (`3.5h → 3.0h`). Đồng thời cho gói `1.4.2` (`#33`) khởi động sớm từ `2027-01-11` (`6.00h` cuối CS2 + `6.00h` đầu CS3), giúp tải Cửa sổ 3 của `Hoangde-v` giảm còn `22.00h / 25.87h = 85.0%` (CS2 là `34.00h / 36.38h = 93.5%`, không vượt `100%`).

### 2.2. Bảng so sánh Trước – Sau điều chỉnh (`Utilization %`)

| Thành viên | `Available Hours` | Trước điều chỉnh (`E` / `Util %`) | **Sau điều chỉnh (`E` / `Util %`)** | Trạng thái sau điều chỉnh |
| :--- | :---: | :---: | :---: | :--- |
| **Bùi Quang Vinh** (`VinhIT2`) | `76.50h` | `40.00h` (`52.3%`) | **`56.00h` (`73.2%`)** | Tối ưu (`60%–85%`) |
| **Nguyễn Huy Hoàng** (`Hoangde-v`) | `79.50h` | `84.00h` (`105.7%` — *CS3: 143%*) | **`62.00h` (`78.0%` — *CS3: 85.0%*)** | Tối ưu (`60%–85%`), hết quá tải |
| **Nguyễn Hữu Luân** (`HuuLuan-Nguyen`) | `73.50h` | `43.00h` (`58.5%`) | **`50.00h` (`68.0%`)** | Tối ưu (`60%–85%`) |
| **Hà Thị My** (`HaThiMy-206`) | `73.50h` | `64.50h` (`87.8%`) | **`61.00h` (`83.0%`)** | Tối ưu (`60%–85%`) |
| **Trần Đức Lập** (`tranduclap`) | `73.50h` | `53.50h` (`72.8%`) | **`56.00h` (`76.2%`)** | Tối ưu (`60%–85%`) |
| **Tổng / Chênh lệch Max–Min** | **`376.50h`** | **`285.00h` / Chênh `53.4%`** | **`285.00h` / Chênh `15.0%`** | **Đạt chuẩn `<= 20%` & `0` quá tải** |

*(Nếu kích hoạt toàn bộ Quỹ dự phòng `42.75h` chia đều ~`8.55h/người`, mức sử dụng của 5 thành viên tăng lên `79.7% – 94.6%`, vẫn hoàn toàn `<= 100%`.)*

### 2.3. Chi tiết điều chuyển cân bằng tải (Mục 10.2–10.3 TH3)

| Gói WBS (Issue) | Nguyên nhân | Kỹ thuật xử lý | Người chuyển → Người nhận mới | Giờ điều chuyển | Ngày thay đổi |
| :---: | :--- | :--- | :--- | :---: | :---: |
| `1.2.1` (`#27`) | `Hoangde-v` trùng tải với `1.4.1` Web Mock | Resource Smoothing | `Hoangde-v` → `HuuLuan-Nguyen` | `6.00h` | `2026-12-16` |
| `1.4.3` (`#32`) | `Hoangde-v` quá tải (`105.7%`) | Resource Smoothing | `Hoangde-v` → `VinhIT2` | `7.00h` | `2026-12-16` |
| `1.4.4` (`#34`) | `Hoangde-v` quá tải Cửa sổ 3 (`143.0%`) | Resource Smoothing | `Hoangde-v` → `VinhIT2` | `7.00h` | `2026-12-16` |
| `1.5.3` (`#26`) | `HaThiMy-206` cận biên (`87.8%`) | Resource Smoothing | `HaThiMy-206` → `tranduclap` | `3.00h` | `2026-12-16` |
| `1.6.2` (`#20`) | San đều tải tổng hợp báo cáo cuối kỳ | Resource Smoothing | `Hoangde-v` (`-2.0h`), `HaThiMy-206` (`-0.5h`), `tranduclap` (`-0.5h`) → `VinhIT2` (`+2.0h`), `HuuLuan-Nguyen` (`+1.0h`) | `3.00h` | `2026-12-16` |

### 2.4. Phân chia `E` theo thành viên sau Resource Leveling

> Tổng `E` của từng gói công việc không thay đổi khi cân bằng tải. `Resource Leveling` chỉ chuyển phần workload giữa các thành viên; tổng sau phân chia vẫn bằng đúng `E` của gói và tổng toàn nhóm giữ nguyên `285.00h`.

| Mã WBS | Tổng `E` (h) | Phân chia workload sau cân bằng |
| :---: | :---: | :--- |
| **`1.2.1`** (`#27`) | `26.00h` | Luân `20.00h` + Hoàng `6.00h` |
| **`1.4.3`** (`#32`) | `11.00h` | Vinh `7.00h` + Hoàng `4.00h` |
| **`1.4.4`** (`#34`) | `15.00h` | Vinh `7.00h` + Hoàng `8.00h` |
| **`1.5.3`** (`#26`) | `14.00h` | My `4.00h` + Lập `10.00h` |
| **`1.6.2`** (`#20`) | `22.00h` | Vinh `10.00h` + Luân `4.00h` + Hoàng `2.00h` + My `3.00h` + Lập `3.00h` |

| Thành viên | `E` sau cân bằng (h) | `Available Hours` (h) | `Utilization (%)` |
| :--- | :---: | :---: | :---: |
| **Bùi Quang Vinh** (`VinhIT2`) | `56.00h` | `76.50h` | `73.2%` *(Tối ưu)* |
| **Nguyễn Huy Hoàng** (`Hoangde-v`) | `62.00h` | `79.50h` | `78.0%` *(Tối ưu)* |
| **Nguyễn Hữu Luân** (`HuuLuan-Nguyen`) | `50.00h` | `73.50h` | `68.0%` *(Tối ưu)* |
| **Hà Thị My** (`HaThiMy-206`) | `61.00h` | `73.50h` | `83.0%` *(Tối ưu)* |
| **Trần Đức Lập** (`tranduclap`) | `56.00h` | `73.50h` | `76.2%` *(Tối ưu)* |
| **Tổng cộng / Chênh lệch Max–Min** | **`285.00h`** | **`376.50h`** | **Chênh `15.0%` (`<= 20%`, 0 quá tải)** |

---

## 3. Phân Tích Khoảng Trống Kỹ Năng (Skill Gap) & Điểm Nghẽn Đơn Điểm (SPOF)

Dựa trên bảng **Skill Matrix** tại [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md):

| Vấn đề nhận diện | Gói WBS ảnh hưởng | Mô tả rủi ro cụ thể | Biện pháp khắc phục (`Pair Work` / `Backup` / Đào tạo) |
| :--- | :--- | :--- | :--- |
| **SPOF 1:** Chỉ có `VinhIT2` (điểm `4`) chuyên sâu RL GRPO | `1.2.3` (`#19`) | Nếu Vinh bận lịch thi hoặc gặp lỗi kẹt reward, không có người thay thế trực tiếp. | Chỉ định **`HaThiMy-206`** (điểm SFT `3`, Python `4`) làm **Backup**, tham gia `Pair Work` đọc log và chạy lại script checkpoint từ `1.2.2`. |
| **SPOF 2:** Chỉ có `tranduclap` (điểm `4` — cao nhất mảng SymPy) phụ trách chính | `1.3.1` (`#35`), `1.3.2` (`#36`) | Nếu Lập gặp ca biểu thức Giải tích khó gây treo parser sẽ chậm **Cổng 2**. | Chỉ định **`HuuLuan-Nguyen`** (điểm Toán `4`) rà soát công thức LaTeX đầu vào; **`VinhIT2`** review cơ chế Timeout trước Cổng 2. |
| **SPOF 3:** `Hoangde-v` (điểm `4` — cao nhất mảng Web/Docker) ôm toàn bộ khối Web & Docker | `1.4.1`–`1.4.4` | Dễ quá tải cuối kỳ nếu UI + Docker + tích hợp dồn cùng lúc. | Đã chuyển phần Docker backend (`1.4.3`) & Rate limit (`1.4.4`) sang `Pair Work` với **`VinhIT2`** (điểm Frontend/Docker `3`). |
| **Skill Gap 1:** Chưa có kinh nghiệm xử lý OOM trên GPU `16GB` khi chạy QLoRA + GRPO | `1.2.2`, `1.2.3` | `HaThiMy-206` (điểm LLM `3`) có thể mất nhiều giờ debug VRAM/batch size. | Dành `2.0h` đầu của `1.2.2` để test khung Unsloth/TRL chuẩn trên mẫu nhỏ (`50` bài) cùng `VinhIT2` trước khi train toàn tập. |

---

## 4. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu & Ngân Sách (5 Câu Hỏi TH3)

1. **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?** Có — bộ dữ liệu ~`400–600` bài Giải tích tiếng Việt được tự biên soạn và chuẩn hóa từ học liệu/giáo trình mở phục vụ học thuật, không vi phạm bản quyền thương mại (xem [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md)).
2. **Số bản ghi đã gán nhãn có phù hợp thời gian không?** Có — với ~`400–600` bài (3 chủ đề lõi), quỹ `26.00h` của `HuuLuan-Nguyen` (`20.00h`) và `Hoangde-v` (`6.00h`) kết hợp script lọc trùng tự động hoàn toàn khả thi trong cửa sổ `2026-12-15 → 2026-12-28` (Issue `#27`).
3. **GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?** Có — mô hình `1.5B–3B` dùng QLoRA 4-bit vừa vặn GPU `16GB VRAM` (Kaggle P100/T4x2 & Colab T4); 5 laptop cá nhân đủ RAM 8–16 GB để code SymPy, Web Demo và Docker (xem [`01_co_cau_va_nang_luc_nguon_luc.md`](./01_co_cau_va_nang_luc_nguon_luc.md)).
4. **API/Hosting có nằm trong ngân sách không?** Có — nhóm không bắt buộc dùng API trả phí; tổng chi phí tiền mặt trực tiếp tối đa `586.500 VNĐ` (đã gồm dự phòng 15%), tương đương `~117.000 VNĐ/sinh viên` (xem [`05_du_toan_chi_phi_va_ha_tang.md`](./05_du_toan_chi_phi_va_ha_tang.md)).
5. **Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?** Luân phiên `5` tài khoản Kaggle (`150h/tuần` toàn nhóm) + Google Colab Free; phương án dự phòng cuối là thuê GPU ngắn hạn Vast.ai/RunPod (~`8.000đ/giờ`, tối đa `20h` từ quỹ dự phòng) và lưu checkpoint thường xuyên lên Google Drive/HF Hub.

---

## 5. Kế Hoạch Đồng Bộ Lại GitHub Projects (Task 02 ↔ Task 03)

Sau khi chốt bảng PERT và cân bằng tải, nhóm cập nhật đồng bộ lên **GitHub Project #4** (`https://github.com/users/VinhIT2/projects/4`) và tệp [`02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md):
1. **Cập nhật trường `Estimate`:** Chuyển từ tổng `142` giờ (sơ bộ Task 02) sang **`285.00` giờ** theo giá trị `E` của PERT sau chuẩn hóa (`1.1.1`: `8`, `1.1.2`: `8`, `1.1.3`: `6`, `1.2.1`: `26`, `1.2.2`: `23`, `1.2.3`: `28`, `1.3.1`: `21`, `1.3.2`: `12`, `1.3.3`: `15`, `1.4.1`: `18`, `1.4.2`: `12`, `1.4.3`: `11`, `1.4.4`: `15`, `1.5.1`: `17`, `1.5.2`: `17`, `1.5.3`: `14`, `1.6.1`: `12`, `1.6.2`: `22`).
2. **Cập nhật `Assignees` & `Start/Target Date`:** Bổ sung `VinhIT2` vào Issue `#32` (`1.4.3`) và `#34` (`1.4.4`) theo phương án `Pair Work`, và điều chỉnh `Start Date` của `#33` (`1.4.2`) sang `2027-01-11` sau cân bằng tải; giữ nguyên mốc đóng **Cổng 1, 2, 3** và hạn cuối `2027-02-07`.

> *Xác nhận rà soát: tranduclap — 2026-12-14.*
