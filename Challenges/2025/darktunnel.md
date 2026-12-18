# Phân tích code 
## Hàm main
<img width="746" height="811" alt="Screenshot 2026-12-18 152848" src="https://github.com/user-attachments/assets/3ba6cda4-0061-4504-ac7a-12d1ff9b3b16" />


- Gọi menu và cho phép mình chọn 3 option. 1 sẽ gọi hàm input_id(), 2 sẽ gọi hàm print_id() và hàm send_buff(), 0 sẽ exit.

## Hàm input_id
<img width="833" height="426" alt="Screenshot 2026-12-18 153154" src="https://github.com/user-attachments/assets/13d5be2b-f57f-4b0f-b633-89495c6df1c9" />

- Cho phép mình nhập 4 lần id, ở đây có hàm scanf() với format nhập vào là %lu, vậy nếu mình nhập vào 1 ký tự mà không phải là số thì chương trình vẫn sẽ nhận nhưng không ghi vào mảng id.

## Hàm send_buff

<img width="1007" height="563" alt="Screenshot 2026-12-18 153806" src="https://github.com/user-attachments/assets/0fc6e6df-285e-4335-b00d-9e15afe8cc05" />

- Ở đây mình thấy có lỗi Buffer Overflow khi scanf cho phép nhập vào biến buff nhưng không giới hạn số byte

## Hàm admin
<img width="373" height="190" alt="Screenshot 2026-12-18 153937" src="https://github.com/user-attachments/assets/326c587d-6173-4035-afbb-90182008dbf6" />
<img width="727" height="131" alt="Screenshot 2026-12-18 153932" src="https://github.com/user-attachments/assets/0cecac50-daaa-49da-9933-93e93ec37ed0" />

- Trong file binary có cả hàm admin để mình tạo shell


# Lớp bảo vệ
<img width="846" height="311" alt="Screenshot 2026-12-18 154052" src="https://github.com/user-attachments/assets/79d568a5-ea91-4c42-b267-0cc3cbe1dd29" />

- PIE tắt và có Buffer Overflow -> mình chỉ cần ghi đè saved-rip của hàm send_buff() thành hàm admin() là tạo được shell
- Nhưng có Canary nên mình phải leak Canary trước.

# Khai thác
<img width="1372" height="597" alt="Screenshot 2026-12-18 155041" src="https://github.com/user-attachments/assets/31a7a13d-fb18-47c8-9885-7d3d053bf97e" />

- Mình nhập thử id thì thấy id được ghi ở trên Stack, nhập đến id thứ 3 thì ngay phía dưới lại là giá trị canary, mà chương trình lại bắt nhập id 4 lần, nếu ghi id thứ 4 mình sẽ ghi đè luôn canary.
- Nhưng như ở trên phân tích, hàm scanf() nhập id lấy format là %lu, nếu mình nhập kí tự không phải con số thì vẫn chạy tiếp được và canary sẽ không bị ghi.
- Lúc đó canary sẽ đóng vai trò là id thứ 4 và khi gọi hàm print_id() nó sẽ in luôn ra canary cho mình.

<img width="1216" height="547" alt="Screenshot 2026-12-18 155610" src="https://github.com/user-attachments/assets/b59550e8-0206-42e2-9f58-3ea1ad57cdc3" />

- Giờ chỉ cần viết script nhận chuỗi byte đó là leak được canary

<img width="450" height="227" alt="Screenshot 2026-12-18 155701" src="https://github.com/user-attachments/assets/c750ab7a-a199-4d04-a57c-d9bd9375ad13" />

- Sau đó là ghi cho đủ buffer, rồi canary, saved-rbp và cuối cùng là ghi đè saved-rip

<img width="846" height="52" alt="Screenshot 2026-12-18 155754" src="https://github.com/user-attachments/assets/48fafcdd-540e-4665-8a15-c8fd080eeb55" />


# Script

<img width="852" height="568" alt="Screenshot 2026-12-18 155852" src="https://github.com/user-attachments/assets/4c0232f2-6783-4da5-995f-9dc155ca6302" />

