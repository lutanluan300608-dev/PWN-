# Phân tích code

<img width="572" height="700" alt="Screenshot 2026-12-11 191646" src="https://github.com/user-attachments/assets/94067db4-3c55-4fe0-b0c8-80bf2c66a8bc" />

- Bài này sẽ bắt mình nhập name để tạo user với id là 0. Và sau đó cho phép mình chọn 4 option
1. Tạo user mới bằng cách nhập id (index, ở đây xuất hiện lỗi OOB) và nhập name
2. Xem user: chọn id bằng cách nhập index và in ra dữ liệu là name đã nhập tại index được chỉ định
3. Make noise: in ra tên tất cả user cùng với ký tự ngẫu nhiên phía dưới
4. Exit: thực thi exit()

- Name được nhập vào sẽ được nằm trong mảng users. Mình sẽ vào gdb để xem phía trên và dưới mảng users có gì để khai thác

<img width="372" height="110" alt="Screenshot 2026-12-11 220735" src="https://github.com/user-attachments/assets/7f232c93-8418-47c3-ac62-016f8466c06e" />

- Quan sát thì mấy thấy có cả hàm win ở đây, mình có thể dùng cách Ret2win để lấy shell

# 1. Khai thác bằng việc ghi đè printf 
## Lớp bảo vệ
<img width="810" height="248" alt="Screenshot 2026-12-11 220552" src="https://github.com/user-attachments/assets/1216ce87-f1b6-4e6c-955e-bbbb7ff1fdc5" />

- PIE tắt và RELRO là Patrial RELRO, mình có thể ghi đè GOT 

## GDB
<img width="1077" height="810" alt="Screenshot 2026-12-11 221951" src="https://github.com/user-attachments/assets/3b5733a1-64fe-4039-aeba-ebe2f3d4f072" />

- Nhập thử user id 0 và xem thì mình thấy là phía trên mảng users là bảng GOT của các hàm, mình có thể tận dụng OOB ghi id là số âm và nhập name để ghi đè các hàm thành hàm win()

<img width="1076" height="741" alt="Screenshot 2026-12-11 223401" src="https://github.com/user-attachments/assets/a1ad5b79-ba11-4cc3-8f7c-8cd47aa86cc0" />

- Mình nhập id = -1 và xem offset là bao nhiêu, mình tính được là 80 byte thì vẫn chưa đủ trỏ tới bảng GOT, nếu ghi id là -2 sẽ trỏ được tới bảng GOT nhưng mình sẽ ghi lên hàm system, điều này có thể dẫn tới lỗi khi nhảy vào hàm win và thực thi system. Thế nên mình cần ghi lại đúng địa chỉ plt của hàm system, rồi chọn 1 trong các hàm ở dưới để ghi đè hàm win()
- _**NOTE**_: Mình có thể biết offset nhanh luôn bằng cách xem lúc nhập name thì nó chỉ read 80 byte. Chứ không cần đếm từng dòng.

- Lựa chọn hàm exit() để ghi đè sẽ an toàn nhất vì có thể chọn 1 option riêng ở menu cho exit(), nhưng với điều kiện mình phải ghi đúng lại những địa chỉ GOT khác của các hàm bên trên exit để gây lỗi (do mình không trỏ thẳng tới exit được mà chỉ có thể ghi từ system xuống). Nhưng do 1 số hàm là địa chỉ của libc nên mình phải leak libc.
- Nhưng để ý kỹ thì ngay sau khi nhập id và name xong thì chương trình sẽ quay lại main và chạy printf in ra chuỗi "Input your choice:", tức sau khi ghi đè xong sẽ thực hiện printf, mà printf lại nằm ngay dưới system -> mình có thể ghi ngay địa chỉ hàm win vào GOT của printf rồi ngay sau khi ghi đè, sẽ thực thi hàm win().

## Viết Script

<img width="718" height="543" alt="Screenshot 2026-12-13 003507" src="https://github.com/user-attachments/assets/80e81883-950d-4045-ad74-6943707a3e7b" />


# 2. Khai thác bằng cách leak libc

<img width="946" height="845" alt="Screenshot 2026-12-13 003955" src="https://github.com/user-attachments/assets/0772ded4-5743-4618-8254-6dc5ed515dec" />

- Vì index -2 là system, mà nó đang không chứa địa chỉ libc nên mình sẽ chọn index -3 để trỏ tới puts đang chứa libc

<img width="485" height="168" alt="Screenshot 2026-12-13 005521" src="https://github.com/user-attachments/assets/ba76a90a-50af-405f-953e-ea5eb9fd17c1" />
<img width="521" height="55" alt="Screenshot 2026-12-13 005454" src="https://github.com/user-attachments/assets/2d43b542-fbe9-4fad-a6d4-c757cfc539a8" />

- Leak được libc rồi tính offset và sau đó là ghi đè hàm printf thành win

## Script

<img width="867" height="698" alt="Screenshot 2026-12-13 010306" src="https://github.com/user-attachments/assets/d6a1f658-2ddd-4d27-ae18-7921b9192fc8" />

