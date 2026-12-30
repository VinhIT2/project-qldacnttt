# 02. Mạng Công Việc PDM & Tính Toán Đường Găng (CPM / PERT–CPM)

- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`nhom02-66httt2`)
- **Đề tài NCKH:** *Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu* (`v1.0`)
- **Người phụ trách tài liệu:** Trần Đức Lập (`tranduclap` — MSV: `2251172404`)
- **Phối hợp rà soát:** Bùi Quang Vinh (`VinhIT2`), Hà Thị My (`HaThiMy-206`)
- **Tài liệu liên kết:**
  - [`01_quan_he_phu_thuoc_va_thoi_luong.md`](./01_quan_he_phu_thuoc_va_thoi_luong.md)
  - [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](./03_bieu_do_gantt_va_toi_uu_tien_do.md)
  - [`../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md`](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md)

---

## 1. Bảng Tính CPM Đầy Đủ (100% WBS Cấp 3 — Chưa Nén Tiến Độ)

> **Quy ước:** Bắt đầu tại thời điểm **`0`** (`2026-12-01`). Đơn vị thống nhất toàn mạng: **ngày lịch**.
> - Duyệt xuôi: `ES_j = max(EF_i + Lag_ij)`, `EF_i = ES_i + D_i`
> - Duyệt ngược: `LF_i = min(LS_j - Lag_ij)`, `LS_i = LF_i - D_i`
> - `TF_i = LS_i - ES_i = LF_i - EF_i` | `FF_i = min(ES_j - Lag_ij) - EF_i` *(luôn thỏa `0 <= FF_i <= TF_i`)*

| Mã WBS | Issue | Duration `D` (ngày) | Predecessors | `ES` | `EF` | `LS` | `LF` | Total Float (`TF`) | Free Float (`FF`) | Găng (`TF = 0`)? |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.1.1`** | `#22` | `4` | `—` | `0` | `4` | `0` | `4` | **`0`** | `0` | **Có** |
| **`1.1.2`** | `#18` | `4` | `1.1.1` | `4` | `8` | `88` | `92` | `84` | `0` | Không |
| **`1.1.3`** | `#30` | `5` | `1.1.1` | `4` | `9` | `4` | `9` | **`0`** | `0` | **Có** |
| **`1.2.1`** | `#27` | `12` | `1.1.1, 1.1.3` | `9` | `21` | `9` | `21` | **`0`** | `0` | **Có** |
| **`1.2.2`** | `#23` | `21` | `1.2.1, 1.1.3` | `21` | `42` | `21` | `42` | **`0`** | `0` | **Có** |
| **`1.2.3`** | `#19` | `24` | `1.2.2, 1.3.2` | `42` | `66` | `42` | `66` | **`0`** | `0` | **Có** |
| **`1.3.1`** | `#35` | `19` | `1.1.3` | `9` | `28` | `12` | `31` | `3` | `0` | Không |
| **`1.3.2`** | `#36` | `11` | `1.3.1` | `28` | `39` | `31` | `42` | `3` | `3` | Không |
| **`1.3.3`** | `#24` | `14` | `1.5.3` | `89` | `103` | `89` | `103` | **`0`** | `0` | **Có** |
| **`1.4.1`** | `#31` | `15` | `1.1.3` | `9` | `24` | `71` | `86` | `62` | `0` | Không |
| **`1.4.2`** | `#33` | `10` | `1.4.1, 1.5.2 (FS-10)` | `72` | `82` | `86` | `96` | `14` | `0` | Không |
| **`1.4.3`** | `#32` | `5` | `1.4.1` | `24` | `29` | `98` | `103` | `74` | `74` | Không |
| **`1.4.4`** | `#34` | `7` | `1.4.2` | `82` | `89` | `96` | `103` | `14` | `14` | Không |
| **`1.5.1`** | `#29` | `5` | `1.2.3, 1.3.2, 1.4.1` | `66` | `71` | `98` | `103` | `32` | `32` | Không |
| **`1.5.2`** | `#28` | `16` | `1.2.3` | `66` | `82` | `66` | `82` | **`0`** | `0` | **Có** |
| **`1.5.3`** | `#26` | `7` | `1.2.3, 1.5.2` | `82` | `89` | `82` | `89` | **`0`** | `0` | **Có** |
| **`1.6.1`** | `#25` | `11` | `1.1.2` | `8` | `19` | `92` | `103` | `84` | `84` | Không |
| **`1.6.2`** | `#20` | `4` | `1.5.1, 1.5.2, 1.5.3, 1.4.3, 1.4.4, 1.3.3, 1.6.1` | `103` | `107` | `103` | `107` | **`0`** | `0` | **Có** |

- **Tổng thời lượng dự án chưa nén (`T_dự án`):** **`107` ngày lịch** (`≈ 15.29` tuần).
- **Chuỗi Đường găng (`Critical Path`, `TF = 0`):**
  ```text
  1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.2.3 → 1.5.2 → 1.5.3 → 1.3.3 → 1.6.2
  ```
  *(Kiểm chứng: `4 + 5 + 12 + 21 + 24 + 16 + 7 + 14 + 4 = 107` ngày lịch).*
- **Lưu ý nhánh cận găng (`Near-Critical Path`):** Nhánh `1.3.1 → 1.3.2` chỉ có `TF = 3` ngày; nếu SymPy bị trễ quá 3 ngày sẽ lập tức biến thành đường găng mới chặn `1.2.3` (**Cổng 2**).

---

## 2. Sơ Đồ Mạng Công Việc PDM (Mermaid `flowchart LR`)

```mermaid
flowchart LR
    classDef crit fill:#fee2e2,stroke:#b60205,stroke-width:2.5px,color:#7f1d1d,font-weight:bold;
    classDef norm fill:#f1f5f9,stroke:#64748b,stroke-width:1.2px,color:#0f172a;

    W111["1.1.1 (#22)<br/>4d | ES:0 EF:4<br/>TF:0"]:::crit
    W112["1.1.2 (#18)<br/>4d | ES:4 EF:8<br/>TF:84"]:::norm
    W113["1.1.3 (#30)<br/>5d | ES:4 EF:9<br/>TF:0"]:::crit
    W121["1.2.1 (#27)<br/>12d | ES:9 EF:21<br/>TF:0"]:::crit
    W122["1.2.2 (#23)<br/>21d | ES:21 EF:42<br/>TF:0"]:::crit
    W123["1.2.3 (#19)<br/>24d | ES:42 EF:66<br/>TF:0"]:::crit
    W131["1.3.1 (#35)<br/>19d | ES:9 EF:28<br/>TF:3"]:::norm
    W132["1.3.2 (#36)<br/>11d | ES:28 EF:39<br/>TF:3"]:::norm
    W133["1.3.3 (#24)<br/>14d | ES:89 EF:103<br/>TF:0"]:::crit
    W141["1.4.1 (#31)<br/>15d | ES:9 EF:24<br/>TF:62"]:::norm
    W142["1.4.2 (#33)<br/>10d | ES:72 EF:82<br/>TF:14"]:::norm
    W143["1.4.3 (#32)<br/>5d | ES:24 EF:29<br/>TF:74"]:::norm
    W144["1.4.4 (#34)<br/>7d | ES:82 EF:89<br/>TF:14"]:::norm
    W151["1.5.1 (#29)<br/>5d | ES:66 EF:71<br/>TF:32"]:::norm
    W152["1.5.2 (#28)<br/>16d | ES:66 EF:82<br/>TF:0"]:::crit
    W153["1.5.3 (#26)<br/>7d | ES:82 EF:89<br/>TF:0"]:::crit
    W161["1.6.1 (#25)<br/>11d | ES:8 EF:19<br/>TF:84"]:::norm
    W162["1.6.2 (#20)<br/>4d | ES:103 EF:107<br/>TF:0"]:::crit

    W111 ==> W113
    W111 --> W112
    W111 --> W121
    W112 --> W161
    W113 ==> W121
    W113 --> W131
    W113 --> W141
    W121 ==> W122
    W131 --> W132
    W122 ==> W123
    W132 --> W123
    W141 --> W143
    W141 --> W142
    W141 --> W151
    W132 --> W151
    W123 --> W151
    W123 ==> W152
    W123 --> W153
    W152 -. "FS-10d" .-> W142
    W152 ==> W153
    W153 ==> W133
    W142 --> W144
    W151 --> W162
    W152 --> W162
    W153 --> W162
    W143 --> W162
    W144 --> W162
    W133 ==> W162
    W161 --> W162
```

*(Các nút viền đỏ đậm và mũi tên nét dày `==>` là **Đường găng**.)*

---

## 3. Phân Tích Xác Suất Hoàn Thành Đúng Hạn (`PERT–CPM` / `Z-score`)

Quy đổi độ lệch chuẩn `σ_E` (giờ) từ Task 03 sang đơn vị **ngày lịch** theo đúng quỹ giờ khả dụng của từng gói trên đường găng: `σ_D = (σ_E / Cap_tuần) × 7`.

| Gói găng | `σ_E` (h) | Quỹ giờ/tuần (`Σ h/w`) | `σ_D` (ngày) | `σ²_D` (ngày²) |
| :---: | :---: | :---: | :---: | :---: |
| **`1.1.1`** | `0.67` | `15.75` | `0.30` | `0.09` |
| **`1.1.3`** | `0.33` | `8.63` | `0.27` | `0.07` |
| **`1.2.1`** | `4.00` | `16.50` | `1.70` | `2.89` |
| **`1.2.2`** | `3.00` | `7.88` | `2.67` | `7.13` |
| **`1.2.3`** | `4.00` | `8.25` | `3.39` | `11.49` |
| **`1.5.2`** | `2.33` | `7.88` | `2.07` | `4.28` |
| **`1.5.3`** | `2.00` | `15.75` | `0.89` | `0.79` |
| **`1.3.3`** | `2.33` | `7.88` | `2.07` | `4.28` |
| **`1.6.2`** | `2.00` | `40.50` | `0.35` | `0.12` |
| **Tổng đường găng** | — | — | **`σ_CP = √31.14 = 5.58`** | **`Σσ²_D = 31.14`** |

### Tính chỉ số `Z-score` đối chiếu hạn chót học phần (`T_mục tiêu = 69 ngày` — `2026-12-01 → 2027-02-07`)
- **Trước nén tiến độ (`D_CP = 107 ngày`):**
  ```text
  Z = (T_mục tiêu - D_CP) / σ_CP = (69 - 107) / 5.58 = -6.81
  ```
  → Xác suất hoàn thành đúng hạn **`P(X ≤ 69 ngày) ≈ 0%`** (`< 85%`).
- **Kết luận bắt buộc:** Nếu giữ nguyên quan hệ `FS` cứng và để các gói AI (`1.2.2`, `1.2.3`, `1.5.2`), phân tích lỗi (`1.5.3`) cùng gói mở rộng `Could-Have` (`1.3.3`) chạy tuần tự 1 người/gói thì dự án **chắc chắn trễ hạn 38 ngày**. Nhóm **bắt buộc phải nén tiến độ** ở tệp [`03_bieu_do_gantt_va_toi_uu_tien_do.md`](./03_bieu_do_gantt_va_toi_uu_tien_do.md) *(Crashing + Fast Tracking + ưu tiên MoSCoW)*.
- **Đối chiếu nhanh nếu nén về `D_CP = 60 ngày`:** `Z = (69 - 60) / 5.58 = +1.61` → **`P(X ≤ 69 ngày) ≈ 94.63%`** *(sát ngưỡng tin cậy khuyến nghị `95%`!)*.

> *Xác nhận rà soát: tranduclap — 2026-12-21.*
