# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem lộ trình) | Không cần nhập thêm | `1. <điểm 1> -> 2. <điểm 2> -> ...` | Lộ trình rỗng `[]`: `Lộ trình trống.` |
| 2 (Chèn điểm dừng) | - Vị trí: `str` -> `int` (`1..n+1`)<br>- Tên điểm dừng: `str` (1..40 ký tự sau `strip`) | Chèn tại chỗ và in `Đã chèn vào vị trí <i> (dịch <k> điểm).` (chèn cuối dịch `0` điểm, chèn đầu dịch `n` điểm) | - Vị trí không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`<br>- Vị trí ngoài `1..n+1`: `Lỗi: Vị trí phải từ 1 đến <n+1>`<br>- Tên trống hoặc > 40 ký tự: `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| 3 (Xóa điểm dừng) | Vị trí: `str` -> `int` (`1..n`) | Xóa tại chỗ và in `Đã xóa <tên> (dịch <k> điểm).` (xóa cuối dịch `0` điểm) | - Vị trí không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`<br>- Lộ trình rỗng hoặc ngoài `1..n`: `Lỗi: Vị trí phải từ 1 đến <n>` |
| 4 (Sắp lại lộ trình) | - Thao tác: `str` (`"1"` đảo ngược, `"2"` xoay)<br>- Nếu chọn `2`: `k` dạng `str` -> `int` (`1..n`) | - `1`: `Đã đảo ngược (<swaps> lần đổi chỗ).`<br>- `2`: `Đã xoay (<swaps> lần đổi chỗ).` (`k=1` giữ nguyên `0` đổi chỗ; `k=n` đưa điểm cuối lên đầu) | - `k` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`<br>- `k` ngoài `1..n`: `Lỗi: Vị trí phải từ 1 đến <n>`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 5 & Menu chính | Lựa chọn: `str` (`"1"`..`"5"`) | Chọn `5`: `Chúc tài xế giao hàng thuận lợi!` và thoát | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
1. Khởi tạo route = make_route() (bản sao 5 điểm mẫu).
2. Lặp vô hạn:
   a. Gọi show_menu() in menu chính (1..5).
   b. Đọc lựa chọn choice.
   c. choice == "1": in lộ trình dạng đánh số nối bởi " -> " (rỗng thì báo trống).
   d. choice == "2": đọc pos qua read_pos và tên điểm; gọi insert_stop(route, pos, name) trong try/except ValueError.
   e. choice == "3": đọc pos qua read_pos; gọi remove_stop(route, pos) trong try/except ValueError.
   f. choice == "4": đọc thao tác phụ ("1": gọi reverse_route, "2": đọc k qua read_pos và gọi rotate_route, khác: báo lỗi).
   g. choice == "5": in "Chúc tài xế giao hàng thuận lợi!" và thoát.
   h. Khác: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Số điểm phải dịch

Với lộ trình có `n` điểm dừng:

| Thao tác | Vị trí 1 | Giữa (`pos = i`) | Cuối (`n + 1` với chèn, `n` với xóa) | Big-O |
|---|---|---|---|---|
| Chèn | `n` | `n - i + 1` | `0` | Xấu nhất: $O(n)$<br>Tốt nhất (cuối): $O(1)$ |
| Xóa | `n - 1` | `n - i` | `0` | Xấu nhất: $O(n)$<br>Tốt nhất (cuối): $O(1)$ |

- **Vòng dịch đúng chiều:** Khi **chèn** phải dịch **từ cuối về** (`j` từ `n` xuống `target + 1`) để đẩy phần tử vào ô trống bên phải mà không ghi đè mất dữ liệu; khi **xóa** phải dịch **từ vị trí xóa sang trái** (`j` từ `target` lên `n - 2`) rồi `pop()` bỏ ô cuối.

## 4. Xoay bằng ba lần đảo

Chạy tay `rotate_route(route, 3)` trên 5 điểm mẫu:
`["Kho Quận 1", "Chợ Bến Thành", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"]` (`shift = k - 1 = 2`, đoạn đầu `0..1`, đoạn sau `2..4`):

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu (`0..1`, `1` lần đổi) | `["Chợ Bến Thành", "Kho Quận 1", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"]` |
| Đảo đoạn sau (`2..4`, `1` lần đổi) | `["Chợ Bến Thành", "Kho Quận 1", "Thảo Điền", "Landmark 81", "Nhà thờ Đức Bà"]` |
| Đảo cả list (`0..4`, `2` lần đổi) | `["Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền", "Kho Quận 1", "Chợ Bến Thành"]` |

- **Vì sao ba lần đảo cho đúng kết quả:** Chia lộ trình thành $A \cdot B$ với $A$ là $k - 1$ điểm đầu và $B$ là $n - k + 1$ điểm sau. Đảo $A$ được $A^R$, đảo $B$ được $B^R$ (lúc này danh sách là $A^R \cdot B^R$). Khi đảo toàn bộ một lần nữa ta có $(A^R \cdot B^R)^R = (B^R)^R \cdot (A^R)^R = B \cdot A$ — đúng thứ tự xoay mong muốn.
- **Số lần đổi chỗ theo `n`:** $\lfloor \frac{k - 1}{2} \rfloor + \lfloor \frac{n - k + 1}{2} \rfloor + \lfloor \frac{n}{2} \rfloor \le n$ lần đổi chỗ (với $n = 200.000, k = 100.001$ đúng bằng `200.000` lần đổi, thời gian **$O(n)$**).
- **Bộ nhớ phụ so với cách cắt lát:** Cách ba lần đảo chỉ dùng vài biến chỉ số nguyên nên bộ nhớ phụ là **$O(1)$**; trong khi cách cắt lát `route[k-1:] + route[:k-1]` tạo ra các list bản sao mới tốn **$O(n)$** bộ nhớ phụ.
