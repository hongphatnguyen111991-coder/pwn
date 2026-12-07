# Source

*Video anh Trí*: [[Heap] Bài 5: Double Free](https://youtu.be/OB8q0Fj91kU)

# Double free

*Double free* xảy ra khi cùng 1 chunk được free 2 lần. Lúc này trong bins sẽ xuất hiện 2 bản sao của cùng 1 chunk và có thể được cấp phát 2 lần.

Điều này đồng nghĩa với việc 2 con trỏ cùng truy cập được chunk đó. Nếu 1 con trỏ dùng gọi hàm và 1 con trỏ có thể ghi đè dẫn đến việc bị tấn công.

# Phân tích challenge

<img width="1162" height="665" alt="image" src="https://github.com/user-attachments/assets/b5617a9b-0f82-4efe-bd94-a349dfef2e56" />

Bài này cũng tương tự bài trước 
