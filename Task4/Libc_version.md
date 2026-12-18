## glibc 2.26

Xuất hiện tcache bins

## glibc 2.29
 
Bổ sung cơ chế bảo vệ cho tcache bins:

- Kiểm tra key: trùng -> Double free
- Kiểm tra kích thước top chunk không hợp lệ.

## glibc 2.32

- Mã hóa con trỏ `fd` trong tcache và fast bins

result = target ^ ( pos >> 12)

## glibc 2.34

Các hook cũ như:

- __malloc_hook
- __free_hook
- __realloc_hook

Bị loại bỏ khỏi cơ chê hoạt động trong Heap.

## glibc 2.42

Tcache có khả năng quản lý thêm large chunks.
