- Source: https://dreamhack.io/wargame/challenges/11

<img width="657" height="287" alt="Screenshot 2026-12-08 174407" src="https://github.com/user-attachments/assets/ea849e8c-08a2-4994-be75-37054c34937c" />
<img width="553" height="912" alt="Screenshot 2026-12-08 174436" src="https://github.com/user-attachments/assets/9bec54ea-2916-4ccd-91c5-96d35bced7b5" />
<img width="782" height="208" alt="Screenshot 2026-12-08 182221" src="https://github.com/user-attachments/assets/851e7ff3-6ded-4c6b-b4b6-f6220ce5f5f3" />

- Bài này cho phép mình nhập vào biến name, sau đó nhập index để chọn option thực thi system. Do index nằm ở dạng int và cũng không giới hạn nên mình có thể nhập trỏ ra ngoài mảng command
- Mình có thể nhập vào biến name chuỗi /bin/sh rồi cho nó trỏ tới biến name


<img width="1917" height="915" alt="Screenshot 2026-12-08 181958" src="https://github.com/user-attachments/assets/7fc62255-34eb-4d3e-9ffb-513315607b17" />

- Vì khi system thực thi, nó sẽ lấy giá trị thứ index của mảng command, tức nó sẽ tính toán bắt đầu từ đầu mảng command cộng thêm offset để tới vị trí thứ index. Thế nên mình chỉ cần tìm địa chỉ biến name rồi trừ đi đầu command rồi chia 4 (mỗi phần tử có kích thước 32 bit) là ra được index thứ bao nhiêu sẽ trỏ tới name. 

