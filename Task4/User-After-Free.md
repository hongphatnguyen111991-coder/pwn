# Source

*Video anh Trí*: [[Heap] Bài 4: Use-After-Free](https://youtu.be/aU1_PXlMBhg)

# Use-After-Free
*User-After-Free* là một lỗ hổng khi mà chương trình cho phép truy cập vùng nhớ kể cả sau khi đã free.

Ví dụ: 

- Ban đầu khởi tạo `*ptr = malloc()`
- sau đó `free(ptr)`
- Chương trình không xóa ptr mà dùng tiếp

Nếu con trỏ đó vẫn được dùng cho các thao tác gọi hàm mà không được dọn dẹp thì người khai thác có thể cài các lệnh chuyển hướng để tạo shell, lấy flag.

# Phân tích code 
