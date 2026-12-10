# Phân tích code 
<img width="563" height="337" alt="image" src="https://github.com/user-attachments/assets/f8a13e44-f77a-478d-ae21-cdfe9ecdbc4c" />

Trong chương trình chủ yếu ta sẽ tương tác với các danh sách liên kết có kiểu dữ liệu `struct User`. 

Con trỏ `*head` để xác định điểm bắt đầu của danh sách.

Con trỏ `*current_user` để xác định phần tử ta đang truy cập hiện tại.

<br>

### Hàm main:

<img width="1013" height="881" alt="image" src="https://github.com/user-attachments/assets/647c0cdd-0e53-49ff-a890-ff5bb5101e69" />

Chương trình cho nhập các lựa chọn để thực thi các hàm khác nhau.

### Lỗ hổng:
-  `use_services()`:

<img width="612" height="170" alt="image" src="https://github.com/user-attachments/assets/fadb374e-a58c-46c7-b2e4-94ca205ce8ca" />

Hàm này có lỗ hổng *Heap overflow* cho phép ghi đè 0x10 BYTES lên `rating` (8 BYTES) làm tràn xuống con trỏ `*next`.

Vì có khả năng ghi đè *next nên có thể thay đổi phần tử tiếp theo trong danh sách liên kết.

- `login_user()`:
<img width="817" height="487" alt="image" src="https://github.com/user-attachments/assets/e027350a-a2a7-4b82-ad92-81810392f06a" />

Khi nhập `username` và `password` thì vòng lặp sẽ quét từ đầu con trỏ `*head` đến khi gặp tài khoản có cùng dữ liệu hoặc kết thúc danh sách.

Vì trước đó ta đã có thể ghi đè lên con trỏ `*next` nên có thể đưa địa chỉ 1 vùng nhớ Heap đã free vào. Sau đó nhập `username` và `password` tương ứng để truy cập vùng nhớ đó. từ đó có thêm lỗ hổng *Use-After-Free*.

