# TỔNG QUAN

- Binary file : KCSC_Telecomunicaton_Revenge

- Architechture: x86-64

- Vulnerable: Use-After-Free

## Mitigation

<img width="802" height="242" alt="image" src="https://github.com/user-attachments/assets/e1ee7503-5d7c-43aa-94d3-9f62b54406e4" />

# Source Code

Cấu trúc dữ liệu mà người dùng tương tác xuyên suốt chương trình là `User`. Tổng nội dung là 0x78 BYTES:

<img width="517" height="222" alt="image" src="https://github.com/user-attachments/assets/446a3299-e3bb-429f-8b3e-537879b7902e" />

Kiểu dữ liệu phục vụ cho việc tạo danh sách liên kết các phần tử nối với nhau qua con trỏ *next và *prev.

<br><br>

- Hàm main:

<img width="1240" height="876" alt="image" src="https://github.com/user-attachments/assets/6dab4627-f778-459d-95f5-3341e870ef65" />

Chương trình khởi tạo một vòng lặp while, hiển thị menu và cho người dùng nhập lựa chọn qua biến choice. Dựa trên biến choice mà chương trình sẽ chuyển hướng đến các hàm khác.
1. `register_user()`: tạo vùng nhớ kiểu dữ liệu User. 
2. `login_user()`: đưa con trỏ phần tử hiện t
