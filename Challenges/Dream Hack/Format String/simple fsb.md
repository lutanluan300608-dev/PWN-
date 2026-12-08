# Phân tích code
## Hàm main

<img width="755" height="561" alt="Screenshot 2026-12-06 222649" src="https://github.com/user-attachments/assets/109f18ec-f1b6-4d47-a3f3-9d39e2dd5aff" />
<img width="783" height="270" alt="Screenshot 2026-12-06 225141" src="https://github.com/user-attachments/assets/be1f10de-c24a-45dc-b622-66fe3ea5504f" />

- Hàm main chạy 1 vòng lặp liên tục cho mình chọn: 1 sẽ vào hàm flag(), 2 sẽ vào hàm fsb(), 3 sẽ break và exit.

## Hàm flag
<img width="775" height="360" alt="Screenshot 2026-12-06 222700" src="https://github.com/user-attachments/assets/fec21fd7-bbaf-4c1b-a139-58c4b8404900" />

- Hàm flag() open file flag và đưa lên đầu của flag_buf. 

## Hàm fsb
<img width="467" height="237" alt="Screenshot 2026-12-06 222708" src="https://github.com/user-attachments/assets/9a74e32f-00a8-484f-a409-8894985d0691" />

- Hàm fsb cho phép mình nhập vào 80 byte và có lỗi format string.

## Ý tưởng
- Mình có thể tận dụng được nhiều lần Format String. Do flag nằm ở flag_buf, nên mình sẽ dùng format string để trỏ tới và cho printf in ra chuỗi flag.
- Do PIE bật nên mình sẽ leak địa chỉ binary trước.

# Khai thác
### Leak binary
<img width="1688" height="451" alt="Screenshot 2026-12-06 231353" src="https://github.com/user-attachments/assets/3e2a8841-3d0a-4698-8286-14e3b7d2042a" />

- Mình chạy thử vào hàm fsb() thì thấy có địa chỉ binary trên Stack nên mình sẽ dùng %p để leak 

<img width="563" height="170" alt="Screenshot 2026-12-06 223940" src="https://github.com/user-attachments/assets/cad20266-2068-4273-ac28-172f9ac02466" />

- Có được địa chỉ binary rồi, mình sẽ gọi hàm flag() để đưa flag lên flag_buf, rồi đưa địa chỉ flag_buf lên stack và cho 5s trỏ tới rồi in ra

### Get Flag
<img width="378" height="186" alt="Screenshot 2026-12-06 223935" src="https://github.com/user-attachments/assets/4c55b4b0-1625-40ec-aec3-cb3cd92ed8a9" />
<img width="977" height="218" alt="Screenshot 2026-12-06 232911" src="https://github.com/user-attachments/assets/8e710752-a5ac-473f-bd3c-3b0d32dac71d" />


## Final Script 

<img width="696" height="811" alt="Screenshot 2026-12-06 223945" src="https://github.com/user-attachments/assets/2eb0edec-a896-4e6b-b596-6c24a70c4a8f" />
