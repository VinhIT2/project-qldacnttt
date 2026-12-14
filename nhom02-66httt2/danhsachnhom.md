# Danh Sách Nhóm Và Phân Công Nhiệm Vụ

## 1. Thông Tin Chung

- **Tên nhóm:** nhom02-66httt2
- **Tên lớp học phần:** 66HTTT2
- **Tên đề tài / dự án:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu
- **Giảng viên hướng dẫn:** TS.Đỗ Oanh Cường

---

## 2. Danh Sách Thành Viên

| STT | Họ và Tên | Mã Sinh Viên | Lớp Sinh Hoạt | Vai Trò Trong Dự Án | Nhiệm Vụ Phân Công | Tỷ Lệ Đóng Góp (%) | Email |
| :-: | :--- | :-: | :-: | :--- | :--- | :-: | :--- |
| 1 | Bùi Quang Vinh | 2451160852 | 66HTTT2 | Nhóm trưởng (PM / AI RL) | Điều phối chung, Gantt/Rủi ro/CR, Huấn luyện GRPO (`1.2.3`), Báo cáo tổng kết (`1.6.2`) | 100% | vinhbui.dz2k6@gmail.com |
| 2 | Nguyễn Huy Hoàng | 2451160781 | 66HTTT2 | Thành viên (Hạ tầng / Frontend) | Hạ tầng Git/GPU (`1.1.3`), Web Demo, KaTeX, Docker & tiện ích (`1.4.1`–`1.4.4`), phối hợp dữ liệu | 100% | Hoangbknk241@gmail.com |
| 3 | Nguyễn Hữu Luân | 2451160808 | 66HTTT2 | Thành viên (BA / Data & Đánh giá) | Tuyên bố phạm vi (`02`), Bộ dữ liệu Giải tích & chia tập sạch (`1.2.1`), Đối chứng 3 mốc KPI (`1.5.2`) | 100% | nguyenluan03042006@gmail.com |
| 4 | Hà Thị My | 2451160812 | 66HTTT2 | Thành viên (AI SFT & Theo dõi) | WBS (`03`), Cold-start SFT (`1.2.2`), Reward curve (`1.5.3`), Biên bản họp & Hướng dẫn Demo (`1.6.1`) | 100% | hamy14122006@gmail.com |
| 5 | Trần Đức Lập | 2251172404 | 64KTPM2 | Thành viên (Backend / QA SymPy) | RACI (`04`), Bộ chấm SymPy + Timeout & Unit test (`1.3.1`, `1.3.2`), Phân tích lỗi (`1.5.3`) | 100% | lapdz1969@gmail.com |

---

## 3. Cấu Trúc Thư Mục Và Danh Mục Bàn Giao (Deliverables)

Toàn bộ hồ sơ quản lý dự án và mã nguồn (nếu có) phải được đặt trong thư mục nhóm theo cấu trúc thực tế sau:

```text
nhom02-66httt2/
├── danhsachnhom.md                                      # Tệp tin thông tin nhóm, vai trò và phân công
├── docs/                                                # Tài liệu phân tích ban đầu
│   └── 01_project_charter/phan_tich_pham_vi_moscow.md
├── projects/
│   └── 01-nckh/
│       ├── 01-pham-vi-du-an/                            # Nhiệm vụ 01: Phạm vi, WBS 3 cấp, RACI, Kiểm soát CR
│       ├── 02-github-projects/                          # Nhiệm vụ 02: Cấu hình GitHub Project, Issues, Milestones
│       └── 03-uoc-luong-nguon-luc/                      # Nhiệm vụ 03: RBS, PERT, Cân bằng tải, Dự toán, Checklist
└── src/                                                 # Mã nguồn thử nghiệm & Web Demo (cập nhật theo tiến độ)
    ├── backend/
    ├── frontend/
    └── database/
```

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn (Nếu Có)

### 4.1. Công cụ và môi trường yêu cầu
- Công cụ quản lý dự án: GitHub Projects (`https://github.com/users/VinhIT2/projects/4`), GitHub Issues & Milestones, Markdown, Mermaid.
- Hệ điều hành: Windows 10/11 (phát triển & kiểm thử cục bộ), Linux/Ubuntu (môi trường GPU Google Colab / Kaggle và Docker).
- Nền tảng thực thi: Python 3.10+, PyTorch, Hugging Face Transformers / TRL / Unsloth (QLoRA SFT & GRPO), SymPy, FastAPI & Frontend (HTML/CSS/JS + KaTeX), Docker.
- Lưu trữ dữ liệu & Checkpoint: JSON/JSONL (bộ dữ liệu Giải tích tiếng Việt), Google Drive / Hugging Face Hub (lưu trữ checkpoint mô hình `1.5B–3B`, không đẩy tệp nặng lên Git).

### 4.2. Các bước cài đặt và khởi chạy
1. Bước 1: Clone kho Fork của nhóm (`https://github.com/VinhIT2/project-qldacnttt.git`) và chuyển sang nhánh `nhom02-66httt2`.
2. Bước 2: Xem toàn bộ hồ sơ quản lý dự án tại thư mục `nhom02-66httt2/projects/01-nckh/` (gồm `01-pham-vi-du-an/`, `02-github-projects/`, `03-uoc-luong-nguon-luc/`).
3. Bước 3: Theo dõi tiến độ công việc, Issues và Milestones trực tiếp trên GitHub Project (`https://github.com/users/VinhIT2/projects/4`).
