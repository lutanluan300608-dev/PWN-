# Phân tích lỗi
<img width="835" height="652" alt="Screenshot 2026-12-01 171817" src="https://github.com/user-attachments/assets/043e222e-bfd0-43c0-95e6-bba47883769b" />

<img width="817" height="498" alt="Screenshot 2026-12-01 171835" src="https://github.com/user-attachments/assets/12eb88de-a658-48f6-a59c-35a62a7a851b" />

<img width="881" height="470" alt="Screenshot 2026-12-01 171843" src="https://github.com/user-attachments/assets/ef129fee-d7a7-4600-9954-ace4584b2ee6" />
<img width="932" height="285" alt="Screenshot 2026-12-01 171931" src="https://github.com/user-attachments/assets/0818abe2-e129-4fea-b572-70b9b875b108" />

- Bài cho mình nhập vào biến name và in chuỗi đó ra, sau đó cho mình nhập vào passwd, nếu giống với chuỗi backup_passwd trước đó được random generated ra (gồm 16 byte) thì sẽ cho mình nhảy vào hàm write_passwd.
- Trong hàm write_passwd có thêm 1 lần Format String. Trong file binary cũng có hàm win() tạo shell cho mình. Bây giờ mình cần tìm cách lấy được chuỗi backup_passwd đó, leak địa chỉ binary và nhảy về hàm win()


# Khai thác
<img width="1193" height="148" alt="Screenshot 2026-12-01 172901" src="https://github.com/user-attachments/assets/31d2ca06-a6d6-4e5d-b66f-2c5321b24125" />

- Mình vào gdb chạy thử, sau khi tạo account thì mình thấy trên Stack xuất hiện 1 địa chỉ `.bss` đang chứa luôn chuỗi backup_passwd. Mình chỉ cần dùng %p và %s là leak được cả 2.

<img width="410" height="205" alt="Screenshot 2026-12-01 173228" src="https://github.com/user-attachments/assets/bea9efe5-74a1-40a4-b99e-a17629de30f0" />

- Vì lúc in ra thì cả địa chỉ binary lẫn chuỗi backup_passwd bị dính vào nên mình cần tách ra(địa chỉ binary gồm 14 ký tự và backup_passwd gồm 16 ký tự)
- Lấy được backup_passwd rồi mình sẽ vào hàm write_passwd() để khai thác
- Mình sẽ dùng lần Format String thứ 2 để ghi đè saved-rip

<img width="740" height="127" alt="Screenshot 2026-12-01 173703" src="https://github.com/user-attachments/assets/eb554dc6-60b8-44e5-91f5-d5e60d7f6281" />

- Nhưng khúc này chạy mới biết là trong hàm sẽ có lệnh thực thi hàm system(), lúc chạy system() xong thì bị crash -> không thể chạy để saved-rip để ret2win -> Mình buộc phải thực thi hàm system() với 1 lệnh nào đó -> `/bin/sh`
- Vậy làm sao để đưa `/bin/sh` vào?

<img width="1672" height="216" alt="Screenshot 2026-12-01 175318" src="https://github.com/user-attachments/assets/608bf50f-9186-4b3a-82de-f961a3be521f" />


- Mình cần chú ý đến hàm snprintf() này, nó sẽ đưa chuỗi `echo "<backup_passwd>" > admin` vào trong `cmd`, system sẽ lấy cmd và thực hiện lệnh echo đưa backup_passwd vào file admin.
- Mà backup_passwd được đưa vào giữa, nếu mình có thể nối cái gì đó(hoặc ghi đè backup_passwd) để biến đổi lệnh echo ban đầu, đưa chuỗi `/bin/sh` vào và system() sẽ thực hiện lần lượt các lệnh.

<img width="1697" height="765" alt="Screenshot 2026-12-01 180605" src="https://github.com/user-attachments/assets/8f214827-4323-4ad3-978a-1347b3de7f35" />

- Ý tưởng là mình sẽ ghi đè chuỗi câu lệnh ban đầu thành 3 câu lệnh khác nhau, trong đó chứa chuỗi `/bin/sh`.
- -> Mình sẽ thực hiện bằng cách ghi đè chuỗi backup_passwd từ 1 dãy ký tự ngẫu nhiên thành: `";sh;"xx` (xx là 2 byte rác)
- Mình đã leak được binary rồi thì chỉ cần dùng Format String ghi lần lượt 2 byte của chuỗi trên vào backup_passwd là được.


<img width="501" height="480" alt="Screenshot 2026-12-01 181227" src="https://github.com/user-attachments/assets/bee67694-8c94-40d4-b370-67060d197b15" />

- Do các lần ghi mình đều ghi số lượng là 2 byte thế nên có nhưng byte chuyển ra dạng int sẽ nhỏ hơn byte phía trước, lúc dùng trừ đi để ghi %hn
có thể ra thành số âm và dẫn đến lỗi. Nên mình đưa vào 1 package và sắp xếp lại theo độ lớn, và cho nó trỏ tới đúng vị trí của địa chỉ backup_passwd
### Final Script
<img width="500" height="927" alt="Screenshot 2026-12-01 165130" src="https://github.com/user-attachments/assets/0c7d1a3a-ccbd-494d-9ee2-8b59479bca78" />
