# General

- Binary file: a_gift_for_AT23
- Architecture: x86-64
- Vulnerable: Buffer overflow

## Mitigation

<img width="852" height="211" alt="image" src="https://github.com/user-attachments/assets/83e8cb47-caa0-4cef-a6b1-bb56374d7bde" />

- Partial RELRO: bảng `GOT` và các dữ liệu quan trọng sẽ được sắp xếp nằm trước các biến toàn cục để tránh bị ghi đè do Buffer overflow.

- Canary: Cơ chế này sẽ chèn một giá trị ngẫu nhiên gọi là canary nằm trước saved rbp nhằm phát hiện các cuộc tấn công ghi đè chiếm quyền điều khiển chương trình.

- NX: Các phân vùng Stack/Heap bị bỏ quyền execute.

- PIE: Địa chỉ phân vùng binary được tạo ngẫu nhiên.

# IDA

- `main()`

<img width="632" height="161" alt="image" src="https://github.com/user-attachments/assets/f32a6ed9-cb28-4b23-b19f-3978065b0d7a" />

Tại `main()` gọi `init()` sau đó thực thi hàm `gift()`.

- `gift()`

<img width="810" height="465" alt="image" src="https://github.com/user-attachments/assets/7bbf05dd-b6a0-496e-bb68-4b4f13e72620" />

Đầu tiên các biến cục bộ được khởi tạo.

Sau đó vòng lặp while được thiết lập với điều kiện `v1` <= 1  

