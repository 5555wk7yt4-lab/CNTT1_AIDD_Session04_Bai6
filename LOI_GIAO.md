# Lời giao cho từng bước

Họ tên: Cao Tất Thành
Lớp: K24_CNTT1

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Cập nhật lệnh `add` trong `todo.js` để hỗ trợ thêm tùy chọn `--han <YYYY-MM-DD>` ở cuối lệnh và lưu trường `due` vào `todos.json`.

Bối cảnh: App Todo chạy bằng Node 22, tệp chính là `todo.js`, dữ liệu lưu trong `todos.json` cùng thư mục. Hiện tại `add`, `list`, `done` đang chạy theo `HOP_DONG.md`. Chưa có lệnh nào xử lý hạn (`--han` hay `due`).

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Nếu không có `--han`, `add` phải hoạt động y như cũ và không thêm trường `due` vào object việc. Ngày phải đúng định dạng `YYYY-MM-DD` và có thật trên lịch. Khi lỗi phải in đúng 1 dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Thêm việc có hạn nhiều từ: `node todo.js add Gửi lịch demo --han 2026-12-21` in `Đã thêm #1: Gửi lịch demo (hạn 2026-12-21)` và lưu `due: "2026-12-21"` trong `todos.json`.
- Thêm việc không có hạn: `node todo.js add A` in `Đã thêm #2: A` và object trong `todos.json` không có trường `due`.
- Lỗi ngày sai định dạng hoặc không có thật: `node todo.js add A --han 20-12-2026` và `node todo.js add A --han 2026-02-30` mỗi lệnh in 1 dòng lý do, thoát mã 1, giữ nguyên `todos.json`.
- Thiếu giá trị sau `--han` hoặc tên việc rỗng: `node todo.js add A --han` và `node todo.js add --han 2026-12-20` in 1 dòng lý do, thoát mã 1, giữ nguyên `todos.json`.
```

## Bước 2

```text
Mục tiêu: Cập nhật lệnh `list` trong `todo.js` để hiển thị thêm `(hạn <ngày>)` cho các việc có trường `due`, đồng thời giữ nguyên cách hiển thị với việc không có hạn và dữ liệu cũ.

Bối cảnh: App Todo trong `todo.js` đã hoàn thành Bước 1 (`add ... --han <YYYY-MM-DD>` lưu trường `due` vào `todos.json` và kiểm tra ngày hợp lệ). Hiện tại `list` vẫn chỉ in `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`, chưa hiển thị `due`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không làm thay đổi lệnh `add` và `done` (kể cả `done` trên việc có hạn phải giữ nguyên trường `due`). Dữ liệu cũ (trong `mau_du_lieu/todos_cu.json`, không có `due`) phải in y hệt trước đây, không được hiện `(hạn undefined)`.

Tiêu chí hoàn thành:
- Việc có hạn chưa xong và đã xong: `node todo.js add A --han 2026-12-20`, `node todo.js done 1`, `node todo.js list` in `#1 [x] A (hạn 2026-12-20)`.
- Hỗn hợp có hạn và không hạn: `node todo.js add B`, `node todo.js list` in `#1 [x] A (hạn 2026-12-20)` và `#2 [ ] B`.
- Dữ liệu cũ: chép `mau_du_lieu/todos_cu.json` sang `todos.json`, chạy `node todo.js list` in đúng 3 dòng như hợp đồng cũ, thoát mã 0.
```

## Bước 3

```text
Mục tiêu: Thêm lệnh `due [<ngày>]` vào `todo.js` để liệt kê các việc chưa xong có hạn đến hoặc trước `<ngày>` (mặc định hôm nay), xếp theo hạn tăng dần và đánh dấu quá hạn.

Bối cảnh: App Todo trong `todo.js` đã hoàn thành Bước 1 (`add ... --han <YYYY-MM-DD>` và hàm `isValidDate`) và Bước 2 (`list` hiển thị `(hạn <ngày>)` và giữ nguyên dữ liệu cũ). Hiện chưa có lệnh `due`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. `due` chỉ đọc, tuyệt đối không ghi `todos.json`. Không làm thay đổi `add`, `list`, `done`. Khi không đưa `<ngày>`, phải lấy ngày hôm nay theo giờ địa phương của máy (`YYYY-MM-DD`). Việc có hạn bằng `<ngày>` không bị gắn `, quá hạn`; chỉ việc có hạn `<` `<ngày>` mới gắn `, quá hạn`.

Tiêu chí hoàn thành:
- Lọc, sắp xếp và quá hạn: với các việc #1 hạn `2026-12-18`, #2 hạn `2026-12-20`, #3 không hạn, #4 hạn `2026-12-18`, `node todo.js due 2026-12-20` in lần lượt `#1 ... (hạn 2026-12-18, quá hạn)`, `#4 ... (hạn 2026-12-18, quá hạn)`, `#2 ... (hạn 2026-12-20)`.
- Không có việc đến hạn: `node todo.js due 2020-01-01` in `Không có việc đến hạn.` và thoát mã 0.
- Mặc định hôm nay và chỉ đọc: `node todo.js due` dùng ngày hôm nay của máy và không làm đổi `todos.json`.
- Ngày sai: `node todo.js due 2026-13-40` và `node todo.js due abc` mỗi lệnh in 1 dòng lý do ra stderr, thoát mã 1.
```
