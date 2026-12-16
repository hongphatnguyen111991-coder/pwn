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

<img width="1022" height="702" alt="image" src="https://github.com/user-attachments/assets/5f1ae515-3752-4d99-ae68-4c85a60cf6a3" />

Hàm add khởi tạo một phần tử trong mảng gồm 47 con trỏ, tùy theo index nhập vào.

Mỗi con trỏ sẽ trỏ đến một vùng trong Heap có struct:

<img width="490" height="181" alt="image" src="https://github.com/user-attachments/assets/80bfe228-4170-43b7-8587-af9a23cb4ac4" />

