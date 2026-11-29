# Phân tích lỗi

<img width="410" height="268" alt="Screenshot 2026-11-29 114952" src="https://github.com/user-attachments/assets/f5603594-225b-4a7e-a659-aa63a92faddd" />


<img width="542" height="181" alt="Screenshot 2026-11-29 103456" src="https://github.com/user-attachments/assets/5796d885-3595-4b8d-9ff1-3cea752fb01c" />

<img width="632" height="317" alt="Screenshot 2026-11-29 114426" src="https://github.com/user-attachments/assets/c36d86d7-a90a-4d45-8b57-6883693a4f0d" />

<img width="907" height="240" alt="Screenshot 2026-11-29 114739" src="https://github.com/user-attachments/assets/923e1101-cd47-4f20-8906-75c06bd1b9e6" />


- Bài này xuất hiện lỗi Buffer Overflow ở hàm changeDescription(), cho phép mình nhập lố 16 byte. Có cả hàm win để đọc và in ra flag cho mình.
- Ý tưởng là mình sẽ leak địa chỉ binary rồi tìm exe base rồi nhảy vào hàm win để lấy flag

# Khai thác
<img width="481" height="210" alt="Screenshot 2026-11-29 185215" src="https://github.com/user-attachments/assets/1c8f5154-0315-4152-8234-c8901f4c46cc" />

- Mình sẽ tạo và đăng nhập vào tài khoản rồi vào hàm menu2() khai thác

<img width="422" height="110" alt="Screenshot 2026-11-29 185534" src="https://github.com/user-attachments/assets/ec351423-853b-4fc7-9a3c-ff9f65bf4371" />
<img width="948" height="292" alt="Screenshot 2026-11-29 185602" src="https://github.com/user-attachments/assets/70b0ff0b-625b-49e6-a392-ab247dcdb9d1" />

- Mình dừng sau read() nhưng lại không thấy chuỗi mình nhập vào trên Stack.

<img width="675" height="122" alt="Screenshot 2026-11-29 185719" src="https://github.com/user-attachments/assets/1ad18a8d-385d-444e-a4fa-a75642df28b2" />

<img width="943" height="385" alt="Screenshot 2026-11-29 185743" src="https://github.com/user-attachments/assets/7ddd485f-e7f5-4e7e-beec-0b31e62287d2" />

- Mình đi lên kiểm tra RSI đang trỏ tới đâu thì mình thấy nó nằm ở binary, cụ thể là vùng `.bss`. Bên dưới có cả địa chỉ funcViewBalance đang trỏ tới hàm ViewBalance()
