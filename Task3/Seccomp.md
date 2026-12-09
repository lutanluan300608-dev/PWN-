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



