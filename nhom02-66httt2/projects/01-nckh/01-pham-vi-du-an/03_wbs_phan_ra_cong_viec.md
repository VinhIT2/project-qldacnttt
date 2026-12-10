# 03. Phân Rã Cấu Trúc Công Việc (WBS — Work Breakdown Structure)

- **Tên đề tài:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu (`v1.0`)
- **Nhóm thực hiện:** Nhóm 02 — Lớp `66HTTT2` (`Vinh, Hoàng, Luân, My, Lập`)
- **Người phụ trách tài liệu:** Hà Thị My *(MSV: `2451160812` — Lớp `66HTTT2`)*
- **Tài liệu liên kết:**
  - [`01_tong_quan_va_muc_tieu.md`](./01_tong_quan_va_muc_tieu.md)
  - [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md)
  - [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md)
  - [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md)
  - [`tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md`](./tai_lieu_nckh_goc/phan_tich_pham_vi_moscow.md)

---

## 1. Mục Tiêu & Quy Ước Cấu Trúc WBS 3 Cấp

Tài liệu này phân rã toàn bộ phạm vi phiên bản `v1.0` đã chốt tại [`02_tuyen_bo_pham_vi.md`](./02_tuyen_bo_pham_vi.md) thành **18 gói công việc (Work Packages)** để làm cơ sở lập lịch Gantt, phân công **RACI** tại [`04_raci_va_kiem_soat_pham_vi.md`](./04_raci_va_kiem_soat_pham_vi.md) và kiểm soát thay đổi tại [`05_kiem_soat_thay_doi_pham_vi.md`](./05_kiem_soat_thay_doi_pham_vi.md).

### Nguyên tắc xây dựng
1. **Cấu trúc 3 cấp chuẩn:**
   - **Cấp 1 (`1`):** Toàn bộ dự án `v1.0` (MVP bàn giao cuối môn QLDA CNTT).
   - **Cấp 2 (`1.1` → `1.6`):** **06 giai đoạn / hạng mục lớn** (Quản lý & Hạ tầng; Dữ liệu & Huấn luyện; Kiểm chứng SymPy; Ứng dụng Web Demo; Kiểm thử & Đánh giá; Báo cáo & Nghiệm thu).
   - **Cấp 3 (`1.1.1` → `1.6.2`):** **18 gói công việc** ánh xạ 1-1 với **18 sản phẩm bàn giao (`DEL-01` → `DEL-18`)**.
2. **Quy tắc 100% (100% Rule):** Bao phủ toàn bộ hạng mục `Must`, `Should`, `Could` trong bảng MoSCoW (`PV01–03`, `CN01–06`, `HT01–08`, `UI01–07`, `KT01–07`, `QL01–07`); **loại trừ hoàn toàn** nhóm `Won't-Have` (`PV04`, `PV05`, `CN07`, `HT09`, `UI08–10`, `QL08`).
3. **Thứ tự ưu tiên MoSCoW:** Hoàn thành toàn bộ gói **Must-Have** trước khi làm **Should-Have**, sau đó mới xét **Could-Have**. Riêng giao diện Web (`1.4.1`) được phát triển song song bằng dữ liệu giả lập (Mock) để không bị chờ nhóm AI.

---

## 2. Sơ Đồ Cây WBS 3 Cấp

### 2.1. Sơ đồ trực quan (Mermaid)

```mermaid
flowchart TD
    P["1. Dự án QLDA CNTT: Web Giải toán Giải tích tiếng Việt (v1.0)"]

    P --> G1["1.1 Quản lý dự án & Hạ tầng"]
    P --> G2["1.2 Dữ liệu & Huấn luyện mô hình"]
    P --> G3["1.3 Kiểm chứng SymPy"]
    P --> G4["1.4 Ứng dụng Web Demo & Đóng gói"]
    P --> G5["1.5 Kiểm thử & Đánh giá đối chứng"]
    P --> G6["1.6 Báo cáo, Theo dõi & Nghiệm thu"]

    G1 --> W111["1.1.1 Charter, MoSCoW & Phạm vi (DEL-01 / QL01)"]
    G1 --> W112["1.1.2 WBS, Gantt, RACI, Rủi ro & CR (DEL-02 / QL02-04)"]
    G1 --> W113["1.1.3 Git, Lưu trữ & GPU 16GB (DEL-03 / HT01,02,04)"]

    G2 --> W121["1.2.1 Dữ liệu Giải tích & Chia tập sạch (DEL-04 / PV01-03,KT01-02)"]
    G2 --> W122["1.2.2 Huấn luyện Cold-start SFT 1.5B-3B (DEL-05 / CN01,03)"]
    G2 --> W123["1.2.3 Huấn luyện RL GRPO + SymPy (DEL-06 / CN04)"]

    G3 --> W131["1.3.1 Bộ chấm SymPy & Timeout (DEL-07 / CN02,HT03)"]
    G3 --> W132["1.3.2 Kiểm thử bộ chấm SymPy (DEL-08 / KT03)"]
    G3 --> W133["1.3.3 Mở rộng TIR & Chấm từng bước (DEL-09 / CN05-06,HT07)"]

    G4 --> W141["1.4.1 Web Demo cơ bản: Nhập đề & Lời giải (DEL-10 / UI01-02)"]
    G4 --> W142["1.4.2 KaTeX & Báo đúng/sai SymPy (DEL-11 / UI03-04)"]
    G4 --> W143["1.4.3 Đóng gói Docker Demo (DEL-12 / HT06)"]
    G4 --> W144["1.4.4 Bài mẫu, Lịch sử, Rate limit & Tăng tốc (DEL-13 / UI05-07,HT08)"]

    G5 --> W151["1.5.1 Kiểm thử tích hợp hệ thống (DEL-14 / KT04)"]
    G5 --> W152["1.5.2 Đánh giá đối chứng 3 mốc & KPI (DEL-15 / KT05)"]
    G5 --> W153["1.5.3 Reward curve & Phân tích lỗi (DEL-16 / HT05,KT06-07)"]

    G6 --> W161["1.6.1 Biên bản họp & Hướng dẫn Demo (DEL-17 / QL06-07)"]
    G6 --> W162["1.6.2 Báo cáo tổng kết & Slide bảo vệ (DEL-18 / QL05)"]
```

### 2.2. Cấu trúc phân cấp dạng cây (Text Tree)

```text
1. Dự án QLDA CNTT: Web Giải toán Giải tích tiếng Việt bằng LLM + RL + SymPy (v1.0)
├── 1.1 Quản lý dự án & Hạ tầng
│   ├── 1.1.1 Tôn chỉ dự án, Phân tích MoSCoW, Tổng quan & Tuyên bố phạm vi [DEL-01 / QL01 | Must]
│   ├── 1.1.2 Lập WBS, lịch Gantt/Milestones, RACI, Bảng rủi ro & Quy trình CR [DEL-02 / QL02-04 | Must]
│   └── 1.1.3 Thiết lập Git, kho lưu trữ dữ liệu/checkpoint & GPU 16GB [DEL-03 / HT01,02,04 | Must]
├── 1.2 Dữ liệu & Huấn luyện mô hình
│   ├── 1.2.1 Dữ liệu Giải tích tiếng Việt chuẩn LaTeX & Chia tập sạch [DEL-04 / PV01-03,KT01-02 | Must/Should]
│   ├── 1.2.2 Huấn luyện khởi động Cold-start SFT trên model 1.5B-3B QLoRA [DEL-05 / CN01,03 | Must]
│   └── 1.2.3 Huấn luyện Học tăng cường GRPO với phần thưởng SymPy [DEL-06 / CN04 | Must]
├── 1.3 Kiểm chứng SymPy
│   ├── 1.3.1 Xây dựng bộ chấm SymPy & cơ chế Timeout chống treo [DEL-07 / CN02,HT03 | Must]
│   ├── 1.3.2 Kiểm thử bộ chấm SymPy trước khi chạy RL [DEL-08 / KT03 | Must]
│   └── 1.3.3 Nghiên cứu mở rộng TIR trong Sandbox & Chấm từng bước [DEL-09 / CN05-06,HT07 | Could]
├── 1.4 Ứng dụng Web Demo & Đóng gói
│   ├── 1.4.1 Giao diện Web Demo nhập đề & hiển thị lời giải từng bước (Mock song song) [DEL-10 / UI01-02 | Must]
│   ├── 1.4.2 Hiển thị công thức KaTeX/MathJax & Báo đúng/sai SymPy [DEL-11 / UI03-04 | Should]
│   ├── 1.4.3 Đóng gói Docker cho môi trường chạy Demo [DEL-12 / HT06 | Should]
│   └── 1.4.4 Tiện ích Demo: Bài mẫu, Lịch sử, Rate limit & Tăng tốc [DEL-13 / UI05-07,HT08 | Could]
├── 1.5 Kiểm thử & Đánh giá đối chứng
│   ├── 1.5.1 Kiểm thử tích hợp toàn hệ thống (Web <-> Backend <-> AI/SymPy) [DEL-14 / KT04 | Must]
│   ├── 1.5.2 Đánh giá đối chứng 3 mốc (Gốc vs. SFT vs. RL + SymPy) & KPI [DEL-15 / KT05 | Must]
│   └── 1.5.3 Lưu nhật ký/biểu đồ Reward curve, Phân tích lỗi & Đối chứng mở rộng [DEL-16 / HT05,KT06-07 | Should/Could]
└── 1.6 Báo cáo, Theo dõi & Nghiệm thu
    ├── 1.6.1 Biên bản họp nhóm, theo dõi tiến độ & Hướng dẫn sử dụng Demo [DEL-17 / QL06-07 | Should/Could]
    └── 1.6.2 Báo cáo tổng kết cuối kỳ, Slide bảo vệ & Hồ sơ nộp QLDA [DEL-18 / QL05 | Must]
```

---

## 3. Bảng Phân Rã WBS 3 Cấp & Ánh Xạ MoSCoW

| Cấp 1 | Cấp 2 (Giai đoạn) | Cấp 3 (Mã WBS) | Tên gói công việc (Work Package) | DEL / Mã MoSCoW | Mức MoSCoW | Cổng kiểm soát |
| :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| `1` | `1.1` Quản lý & Hạ tầng | **`1.1.1`** | Tôn chỉ dự án, Phân tích MoSCoW, Tổng quan & Tuyên bố phạm vi | `DEL-01` (`QL01`) | **Must** | Nền tảng dự án |
| `1` | `1.1` Quản lý & Hạ tầng | **`1.1.2`** | Lập WBS, lịch Gantt/Milestones, RACI, Bảng rủi ro & Quy trình CR | `DEL-02` (`QL02–04`) | **Must** | Nền tảng dự án |
| `1` | `1.1` Quản lý & Hạ tầng | **`1.1.3`** | Thiết lập Git, kiến trúc 4 khối, lưu trữ checkpoint & GPU `16GB` | `DEL-03` (`HT01–02,04`) | **Must** | Trước pha dữ liệu/code |
| `1` | `1.2` Dữ liệu & Huấn luyện | **`1.2.1`** | Bộ dữ liệu Giải tích tiếng Việt LaTeX & Chia tập sạch *(3 chủ đề lõi; mở rộng `PV03`)* | `DEL-04` (`PV01–03,KT01–02`) | **Must** *(PV03: Should)* | Đóng **Cổng 1** |
| `1` | `1.2` Dữ liệu & Huấn luyện | **`1.2.2`** | Huấn luyện khởi động Cold-start SFT (`1.5B–3B` QLoRA) | `DEL-05` (`CN01,CN03`) | **Must** | Đóng **Cổng 2** |
| `1` | `1.2` Dữ liệu & Huấn luyện | **`1.2.3`** | Huấn luyện Học tăng cường GRPO với SymPy | `DEL-06` (`CN04`) | **Must** | Đầu vào Cổng 3 |
| `1` | `1.3` Kiểm chứng SymPy | **`1.3.1`** | Xây dựng bộ chấm SymPy & cơ chế Timeout chống treo | `DEL-07` (`CN02,HT03`) | **Must** | Đầu vào Cổng 2 |
| `1` | `1.3` Kiểm chứng SymPy | **`1.3.2`** | Kiểm thử bộ chấm SymPy trước khi chạy RL | `DEL-08` (`KT03`) | **Must** | Đóng **Cổng 2** |
| `1` | `1.3` Kiểm chứng SymPy | **`1.3.3`** | Nghiên cứu mở rộng TIR (Sandbox) & Chấm từng bước trung gian | `DEL-09` (`CN05–06,HT07`) | **Could** | Sau **Cổng 3** |
| `1` | `1.4` Web Demo & Đóng gói | **`1.4.1`** | Giao diện Web Demo cơ bản: Nhập đề & Xem lời giải từng bước | `DEL-10` (`UI01–02`) | **Must** | Song song → **Cổng 3** |
| `1` | `1.4` Web Demo & Đóng gói | **`1.4.2`** | Hiển thị công thức KaTeX/MathJax & Báo đúng/sai SymPy | `DEL-11` (`UI03–04`) | **Should** | Sau **Cổng 3** |
| `1` | `1.4` Web Demo & Đóng gói | **`1.4.3`** | Đóng gói Docker cho môi trường chạy Demo | `DEL-12` (`HT06`) | **Should** | Sau **Cổng 3** |
| `1` | `1.4` Web Demo & Đóng gói | **`1.4.4`** | Tiện ích Demo: Bài mẫu, Lịch sử, Rate limit & Tăng tốc phản hồi | `DEL-13` (`UI05–07,HT08`) | **Could** | Sau **Cổng 3** |
| `1` | `1.5` Kiểm thử & Đánh giá | **`1.5.1`** | Kiểm thử tích hợp toàn hệ thống (`Web ↔ Backend ↔ AI/SymPy`) | `DEL-14` (`KT04`) | **Must** | Đóng **Cổng 3** |
| `1` | `1.5` Kiểm thử & Đánh giá | **`1.5.2`** | Đánh giá đối chứng 3 mốc (`Gốc vs. SFT vs. RL + SymPy`) & KPI | `DEL-15` (`KT05`) | **Must** | Đóng **Cổng 3** |
| `1` | `1.5` Kiểm thử & Đánh giá | **`1.5.3`** | Nhật ký/Biểu đồ Reward curve, Phân tích lỗi & Đối chứng mở rộng | `DEL-16` (`HT05,KT06–07`) | **Should** *(KT07: Could)* | Sau **Cổng 3** |
| `1` | `1.6` Báo cáo & Theo dõi | **`1.6.1`** | Biên bản họp nhóm, theo dõi tiến độ & Hướng dẫn sử dụng Demo | `DEL-17` (`QL06–07`) | **Should / Could** | Xuyên suốt / Cuối kỳ |
| `1` | `1.6` Báo cáo & Theo dõi | **`1.6.2`** | Báo cáo tổng kết cuối kỳ, Slide bảo vệ & Hồ sơ nộp QLDA | `DEL-18` (`QL05`) | **Must** | Nghiệm thu cuối |

---

## 4. Từ Điển WBS (WBS Dictionary)

| Mã WBS | Tên gói công việc | Mô tả phạm vi công việc | Đầu ra bàn giao | Tiêu chí hoàn thành / Phụ trách (`A` / `R`) |
| :---: | :--- | :--- | :--- | :--- |
| **`1.1.1`** | Tôn chỉ dự án, Phân tích MoSCoW, Tổng quan & Tuyên bố phạm vi | Phân tích phạm vi theo MoSCoW; lập Tôn chỉ dự án (`QL01`), mục tiêu/KPI, phương án dự phòng và ranh giới `In-Scope / Out-of-Scope` cho MVP `v1.0`. | - `phan_tich_pham_vi_moscow.md`<br>- `01_tong_quan_va_muc_tieu.md`<br>- `02_tuyen_bo_pham_vi.md` | Thống nhất mục tiêu, KPI và bảng MoSCoW.<br>**`A`:** Vinh · **`R`:** Luân, My |
| **`1.1.2`** | Lập WBS, Gantt/Milestones, RACI, Bảng rủi ro & Quy trình CR | Phân rã WBS 3 cấp, lập lịch Gantt & các mốc (`QL02`), ma trận RACI (`QL03`), bảng quản lý rủi ro & ứng phó (`QL04`), quy trình thay đổi và `danhsachnhom.md`. | - `03_wbs_phan_ra_cong_viec.md`<br>- `04_raci_va_kiem_soat_pham_vi.md`<br>- `05_kiem_soat_thay_doi_pham_vi.md`<br>- Lịch Gantt & Bảng rủi ro | Đủ 18 mã WBS khớp RACI; đủ thông tin 5 thành viên.<br>**`A`:** Vinh · **`R`:** Vinh, Lập |
| **`1.1.3`** | Thiết lập Git, kiến trúc 4 khối, lưu trữ checkpoint & GPU `16GB` | Thiết lập nhánh `nhom02-66httt2`, cấu trúc 4 khối (*Dữ liệu, Huấn luyện, Kiểm chứng, Demo*), kho lưu trữ dữ liệu/checkpoint tránh mất khi ngắt phiên GPU `16GB`. | - Nhánh Git `nhom02-66httt2`<br>- Môi trường GPU `16GB` & kho lưu checkpoint (`DEL-03`) | 5 thành viên push/pull được; chạy kiểm tra GPU `16GB` và lưu checkpoint ổn định.<br>**`A`:** Vinh · **`R`:** Hoàng |
| **`1.2.1`** | Dữ liệu Giải tích tiếng Việt LaTeX & Chia tập sạch | Biên soạn/chuẩn hóa dữ liệu Giải tích tiếng Việt có đáp án chuẩn cho 3 chủ đề lõi (*Giới hạn, Đạo hàm, Tích phân*), chia tập Huấn luyện/Kiểm thử sạch, không trùng lặp *(mở rộng Chuỗi số & PTVP ở mức Should)*. | - Bộ dữ liệu JSON/JSONL đã chia tập sạch (`DEL-04`) | 0% trùng lặp giữa tập Huấn luyện và Kiểm thử (**Đóng Cổng 1**).<br>**`A/R`:** Luân · **`R`:** Hoàng |
| **`1.2.2`** | Huấn luyện khởi động Cold-start SFT (`1.5B–3B` QLoRA) | Chạy SFT trên mô hình `1.5B–3B` (QLoRA) để cố định ngôn ngữ tiếng Việt và định dạng trả lời từng bước trước khi vào RL. *Phụ thuộc `1.1.3`, `1.2.1`.* | - Script SFT & Checkpoint `Cold-start SFT` (`DEL-05`) | Mô hình trả lời đúng tiếng Việt và định dạng ổn định trên tập kiểm tra.<br>**`A`:** Vinh · **`R`:** My |
| **`1.2.3`** | Huấn luyện Học tăng cường GRPO với SymPy | Chạy huấn luyện GRPO trên mô hình `1.5B–3B` (QLoRA) dùng phần thưởng kiểm chứng từ bộ chấm SymPy, lưu checkpoint định kỳ. *Phụ thuộc Cổng 2.* | - Script GRPO & Checkpoint `SFT + RL` (`DEL-06`) | Hoàn tất huấn luyện trên GPU `16GB`, không sập phiên.<br>**`A/R`:** Vinh |
| **`1.3.1`** | Xây dựng bộ chấm SymPy & cơ chế Timeout chống treo | Xây dựng bộ chấm SymPy kiểm tra đáp án đúng/sai các bài Giải tích và tích hợp cơ chế Timeout tự ngắt khi gặp biểu thức phức tạp. | - Module bộ chấm SymPy + Timeout (`DEL-07`) | Xử lý đúng các dạng bài lõi và tự ngắt khi quá thời gian.<br>**`A/R`:** Lập |
| **`1.3.2`** | Kiểm thử bộ chấm SymPy trước khi chạy RL | Viết và chạy bộ kiểm thử cho bộ chấm SymPy trước khi đưa vào huấn luyện RL để tránh nhiễu phần thưởng. *Phụ thuộc `1.3.1`.* | - Bộ test & Báo cáo kiểm thử SymPy (`DEL-08`) | Đạt 100% ca kiểm thử chuẩn (**Đóng Cổng 2** cùng `1.2.2`).<br>**`A`:** Vinh · **`R`:** Lập |
| **`1.3.3`** | Nghiên cứu mở rộng TIR (Sandbox) & Chấm từng bước | *(Could-Have)* Thử nghiệm mô hình tự gọi SymPy trong sandbox cô lập (`CN05`, `HT07`) và chấm điểm bước trung gian (`CN06`). *Chỉ làm khi dư thời gian/GPU.* | - Module Sandbox TIR / Thử nghiệm chấm từng bước (`DEL-09`) | Sandbox ngắt an toàn khi timeout; có báo cáo kết quả thử nghiệm.<br>**`A`:** Vinh · **`R`:** My |
| **`1.4.1`** | Giao diện Web Demo cơ bản: Nhập đề & Xem lời giải | *(Must-Have)* Xây dựng giao diện Web đơn giản cho phép nhập đề (văn bản/LaTeX) và hiển thị lời giải từng bước tiếng Việt. *Phát triển song song bằng dữ liệu Mock.* | - Mã nguồn Web Demo cơ bản (`DEL-10`) | Chạy thông suốt luồng *Nhập đề → Giải từng bước → Hiển thị kết quả*.<br>**`A/R`:** Hoàng |
| **`1.4.2`** | Hiển thị công thức KaTeX/MathJax & Báo đúng/sai SymPy | *(Should-Have)* Tích hợp hiển thị công thức toán chuẩn đẹp (KaTeX/MathJax) và báo đúng/sai với bài mẫu (hoặc kiểm tra ngược dạng hỗ trợ). | - Giao diện tích hợp KaTeX & trạng thái kiểm chứng (`DEL-11`) | Công thức hiển thị rõ ràng; bài mẫu/dạng hỗ trợ báo đúng/sai chính xác.<br>**`A/R`:** Hoàng |
| **`1.4.3`** | Đóng gói Docker cho môi trường chạy Demo | *(Should-Have)* Đóng gói ứng dụng Demo bằng Docker để triển khai và chạy lại ổn định trên máy khác. | - `Dockerfile` / cấu hình Docker (`DEL-12`) | Dựng và chạy thành công bản Demo qua Docker.<br>**`A`:** Vinh · **`R`:** Hoàng |
| **`1.4.4`** | Tiện ích Demo: Bài mẫu, Lịch sử, Rate limit & Tăng tốc | *(Could-Have)* Bổ sung danh sách bài mẫu chọn nhanh (`UI05`), lưu lịch sử kèm DB đơn giản (`UI06`), Rate Limiting (`UI07`) và tăng tốc phản hồi (`HT08`). | - Các tính năng mở rộng trên Web Demo (`DEL-13`) | Hoạt động ổn định nếu được kích hoạt triển khai.<br>**`A/R`:** Hoàng |
| **`1.5.1`** | Kiểm thử tích hợp toàn hệ thống | *(Must-Have)* Kiểm thử luồng đầu-cuối `Web ↔ Backend ↔ AI/SymPy` để đảm bảo bản Demo chạy ổn định, không lỗi khi bảo vệ. *Phụ thuộc `1.2.3`, `1.3.2`, `1.4.1`.* | - Báo cáo/Checklist kiểm thử tích hợp (`DEL-14`) | Luồng chính chạy thông suốt, không lỗi kết nối hay treo hệ thống.<br>**`A`:** Vinh · **`R`:** Hoàng, Luân, Lập |
| **`1.5.2`** | Đánh giá đối chứng 3 mốc & KPI | *(Must-Have)* Đánh giá trên tập kiểm thử sạch cho 3 mốc (**Mô hình gốc vs. SFT vs. RL + SymPy**); kiểm tra KPI `Pass@1` (`+5%..+10%`) hoặc kích hoạt phương án dự phòng. | - Bảng số liệu đối chứng 3 mốc (`DEL-15`) | Có đủ số liệu đối chứng trung thực (**Đóng Cổng 3**).<br>**`A`:** Vinh · **`R`:** Luân |
| **`1.5.3`** | Nhật ký/Biểu đồ Reward curve, Phân tích lỗi & Đối chứng mở rộng | *(Should / Could-Have)* Lưu biểu đồ quá trình huấn luyện (`HT05`), phân tích các dạng lỗi hay mắc (`KT06`) và thí nghiệm đối chứng mở rộng (`KT07` — Could). | - Biểu đồ Reward curve & Báo cáo phân tích lỗi (`DEL-16`) | Biểu đồ và phân tích lỗi khớp 100% với log thực nghiệm.<br>**`A/R`:** Lập · **`R`:** My |
| **`1.6.1`** | Biên bản họp nhóm, theo dõi tiến độ & Hướng dẫn Demo | *(Should / Could-Have)* Ghi nhận biên bản họp nhóm và bảng theo dõi tiến độ định kỳ (`QL06` — Should); viết tài liệu hướng dẫn sử dụng Demo (`QL07` — Could). | - Tập biên bản họp, bảng tiến độ & Hướng dẫn Demo (`DEL-17`) | Cập nhật đều hàng tuần; hướng dẫn Demo dễ làm theo.<br>**`A/R`:** My |
| **`1.6.2`** | Báo cáo tổng kết cuối kỳ, Slide bảo vệ & Hồ sơ nộp QLDA | *(Must-Have)* Tổng hợp báo cáo cuối kỳ, slide bảo vệ (`QL05`), biên bản nghiệm thu nội bộ và mở Pull Request nộp bài môn QLDA CNTT. | - Báo cáo tổng kết, Slide & PR nộp bài (`DEL-18`) | Đủ hồ sơ QLDA, số liệu khớp thực nghiệm, nộp đúng hạn.<br>**`A/R`:** Vinh · **`R`:** Cả nhóm |

---

## 5. Luồng Phụ Thuộc & Nguyên Tắc Cắt Giảm Tiến Độ

1. **Luồng phụ thuộc kỹ thuật (`Must-Have`):**
   `Dữ liệu (1.2.1)` → `Bộ chấm SymPy + Timeout + Kiểm thử (1.3.1, 1.3.2)` → `Cold-start SFT (1.2.2)` → `RL GRPO (1.2.3)` → `Đánh giá đối chứng (1.5.2)` → `Tích hợp & Kiểm thử Web Demo (1.4.1, 1.5.1)`.
   *(Nhóm UI/Web `1.4.1` phát triển song song bằng dữ liệu Mock ngay sau khi chốt cấu trúc dữ liệu giao tiếp).*
2. **Cắt giảm khi trễ tiến độ:** Nếu gặp rủi ro thiếu GPU hoặc trễ lịch Gantt, cắt bỏ **Could-Have** (`1.3.3`, `1.4.4`, `KT07`, `QL07`) trước, tiếp theo là **Should-Have** (`PV03`, `1.4.2`, `1.4.3`, `1.5.3`, `1.6.1`); giữ nguyên toàn bộ **Must-Have** để đảm bảo nghiệm thu đúng hạn.
