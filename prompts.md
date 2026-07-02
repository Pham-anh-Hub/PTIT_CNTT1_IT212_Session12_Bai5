# PROMPTS:
```angular2html
Vấn đề nghiệp vụ
Phiên bản API đầu tiên (đã sinh bên trên) tuy chạy được nhưng thiết kế còn thô: Xử lý ngoại lệ (Exception) đang bị rải rác, Service quá dài ôm đồm cả việc validation, thiếu cơ chế ghi log (Logging) để truy vết lỗi. 
Lead Developer yêu cầu phải "Refactor" lại toàn bộ mã nguồn trước khi đưa lên Production.
Mã nguồn đã sinh (abcbank-ekyc-api)
Yêu cầu:
- Thực hiện Review & Refactor code:
- Tách lớp Validation: Đưa logic kiểm tra ra khỏi Service chính.
- Global Exception Handler: Yêu cầu sinh class @RestControllerAdvice (giống như bài toán trả về lỗi 401/403 chuẩn JSON) để gom toàn bộ các lỗi (Validation, Business logic) về chung một cấu trúc trả về duy nhất (ErrorResponse DTO).
- Thêm Logging: Bổ sung log (ví dụ SLF4J) tại các điểm quan trọng (bắt đầu request, khi có lỗi xảy ra, kết thúc thành công).
- lập một bảng tóm tắt: "Mã nguồn trước Refactor vs Sau Refactor đã cải thiện được điều gì?".

```