# Phân tích code

<img width="956" height="697" alt="Screenshot 2026-12-14 141424" src="https://github.com/user-attachments/assets/dde1413e-1fef-488e-a74c-e49ed9f5aceb" />

- Bài này cho phép mình nhập shellcode và thực thi. Tuy nhiên trước khi thực thi, chương trình sẽ dùng vòng lặp để kiểm tra xem có xuất hiện các byte cấm không gồm có syscall(x64), int 0x80(x86-64), sysenter.
- Thế nên mình cần tìm cách để dùng được syscall
 # Lớp bảo vệ
 <img width="892" height="301" alt="Screenshot 2026-12-14 143529" src="https://github.com/user-attachments/assets/5243d52c-1c07-499b-9146-31a2f5c84a74" />

# Ý tưởng
- Mình cần biến đổi hoặc tách chuỗi byte 0x050F (syscall) thành 1 chuỗi byte khác. Ý tưởng ban đầu là mình sẽ tìm 1 thanh ghi ổn định để đưa 0x050F-1 vào, rồi add giá trị đó lên thêm 1.
- Ví dụ
```
mov r9, 0x50f-1
add r9, 1
call r9
```
- NHƯNG khi dùng call để gọi 1 thanh ghi thì nó sẽ nhảy vào địa chỉ mà thanh ghi đang chứa rồi thực thi giá trị tại địa chỉ đó. Mà mình lại đưa thẳng giá trị 0x50f vào, lúc này khi call r9, chương trình sẽ nhảy vào địa chỉ 0x50f thay vì thực thi nó.
- **->**Mình cần cho r9 chứa địa chỉ mà địa chỉ đó chứa chuỗi 0x50f. Mình nhận ra mình có thể lấy được địa chỉ Stack, mặc dù địa chỉ Stack random nhưng có rsp là 1 điểm mốc, và thậm chí NX tắt nên khi nhảy đến địac hỉ Stack đó vẫn có thể thực thi  0x50f
- 
