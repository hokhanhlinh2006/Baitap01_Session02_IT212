Đáp án: Phương án C
1. Tại sao phương án C là tối ưu nhất?

Phương án C áp dụng nguyên tắc "đúng công cụ cho đúng loại công việc" và giảm thiểu tối đa Context Switching (chuyển đổi ngữ cảnh), đồng thời tận dụng thế mạnh riêng của từng loại AI.

Tác vụ 1: Viết tài liệu API Guide

Công cụ phù hợp: Web Chat (ChatGPT/Claude)

Lý do:

Đây là nhiệm vụ thiên về diễn đạt ngôn ngữ tự nhiên, giải thích nghiệp vụ và trình bày tài liệu.
Web Chat thường có khả năng lập luận, tổng hợp và trình bày Markdown rất tốt.
Không cần truy cập toàn bộ repository để viết tài liệu mô tả API.

=> Sử dụng Web Chat giúp tạo tài liệu nhanh, rõ ràng và chuyên nghiệp.

Tác vụ 2: Refactor đối tượng Book trên nhiều file

Công cụ phù hợp: Agentic / Repository-wide Assistant

Lý do:

Thay đổi Book ảnh hưởng đồng thời đến:
Book.java
BookService.java
BookController.java
BookRepository.java
Công cụ Agentic có khả năng:
Phân tích toàn bộ repository.
Tìm tất cả dependency liên quan.
Hiểu mối quan hệ giữa các lớp.
Cập nhật đồng bộ trên nhiều file.

Nếu đổi thuộc tính:

private String author;

thành:

private Author author;

Agentic Assistant có thể tự động xác định:

Getter/Setter cần sửa.
DTO cần sửa.
Query Repository cần sửa.
Service và Controller cần cập nhật.

=> Đây là loại công việc đòi hỏi repository context rất lớn.

Tác vụ 3: Quick Fix lỗi cú pháp

Công cụ phù hợp: Inline Code Assistant

Lý do:

Chỉ sửa một dòng đang mở.
Không cần hiểu toàn bộ dự án.
Inline Assistant có thể sửa ngay trong IDE.

Ví dụ:

int age = "20"

AI gợi ý:

int age = 20;

trong vài giây.

=> Không cần mở Web Chat hay chạy Agent toàn dự án.

2. Phân tích theo góc nhìn Context Window & Context Switching
   Quản lý ngữ cảnh hiệu quả
   Tác vụ	Loại ngữ cảnh cần
   API Guide	Ngữ cảnh nghiệp vụ, mô tả
   Refactor Book	Ngữ cảnh toàn repository
   Quick Fix	Ngữ cảnh file hiện tại

Phương án C sử dụng công cụ có phạm vi ngữ cảnh phù hợp nhất cho từng nhiệm vụ.

Giảm Context Switching

Nếu dùng đúng công cụ:

Viết tài liệu → Web Chat
Refactor → Agent
Quick Fix → Inline

Lập trình viên không phải:

Copy/Paste nhiều lần.
Chuyển qua lại giữa IDE và Browser liên tục.
Tự tìm thủ công các file liên quan.

=> Giảm tải nhận thức (Cognitive Load).

=> Tăng năng suất đáng kể.

3. Nhược điểm của phương án A
   Phương án A:

Dùng Web Chat cho cả 3 tác vụ.

Vấn đề 1: Context Switching rất lớn

Lập trình viên liên tục:

IDE
↓
Copy code
↓
Browser
↓
Paste
↓
Nhận kết quả
↓
Copy lại
↓
IDE

Lặp lại hàng chục lần.

Vấn đề 2: Mất ngữ cảnh dự án

Web Chat không nhìn thấy toàn bộ repository.

Ví dụ:

Bạn gửi:

Book.java

AI không biết:

BookService.java
BookRepository.java
BookController.java

đang phụ thuộc như thế nào.

Dễ gây:

Thiếu cập nhật.
Lỗi compile.
Mất đồng bộ.
Vấn đề 3: Tốn thời gian

Phần lớn thời gian dùng để:

Chọn file.
Copy.
Paste.
Giải thích lại ngữ cảnh.

=> Năng suất thấp.

4. Nhược điểm của phương án B
   Phương án B:

Dùng Inline Assistant cho cả 3 tác vụ.

Điểm mạnh

Quick Fix rất tốt.

Nhưng không phù hợp với API Guide

Inline Assistant thường:

Hiểu file đang mở.
Hiểu đoạn code gần đó.

Nó không mạnh bằng Web Chat trong:

Viết tài liệu dài.
Tổ chức Markdown.
Giải thích nghiệp vụ.
Không tối ưu cho Refactor nhiều file

Inline Assistant chủ yếu hoạt động:

Current File
Current Cursor
Nearby Context

Trong khi Refactor Book cần:

Repository-wide Context

Nó có thể:

Sửa Book.java

Nhưng bỏ sót:

Service
Controller
Repository

=> Dễ tạo lỗi dây chuyền.

Kết luận
Lựa chọn đúng: C

Vì:

Web Chat → mạnh về viết tài liệu và diễn giải.
Agentic/Repository-wide Assistant → mạnh về hiểu toàn bộ dự án và refactor đa tệp.
Inline Assistant → mạnh về sửa lỗi nhanh ngay tại vị trí đang làm việc.

Đây là phương án tối ưu nhất về:

Quản lý Context Window.
Giảm Context Switching.
Độ chính xác khi thay đổi mã nguồn.
Năng suất phát triển phần mềm.