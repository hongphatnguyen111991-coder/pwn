# Source
*Video anh Trí*: [[Heap] Bài 1: Tổng quan về heap](https://www.youtube.com/watch?v=ZghaZXyihbM&list=PLEvZsp0uc3SFuVi6TtcahxqsEbV29lXAM&index=31)

*trhoanglan04*: [Heap Series](https://hackmd.io/@trhoanglan04/heap_introduce)

*nightmare*: [Heap Exploitation](https://guyinatuxedo.github.io/25-heap/index.html)

Azeria: [Part 2: Understanding the GLIBC Heap Implementation](https://azeria-labs.com/heap-exploitation-part-2-glibc-heap-free-bins/)
# Heap
Heap là phân vùng trong chương trình được sử dụng cho việc cấp phát động các vùng nhớ kích thước và vòng đời không xác định. 

<img width="700" height="576" alt="1_3M10Yuk0xd6kXSm2k1W77A" src="https://github.com/user-attachments/assets/3765b988-ec25-4754-bd70-a7db9eba84d0" />

<br><br>

Người viết mã nguồn có thể yêu cầu cấp phát, quản lí các vùng nhớ này thông qua lệnh `malloc` `calloc` `free` `realloc`,...

# Chunk

Khi người dùng gọi lệnh `malloc` thì chương trình tạo ra các vùng nhớ gọi là chunk. Các chunk đã được cấp phát và chưa bị `free` được gọi là Allocated chunk.

<img width="500" height="378" alt="chunk-allocated-simple-CS" src="https://github.com/user-attachments/assets/416deff2-2f5d-4c95-b85b-e03ccd7da597" />

Mỗi Allocated chunk bao gồm `metadata` và `user data`.

- `metadata`: nơi lưu trữ kích thước của chunk
- `user data`:  nơi lưu trữ dữ liệu mà người dùng nhập vào

Mỗi khi gọi `malloc` thì lệnh sẽ trả về địa chỉ tại vùng nhớ `user data` của chunk. 

<br>

<img width="1865" height="793" alt="image" src="https://github.com/user-attachments/assets/18a96174-98a1-4444-87a8-114459d115a5" />

Mỗi chunk có 1 vùng gọi là `metadata` nằm trước `user data` 0x10 BTYES gồm:

- Previous Chunk Size: kích thước của chunk trước đó. (Vùng Previous Chunk Size vốn được khởi tạo nằm ở cuối chunk trước đó) 
- Chunk Size: kích thước của chunk hiện tại

<br>

### VÍ DỤ: Khi chương trình gọi malloc

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
  
    void main(void)
    {
      char *ptr;
      ptr = malloc(0x10);
      strcpy(ptr, "panda");
    }

### Allocated chunk:

    0x555555559250:    0x0    0x21
    0x555555559260:    0x61646e6170    0x0

Kích thước chunk trước bằng 0x0.  Kích thước chunk hiện tại là 0x21, khác với câu lệnh yêu cầu (0x10).

Điều này là do cách tính size của chunk dựa vào tổng của:

- 0x10 BYTES cho `metadata`
- Kích thước được yêu cầu (căn chỉnh chia hết cho 0x10 BYTES ở x64 - 0x08 BYTES ở x86)
- bit cờ đánh dấu

      0x1: Previous in Use    Cho biết khối nằm ngay trước nó trong bộ nhớ hiện đang được sử dụng
      0x2:  Is MMAPPED        Cho biết khối đó được cấp phát thông qua hàm `mmap()`
      0x4:  Non Main Arena    Cho biết khối đó được lấy từ bên ngoài vùng nhớ chính (main arena)

Is MMAPPED: nếu người dùng yêu cầu kích thước vượt quá bộ nhớ tối đa của Heap `0x21000` thì hàm `mmap` sẽ được gọi và tạo ra 1 vùng nhớ riêng.
Lúc đó thì cờ này sẽ được bật

Cấu trúc cụ thể của Allocated chunk:

<img width="600" height="452" alt="upload_d0c3cde29e2757dbdecc2ace098a9c8d" src="https://github.com/user-attachments/assets/85a3f166-7554-4610-b4ea-bb778fb52610" />

# Bin

Khi các chunk được free thì chúng sẽ được quản lí để tái sử dụng lúc dùng `malloc`.

Cụ thể thì sau khi free, các chunk sẽ được đưa vào các bin  (ngăn chứa các khối bộ nhớ tự do). Có 5 loại bin:

- 62 small bin (bin nhỏ)
- 63 large bin (bin lớn)
- 1 unsorted bin (bin chưa phân loại)
- 10 fast bin (bin nhanh)
- 64 tcache bin (bin lưu trữ tạm thời - tcache)

<img width="1012" height="202" alt="image" src="https://github.com/user-attachments/assets/019151b9-925b-4f2a-9b61-feec50a4cdfd" />

## Cơ chế tái sử dụng chunk

1. Nếu chunk có thiết lập bit M trong phần siêu dữ liệu (metadata), nghĩa là nó được cấp phát bên ngoài vùng heap chính và cần được giải phóng bằng hàm `munmap`.
2. Ngược lại, nếu chunk nằm ngay trước chunk hiện tại đang ở trạng thái tự do (free), thì chunk hiện tại sẽ được gộp ngược về phía trước để tạo thành một chunk tự do lớn hơn.
3. Tương tự, nếu chunk nằm ngay sau chunk hiện tại đang ở trạng thái tự do, thì chunk hiện tại sẽ được gộp xuôi về phía sau để tạo thành một chunk tự do lớn hơn.
4. Nếu chunk (sau khi đã gộp) tiếp giáp với phần "đỉnh" (top) của heap, toàn bộ chunk đó sẽ được sáp nhập vào phần cuối của heap thay vì được lưu trữ trong một "bin".
5. Trong các trường hợp còn lại, chunk sẽ được đánh dấu là tự do và đưa vào một "bin" phù hợp.

## Fast bin

Fast bin là một mảng gồm 7 danh sách liên kết tương ứng với các kích thước chunk từ 0x20->0x80
