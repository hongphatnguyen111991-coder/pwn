# General
- Binary file: vuln

- Architecture: x86-64

- Vulnerable: Use-After-Free, Double Free

## Mitigation

<img width="737" height="255" alt="image" src="https://github.com/user-attachments/assets/1015f004-b949-45cc-87ec-7395628010e9" />

# IDA

### Main

<img width="1073" height="702" alt="image" src="https://github.com/user-attachments/assets/edd5a245-019b-4986-b5bf-ba64c122e6ce" />

Ở hàm main khởi chạy vòng lặp while và cho phép người dùng nhập vào `v4`. Từ đó chuyển hướng đến các hàm tương ứng với lựa chọn. Chỉ khi chọn 6 thì chương trình mới kết thúc.

### add()

<img width="845" height="726" alt="image" src="https://github.com/user-attachments/assets/36d325f4-8493-4f72-81ac-2b7d29d9a444" />

Tại hàm `add()` sử dụng một mảng products[48] để lưu các con trỏ đến vùng heap có kiểu dữ liệu product.

Người dùng nhập v1 và phần tử tương ứng khởi tạo một con trỏ. Mỗi con trỏ sẽ trỏ đến một vùng trong Heap có struct:

<img width="490" height="181" alt="image" src="https://github.com/user-attachments/assets/80bfe228-4170-43b7-8587-af9a23cb4ac4" />

# Vulnerable
