## Tcache bins

Cấu trúc một chunk trong tcache bins như sau:

<img width="1650" height="882" alt="image" src="https://github.com/user-attachments/assets/90cf3bd1-8fed-4f93-8335-dda4a59e8463" />

Khi free một chunk vào tcache bins thì 0x10 BYTES của content sẽ bị ghi đè thành các dữ liệu sau:

- `fd`: con trỏ đến chunk tiếp theo trong danh sách
- `key`: giá trị để kiểm tra double free

## Tcache poisoning

Tcache poisoning chỉ thường được dùng khi ta có lỗ hổng Use-After-Free.

Nếu như ta ghi đè được con trỏ `fd` bằng một địa chỉ khác thì sẽ tạo ra một fake chunk trong danh sách.

<img width="705" height="445" alt="Screenshot 2026-12-18 102826" src="https://github.com/user-attachments/assets/7ccc6b8a-f11a-47fa-a5bc-19b8bea95b53" />

Như trong danh sách trên thì con trỏ `fd` đã bị ghi đè bằng một địa chỉ binary.

Bây giờ thì `malloc()` để lấy chunk trên đầu ra:

<img width="650" height="282" alt="image" src="https://github.com/user-attachments/assets/2cb698aa-4197-4893-b41e-b1a8012a423e" />

Lúc này chunk còn lại duy nhất là `data_start` và nếu ta `malloc()` tiếp thì chunk đó sẽ bị lấy ra làm vùng nhớ ta thao tác được.

Kĩ thuật tcache poisoning này cho phép ta ghi đè hoặc leak bất kì dữ liệu nào, miễn là địa chỉ đưa vào hợp lệ. 

*Lưu ý*: Kĩ thuật trên chỉ minh họa tcache poisoning trên libc-2.27. Tức ở các phiên bản libc khác có thể chứa safe-linking hay các cơ chế bảo mật khác. 

# Challenge Dreamhack 

Dreamhack: [Tcache Poisoning](https://dreamhack.io/wargame/challenges/358)

## Tổng quan

- File binary: tcache_poison
- libc: libc-2.27.so
- Architecture: x86-64
- Vulnerable: Use-After-Free

### Mitigation

<img width="685" height="215" alt="image" src="https://github.com/user-attachments/assets/034829a1-eba8-4a6d-9649-d6e5869ac418" />

## IDA

main:

<img width="1006" height="707" alt="image" src="https://github.com/user-attachments/assets/0fc119eb-9670-4f2a-9116-a2290a0000e8" />

Chương trình cho phép nhập lựa chọn để thực hiện:

1. malloc và nhập vào chunk với size tự chọn
2. free chunk
3. in dữ liệu trong chunk
4. chỉnh sửa dữ liệu trong chunk
