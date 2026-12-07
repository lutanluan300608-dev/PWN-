# Mảng trong bộ nhớ

<img width="1745" height="801" alt="Screenshot 2026-12-07 155550" src="https://github.com/user-attachments/assets/b886b244-0f52-4e7a-b857-aa8d00ac17e4" />

- Mảng thực chất là các biến được xếp nằm trên 1 dãy địa chỉ liên tiếp, có thể truy cập các biến (hay còn gọi là phần tử mảng) thông qua index. Index là giá trị dùng để xác định và truy cập vào từng vị trí của mảng. Chương trình sẽ tính offset qua index rồi cộng vào địa chỉ gốc để truy cập được đến phần tử đã được chỉ định.
- Ví dụ
```
arr[0] = 0xffffffffab00 + 0 * 8 = 0xffffffffab00
arr[1] = 0xffffffffab00 + 1 * 8 = 0xffffffffab08
arr[2] = 0xffffffffab00 + 2 * 8 = 0xffffffffab10
arr[index] = 0xffffffffab00 + index * 8 = ???
```
