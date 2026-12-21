# 03. Biểu Đồ Gantt, Kịch Bản Nén Tiến Độ & Schedule Baseline

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách tài liệu:** Bùi Quang Vinh (`VinhIT2` — PM) & Nguyễn Huy Hoàng (`Hoangde-v`)
- **Tài liệu liên kết:**
  - [`01_quan_he_phu_thuoc_va_thoi_luong.md`](./01_quan_he_phu_thuoc_va_thoi_luong.md)
  - [`02_mang_cong_viec_va_duong_gang_cpm.md`](./02_mang_cong_viec_va_duong_gang_cpm.md)
  - [`../02-github-projects/02_bang_anh_xa_wbs_issues.md`](../02-github-projects/02_bang_anh_xa_wbs_issues.md)

---

## 1. Biểu Đồ Gantt Chuẩn Hóa (Schedule Baseline `2026-12-01 → 2027-02-07` — 69 Ngày)

Các gói nằm trên **Đường găng** được đánh dấu bằng từ khóa **`crit`** trong Mermaid Gantt.

```mermaid
gantt
    title Biểu đồ Gantt Baseline — Nhóm 02 (66HTTT2) | v1.0 (10 tuần)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section 1.1 Quản lý dự án & Hạ tầng
    1.1.1 (#22) Charter, MoSCoW & Phạm vi         :crit, done, w111, 2026-12-01, 5d
    1.1.2 (#18) WBS, Gantt, RACI & CR             :done, w112, 2026-12-05, 6d
    1.1.3 (#30) Git, Kiến trúc & GPU 16GB         :crit, done, w113, 2026-12-06, 9d

    section 1.2 Dữ liệu & Huấn luyện mô hình
    1.2.1 (#27) Dữ liệu Giải tích LaTeX           :crit, w121, 2026-12-15, 14d
    1.2.2 (#23) Cold-start SFT 1.5B-3B            :crit, w122, 2026-12-29, 11d
    1.2.3 (#19) Huấn luyện RL GRPO + SymPy        :crit, w123, 2027-01-09, 12d

    section 1.3 Kiểm chứng SymPy
    1.3.1 (#35) Bộ chấm SymPy & Timeout           :w131, 2026-12-15, 14d
    1.3.2 (#36) Kiểm thử bộ chấm SymPy            :w132, 2026-12-29, 7d
    1.3.3 (#24) Mở rộng TIR Sandbox (Could)       :w133, 2027-01-30, 6d

    section 1.4 Web Demo & Đóng gói
    1.4.1 (#31) Web Demo cơ bản (Mock)            :w141, 2026-12-15, 16d
    1.4.3 (#32) Đóng gói Docker Demo              :w143, 2027-01-02, 9d
    1.4.2 (#33) KaTeX & Báo đúng/sai SymPy        :w142, 2027-01-11, 18d
    1.4.4 (#34) Bài mẫu, Lịch sử & Rate limit     :w144, 2027-01-29, 6d

    section 1.5 Kiểm thử & Đánh giá đối chứng
    1.5.1 (#29) Kiểm thử tích hợp E2E             :w151, 2027-01-21, 8d
    1.5.2 (#28) Đánh giá đối chứng 3 mốc & KPI    :crit, w152, 2027-01-21, 9d
    1.5.3 (#26) Reward curve & Phân tích lỗi      :w153, 2027-01-30, 6d

    section 1.6 Báo cáo, Theo dõi & Nghiệm thu
    1.6.1 (#25) Biên bản họp & HD Demo            :w161, 2026-12-01, 67d
    1.6.2 (#20) Báo cáo tổng kết & Slide bảo vệ   :crit, w162, 2027-01-30, 9d
```

---

## 2. Bài Toán Giả Lập Nén Tiến Độ (Schedule Compression Scenario)

- **Tình huống giả định (theo TH4 mục 10.2):** Gói kỹ thuật có `σ_D` lớn nhất trên đường găng là **`1.2.3` (`#19` — Huấn luyện RL GRPO với SymPy, `σ_E = 4.00h`, `σ_D = 3.39 ngày`)** bị **trễ 7 ngày** do ngắt phiên Kaggle/Colab và lỗi dao động hàm thưởng SymPy.
- **Mục tiêu:** Đề xuất tối thiểu **01 phương án Fast Tracking** và **01 phương án Crashing** tác động trực tiếp lên đường găng để bù lại độ trễ và đưa lịch về đúng hạn `2027-02-07`.

| Phương án | Gói găng tác động | Số ngày rút ngắn | Ảnh hưởng Utilization / Chi phí | Rủi ro phát sinh (Rework / Đường găng mới) | Quyết định chọn |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Fast Tracking** | `1.5.2` (`#28`) chạy chồng lấn `1.2.3` (`FS - 5d`): bắt đầu đánh giá mốc Gốc & SFT trước khi RL hoàn tất | **`-5 ngày`** | **Không tăng giờ công / chi phí tiền mặt** (tái cấu trúc script eval sớm) | Rủi ro phải chạy lại script đối chứng nếu thay đổi format output/checkpoint cuối (`rework ~2–3h`). | **Chọn (Ưu tiên 1)** |
| **Crashing** | `1.2.3` (`#19`): bổ sung `HaThiMy-206` (Backup SFT/Python `4`) ghép cặp chạy song song nhiều tài khoản Kaggle + thuê Vast.ai nếu cần | **`-4 ngày`** | Tăng tải `HaThiMy-206` thêm `~6h` (`83.0% → 91.2%`, vẫn `<= 100%`) + chi tối đa `~80.000 VNĐ` (từ quỹ GPU dự phòng `160.000 VNĐ`) | Cần `~2h` đầu để bàn giao log/checkpoint GRPO; có nguy cơ `1.3.1 → 1.3.2` (`TF = 3d`) trở thành **đường găng mới** nếu trễ. | **Chọn kết hợp (Ưu tiên 2)** |
| **Cắt giảm `Could-Have` (dự phòng cuối)** | Hoãn `1.3.3` (`#24` — TIR Sandbox, `14 ngày` chưa nén / `6 ngày` lịch nén) sang `v2.0` | **`-6 ngày`** *(hoặc `-14 ngày` chưa nén)* | Giảm tải `HaThiMy-206` (`-15.0h`), giải phóng GPU cho `1.2.3` | Không ảnh hưởng phạm vi `Must-Have` của `v1.0` (đúng quy tắc MoSCoW). | **Dự phòng nếu trễ > 7 ngày** |

> **Kết quả kiểm tra sau nén:** Kết hợp **Fast Tracking (`-5d`) + Crashing (`-4d`)** rút tổng **`-9 ngày`** (bù trọn `7 ngày` trễ + dư đệm `2 ngày`), giữ nguyên `100% Must-Have` và không thành viên nào vượt `100% Capacity`. *(Lưu ý: do nén `1.2.3`, nhánh `1.3.1 → 1.3.2` với `TF = 3 ngày` cần được theo dõi sát để không trở thành đường găng mới).*

---

## 3. Bảng Schedule Baseline Chốt Cuối Cùng (Đối Chiếu GitHub Projects)

| Mã WBS | Issue | Mốc Milestone (Due Date) | `Start Date` | `Target Date` | Đường găng (`critical-path`)? |
| :---: | :---: | :--- | :---: | :---: | :---: |
| **`1.1.1`** | `#22` | `1.1 Quản lý dự án & Hạ tầng` (`2026-12-14`) | `2026-12-01` | `2026-12-05` | **Có (`critical-path`)** |
| **`1.1.2`** | `#18` | `1.1 Quản lý dự án & Hạ tầng` (`2026-12-14`) | `2026-12-05` | `2026-12-10` | Không |
| **`1.1.3`** | `#30` | `1.1 Quản lý dự án & Hạ tầng` (`2026-12-14`) | `2026-12-06` | `2026-12-14` | **Có (`critical-path`)** |
| **`1.2.1`** | `#27` | `1.2 Dữ liệu & Huấn luyện mô hình` (`2027-01-20`) | `2026-12-15` | `2026-12-28` | **Có (`critical-path`)** |
| **`1.2.2`** | `#23` | `1.2 Dữ liệu & Huấn luyện mô hình` (`2027-01-20`) | `2026-12-29` | `2027-01-08` | **Có (`critical-path`)** |
| **`1.2.3`** | `#19` | `1.2 Dữ liệu & Huấn luyện mô hình` (`2027-01-20`) | `2027-01-09` | `2027-01-20` | **Có (`critical-path`)** |
| **`1.3.1`** | `#35` | `1.3 Kiểm chứng SymPy & Tích hợp nâng cao` (`2027-02-04`) | `2026-12-15` | `2026-12-28` | Không *(Cận găng `TF=3`)* |
| **`1.3.2`** | `#36` | `1.3 Kiểm chứng SymPy & Tích hợp nâng cao` (`2027-02-04`) | `2026-12-29` | `2027-01-04` | Không *(Cận găng `TF=3`)* |
| **`1.3.3`** | `#24` | `1.3 Kiểm chứng SymPy & Tích hợp nâng cao` (`2027-02-04`) | `2027-01-30` | `2027-02-04` | **Có (`critical-path`)** |
| **`1.4.1`** | `#31` | `1.4 Ứng dụng Web Demo & Đóng gói` (`2027-02-03`) | `2026-12-15` | `2026-12-30` | Không |
| **`1.4.2`** | `#33` | `1.4 Ứng dụng Web Demo & Đóng gói` (`2027-02-03`) | `2027-01-11` | `2027-01-28` | Không |
| **`1.4.3`** | `#32` | `1.4 Ứng dụng Web Demo & Đóng gói` (`2027-02-03`) | `2027-01-02` | `2027-01-10` | Không |
| **`1.4.4`** | `#34` | `1.4 Ứng dụng Web Demo & Đóng gói` (`2027-02-03`) | `2027-01-29` | `2027-02-03` | Không |
| **`1.5.1`** | `#29` | `1.5 Kiểm thử & Đánh giá đối chứng` (`2027-02-04`) | `2027-01-21` | `2027-01-28` | Không |
| **`1.5.2`** | `#28` | `1.5 Kiểm thử & Đánh giá đối chứng` (`2027-02-04`) | `2027-01-21` | `2027-01-29` | **Có (`critical-path`)** |
| **`1.5.3`** | `#26` | `1.5 Kiểm thử & Đánh giá đối chứng` (`2027-02-04`) | `2027-01-30` | `2027-02-04` | Không |
| **`1.6.1`** | `#25` | `1.6 Báo cáo, Theo dõi & Nghiệm thu` (`2027-02-07`) | `2026-12-01` | `2027-02-05` | Không |
| **`1.6.2`** | `#20` | `1.6 Báo cáo, Theo dõi & Nghiệm thu` (`2027-02-07`) | `2027-01-30` | `2027-02-07` | **Có (`critical-path`)** |

---

## 4. Minh Chứng Đồng Bộ GitHub Projects Roadmap

> *Sau khi PM (`VinhIT2`) cập nhật nhãn `critical-path` (`#B60205`), kiểm tra `Start Date`/`Target Date` và `Due Date` các Milestone trên **GitHub Project #4**, chụp ảnh màn hình chế độ **Roadmap View** và lưu vào `images/roadmap_baseline.png`.*

```markdown
![GitHub Projects Roadmap Baseline](./images/roadmap_baseline.png)
```

> *Trạng thái ảnh minh chứng: **PM (`VinhIT2`) chụp và bổ sung tệp `images/roadmap_baseline.png`**.*
