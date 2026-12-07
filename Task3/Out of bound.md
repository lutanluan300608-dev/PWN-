# Mảng trong bộ nhớ

<img width="1745" height="801" alt="Screenshot 2026-12-07 155550" src="https://github.com/user-attachments/assets/b886b244-0f52-4e7a-b857-aa8d00ac17e4" />

- Mảng thực chất là các biến được xếp nằm trên 1 dãy địa chỉ liên tiếp, có thể truy cập các biến (hay còn gọi là phần tử mảng) thông qua index. Index là giá trị dùng để xác định và truy cập vào từng vị trí của mảng. Chương trình sẽ tính offset qua index rồi cộng vào địa chỉ gốc để truy cập được đến phần tử đã được chỉ định.
- Ví dụ:
```
arr[0] = 0xffffffffab00 + 0 * 8 = 0xffffffffab00
arr[1] = 0xffffffffab00 + 1 * 8 = 0xffffffffab08
arr[2] = 0xffffffffab00 + 2 * 8 = 0xffffffffab10
arr[index] = 0xffffffffab00 + index * 8 = ???
```

# Out of Bounds 
- Lỗi _Out of Bounds_ xảy ra khi truy cập phần tử vượt ra khỏi phạm vi của mảng.
- Ví dụ mảng arr[10] đang có 10 phần tử nhưng mình lại nhập index 15 (truy cập phần tử thứ 16). Hoặc mình nhập index là -2 (hay một số nguyên có dấu là số âm bất kì)
- Chương trình sẽ tính offset thông qua index trả ra 1 kết quả địa chỉ truy cập tới. Lỗi Out of Bound có thể giúp người khai thác truy cập các dữ liệu khác ngoài mảng

# Challenge
<img width="1122" height="740" alt="Screenshot 2026-12-07 173200" src="https://github.com/user-attachments/assets/ff5bd429-fd03-4898-9231-27d3eb5d7c3f" />


- Lỗi OOB trong bài này nằm ở index, index được khai báo kiểu int (có dấu) nên mình có thể nhập số ấm vào và truy cập ngược lên phía trên các vị trí khác của biến acc


<img width="1412" height="687" alt="Screenshot 2026-12-07 174955" src="https://github.com/user-attachments/assets/b4f6ad06-23c2-4e9b-ba85-007b5c228d75" />

- Mình chọn option 1 và nhập index = -1, sau đó chọn option 4 và xem chương trình chạy từ từ. Dựa vào index mình nhập mà chương trình sẽ tính toán offset để truy cập đúng vào địa chỉ được chỉ định, đó là trước acc. Như trên chương trình thì rax đang chứa giá trị địa chỉ gốc, rdx là offset được cộng vào

<img width="1055" height="591" alt="Screenshot 2026-12-07 175333" src="https://github.com/user-attachments/assets/3ae48469-dda0-4255-a219-f3182e517e5c" />

- Kiểm tra thử thì nó đúng là trước biến acc 
