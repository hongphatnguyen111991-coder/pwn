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
      ptr = malloc(0x20);
      strcpy(ptr, "this_is_my_heap");
    }

### Allocated chunk:

<img width="667" height="75" alt="image" src="https://github.com/user-attachments/assets/ca3778df-a52a-4d7c-9ed0-c97132f851f3" />

Kích thước chunk trước bằng 0x0.  Kích thước chunk hiện tại là 0x31, khác với câu lệnh yêu cầu (0x20).

Điều này là do cách tính size của chunk dựa vào tổng của:

- 0x10 BYTES cho `metadata`
- Kích thước được yêu cầu (căn chỉnh chia hết cho 0x10 BYTES -x64 hoặc 0x08 BYTES -x86)
- bit cờ đánh dấu

      0x1: Previous in Use    Cho biết khối nằm ngay trước nó trong bộ nhớ hiện đang được sử dụng
      0x2:  Is MMAPPED        Cho biết khối đó được cấp phát thông qua hàm `mmap()`
      0x4:  Non Main Arena    Cho biết khối đó được lấy từ bên ngoài vùng nhớ chính (main arena)

Is MMAPPED: nếu người dùng yêu cầu kích thước vượt quá bộ nhớ tối đa của Heap `0x21000` thì hàm `mmap` sẽ được gọi và tạo ra 1 vùng nhớ riêng.
Lúc đó thì cờ này sẽ được bật

Cấu trúc cụ thể của Allocated chunk:

<img width="600" height="452" alt="upload_d0c3cde29e2757dbdecc2ace098a9c8d" src="https://github.com/user-attachments/assets/85a3f166-7554-4610-b4ea-bb778fb52610" />

# Bins

Khi các chunk được free thì chúng sẽ được quản lí để tái sử dụng lúc dùng `malloc`.

Cụ thể thì sau khi free, các chunk sẽ được đưa vào các bin  (ngăn chứa các khối bộ nhớ tự do). Có 5 loại bin:

- 62 small bin (bin nhỏ)
- 63 large bin (bin lớn)
- 1 unsorted bin (bin chưa phân loại)
- 7 fast bin (bin nhanh)
- 64 tcache bin (bin lưu trữ tạm thời - tcache)

<img width="1012" height="202" alt="image" src="https://github.com/user-attachments/assets/019151b9-925b-4f2a-9b61-feec50a4cdfd" />

## Cơ chế tái sử dụng chunk

1. Nếu chunk có thiết lập bit M trong phần siêu dữ liệu (metadata), nghĩa là nó được cấp phát bên ngoài vùng heap chính và cần được giải phóng bằng hàm `munmap`.
2. Ngược lại, nếu chunk nằm ngay trước chunk hiện tại đang ở trạng thái tự do (free), thì chunk hiện tại sẽ được gộp ngược về phía trước để tạo thành một chunk tự do lớn hơn.
3. Tương tự, nếu chunk nằm ngay sau chunk hiện tại đang ở trạng thái tự do, thì chunk hiện tại sẽ được gộp xuôi về phía sau để tạo thành một chunk tự do lớn hơn.
4. Nếu chunk (sau khi đã gộp) tiếp giáp với phần "đỉnh" (top) của heap, toàn bộ chunk đó sẽ được sáp nhập vào phần cuối của heap thay vì được lưu trữ trong một "bin".
5. Trong các trường hợp còn lại, chunk sẽ được đánh dấu là tự do và đưa vào một "bin" phù hợp.

## Fast bins

- Fast bins là một mảng gồm 7 danh sách liên kết đơn.
- Mỗi danh sách truy cập qua idx từ 0->6 tương ứng với kích thước chunk từ 0x20->0x80.
- Trong mỗi danh sách liên kết không giới hạn số chunk chứa được.
- Vì là danh sách liên kết đơn nên các chunk nằm trong fast bins sẽ có forward pointer trỏ đến chunk tiếp theo.

<br>

    Fastbins[idx=0, size=0x10]  ←  Chunk(addr=0x602010, size=0x20, flags=PREV_INUSE)  ←  Chunk(addr=0x602030, size=0x20, flags=PREV_INUSE)
    Fastbins[idx=1, size=0x20]  ←  Chunk(addr=0x602050, size=0x30, flags=PREV_INUSE)
    Fastbins[idx=2, size=0x30]  ←  Chunk(addr=0x602080, size=0x40, flags=PREV_INUSE)
    Fastbins[idx=3, size=0x40]  ←  Chunk(addr=0x6020c0, size=0x50, flags=PREV_INUSE)
    Fastbins[idx=4, size=0x50]  ←  Chunk(addr=0x602110, size=0x60, flags=PREV_INUSE)
    Fastbins[idx=5, size=0x60]  ←  Chunk(addr=0x602170, size=0x70, flags=PREV_INUSE)
    Fastbins[idx=6, size=0x70]  ←  Chunk(addr=0x6021e0, size=0x80, flags=PREV_INUSE)

*Lưu ý*: đối với libc dưới 2.26 thì chỉ có fastbins, không có tcache bin

## Tcache bins

- Tcache bins là cơ chế quản lí bộ nhớ được giới thiệu vào libc 2.26. Tcache gắn liền với thread tức mỗi thread có một tcache riêng. 
- Tcache bins là một mảng gồm 64 danh sách liên kết đơn mỗi thread.
- Mỗi danh sách truy cập qua idx từ 0->63 tương ứng với kích thước chunk từ 0x20-0x410.
- Mỗi danh sách liên kết chứa tối đa 7 chunks.
- Các chunks sẽ được đẩy vào tcache bins đầu tiên. Và nếu đầy, các chunks sau sẽ bị đẩy vào bins khác.

<img width="945" height="333" alt="image" src="https://github.com/user-attachments/assets/68a023a1-152d-4eea-b746-baf2ab93a657" />

Như hình trên thì sau khi tcache đủ 7 chunks, từ chunk thứ 8 trở đi sẽ bị đẩy vào fast bins.

## Unsorted, Large và Small Bins

Unsorted, Large và Small Bins cùng nằm trong cùng một mảng và chứa các danh sách liên kết đôi. Tức các chunks giờ đây có cả forward pointer lẫn backward pointer trỏ đến chunks nằm trước và sau trong danh sách.

    0x00:         Not Used
    0x01:         Unsorted Bin
    0x02 - 0x3f:  Small Bin    //chunk size: 0x20-0x3f0
    0x40 - 0x7e:  Large Bin    //chunk size: >=0x400

Có 1 danh sách cho Unsorted Bin, 62 danh sách cho Small Bin và 63 danh sách cho Large Bin.

## Unsorted bins:

Các chunks không phù hợp lưu vào tcache hay fast bins thì sẽ được đưa vào Unsorted bins. Các chunks này sẽ nằm tại đó cho đến khi được phân loại. Khi có một lệnh gọi `malloc`, hệ thống sẽ kiểm tra Unsorted Bin để tìm các khối phù hợp với yêu cầu cấp phát. Unsorted Bin có thể cắt nhỏ một khối bộ nhớ để đáp ứng yêu cầu (hoặc gộp các khối lại với nhau). Ngoài ra, trong quá trình kiểm tra Unsorted Bin, hệ thống cũng sẽ xác định xem có khối nào chuyển vào Small bins hay Large bins.

### Khả năng gộp chunk kề (Consolidation)

Ban đầu `free` 1 chunk 0x410
<img width="893" height="282" alt="image" src="https://github.com/user-attachments/assets/563402e0-ac0b-4d6c-b3c6-f63834ae4fe4" />

Sau đó `free` 1 chunk 0x410 nữa:
<img width="890" height="285" alt="image" src="https://github.com/user-attachments/assets/b08266a3-8153-4b18-96b2-d96333c388a7" />

2 chunk trong Unsorted bins đã được gộp lại thành 1 chunk lớn hơn là 0x820. 

*Lưu ý*: Chỉ các chunk kề nhau mới có khả năng gộp. Nếu có 1 chunk (đang sử dụng) chèn giữa 2 chunk được free thì chúng sẽ được đẩy vào riêng biệt trong danh
sách liên kết.

### Khả năng sắp xếp

Ví dụ như chương trình này có 2 chunk nằm trong Unsorted bins có size là 0x210 và 0x410:
<img width="1095" height="516" alt="image" src="https://github.com/user-attachments/assets/f77b8381-eace-4ff9-a65a-3a7064190c74" />

Sau khi gọi `malloc(0x10000)`:
<img width="961" height="313" alt="image" src="https://github.com/user-attachments/assets/54e3d5d9-adba-433f-b6e9-13a340188b39" />

Lúc này vì `malloc` không tìm thấy chunk nào đủ kích thước đáp ứng nên các chunk đó được đưa vào các bins khác: chunk 0x210 vào small bins và chunk 0x410 vào large bins.

### Khả năng tách chunk

Ban đầu `free` một chunk có kích thước 0x410.
<img width="891" height="286" alt="image" src="https://github.com/user-attachments/assets/34acb4dc-d1ca-44de-a9db-7df5c82bff2c" />

Sau khi gọi `malloc(0x200)`:
<img width="898" height="282" alt="image" src="https://github.com/user-attachments/assets/b5f6a5f8-fd3b-4135-8be9-169190799f05" />

Trong Unsorted bins đang có 1 chunk với kích thước 0x410. Khi gọi `malloc(0x200)` thì chương trình đã tách 1 khối 0x210 BYTES từ chunk 0x410 để cấp phát.

### Cấu trúc chunk:
<img width="595" height="191" alt="image" src="https://github.com/user-attachments/assets/665189b5-e575-41ca-be76-978697339e39" />

- Cấu trúc chung: 2 địa chỉ đầu được lưu trong chunk là fd và bk. forward pointer (fd) trỏ đến chunk nằm sau và backward pointer(bk) trỏ đến chunk nằm trước.

- Chỉ với large bins: 2 địa chỉ sau là fd_nextsize và bk_nextsize trỏ đến chunk có kích thước khác chunk hiện tại. Trong đó fd_nextsize trỏ đến chunk kích thước lớn hơn (nằm sau) và bk_nextsize trỏ đến chunk có kích thước nhỏ hơn (nằm trước).

## Top chunk

- Top chunk là vùng nhớ chưa được cấp phát, không nằm trong bất kì bin list nào.
- Top chunk xin thêm bộ nhớ từ kernel mỗi khi gặp request vùng nhớ lớn hơn chính nó.
- `malloc` sẽ lấy từ top chunk nếu không có bins nào đủ kích thước đáp ứng được.

### Top chunk Consolidation
Có nhiều thủ thuật tấn công nhắm vào bins. Vì thế vùng nhớ kề với top chunk khi được `free` sẽ được gộp vào top chunk. Vậy nên khi tấn công thì cần tạo một vùng nhớ ngăn cách giữa chunk mục tiêu với top chunk để tránh Consolidation.

## Main Arena
Main arena là cấu trúc dữ liệu dùng để quản lí bộ nhớ Heap. Đây nơi chứa các con trỏ head pointer dẫn đến các danh sách bins.

