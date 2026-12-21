# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: Cao Tất Thành
Lớp: K24_CNTT1

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Bổ sung tính năng hạn của việc cho app Todo: hỗ trợ `add ... --han <YYYY-MM-DD>`, hiển thị hạn trong `list`, và thêm lệnh `due [<ngày>]` theo `HOP_DONG_V2.md`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal, tệp chính là `todo.js`, dữ liệu lưu trong `todos.json` cùng thư mục. Hiện tại app đã có ba lệnh `add`, `list`, `done` theo `HOP_DONG.md` và cần tương thích ngược với dữ liệu cũ (`mau_du_lieu/todos_cu.json`, các việc không có trường `due`).

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi cấu trúc lưu trữ cơ bản của `todos.json` (việc không có hạn không thêm trường `due`). Các lệnh cũ `add` (không `--han`), `list` (việc không hạn), `done` phải chạy y như trước. Khi lỗi phải in đúng một dòng lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.

Tiêu chí hoàn thành:
- Thêm việc có hạn: `node todo.js add Đặt phòng họp --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due: "2026-12-20"` vào `todos.json`.
- Thêm việc không hạn: `node todo.js add Gửi lịch demo` in `Đã thêm #2: Gửi lịch demo` và không có trường `due` trong `todos.json`.
- Ngày sai ở `add`: `node todo.js add A --han 2026-02-30` hoặc thiếu giá trị `node todo.js add A --han` in đúng 1 dòng lý do, thoát mã 1 và không đổi `todos.json`.
- Hiển thị `list` hỗn hợp: `node todo.js list` in `#1 [ ] Đặt phòng họp (hạn 2026-12-20)` cho việc có hạn và `#2 [ ] Gửi lịch demo` cho việc không hạn.
- Dữ liệu cũ: chép `mau_du_lieu/todos_cu.json` sang `todos.json`, chạy `node todo.js list` phải in y nguyên 3 dòng như hợp đồng cũ, không lỗi.
- Lệnh `due <ngày>`: `node todo.js due 2026-12-20` chỉ in các việc chưa xong có `due <= 2026-12-20`, xếp theo hạn tăng dần (cùng hạn xếp số nhỏ trước), việc `due < 2026-12-20` có thêm `, quá hạn` trước dấu `)`.
- Lệnh `due` rỗng hoặc mặc định hôm nay: `node todo.js due 2020-01-01` in `Không có việc đến hạn.` và thoát mã 0; `node todo.js due` dùng ngày hôm nay của máy.
- Lệnh `due` lỗi ngày và chỉ đọc: `node todo.js due 2026-13-40` in đúng 1 dòng lý do, thoát mã 1; chạy `due` không làm thay đổi `todos.json`.
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | Hỗ trợ `add <tên việc> --han <YYYY-MM-DD>` và kiểm tra ngày hợp lệ | `node todo.js add Họp --han 2026-12-20` in `Đã thêm #1: Họp (hạn 2026-12-20)`; `node todo.js add A --han 2026-02-30` thoát mã 1; `node kiem_tra.js 1` đạt 10/10 | Phải lưu được trường `due` vào `todos.json` trước thì các bước hiển thị và truy vấn mới có dữ liệu thật để dùng |
| 2 | Cập nhật `list` để hiện `(hạn <ngày>)` cho việc có `due` và giữ nguyên việc không có `due` | `node todo.js list` in `#1 [ ] Họp (hạn 2026-12-20)`; trên `todos_cu.json` in y như cũ; `node kiem_tra.js 2` đạt 14/14 | Sau khi lưu được `due`, cập nhật `list` giúp quan sát trực tiếp dữ liệu có hạn và đảm bảo tương thích ngược dữ liệu cũ |
| 3 | Thêm lệnh `due [<ngày>]` lọc, sắp xếp, đánh dấu quá hạn và kiểm tra ngày | `node todo.js due 2026-12-20` in đúng danh sách lọc/xếp; `node todo.js due 2026-13-40` thoát mã 1; `node kiem_tra.js 3` đạt 20/20 | Logic phức tạp nhất (lọc, so sánh ngày, sắp xếp, quá hạn) làm sau cùng khi dữ liệu và hiển thị đã ổn định |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Fast | Hỏi trước khi chạy lệnh terminal và sửa tệp | Phạm vi nhỏ (chỉ hàm `add` và hàm kiểm tra ngày), khung đã nêu rõ định dạng và 3 trường hợp lỗi |
| 2 | Fast | Hỏi trước khi chạy lệnh terminal và sửa tệp | Thay đổi rất nhỏ trong `list`, chỉ cần kiểm kỹ xem có làm hỏng định dạng dữ liệu cũ không |
| 3 | Planning (hoặc Fast kèm kiểm kỹ diff) | Hỏi trước khi chạy lệnh terminal và sửa tệp | `due` có nhiều nhánh logic (ngày mặc định hôm nay, lọc chưa xong/có hạn, sắp xếp 2 tiêu chí, phân biệt `<=` và `<` để ghi `, quá hạn`) |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Kiểm tra ngày kiểu `new Date("2026-02-30")` bị JS tự cuộn sang tháng 3 | `new Date('2026-02-30')` trong JS vẫn hợp lệ và thành `2026-03-02` nếu không so ngược lại năm/tháng/ngày | Chạy `node todo.js add A --han 2026-02-30`; nếu không báo lỗi mã 1 là sai |
| Dùng `toISOString().slice(0, 10)` lấy ngày hôm nay bị lệch múi giờ UTC | Giờ địa phương Việt Nam (UTC+7) đầu ngày có thể bị lùi về hôm qua theo UTC | Chạy `node todo.js due` không tham số với việc có hạn là ngày hôm nay; so với `homNay()` trong `kiem_tra.js` |
| Việc có hạn bằng đúng `<ngày>` cũng bị gắn `, quá hạn` | Nhầm điều kiện `<` với `<=` khi định dạng dòng trong `due` | Chạy `node todo.js due 2026-12-20` khi có việc hạn `2026-12-20`; nếu có `, quá hạn` là sai |
| Dữ liệu cũ (không có `due`) bị `list` in thành `(hạn undefined)` hoặc `due` bị crash | Quên kiểm tra `if (t.due)` trước khi nối chuỗi hoặc lọc | Chạy `node todo.js list` trên `mau_du_lieu/todos_cu.json` và so với `ban_luu_b2.txt` |
| Lệnh `add --han 2026-12-20` (tên việc rỗng khi chỉ có `--han`) không bị chặn | Chỉ kiểm tra `args.join(' ')` khác rỗng trước khi tách `--han` | Chạy `node todo.js add --han 2026-12-20`; nếu không báo lỗi mã 1 là kẽ hở |
