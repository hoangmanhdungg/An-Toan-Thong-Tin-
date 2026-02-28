# Thuật toán Mã hóa Playfair - Lab 01

## Thông tin sinh viên
- **Họ và tên:** Hoàng Mạnh Dũng
- **MSSV:** 20234002
- **Môn học:** An toàn thông tin 

## 1. Giới thiệu
Playfair là một thuật toán mã hóa đối xứng thay thế đa ký tự, sử dụng một ma trận 5x5 chứa các chữ cái trong bảng chữ cái tiếng Anh (thường gộp 'I' và 'J'). Thuật toán này mã hóa dựa trên từng cặp ký tự (digraphs) thay vì từng chữ cái riêng lẻ.

---

## 2. Quy trình thiết lập ma trận (Matrix Generation)

Quy trình tạo ma trận 5x5 từ từ khóa (Keyword) được thực hiện qua các bước sau:

1.  **Chuẩn hóa từ khóa:** 
    - Chuyển từ khóa thành chữ hoa.
    - Thay thế toàn bộ ký tự `J` thành `I`.
    - Loại bỏ các ký tự không phải chữ cái và các chữ cái trùng lặp.
2.  **Tạo chuỗi ký tự ma trận:**
    - Lấy các ký tự duy nhất từ từ khóa đã chuẩn hóa làm phần đầu.
    - Điền các ký tự còn lại của bảng chữ cái (A-Z, bỏ J) vào sau chuỗi đó để đủ 25 ký tự.
3.  **Điền vào ma trận:** 
    - Sắp xếp 25 ký tự này vào một lưới vuông kích thước 5x5.

**Ví dụ với Keyword `MONARCHY`:**
Ma trận sẽ được thiết lập như sau:
|   | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| **0** | M | O | N | A | R |
| **1** | C | H | Y | B | D |
| **2** | E | F | G | I | K |
| **3** | L | P | Q | S | T |
| **4** | U | V | W | X | Z |

---

## 3. Quy trình chuyển đổi mã hóa (Encryption Process)

Quá trình mã hóa được thực hiện qua 2 giai đoạn:

### Giai đoạn 1: Tiền xử lý văn bản (Preprocessing)
- Chuyển văn bản cần mã hóa thành chữ hoa, thay `J` thành `I`.
- Tách văn bản thành các cặp (digraphs):
    - Nếu hai ký tự trong cặp giống nhau (ví dụ: `LL`), chèn một ký tự độn (thường là `X`) vào giữa: `LX`, `L...`.
    - Nếu sau khi tách, số ký tự bị lẻ, thêm một ký tự `X` vào cuối cùng.
- **Ví dụ:** `HELLO` -> `HE` `LX` `LO`.

### Giai đoạn 2: Quy tắc mã hóa cặp ký tự
Với mỗi cặp ký tự $(a, b)$, tìm vị trí hàng ($r$) và cột ($c$) của chúng trong ma trận:

1.  **Trường hợp cùng hàng ($r_a = r_b$):** 
    - Mỗi ký tự được thay thế bằng ký tự bên phải nó (xoay vòng về đầu hàng nếu ở cuối).
    - $a \to Matrix[r_a][(c_a + 1) \pmod 5]$
    - $b \to Matrix[r_b][(c_b + 1) \pmod 5]$
2.  **Trường hợp cùng cột ($c_a = c_b$):** 
    - Mỗi ký tự được thay thế bằng ký tự bên dưới nó (xoay vòng lên đầu cột nếu ở cuối).
    - $a \to Matrix[(r_a + 1) \pmod 5][c_a]$
    - $b \to Matrix[(r_b + 1) \pmod 5][c_b]$
3.  **Trường hợp tạo thành hình chữ nhật ($r_a \neq r_b$ và $c_a \neq c_b$):** 
    - Mỗi ký tự được thay thế bằng ký tự nằm trên cùng hàng với nó nhưng ở cột của ký tự kia.
    - $a \to Matrix[r_a][c_b]$
    - $b \to Matrix[r_b][c_a]$

---

## 4. Hướng dẫn chạy chương trình

### Yêu cầu
- Trình biên dịch C++ (GCC/G++).

### Lệnh thực thi
```bash
g++ Playfair.cpp -o Playfair
./Playfair