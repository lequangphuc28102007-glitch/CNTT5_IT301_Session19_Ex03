# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không có | Danh sách sản phẩm đánh số từ 1 và `Có <n> sản phẩm` | Danh mục rỗng: in `Có 0 sản phẩm` |
| 2. Lọc theo giá | Lựa chọn menu phụ (`1`–`4`), mức giá (`str` số nguyên `0`–`200000000`, cho phép dấu `.`) | Danh sách thỏa điều kiện (tính cả 2 đầu với lọc khoảng) và `Có <n> sản phẩm` | Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; Khoảng ngược: `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`; Chọn sai: `Lỗi: Lựa chọn lọc phải từ 1 đến 4`; Khoảng rỗng: `Có 0 sản phẩm` |
| 3. Gợi ý theo ngân sách | Ngân sách (`str`) | Dòng `Vừa túi tiền nhất: ...` và `Rẻ nhất vượt ngân sách: ...` | Ngân sách nhỏ/lớn hơn mọi giá hoặc danh mục rỗng: một hoặc cả hai dòng là `không có`; Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| 4. Thêm sản phẩm | Giá (`str`), mã (`NK` + 4 số), tên (1–40 ký tự) | `Đã thêm <mã> ở vị trí <i>` (đánh số từ 1) | Mã sai: `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`; Trùng mã: `Lỗi: Mã sản phẩm đã có: <mã>`; Tên sai: `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự` |
| 5. Thoát | Chọn `5` | `Danh mục có <n> sản phẩm. Tạm biệt!` | Chọn ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ
1. Khởi tạo `catalog = make_catalog()` và tập hợp mã `codes = {row[1] for row in catalog}`.
2. Lặp vô hạn: in menu chính, nhận lựa chọn `1`–`5`.
3. Xử lý từng chức năng trong khối `try ... except ValueError`: nếu có lỗi thì in `Lỗi: <thông báo>` và quay lại menu chính.
4. Riêng chức năng `2` gọi `filter_menu(catalog)` để chọn `1` (trong khoảng), `2` (dưới mức giá), `3` (từ mức giá trở lên), `4` (quay lại).
5. Chức năng `5` in tổng số sản phẩm hiện có và thoát vòng lặp.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu
Trong Python, khi so sánh hai tuple, Python so sánh phần tử đầu tiên (giá) trước. Nếu cùng giá, tuple ngắn hơn `(giá,)` **luôn nhỏ hơn** tuple dài hơn `(giá, mã, tên)`. Do đó, `bisect_left(catalog, (p,))` luôn trả về chỉ số của **sản phẩm đầu tiên có giá >= p**.

Bảng vị trí trên `make_catalog()` (8 phần tử, chỉ số 0 đến 7):
| Mốc giá | Tuple tìm | `bisect_left` trả về | Ý nghĩa |
|---|---|---|---|
| `3.990.000` | `(3990000,)` | `1` | Đứng ngay trước `NK1002` (phần tử đầu tiên giá 3.990.000) |
| `4.000.000` | `(4000000,)` | `3` | Đứng sau `NK1005` (3.990.000), trước `NK1001` (6.490.000) |
| `8.990.000` | `(8990000,)` | `4` | Đứng ngay trước `NK1004` (phần tử đầu tiên giá 8.990.000) |
| `9.000.000` | `(9000000,)` | `6` | Đứng sau `NK1008` (8.990.000), trước `NK1003` (12.990.000) |

## 4. Mốc "giá đến + 1"
- `bisect_right(catalog, (high,))` bị **sai** vì `(high,) < (high, code, name)`, nên `bisect_right` vẫn dừng ở **trước** các sản phẩm có giá đúng bằng `high` (không lấy được sản phẩm ở đầu trên).
- Dùng `bisect_left(catalog, (high + 1,))` giúp nhảy qua **tất cả** sản phẩm có giá `<= high` và dừng ngay trước sản phẩm đầu tiên có giá `>= high + 1` (tức `> high`), đảm bảo lấy trọn vẹn cả hai đầu `[low, high]`.

## 5. Big-O
- Tìm vị trí bằng `bisect_left`: $O(\log n)$.
- Gợi ý `suggest`: $O(\log n)$.
- Lọc khoảng / dưới / từ (`in_range`, `below`, `at_least`): $O(\log n + k)$ với $k$ là số phần tử kết quả (do thao tác cắt lát list).
- Thêm sản phẩm `add_product`: tìm vị trí $O(\log n)$, chèn vào list bằng `insert()` là $O(n)$, cập nhật set `codes` là $O(1)$ trung bình $\Rightarrow$ tổng $O(n)$.