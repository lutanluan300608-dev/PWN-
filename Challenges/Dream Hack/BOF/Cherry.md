# Source
https://dreamhack.io/wargame/challenges/959

# Code

<img width="735" height="520" alt="Screenshot 2026-12-18 010011" src="https://github.com/user-attachments/assets/4a015736-3a60-4a9f-9252-98d153c02f25" />
<img width="547" height="212" alt="Screenshot 2026-12-18 010240" src="https://github.com/user-attachments/assets/6784d203-fecb-47df-a16b-38ea16e654d4" />


- Mình có thể ghi tràn từ buf với 6 byte đầu là ký tự "cherry" và 10 byte sau là để tràn qua cho tới biến v7 (điều khiển số lượng byte ghi vào ở lần read thứ 2)
- Rồi chỉ cần ghi đè saved-rip để nhảy vào hàm flag

# Script

![Uploading Screenshot 2026-12-18 010550.png…]()
