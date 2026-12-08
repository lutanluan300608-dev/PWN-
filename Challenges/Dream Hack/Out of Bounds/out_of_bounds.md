- Source: https://dreamhack.io/wargame/challenges/11
# Xem code
<img width="657" height="287" alt="Screenshot 2026-12-08 174407" src="https://github.com/user-attachments/assets/ea849e8c-08a2-4994-be75-37054c34937c" />
<img width="553" height="912" alt="Screenshot 2026-12-08 174436" src="https://github.com/user-attachments/assets/9bec54ea-2916-4ccd-91c5-96d35bced7b5" />
<img width="782" height="208" alt="Screenshot 2026-12-08 182221" src="https://github.com/user-attachments/assets/851e7ff3-6ded-4c6b-b4b6-f6220ce5f5f3" />

- Bài này cho phép mình nhập vào biến name, sau đó nhập index để chọn option thực thi system. Do index nằm ở dạng int và cũng không giới hạn nên mình có thể nhập trỏ ra ngoài mảng command
- Mình có thể nhập vào biến name chuỗi /bin/sh rồi cho nó trỏ tới biến name




# Khai thác 

<img width="1917" height="915" alt="Screenshot 2026-12-08 181958" src="https://github.com/user-attachments/assets/7fc62255-34eb-4d3e-9ffb-513315607b17" />

- Vì khi system thực thi, nó sẽ lấy giá trị thứ index của mảng command, tức nó sẽ tính toán bắt đầu từ đầu mảng command cộng thêm offset để tới vị trí thứ index. Thế nên mình chỉ cần tìm địa chỉ biến name rồi trừ đi đầu command rồi chia 4 (mỗi phần tử có kích thước 32 bit) là ra được index thứ bao nhiêu sẽ trỏ tới name. 

<img width="1906" height="611" alt="Screenshot 2026-12-08 183233" src="https://github.com/user-attachments/assets/38839fed-0e39-4fb4-ae53-21d888e9f4e3" />
<img width="1917" height="602" alt="Screenshot 2026-12-08 183335" src="https://github.com/user-attachments/assets/3d4c8903-2bbf-45aa-9574-a05bdf95c1ac" />


- Mình thử chuỗi /bin/sh thì không được do bài này thuộc dạng x86 (32 bit) nên chuỗi bị cắt ra
- Nhưng mình thử luôn chuỗi sh vẫn không được dù đã trỏ đúng tới chuỗi
- Nên mình cần phải kiểm tra những cái liên quan tới chỗ của hàm system(), như biến command hoặc index
- Index thì không có vấn đề gì nhưng đến command thì:


<img width="1772" height="570" alt="Screenshot 2026-12-08 183922" src="https://github.com/user-attachments/assets/6df91341-a850-426a-a842-fc2ad6d99aa0" />

- Mình thấy được là command đang nhận địa chỉ chứ không nhận trực tiếp các chuỗi. Tức các phần tử của command sẽ trỏ tới địa chứa các chuỗi lệnh. Thế nên việc mình nhập vào chuỗi sh không sẽ dẫn đến lỗi
- -> Lúc này mình cần nhập địa chỉ, và địa chỉ đó phải chứa chuỗi /bin/sh

<img width="1203" height="257" alt="Screenshot 2026-12-08 190219" src="https://github.com/user-attachments/assets/ed685d18-2b83-4001-b04d-81e0be67f357" />

- Do phía dưới biến name có địa chỉ name+4 đang trống khá nhiều, mình có thể tận dụng ghi địa chỉ biến name+4 vào biến name, và nối sau đó là chuỗi /bin/sh sẽ nằm từ name+4 trở đi


<img width="832" height="147" alt="Screenshot 2026-12-08 191243" src="https://github.com/user-attachments/assets/6fae674b-53b6-4023-b4bf-33ceca37fb0e" />

# Final Script
<img width="512" height="322" alt="Screenshot 2026-12-08 191359" src="https://github.com/user-attachments/assets/eb594a8b-f1bb-4dae-8598-a62c2e46046f" />
