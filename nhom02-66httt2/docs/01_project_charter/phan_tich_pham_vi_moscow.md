# PHÂN TÍCH PHẠM VI & PHÂN LOẠI HẠNG MỤC THEO MoSCoW

**Môn học:** Quản lý dự án Công nghệ thông tin  
**Đề tài:** Nâng cao năng lực lập luận toán Giải tích của Mô hình ngôn ngữ lớn thông qua Học tăng cường và Tính toán ký hiệu  
**Phiên bản mục tiêu:** v1.0 (MVP bàn giao cuối môn học)

---

## 1. Xác định & Phân tích phạm vi đề tài (Scope Analysis)

### 1.1. Tổng quan & Tiêu chí thành công

| Nội dung | Mô tả |
| :--- | :--- |
| **Vấn đề** | Mô hình ngôn ngữ lớn (LLM) giải toán Giải tích tiếng Việt còn hay tính sai, bỏ bước biến đổi và lẫn ngôn ngữ (Anh/Trung). |
| **Mục tiêu** | Xây dựng hệ thống Web giải toán Giải tích tiếng Việt từng bước; nâng cao độ chính xác lập luận của LLM bằng Học tăng cường (RL) kết hợp SymPy để kiểm chứng đúng/sai. |
| **Người dùng** | Sinh viên học Giải tích; Giảng viên đánh giá đồ án môn QLDA CNTT. |
| **Sản phẩm bàn giao** | Mô hình đã huấn luyện, ứng dụng Web Demo, báo cáo thực nghiệm đối chứng kết quả, bộ hồ sơ quản lý dự án (Charter, WBS, Gantt, RACI, Rủi ro, Slide). |
| **Tiêu chí nghiệm thu (KPI)** | Luồng chính (*Nhập đề → Giải từng bước → Hiển thị kết quả*) chạy thông suốt; độ chính xác (`Pass@1`) sau RL kỳ vọng tăng tối thiểu **+5% đến +10%** so với mô hình gốc trên tập kiểm thử Giải tích. |
| **Phương án dự phòng** | Nếu RL chưa tăng độ chính xác như kỳ vọng do giới hạn GPU/dữ liệu, nhóm dùng kết quả tốt nhất đạt được (từ SFT/RL) kết hợp bộ kiểm chứng SymPy và báo cáo phân tích nguyên nhân cụ thể để vẫn nghiệm thu đúng hạn. |

### 1.2. Phạm vi trong (In-Scope cho v1.0)
- **Kiến thức & Ngôn ngữ:** Giải các bài toán **Giải tích tiếng Việt** (Giới hạn, Đạo hàm, Tích phân là lõi bắt buộc; Chuỗi số & PTVP cơ bản là phần mở rộng ưu tiên sau).
- **Mô hình & Huấn luyện:** Sử dụng LLM mã nguồn mở cỡ nhỏ (`1.5B`, tối đa `3B` tham số với QLoRA) phù hợp GPU `16GB`; áp dụng khởi động SFT và Học tăng cường (GRPO) với phần thưởng kiểm chứng từ SymPy.
- **Ứng dụng & Kiểm chứng:** Giao diện Web đơn giản cho phép nhập đề (văn bản/LaTeX) và xem lời giải từng bước tiếng Việt. Với bài mẫu có sẵn đáp án thì SymPy đối chiếu trực tiếp; với đề người dùng tự nhập thì SymPy kiểm tra ngược các dạng hỗ trợ (như đạo hàm ngược nguyên hàm) hoặc ghi nhận trạng thái *"Chưa thể kiểm chứng tự động"*.

### 1.3. Phạm vi ngoài (Out-of-Scope — loại khỏi v1.0)
- **Môn học & Ngôn ngữ:** Không làm Đại số tuyến tính, Xác suất thống kê, Hình học và không hỗ trợ đa ngôn ngữ (tiếng Anh/song ngữ).
- **Mô hình quy mô lớn:** Không tự huấn luyện LLM từ đầu (Pre-training) và không dùng mô hình lớn (`> 3B` / `7B+` tham số).
- **Đầu vào & Đồ họa:** Không nhận diện ảnh chụp/chữ viết tay (Math OCR) và không vẽ đồ thị 3D tương tác nặng.
- **Sản phẩm thương mại:** Không làm đăng nhập/phân quyền, thanh toán, ứng dụng Mobile Native (iOS/Android), tích hợp LMS hay hạ tầng chịu tải nhiều người dùng đồng thời.

### 1.4. Ràng buộc quản lý dự án
- **Thời gian & Nhân lực:** Thực hiện trong 1 học kỳ bởi nhóm sinh viên (chia vai trò PM/BA, Data/AI, Hạ tầng/Backend, Frontend/QA).
- **Tài nguyên GPU:** Dùng GPU miễn phí hoặc thuê ngắn hạn (khoảng `16GB VRAM`, có giới hạn thời gian phiên chạy), bắt buộc tối ưu bộ nhớ và lưu checkpoint thường xuyên.

---

## 2. Quy ước phân loại MoSCoW

| Mức | Ý nghĩa | Nguyên tắc quyết định |
| :--- | :--- | :--- |
| **M** (Must have) | Bắt buộc có | Thiếu thì dự án không chạy được luồng chính hoặc không đạt mục tiêu môn học. |
| **S** (Should have) | Nên có | Quan trọng cho trải nghiệm và tính thuyết phục khi báo cáo, thiếu thì hệ thống vẫn chạy. |
| **C** (Could have) | Có thể có | Làm thêm khi còn dư thời gian và GPU. |
| **W** (Won't have) | Không làm ở v1.0 | Ngoài phạm vi, chuyển sang phiên bản sau để tránh trễ hạn (scope creep). |

---

## 3. Liệt kê và phân loại hạng mục (Mỗi dòng một đầu việc)

### 3.1. Phạm vi đề tài

| Mã | Hạng mục | Mức | Lý do |
| :--- | :--- | :---: | :--- |
| PV01 | Bài toán và lời giải bằng tiếng Việt, công thức LaTeX | M | Đúng đối tượng và ngôn ngữ mục tiêu của đề tài |
| PV02 | Chủ đề Giới hạn, Đạo hàm, Tích phân | M | Nội dung cốt lõi của Giải tích, dễ chuẩn hóa kiểm chứng |
| PV03 | Chủ đề Chuỗi số, Phương trình vi phân cơ bản | S | Mở rộng độ bao phủ nhưng khó kiểm chứng tự động hơn |
| PV04 | Đại số tuyến tính, Xác suất thống kê, Hình học | W | Làm phạm vi quá rộng so với 1 học kỳ |
| PV05 | Hỗ trợ đa ngôn ngữ (tiếng Anh / song ngữ) | W | Không thuộc mục tiêu `v1.0` |

### 3.2. Công nghệ lõi

| Mã | Hạng mục | Mức | Lý do |
| :--- | :--- | :---: | :--- |
| CN01 | Mô hình mã nguồn mở cỡ nhỏ (`1.5B`, tối đa `3B` QLoRA) | M | Vừa với GPU `16GB`, đủ khả năng chạy RL ổn định |
| CN02 | Bộ chấm SymPy kiểm tra đáp án đúng/sai | M | Thành phần "Tính toán ký hiệu" cốt lõi của đề tài |
| CN03 | Huấn luyện khởi động (Cold-start SFT) | M | Cố định ngôn ngữ tiếng Việt và định dạng trả lời trước RL |
| CN04 | Huấn luyện Học tăng cường (GRPO) | M | Thành phần "Học tăng cường" cốt lõi của đề tài |
| CN05 | Mô hình tự gọi SymPy trong lúc giải (TIR) | C | Kỹ thuật nâng cao, tích hợp phức tạp, dễ trễ hạn |
| CN06 | Chấm điểm từng bước biến đổi trung gian | C | Khó làm và chưa cần thiết để chứng minh mục tiêu `v1.0` |
| CN07 | Tự huấn luyện từ đầu hoặc dùng mô hình trên `3B–7B` | W | Vượt quá tài nguyên GPU của nhóm sinh viên |

### 3.3. Hạ tầng & Kiến trúc

| Mã | Hạng mục | Mức | Lý do |
| :--- | :--- | :---: | :--- |
| HT01 | Môi trường GPU huấn luyện và máy chạy Demo | M | Không có thì không thể huấn luyện và trình diễn |
| HT02 | Kiến trúc 4 khối: Dữ liệu, Huấn luyện, Kiểm chứng, Demo | M | Tách lớp rõ ràng, dễ chia việc và kiểm thử độc lập |
| HT03 | Cơ chế Timeout chống treo khi SymPy tính toán | M | Ngăn sập/treo hệ thống khi gặp biểu thức phức tạp |
| HT04 | Git quản lý mã nguồn; kho lưu trữ dữ liệu và checkpoint | M | Phối hợp nhóm và tránh mất kết quả khi GPU ngắt phiên |
| HT05 | Lưu nhật ký và biểu đồ quá trình huấn luyện (Reward curve) | S | Làm minh chứng định lượng cho báo cáo đồ án |
| HT06 | Đóng gói Docker cho môi trường chạy Demo | S | Giúp triển khai và tái lập ổn định trên máy khác |
| HT07 | Sandbox cô lập cho LLM chạy mã tự do (đi cùng `CN05`) | C | Chỉ cần thiết khi triển khai tính năng tự gọi code SymPy |
| HT08 | Tăng tốc độ phản hồi (Caching / Quantization) | C | Cải thiện trải nghiệm Demo, không ảnh hưởng tính đúng |
| HT09 | Hạ tầng chịu tải nhiều người dùng cùng lúc | W | Chưa phải hệ thống thương mại hóa |

### 3.4. Nghiệp vụ & Giao diện

| Mã | Hạng mục | Mức | Lý do |
| :--- | :--- | :---: | :--- |
| UI01 | Nhập đề bài dạng văn bản / công thức LaTeX | M | Chức năng đầu vào chính của ứng dụng |
| UI02 | Hiển thị lời giải từng bước và đáp án trên Web đơn giản | M | Chức năng đầu ra chính, bắt buộc để Demo |
| UI03 | Hiển thị công thức toán chuẩn đẹp (KaTeX / MathJax) | S | Tăng khả năng đọc hiểu cho người học khi bảo vệ |
| UI04 | Báo đúng/sai với bài mẫu (hoặc kiểm tra ngược dạng hỗ trợ) | S | Thể hiện trực quan vai trò kiểm chứng của SymPy |
| UI05 | Danh sách bài mẫu chọn nhanh theo chủ đề | C | Tiện lợi khi trình diễn Demo trước giảng viên |
| UI06 | Lưu lịch sử bài đã hỏi (kèm Database đơn giản) | C | Tiện ích phụ, MVP `v1.0` chạy không cần trạng thái |
| UI07 | Giới hạn lượt hỏi cơ bản (Rate Limiting) | C | Chỉ cần nếu công khai đường dẫn Demo ra ngoài |
| UI08 | Vẽ đồ thị 2D/3D tương tác | W | Tốn nhiều công sức UI, không phải trọng tâm đề tài |
| UI09 | Nhận diện ảnh chụp, chữ viết tay (Math OCR) | W | Là một bài toán thị giác máy tính riêng biệt |
| UI10 | Đăng nhập, phân quyền, thanh toán, Mobile App, tích hợp LMS | W | Không phục vụ mục tiêu học thuật của `v1.0` |

### 3.5. Dữ liệu & Kiểm thử

| Mã | Hạng mục | Mức | Lý do |
| :--- | :--- | :---: | :--- |
| KT01 | Bộ dữ liệu Giải tích tiếng Việt có đáp án chuẩn | M | Đầu vào bắt buộc cho huấn luyện và đánh giá |
| KT02 | Chia tập Huấn luyện / Kiểm thử sạch, không trùng lặp | M | Đảm bảo kết quả đánh giá trung thực, không rò rỉ |
| KT03 | Kiểm thử bộ chấm SymPy trước khi chạy RL | M | Bộ chấm sai sẽ làm mô hình học sai (nhiễu reward) |
| KT04 | Kiểm thử tích hợp toàn hệ thống (Web ↔ Backend ↔ AI/SymPy) | M | Đảm bảo luồng Demo chạy ổn định, không lỗi khi bảo vệ |
| KT05 | Đánh giá đối chứng: Mô hình gốc vs. SFT vs. RL + SymPy | M | Minh chứng bắt buộc để kết luận dự án đạt KPI |
| KT06 | Phân tích các dạng lỗi mô hình hay mắc (Error Analysis) | S | Làm rõ điểm mạnh, điểm yếu trong báo cáo |
| KT07 | Thí nghiệm đối chứng mở rộng (RL không SymPy, v.v.) | C | Tăng tính thuyết phục nếu còn dư thời gian/GPU |

### 3.6. Quản lý dự án & Tài liệu

| Mã | Hạng mục | Mức | Lý do |
| :--- | :--- | :---: | :--- |
| QL01 | Tôn chỉ dự án (Project Charter) | M | Thống nhất mục tiêu, phạm vi và tiêu chí nghiệm thu |
| QL02 | Phân rã công việc (WBS), lịch Gantt và các mốc (Milestones) | M | Cơ sở lập kế hoạch và theo dõi tiến độ nhóm |
| QL03 | Ma trận phân công vai trò (RACI) | M | Phân định rõ trách nhiệm từng thành viên |
| QL04 | Bảng quản lý rủi ro & phương án ứng phó | M | Kiểm soát rủi ro thiếu GPU, thiếu dữ liệu, trễ hạn |
| QL05 | Báo cáo tổng kết cuối kỳ và Slide bảo vệ | M | Sản phẩm nộp bắt buộc của môn Quản lý dự án CNTT |
| QL06 | Biên bản họp nhóm và bảng theo dõi tiến độ định kỳ | S | Duy trì kiểm soát tiến độ hàng tuần |
| QL07 | Tài liệu hướng dẫn sử dụng bản Demo | C | Hỗ trợ giảng viên/người xem tự chạy thử |
| QL08 | Viết và công bố bài báo khoa học | W | Vượt ngoài yêu cầu của môn học |

---

## 4. Bảng tổng hợp MoSCoW

| Nhóm | **M · Must-Have** | **S · Should-Have** | **C · Could-Have** | **W · Won't-Have** |
| :--- | :--- | :--- | :--- | :--- |
| **Phạm vi đề tài** | Tiếng Việt (`PV01`); Giới hạn, Đạo hàm, Tích phân (`PV02`) | Chuỗi số, PT vi phân (`PV03`) | — | Môn toán khác (`PV04`); Đa ngôn ngữ (`PV05`) |
| **Công nghệ lõi** | Model `1.5B–3B` (`CN01`); SymPy (`CN02`); SFT (`CN03`); GRPO (`CN04`) | — | Tự gọi SymPy (`CN05`); Chấm từng bước (`CN06`) | Pre-train / Model `>3B–7B` (`CN07`) |
| **Hạ tầng & Kiến trúc** | GPU & máy Demo (`HT01`); 4 khối (`HT02`); Timeout (`HT03`); Git & lưu trữ (`HT04`) | Nhật ký/biểu đồ (`HT05`); Docker (`HT06`) | Sandbox TIR (`HT07`); Tăng tốc trả lời (`HT08`) | Chịu tải nhiều người dùng (`HT09`) |
| **Nghiệp vụ & Giao diện** | Nhập đề (`UI01`); Xem lời giải trên Web (`UI02`) | KaTeX dễ đọc (`UI03`); Báo đúng/sai bài mẫu (`UI04`) | Bài mẫu (`UI05`); Lịch sử (`UI06`); Rate limit (`UI07`) | Đồ thị 3D (`UI08`); OCR (`UI09`); Auth/Mobile/LMS (`UI10`) |
| **Dữ liệu & Kiểm thử** | Dữ liệu (`KT01`); Chia tập sạch (`KT02`); Test SymPy (`KT03`); Test hệ thống (`KT04`); Đối chứng (`KT05`) | Phân tích lỗi (`KT06`) | Đối chứng mở rộng (`KT07`) | — |
| **Quản lý dự án** | Charter (`QL01`); WBS/Gantt (`QL02`); RACI (`QL03`); Rủi ro (`QL04`); Báo cáo/Slide (`QL05`) | Biên bản & theo dõi (`QL06`) | Hướng dẫn Demo (`QL07`) | Bài báo khoa học (`QL08`) |

---

## 5. Nguyên tắc thực hiện & Kiểm soát phạm vi

1. **Thứ tự ưu tiên nghiêm ngặt:** Hoàn thành toàn bộ nhóm **Must-Have** rồi mới đến **Should-Have**, sau đó mới xét **Could-Have**.
2. **Luồng phụ thuộc kỹ thuật:** Dữ liệu (`KT01`, `KT02`) → Bộ chấm SymPy + Timeout + Kiểm thử (`CN02`, `HT03`, `KT03`) → SFT (`CN03`) → RL (`CN04`) → Đánh giá đối chứng (`KT05`) → Tích hợp & Kiểm thử Web Demo (`UI01`, `UI02`, `KT04`). Nhóm UI/Web có thể phát triển song song bằng dữ liệu giả lập (Mock) để không bị chờ nhóm AI.
3. **Cắt giảm khi trễ tiến độ:** Nếu gặp rủi ro thiếu GPU hoặc trễ lịch Gantt, cắt bỏ **Could-Have** trước, tiếp theo là **Should-Have**; giữ nguyên **Must-Have** để đảm bảo nghiệm thu đúng hạn.
4. **Kiểm soát thay đổi (Change Control):** Mọi đề xuất thêm hạng mục mới hoặc thay đổi mức MoSCoW phải được cả nhóm thống nhất, đánh giá tác động lên lịch Gantt và cập nhật lại vào bảng này.
