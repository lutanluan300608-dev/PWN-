# Source
https://dreamhack.io/wargame/challenges/835

# Phân tích code
<img width="1122" height="720" alt="Screenshot 2026-12-16 144413" src="https://github.com/user-attachments/assets/1f635d49-a1b2-4479-9ce7-236f56cf3d85" />

- Đầu tiên chương trình sẽ mở file và đọc dữ liệu rồi ghi vào biến flag, sau đó đóng lại.
- Chương trình cho phép mình nhập vào buf tràn 48 byte 
- Sau đó lần lượt in ra flag và buf. Flag được in ra với fd (file description) là giá trị của v5, nếu v5 là giá trị 1 (stdout) thì flag sẽ được in ra luôn. Nhưng lúc mình chạy thử file binary thì flag không được in ra. Nghĩa là v5 đang là giá trị khác ngoài số 1
- Biến v5 nằm ở [rbp-0x10] là cách rbp 16 byte
# Khai thác
<img width="1345" height="391" alt="Screenshot 2026-12-16 145151" src="https://github.com/user-attachments/assets/b4bbb287-f1f2-4ecf-a1b9-b1af52aee451" />

- Sau khi ghi vào buf mình thấy biến v5 đang giữ giá trị -1. Mà v5 nằm ngay dưới buf nên mình có thể ghi từ buf tràn qua biến v5 cho thành 1.

# Final Script
<img width="563" height="310" alt="Screenshot 2026-12-16 143439" src="https://github.com/user-attachments/assets/a934ee59-03d0-4c80-98e6-6e4eb7cf8a03" />


