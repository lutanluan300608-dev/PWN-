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
- Vậy buffer mình nhập vào sẽ nằm ở vùng `.bss`, cụ thể hơn là bên trong state, tức là mình sẽ không thể overwrite save-rip trên Stack. Nhưng mình có thể ghi được tràn qua địa chỉ của hàm ViewBalance(), ghi địa chỉ hàm win() vào, thì khi chọn option view balance thì nó sẽ gọi hàm win(), lúc đó mình sẽ có flag.


<img width="920" height="53" alt="Screenshot 2026-11-30 165140" src="https://github.com/user-attachments/assets/d0d97000-73e2-4ef8-8531-dc2353763d10" />
<img width="927" height="176" alt="Screenshot 2026-11-30 165324" src="https://github.com/user-attachments/assets/87e25072-52b3-45b2-a396-0ef79ab382b2" />

- Do PIE đang bật nên mình cần phải leak địa chỉ binary rồi tìm exe base. Mà địa chỉ funcViewBalance đang chứa 1 binary rồi, giờ mình chỉ cần ghi vào New Description và tràn thêm 8 byte. Đến lúc chọn option View Description nó sẽ nối chuỗi và in ra địa chỉ binary đó luôn cho mình.

<img width="510" height="170" alt="Screenshot 2026-11-30 164723" src="https://github.com/user-attachments/assets/85ea7077-04d2-4bd4-9184-6a9e20eb335f" />

- Nhưng lại có vấn đề lớn ở đây là: mỗi lần nhập New Description xong, chương trình sẽ tự thêm nullbyte vào cuối chuỗi mình nhập thế nên không thể in ra được địa chỉ binary phía sau.

- Bây giờ mình cần đi sang các hàm khác xem có gì có thể khai thác được không

<img width="466" height="195" alt="Screenshot 2026-11-30 165851" src="https://github.com/user-attachments/assets/544d53f9-0253-4e18-90f7-3de95b23fa42" />
<img width="306" height="57" alt="Screenshot 2026-11-30 165930" src="https://github.com/user-attachments/assets/1642fb1f-82bd-414e-bce2-3ac18c20d049" />
<img width="933" height="182" alt="Screenshot 2026-11-30 170355" src="https://github.com/user-attachments/assets/98ca99d2-ccc2-43b8-956c-56204eae4033" />

- Mình thấy là có biến balance cũng nằm bên trong state, mà lại nằm ngay dưới biến description, tức là 8 byte mà mình ghi đè được qua chính là của balance.
- Và có hàm feedback() khi kết thúc hàm nó sẽ cộng balance lên 1. Nếu như mình ghi đè biến balance thành 1 số và cộng 1 lên sau feedback() để nó thành 1 giá trị không có null byte ở cuối. Giá trị đó là `0x0101010101010101`. Nhưng giá trị đó quá lớn, mình không thể gọi hàm feedback() liên tục để cộng đến giá trị đó được.
- Thay vào đó, giá trị 0xff khi +1 lên sẽ là `0x100`. Vậy nếu mình ghi chuỗi `0xffffffffffffff` (7 byte, chừa 1 byte cuối cho null byte để tránh việc nếu ghi 8 byte thì null byte sẽ bị ghi lên địa chỉ binary). Chuỗi `0xffffffffffffff` khi +1 lên sẽ là `0x100000000000000`. Mình chỉ cần ghi `0xff` và +1 lần lượt cho từng byte để lên thành chuỗi `0x01010101010101`(7 byte) và đến lần cuối cùng, nó sẽ cộng thêm +1 vào là thành `0x0101010101010101`(8 byte)
### VÍ DỤ HÌNH DUNG:
- Lần 1: Ghi 7 byte 0xff và gọi feedback() + 1
```
0xffffffffffffff -> +1 của feedback() -> 0x100000000000000
```
- Lần 2: Ghi 6 byte 0xff và gọi feedback() + 1
```
0x100ffffffffffff -> +1 -> 0x101000000000000
```
- Cứ ghi như vậy tiếp tục đến khi thành `0x10101010101010`
- Lần 7: Ghi 0 byte 0xff và gọi feedback +1
```
0x10101010101010 -> thêm 2 byte null vào ở bị trí byte thứ 8 -> +1 -> 0x0101010101010101
```
- Và không còn null byte ở cuối nữa, mình chỉ cần gọi viewDescription là leak được binary

<img width="572" height="445" alt="Screenshot 2026-11-30 182154" src="https://github.com/user-attachments/assets/b19bfe37-0a4b-469f-bc5e-de276a69ae61" />

- Mình sẽ dùng vòng for để thực
- Có địa chỉ binary rồi, chỉ cần tính base addr, overwrite địa chỉ viewBalance() bằng địa chỉ hàm win(), rồi chọn option View Balance là nhảy vô được hàm win()

### Final Script

<img width="586" height="920" alt="Screenshot 2026-11-30 182522" src="https://github.com/user-attachments/assets/ea13cf4a-a0f1-4fd1-ad6b-2f509f9a1f9f" />
