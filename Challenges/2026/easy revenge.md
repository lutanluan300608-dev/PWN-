# Phân tích code
<img width="703" height="410" alt="Screenshot 2026-12-12 184514" src="https://github.com/user-attachments/assets/563f4420-2a44-4ae3-a8e1-c2a09efadb4d" />

- Bài này giống với bài easy mình đã giải nhưng có điều ở hàm input_player() có thêm điều kiện để giới hạn truy cập index mảng user, nếu mình nhập từ -1 trở về trước thì format %llu sẽ biến index thành một số rất lớn vượt qua cả giới hạn 230584300921369394.
- Vì không thể khai thác với việc nhập index là số âm, vậy mình sẽ nhập 1 số cực lớn nhưng vẫn nằm trong giới hạn index. Vì khi nhập xong con số index sẽ được nhân thêm với 80 để trỏ đúng vị trí để nhập name, mà con số đó đã rất lớn thì nhân với 80 sẽ còn lớn hơn, nó sẽ bị integer overflow và biến thành 1 con số khác, cụ thể là số âm.


# Khai thác 
## Lớp bảo vệ
<img width="965" height="268" alt="Screenshot 2026-12-12 185837" src="https://github.com/user-attachments/assets/dc22f2a1-e31e-46bf-9652-d899f31f53c7" />

## GDB
<img width="1372" height="641" alt="Screenshot 2026-12-12 185745" src="https://github.com/user-attachments/assets/6301fbd6-2ea8-4f0a-8de0-1c9184444f16" />

- Mình nhập thử index là 230584300921369394 thì lại trỏ tới __dso_handle. Tức index đã biến thành 1 số âm và trỏ ngược lên trên nhưng vẫn chưa chạm được tới bảng GOT.
- Dù vậy mình đã biết được offset là 11 hàng, vậy để truy cập lên thêm 11 hàng nữa (ngay tại setbuf và bên dưới là system) thì mình cần trừ con số index âm đó đi 1


<img width="1097" height="416" alt="Screenshot 2026-12-12 214333" src="https://github.com/user-attachments/assets/83a55c5c-9b34-44a8-9842-82c771599c9b" />

- Sau khi nhập index = 230584300921369393 thì mình đã trỏ tới được setbuf thành công. PIE tắt nên mình cứ việc ghi đè lại đúng các hàm từ trên xuống đến hàm printf() thì ghi đè bằng hàm win() là được.

## Script
<img width="597" height="731" alt="Screenshot 2026-12-12 213103" src="https://github.com/user-attachments/assets/11d789d1-3824-4aec-aa6f-1a39347a2aef" />



- **_NOTE:_** Mình dùng hàm read để đọc và lấy đúng 8 byte địa chỉ đầu tiên của system GOT, nếu chỉ gửi mỗi địa chỉ exe.got['system'] thì sẽ dẫn đến sai lệch, do ban đầu system trong bảng GOT không trỏ tới exe.got['system'].
- Vì nó lấy ngay trong bảng GOT nên đôi khi cũng có thể gặp lỗi, nên ưu tiên dùng cách leak libc hơn
