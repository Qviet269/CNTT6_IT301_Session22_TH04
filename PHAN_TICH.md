| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mã đã nhập | Lựa chọn `"1"` (`str`) | Từng dòng `<stt>. <mã>`, dòng cuối `Có <n> mã` | Không có lỗi; luôn in đúng thứ tự đã nhập |
| 2. Kiểm tra lô | Chuỗi các mã cách nhau bởi dấu phẩy (`str`) | `Lô <n> mã: không có mã lặp` hoặc `Lô <n> mã: mã thứ <j> lặp lại mã thứ <i> (<mã>)` | Bẫy 1: chuẩn hóa chữ hoa/thường trước khi so. Bẫy 2: báo lần lặp gặp đầu tiên. Bẫy 4: `Lỗi: Lô không có mã nào` hoặc `Lỗi: Mã đơn không hợp lệ: <chuỗi>` |
| 3. Nhập lô | Chuỗi các mã cách nhau bởi dấu phẩy (`str`) | `Đã nhập <a> mã, bỏ <b> mã trùng`; nếu `b > 0` in thêm `Mã bị bỏ: <c1>, <c2>, ...` | Bẫy 1 & 3: chuẩn hóa, bỏ mã trùng trong lô và mã đã có trong hệ thống theo đúng thứ tự gặp. Bẫy 4: báo lỗi và không thêm mã nào của lô |
| 4. Tra một mã | Chuỗi một mã đơn (`str`) | `Mã <mã> ở vị trí <i>` hoặc `Chưa có mã <mã>` | Bẫy 1: chuẩn hóa trước khi tra. Bẫy 4: `Lỗi: Mã đơn không hợp lệ: <chuỗi>`. Bẫy 5: tra trực tiếp bằng `dict`, không duyệt `list` |
| 5. Thoát | Lựa chọn `"5"` (`str`) | `Hệ thống có <n> mã. Tạm biệt!` | Lựa chọn khác `"1"`–`"5"` in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `stock = make_stock()`, tập hợp `known = set(stock)`, từ điển `positions = {code: idx for idx, code in enumerate(stock, 1)}`.
2. Lặp vô hạn:
   - Hiển thị menu và đọc `choice`.
   - `"1"`: duyệt `stock` từ `1` để in `<stt>. <mã>` và tổng số mã.
   - `"2"`: gọi `parse_batch`; nếu lỗi `ValueError` in `Lỗi: <thông báo>`; nếu hợp lệ gọi `first_duplicate` và in kết quả.
   - `"3"`: gọi `parse_batch`; nếu lỗi `ValueError` in `Lỗi: <thông báo>` và không sửa `stock`/`known`/`positions`; nếu hợp lệ gọi `import_batch`, sau đó cập nhật `positions` cho các mã mới thêm ở cuối `stock`.
   - `"4"`: gọi `position_of(positions, raw_code)`; nếu lỗi `ValueError` in `Lỗi: <thông báo>`; nếu hợp lệ in vị trí hoặc thông báo chưa có.
   - `"5"`: in tổng số mã, lời chào và thoát vòng lặp.
   - Khác `"1"`–`"5"`: in thông báo lựa chọn không hợp lệ.

## 3. Các bước, lưu đồ của first_duplicate; chạy tay

**Các bước của `first_duplicate(codes)`:**
- **B1:** Khởi tạo từ điển rỗng `seen = {}`.
- **B2:** Duyệt từng cặp `(index, code)` trong `enumerate(codes, 1)` (`index` tính từ 1).
- **B3:** Kiểm tra `code in seen`:
  - Nếu **Đúng**: trả về `(seen[code], index)` (vị trí lần đầu, vị trí lặp) và kết thúc.
  - Nếu **Sai**: gán `seen[code] = index` rồi sang phần tử kế tiếp.
- **B4:** Duyệt hết `codes` mà không gặp trùng: trả về `None`.

**Lưu đồ:**
```text
Bắt đầu -> seen = {} -> Duyệt (index, code) từ 1
   |-- Hết danh sách? --(Có)--> return None -> Kết thúc
   |-- (Không) --> code in seen?
         |-- (Có)  --> return (seen[code], index) -> Kết thúc
         |-- (Không) --> seen[code] = index --> quay lại bước duyệt