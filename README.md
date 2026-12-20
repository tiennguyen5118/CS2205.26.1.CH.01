# CS2205.26.1.CH.01 – Đồ án cuối kỳ

**VEGA: GIẢM ẢO GIÁC CHO MÔ HÌNH SUY LUẬN ĐA PHƯƠNG THỨC BẰNG CỔNG ENTROPY THỊ GIÁC, QUAY LUI TỪNG BƯỚC VÀ NEO LẠI VÀO ẢNH**

*VEGA: Visual-Entropy Gated Re-Anchoring for Hallucination Mitigation in Multimodal Chain-of-Thought Models*

- Môn học: CS2205 – Phương pháp luận Nghiên cứu Khoa học
- Lớp: CS2205.26.1.CH.01
- Giảng viên: PGS.TS. Lê Đình Duy
- Trường Đại học Công nghệ Thông tin, ĐHQG-HCM

## Học viên

| Họ và tên | MSSV | Email |
|---|---|---|
| Nguyễn Công Tiến | 26848219 | 26848219@grad.uit.edu.vn |

## Tài liệu

| Tài liệu | File |
|---|---|
| Đề cương nghiên cứu | [CS2205.26.1.CH.01.VEGA.DeCuong.pdf](CS2205.26.1.CH.01.VEGA.DeCuong.pdf) |
| Slide trình bày | [CS2205.26.1.CH.01.VEGA.Slide.pdf](CS2205.26.1.CH.01.VEGA.Slide.pdf) |
| Poster | [CS2205.26.1.CH.01.VEGA.Poster.pdf](CS2205.26.1.CH.01.VEGA.Poster.pdf) |
| Video trình bày (≤ 5 phút) | [YouTube](https://www.youtube.com/watch?v=CF1QOruz6PQ) |

## Tóm tắt

Các mô hình suy luận đa phương thức theo chuỗi (Multimodal Chain-of-Thought, MCoT) như GRIT và R1-Onevision viết từng bước suy luận trước khi trả lời, nhưng vẫn nêu vật thể không có trong ảnh. Phương pháp giải mã tốt nhất hiện nay vẫn để 16,0% câu mô tả của GRIT-3B có ảo giác.

Đề tài đề xuất VEGA, một bộ giải mã không cần huấn luyện và không dùng mô hình ngoài, gồm ba thành phần:

1. **Cổng ba điều kiện.** Một token chỉ bị báo động khi vùng ảnh ủng hộ nó dàn trải (entropy thị giác cao), nó là danh từ hoặc tính từ, và nó vẫn được sinh ra khi che ảnh.
2. **Quay lui theo bước.** Khi cổng mở, cả bước suy luận chứa token đó bị xóa và sinh lại.
3. **Neo lại vào ảnh.** Khi sinh lại, chú ý được tăng vào các vùng ảnh đã được xác nhận ở các bước đúng.

Chỉ tiêu dự kiến trên GRIT-3B:
- CHAIRs dưới 16,0 và CHAIRi dưới 5,5;
- báo động nhầm giảm ít nhất 50% so với chỉ dùng entropy thị giác;
- POPE và MathVista không thấp hơn phương pháp tốt nhất;
- thời gian không quá 2 lần giải mã tham lam.

Đây là đề cương nghiên cứu: các con số trên là mục tiêu, chưa phải kết quả thực nghiệm.
