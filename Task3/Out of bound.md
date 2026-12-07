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

<img width="1158" height="872" alt="Screenshot 2026-12-07 183835" src="https://github.com/user-attachments/assets/309a8fcf-de53-4107-8c5f-489a9993ba53" />

- Mình có thể truy cập về phía trên của biến acc

<img width="455" height="105" alt="Screenshot 2026-12-07 184336" src="https://github.com/user-attachments/assets/98515666-fba9-4583-9c4c-46ad9be85480" />

- Trong file binary cũng có sẵn hàm get_shell, mình có thể tận dụng việc truy cập các phần tử phía trên biến acc và ghi đè địa chỉ get_sehll() vào, ví dụ như địa chỉ GOT.

### Khai thác
- Do mục tiêu của mình là ghi đè địa chỉ get_shell() vào địa chỉ GOT, nên mình cần leak được binary trước

<img width="936" height="461" alt="Screenshot 2026-12-07 233810" src="https://github.com/user-attachments/assets/fa7f7158-4db6-488e-a9ef-a082ad416b26" />

- Mình thấy là phía trên acc có 1 địa chỉ binary đang trỏ tới chính nó, đếm từ đầu acc trở lên thì nó nằm ở vị trí -5. Mình sẽ chọn account với index -5 và chọn option 4 là show info để in ra địa chỉ binary.


<img width="497" height="182" alt="Screenshot 2026-12-07 233605" src="https://github.com/user-attachments/assets/9900df55-f7a9-493f-9140-c1e60ca328e7" />

- Sau khi leak được binary, mình sẽ chọn 1 địa chỉ GOT của 1 hàm để ghi đè

<img width="932" height="743" alt="Screenshot 2026-12-07 234522" src="https://github.com/user-attachments/assets/200011ee-3184-4ade-a45d-006a4f0279ef" />

- Mình xem thử thì có địa chỉ hàm exit thỏa mãn mục tiêu của mình. Hàm exit nằm ở vị trí index = -9, mình sẽ ghi đè hàm exit bằng hàm get_shell
- Mình sẽ nhập index = -9 và chọn option 3 là change money: cho phép mình truy cập vào phần tử thứ index và ghi dữ liệu vào

<img width="687" height="158" alt="Screenshot 2026-12-07 234223" src="https://github.com/user-attachments/assets/ed5dcbcc-aa4e-412b-9fc8-7a1471804db0" />

- Do scanf của change money dùng định dạng %lu nên mình cần encode chuỗi địa chỉ get_shell(đang ở dạng string)

## Final Script
<img width="701" height="567" alt="Screenshot 2026-12-07 235208" src="https://github.com/user-attachments/assets/132e0510-d1d8-4084-a75e-c458f39b3221" />
