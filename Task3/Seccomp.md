# Lớp bảo vệ Seccomp 

- Seccomp (Secure Computing Mode) là 1 cơ chế bảo mật được tích hợp trong Linux Kernel, nó sẽ giới hạn các hàm mà syscall có thể thực thi.
- Ví dụ 1 chương trình nếu bật Seccomp cấm thực thi execve, mà mình vẫn dùng syscall thực thi execve thì tiến trình sẽ bị hủy do SIGKILL

- Kiểm tra seccomp: 
```
seccomp-tools dump ./file
```

<img width="931" height="347" alt="Screenshot 2026-12-09 232759" src="https://github.com/user-attachments/assets/a5cf3d83-35eb-4690-89e4-3efb65db00c7" />

- Mình có thể xem được các hàm mà syscall được phép gọi để thực thi (Whitelist). Các hàm khác mà syscall có thể gọi sẽ mặc nhiên là bị chặn thực thi.

### Cách bypass
1. Sử dụng hàm chưa bị chặn để khai thác
2. Vô hiệu hóa hoặc chuyển hướng chương trình để tránh seccomp
3. Khai thác trước khi chương trình chạy seccomp

# 1. Sử dụng các hàm có sẵn






# 2. Bypass seccomp bằng cách ghi đè
- Source: https://dreamhack.io/wargame/challenges/59

## Phân tích code
<img width="765" height="642" alt="Screenshot 2026-12-10 161308" src="https://github.com/user-attachments/assets/049daf6e-b76b-440e-a48f-45503b292358" />

- Bài này cho phép mình chọn 3 option, read shellcode để đưa shellcode vào, execute shellcode để thực thi shellcode, và write address cho phép mình chọn 1 địa chỉ, trỏ tới nó và ghi đè chính địa chỉ đó bằng 1 giá trị nào đó khác

<img width="730" height="887" alt="Screenshot 2026-12-10 163327" src="https://github.com/user-attachments/assets/9a5b1b68-bdf0-46ff-aeb0-9bddbb3a9dc2" />


- Đặc biệt ở option read shellcode, trước khi cho phép nhập shellcode, chương trình gọi hàm syscall filter(), để chạy seccomp.
- Do người dùng cũng có thể lợi dụng seccomp để leo quyền root bằng cách chặn các syscall quan trọng của hệ thống. Nên dòng trên nhằm việc chặn các tiến trình con(không phải root) có thể cài được seccomp và leo quyền (ví dụ như thông qua execve).
- Chỉ khi nào prctl() được thực thi (tắt khả năng leo quyền của tiến trình con) thì seccomp mới được chạy

<img width="926" height="338" alt="Screenshot 2026-12-10 160640" src="https://github.com/user-attachments/assets/21c322f2-dd40-4b74-a969-b86d679b93e9" />

- Check seccomp bài này thì mình chỉ có thể dùng syscall để gọi read, write, exit và sigreturn. Nhưng bài không cung cấp đường dẫn file flag, nên mình sẽ tạm bỏ qua hướng đọc và ghi flag bằng shellcode.

## Khai thác
- Option Write address cho phép mình ghi đè địa chỉ bất kì -> mình có thể thử ghi đè hàm prctl() bằng 1 hàm khác. Lúc đó hàm prctl không chạy, đồng nghĩa với seccomp cũng sẽ không chạy, mình có thể leo quyền bằng syscall execve

<img width="1420" height="571" alt="Screenshot 2026-12-10 165118" src="https://github.com/user-attachments/assets/38bab00b-4685-4626-b2bd-296f93656302" />

<img width="562" height="207" alt="Screenshot 2026-12-10 164545" src="https://github.com/user-attachments/assets/84b792bc-7cc7-465a-a878-aa76d0164196" />

- Patrial RELRO nên mình có thể ghi đè được địa chỉ GOT, PIE cũng tắt nên mình không cần leak địa chỉ

<img width="758" height="55" alt="Screenshot 2026-12-10 165353" src="https://github.com/user-attachments/assets/8e333861-eda0-4bcc-a84d-28ad68327ead" />

- Mình sẽ chọn địa chỉ hàm initialize để ghi đè

<img width="500" height="132" alt="Screenshot 2026-12-10 165538" src="https://github.com/user-attachments/assets/ff600b99-08fa-489b-8163-5b6678f26478" />

- Lúc này prctl() đã bị ghi đè và mình có thể gọi syscall các hàm khác như bình thường, mình sẽ viết shellcode để thực thi execve

<img width="436" height="352" alt="Screenshot 2026-12-10 165723" src="https://github.com/user-attachments/assets/93131f16-934b-40c2-9287-1f16a35fe603" />

- Dù NX bật nhưng shellcode mình nhập vào được nằm ở vùng rwx nên vẫn có thể thực thi được như bình thường

<img width="1916" height="907" alt="Screenshot 2026-12-10 170042" src="https://github.com/user-attachments/assets/8cc08466-aa6d-4974-a887-c6a864b33bf1" />
<img width="1196" height="158" alt="Screenshot 2026-12-10 170024" src="https://github.com/user-attachments/assets/b2b2905a-2edc-4397-930e-9d26d4ca8335" />

## Final Script
<img width="562" height="627" alt="Screenshot 2026-12-10 170404" src="https://github.com/user-attachments/assets/25377f46-d44d-4e15-b027-7fd2c33f5557" />

## NOTE
- Mình cần quan sát xem hàm chạy seccomp thực hiện những gì, và cần điều kiện gì không để chạy seccomp -> Từ đó mình có thể tìm cách bypass seccomp 

