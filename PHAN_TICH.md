# Phân tích và thiết kế: kiểm tra voucher Lazada

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lô voucher | `choice`: `str` (`"1"` hoặc `"2"`); nếu `"2"` nhập `k`: `str` (số nguyên dương) | `1`: in từng dòng `<stt>. <mã> \| <giá_trị>k` và `Tổng: <n> voucher, giá trị <tổng>k`. `2`: in `k` voucher gần nhất (mới nhất trước) | Bẫy 2 (lô rỗng): `Lô voucher đang trống.`. Bẫy 5 (`k` sai): `Lỗi: Số voucher phải là số nguyên dương`; menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2. Phát thêm voucher | `code_text`: `str` (8 ký tự chữ/số, bắt đầu bằng `LZ`); `value_text`: `str` (`10`, `20`, `50`, `100`) | Ghi vào cuối lô (cho phép trùng) và in `Đã phát <mã> trị giá <giá_trị>k. Lô có <n> voucher.` | Bẫy 3 (mã sai): `Lỗi: Mã voucher phải có 8 ký tự chữ hoặc số, bắt đầu bằng LZ`; (giá trị sai): `Lỗi: Giá trị phải là 10, 20, 50 hoặc 100 (nghìn đồng)` |
| 3. Kiểm tra mã trùng | `choice`: `str` (`"1"` cho giải pháp 1, `"2"` cho giải pháp 2) | `Mã trùng: <mã> (<k> lần), ...` xếp tăng dần theo mã | Bẫy 1 (một mã trùng nhiều lần): chỉ in 1 lần kèm đúng số lần. Bẫy 2 (lô rỗng/1 voucher/không trùng): `Không có mã trùng.`. Bẫy 4: không đổi thứ tự lô gốc. Bẫy 5 (menu phụ sai): `Lựa chọn không hợp lệ.` |
| 4. Đo so sánh hai giải pháp | Không có | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms)` cho `n = 1.000, 2.000, 4.000` kèm hệ số tăng | — |
| 5. Thoát & menu chính | `choice`: `str` (`"1"`..`"5"`) | `5`: `Đã khóa lô voucher. Tạm biệt!` và thoát | Bẫy 5 (menu chính nhập ngoài `1..5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
HÀM main():
    vouchers ← make_vouchers()
    LẶP VÔ HẠN:
        show_menu()
        choice ← input("Chọn chức năng (1-5): ").strip()
        NẾU choice == "1":      gọi view_menu(vouchers)
        NGƯỢC LẠI NẾU "2":      gọi issue_menu(vouchers)
        NGƯỢC LẠI NẾU "3":      gọi duplicate_menu(vouchers)
        NGƯỢC LẠI NẾU "4":      gọi benchmark_menu()
        NGƯỢC LẠI NẾU "5":
            in "Đã khóa lô voucher. Tạm biệt!"
            DỪNG VÒNG LẶP
        NGƯỢC LẠI:
            in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Hai giải pháp tìm mã trùng

### Giải pháp 1

- **Ý tưởng (`find_duplicates_v1`)**: Duyệt từng voucher trong lô; nếu mã chưa từng kiểm tra (`checked_codes`), quét lại toàn bộ lô để đếm số lần xuất hiện của mã đó. Nếu đếm được `>= 2` thì thêm `(mã, số_lần)` vào kết quả, cuối cùng sắp xếp kết quả tăng dần theo mã.
- **Minh họa trên lô mẫu** `["LZ8K2Q1A", "LZ3M9P0B", "LZ8K2Q1A", "LZ7T4R2C", "LZ3M9P0B", "LZ1X5W6D", "LZ8K2Q1A"]`:
  - Lượt `LZ8K2Q1A`: quét cả 7 phần tử → đếm được `3` → thêm `("LZ8K2Q1A", 3)`.
  - Lượt `LZ3M9P0B`: quét cả 7 phần tử → đếm được `2` → thêm `("LZ3M9P0B", 2)`.
  - Lượt `LZ8K2Q1A`: đã có trong `checked_codes` → bỏ qua.
  - Lượt `LZ7T4R2C`: đếm được `1` → không thêm.
  - Lượt `LZ1X5W6D`: đếm được `1` → không thêm.
  - Sắp xếp tăng dần → `[("LZ3M9P0B", 2), ("LZ8K2Q1A", 3)]`.
- **Mã giả**:

```text
HÀM find_duplicates_v1(vouchers):
    result ← [], checked_codes ← []
    VỚI MỖI voucher TRONG vouchers:
        code ← voucher[0]
        NẾU code ĐÃ CÓ TRONG checked_codes: TIẾP TỤC
        THÊM code VÀO checked_codes
        count ← số lần code xuất hiện trong vouchers (duyệt cả lô)
        NẾU count >= 2: THÊM (code, count) VÀO result
    SẮP XẾP result TĂNG DẦN THEO code
    TRẢ VỀ result
```

### Giải pháp 2

- **Ý tưởng (`find_duplicates_v2`)**: Trích danh sách mã sang một bản sao mới và sắp xếp tăng dần (`sorted`). Khi đã sắp xếp, các mã giống nhau nằm **liền kề nhau**, nên chỉ cần duyệt một lượt tuyến tính để đếm độ dài từng đoạn liên tiếp; đoạn nào có `count >= 2` thì thêm `(mã, count)` vào kết quả (tự động đúng thứ tự tăng dần theo mã, không cần dùng `dict`/`set`).
- **Minh họa trên lô mẫu**:
  - Sau khi sắp xếp bản sao mã:
    `["LZ1X5W6D", "LZ3M9P0B", "LZ3M9P0B", "LZ7T4R2C", "LZ8K2Q1A", "LZ8K2Q1A", "LZ8K2Q1A"]`
  - Gom nhóm liên tiếp:
    - `"LZ1X5W6D"` (1 lần) → bỏ qua
    - `"LZ3M9P0B"` (2 lần) → thêm `("LZ3M9P0B", 2)`
    - `"LZ7T4R2C"` (1 lần) → bỏ qua
    - `"LZ8K2Q1A"` (3 lần) → thêm `("LZ8K2Q1A", 3)`
  - Kết quả: `[("LZ3M9P0B", 2), ("LZ8K2Q1A", 3)]`.
- **Mã giả**:

```text
HÀM find_duplicates_v2(vouchers):
    NẾU vouchers RỖNG: TRẢ VỀ []
    codes ← sorted(v[0] với mọi v trong vouchers)
    result ← [], current ← codes[0], count ← 1
    CHO i TỪ 1 ĐẾN len(codes) - 1:
        NẾU codes[i] == current:
            count ← count + 1
        NGƯỢC LẠI:
            NẾU count >= 2: THÊM (current, count) VÀO result
            current ← codes[i], count ← 1
    NẾU count >= 2: THÊM (current, count) VÀO result
    TRẢ VỀ result
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | `O(n²)` (`29.7 ms` ở 1.000 mã; `478.5 ms` ở 4.000 mã) | `O(n log n)` (`0.1 ms` ở 1.000 mã; `0.3 ms` ở 4.000 mã) |
| Bộ nhớ phụ | `O(n)` (lưu `checked_codes` và `result`) | `O(n)` (lưu bản sao `codes` đã sắp xếp) |
| Độ dễ đọc | Rất trực quan, dễ hiểu ngay | Dễ đọc, logic gom nhóm rõ ràng |
| Dễ bảo trì | Dễ sửa nhưng có hai vòng lặp lồng nhau | Dễ bảo trì, tách biệt bước sắp xếp và bước đếm |
| Phù hợp lô 200.000 mã | Không phù hợp (tăng bậc hai ~x4 khi `n` gấp đôi, sẽ mất hàng chục phút) | Rất phù hợp (xử lý 200.000 mã dưới 2 giây) |

Phiên bản Python, máy đo: Python 3.13.13 (Windows)

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 29.7 | 0.1 |
| 2.000 | 117.8 (x4.0) | 0.2 (x2.0) |
| 4.000 | 478.5 (x4.1) | 0.3 (x1.6) |

Lựa chọn và lý do: Chọn **Giải pháp 2 (`find_duplicates_v2`)** cho lô 200.000 mã vì độ phức tạp `O(n log n)` giúp thời gian tăng gần tuyến tính khi `n` gấp đôi (thay vì tăng gấp 4 như `O(n²)` của Giải pháp 1), kịp hoàn thành kiểm tra trước giờ mở bán 11.11 mà vẫn giữ nguyên lô gốc và không cần dùng `dict` hay `set`.
