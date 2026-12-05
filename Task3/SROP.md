# Đọc chương trình

<img width="632" height="245" alt="Screenshot 2026-12-04 145745" src="https://github.com/user-attachments/assets/fe2a4cb7-2684-4aea-9904-e72c17eddb22" />
<img width="717" height="228" alt="Screenshot 2026-12-04 145618" src="https://github.com/user-attachments/assets/adc62610-7279-426a-862c-052a072d3dbc" />

- Bài này chỉ có hàm main cho phép mình nhập vào buffer tận 0x500 byte 

<img width="772" height="46" alt="Screenshot 2026-12-04 150159" src="https://github.com/user-attachments/assets/0912f191-30b8-4a08-a7e4-8bb11b584f51" />

- Có syscall thì mình có thể gọi các lệnh cần thiết để khai thác, nhưng mình cần có các argument cần thiết rdi, rsi, rdx. Mà mình lại khôgn có gadget nào kiểm soát được các thanh ghi tham số đó.

<img width="1811" height="201" alt="Screenshot 2026-12-04 153307" src="https://github.com/user-attachments/assets/83789cb5-fdac-4254-ad23-0c063d524ec0" />

- Có 1 syscall number đặc biệt là `0xf` thực hiện sigreturn, các tham số đều là ? 

# Khai thác

<img width="430" height="202" alt="Screenshot 2026-12-04 222107" src="https://github.com/user-attachments/assets/64b0684c-8201-49d9-88cf-4a3afb463c0a" />

<img width="957" height="486" alt="Screenshot 2026-12-04 222100" src="https://github.com/user-attachments/assets/a1826a3f-747d-476d-8502-0528635fca45" />

- Mình viết script đưa giá trị 0xf vào rax và syscall, sau đó thêm thử 0x300 byte rác vào. Mình chạy đến và cho syscall thực thi thì thấy rằng cái syscall number `0xf` này lấy các byte rác nằm trên Stack và set vào các thanh ghi trên 
- Điều này đồng nghĩa với việc mình có thể kiểm soát các thanh ghi theo giá trị mình mong muốn

<img width="373" height="386" alt="Screenshot 2026-12-05 204216" src="https://github.com/user-attachments/assets/c7cecae4-a43f-4f00-ad31-1e2863999c8c" />

<img width="948" height="801" alt="Screenshot 2026-12-04 224253" src="https://github.com/user-attachments/assets/542d722c-d1ad-4eee-aa94-52ebea24ff1a" />

- Mình đã viết 1 framework sử dụng `SigreturnFrame`, SigreturnFrame sẽ tính toán và set đúng các giá trị được mình ghi cho các thanh ghi. LƯU Ý là frame phải nằm ở đầu Stack.
- Do lúc thực thi cần phải có rsp và rip, mình set địa chỉ vùng `.bss` cho rsp (Stack Pivot) và đặt rip là syscall
- Mình chạy tiếp thì các lệnh sau đó đều không gặp lỗi và thực hiện read() bình thường. Vậy nghĩa là nếu mình tìm có sẵn chuỗi `/bin/sh` thì có thể set thẳng cho các thanh ghi trong frame các giá trị cần thiết rồi gọi syscall execve luôn (không cần read).

<img width="952" height="77" alt="Screenshot 2026-12-04 230506" src="https://github.com/user-attachments/assets/e961ad57-8eb0-4fd4-b9e7-c1ac56c31913" />

- Nhưng mình tìm thì chỉ có sẵn trong libc thôi nên mình sẽ qua cách khác

<img width="592" height="310" alt="Screenshot 2026-12-05 203121" src="https://github.com/user-attachments/assets/18a058fc-7540-4835-9238-a3b98ed2041c" />

- Tiếp tục sau frame gọi hàm read(), mình viết 1 frame thứ 2 để đưa chuỗi `/bin/sh` vào rdi và set rax là 0x3b để gọi syscall execve.
- Do ở lần đầu mình đã Stack Pivot tới 1 địa chỉ trong vùng .bss, địa chỉ Stack lúc này là địa chỉ binary, mà PIE tắt nên mình có thể chạy thử chương trình, xem chuỗi `/bin/sh` mình đưa vào đang nằm ở đâu. Cuối cùng là sửa lại frame cho rdi trỏ tới địa chỉ Stack chứa `/bin/sh` là được.

<img width="956" height="872" alt="Screenshot 2026-12-05 202719" src="https://github.com/user-attachments/assets/b94e8d9c-42a4-40d3-b9dd-7dfc7e83be65" />

### Final Script 
<img width="832" height="887" alt="Screenshot 2026-12-05 202643" src="https://github.com/user-attachments/assets/6fca04a6-b0be-405e-af43-06e19d33e890" />

