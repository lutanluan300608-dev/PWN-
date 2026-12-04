<img width="632" height="245" alt="Screenshot 2026-12-04 145745" src="https://github.com/user-attachments/assets/fe2a4cb7-2684-4aea-9904-e72c17eddb22" />
<img width="717" height="228" alt="Screenshot 2026-12-04 145618" src="https://github.com/user-attachments/assets/adc62610-7279-426a-862c-052a072d3dbc" />

- Bài này chỉ có hàm main cho phép mình nhập vào buffer tận 0x500 byte 

<img width="772" height="46" alt="Screenshot 2026-12-04 150159" src="https://github.com/user-attachments/assets/0912f191-30b8-4a08-a7e4-8bb11b584f51" />

- Có syscall thì mình có thể gọi các lệnh cần thiết để khai thác, nhưng mình cần có các argument cần thiết rdi, rsi, rdx. Mà mình lại khôgn có gadget nào kiểm soát được các thanh ghi tham số đó.

<img width="1811" height="201" alt="Screenshot 2026-12-04 153307" src="https://github.com/user-attachments/assets/83789cb5-fdac-4254-ad23-0c063d524ec0" />

- Có 1 syscall number đặc biệt thực hiện sigreturn, các tham số đều là ? 
