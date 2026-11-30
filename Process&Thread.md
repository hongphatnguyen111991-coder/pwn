# PROCESS
## Tiến trình là gì?
Để hiểu tiến trình (process) thì trước tiên ta cần biết về chương trình (program). Chương trình là khối mã máy và dữ liệu được lưu trữ sẵn trong bộ nhớ máy tính. Khái niệm này cũng thường được dùng để mô tả file thực thi. Một chương trình thì ở trạng thái tĩnh tức chỉ nằm yên trong bộ nhớ máy tính

<img width="1390" height="430" alt="image" src="https://github.com/user-attachments/assets/2aafd6c3-1081-43e2-bedc-08075e5b9020" />

Khi ta khởi chạy một chương trình thì máy tính tạo ra một thực thể động gọi là tiến trình. Tiến trình được cấp phát không gian bộ nhớ và dựa vào đoạn mã máy được lưu trữ sẵn để thực hiện các tác vụ. Cùng 1 chương trình duy nhất nhưng có thể tạo ra nhiều tiến trình là các thực thể riêng biệt.

<img width="1453" height="956" alt="image" src="https://github.com/user-attachments/assets/bdd0af10-5446-43f9-af9c-23a390d59c29" />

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

Luồng (thread) là đơn vị thực thi nhỏ hơn từ tiến trình (process). Có thể xem các luồng giống như các tiến trình nhỏ. Mỗi tiến trình có ít nhất 1 luồng, và có thể có nhiều hơn 1 luồng.

<img width="967" height="590" alt="image" src="https://github.com/user-attachments/assets/541f6522-5865-413d-aa0e-161460d32325" />

Các luồng sử dụng chung các dữ liệu trong tiến trình như Code, Data, Heap, File. Trong khi đó các luồng vẫn có 
