# Source
*University of Washinton*: [Introduction to Concurrency](https://courses.cs.washington.edu/courses/cse333/24au/lectures/25-concurrency-intro.pdf)

*xannon*: [Chapter 4: Threads](https://www.slideserve.com/xannon/chapter-4-threads)

*Core Dumped*: [Why Are Threads Needed On Single Core Processors](https://www.youtube.com/watch?v=M9HHWFp84f0)

*ByteByteGo*: [FANG Interview Question | Process vs Thread](https://www.youtube.com/watch?v=4rLW7zg21gI)

*geeksforgeeks*: [Thread Control Block in Operating System](https://www.geeksforgeeks.org/operating-systems/thread-control-block-in-operating-system/)

# PROCESS
## Tiến trình là gì?
Để hiểu tiến trình (process) thì trước tiên ta cần biết về chương trình (program). Chương trình là khối mã máy và dữ liệu được lưu trữ sẵn trong bộ nhớ máy tính. Khái niệm này cũng thường được dùng để mô tả file thực thi. Một chương trình thì ở trạng thái tĩnh tức chỉ nằm yên trong bộ nhớ máy tính

<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/2aafd6c3-1081-43e2-bedc-08075e5b9020" />

Khi ta khởi chạy một chương trình thì máy tính tạo ra một thực thể động gọi là tiến trình. Tiến trình được cấp phát không gian bộ nhớ và dựa vào đoạn mã máy được lưu trữ sẵn để thực hiện các tác vụ. Cùng 1 chương trình duy nhất nhưng có thể tạo ra nhiều tiến trình là các thực thể riêng biệt.

<img width="968" height="637" alt="image" src="https://github.com/user-attachments/assets/bdd0af10-5446-43f9-af9c-23a390d59c29" />

<br><br>

Mỗi tiến trình có không gian bộ nhớ để lưu dữ liệu sinh ra trong quá trình chạy. Bố cục của không gian bộ nhớ này gọi là Memory Layout.
Memory Layout gồm các phân vùng:

- Text (Code Segment): Chứa mã máy đã biên dịch và thường là các hằng số.

- Initialized Data Segment: Chứa biến toàn cục (global) và biến tĩnh (static) đã được khởi tạo giá trị khác 0.

- BSS (Uninitialized Data Segment): Chứa biến toàn cục và biến tĩnh chưa khởi tạo hoặc có giá trị bằng 0. Hệ thống tự động khởi tạo về 0 khi chạy.

- Heap: Vùng nhớ cấp phát động khi chạy (ví dụ malloc, free, new, delete).

- Stack: Quản lý lời gọi hàm theo cơ chế LIFO (vào sau ra trước), lưu biến cục bộ, tham số hàm và địa chỉ trả về trong từng stack frame.

<img width="1225" height="776" alt="eccce77d-6b51-4792-b544-a058f013b43d" src="https://github.com/user-attachments/assets/4bc278c1-87cc-4c02-95c1-d6d8af580446" />


# THREAD
## Luồng là gì?

Luồng (thread) là đơn vị thực thi nhỏ hơn từ tiến trình (process). Có thể xem các luồng giống như các tiến trình nhỏ.

- Process là bao hàm tất cả không gian lưu trữ, tài nguyên được hệ điều hành cấp phát.

- Thread gồm stack, con trỏ stack (SP), Program Counter (PC), thanh ghi (register).

 Mỗi tiến trình có ít nhất 1 luồng, và có thể có nhiều hơn 1 luồng. Trong khi tiến trình đơn luồng chỉ thực hiện các tác vụ theo tuần tự thì tiến trình đa luồng
 thường xử lí nhiều tác vụ 1 lúc. Ví dụ dễ hiểu thì ta thấy 1 trang web có thể vừa xử lí giao diện, nhận input từ người dùng và làm các tác vụ khác tại 1 thời điểm.

<img width="967" height="590" alt="image" src="https://github.com/user-attachments/assets/541f6522-5865-413d-aa0e-161460d32325" />

Các luồng sử dụng chung các dữ liệu trong tiến trình như Code, Data, Heap, File. Nhưng vì mỗi luồng thực hiện một tác vụ khác nhau nên chúng cũng cần lưu trạng thái
và biến cục bộ tại thời điểm thực thi đó. Vậy nên các luồng thường có Stack và trạng thái thanh ghi riêng.

## Multi-threads

Một tiến trình đơn luồng ban đầu chỉ có 1 luồng cha cùng 1 Stack, con trỏ Stack và Program Counter.

<img width="1210" height="767" alt="image" src="https://github.com/user-attachments/assets/6ab6576b-c8ff-478d-8945-d1b18227aed5" />

<br><br>

Sau đó tạo thêm 1 luồng mới:

<img width="1130" height="761" alt="image" src="https://github.com/user-attachments/assets/3c23db86-082e-4ef8-bbb4-22e3e91a3bfc" />

Lúc này luồng sau đó được tạo là luồng con cùng Stack, SP, PC mới. Dù vậy các không gian lưu trữ chung vẫn được giữ nguyên. 

Luồng con được tạo ra có thể truy cập vào không gian lưu trữ chung nằm trong process. Tuy nhiên nếu không quản lí tốt thì các luồng có thể cùng truy cập 
1 vùng nhớ tại cùng thời điểm. Rủi ro tiềm ẩn lỗ hổng [Race Condition](https://github.com/hongphatnguyen111991-coder/pwn/blob/main/Task3/Race-Condition.md)

## Multi-processes

Đa tiến trình thì tạo mới toàn bộ không gian lưu trữ. Tiến trình cha độc lập với tiến trình con và không gây ảnh hưởng lên nhau.

Tuy nhiên khả năng chia sẻ dữ liệu giữa các tiến trình rất hạn chế.

<img width="1120" height="861" alt="image" src="https://github.com/user-attachments/assets/defe1ce6-eed7-48f0-9b0b-39aa7da5d95c" />

# Thread Control Blocks (TCB)

# Thread Local Storage (TLS)





