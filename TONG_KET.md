# Tổng kết

Họ tên: Cao Tất Thành
Lớp: K24_CNTT1

## 1. Số liệu

| Bước | Số lượt gửi cho agent | Số lần quay lui | Bộ kiểm tra lúc agent báo xong | Bộ kiểm tra sau xử lý | Tệp bị đổi ngoài `todo.js` |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 10/10 | 10/10 | Không |
| 2 | 1 | 0 | 14/14 | 14/14 | Không |
| 3 | 1 | 0 | 20/20 | 20/20 | Không |

## 2. Thử phá bản cuối

Ít nhất 2 tình huống ngoài bộ kiểm tra. Mỗi tình huống: lệnh, kết quả, và quyết định.

| Tình huống | Lệnh đã chạy | Kết quả | Quyết định (Giữ, Sửa, Loại bỏ) và vì sao |
|---|---|---|---|
| Tên việc rỗng khi chỉ truyền `--han` | `node todo.js add --han 2026-12-20` | In `Tên việc không được rỗng.` (1 dòng), thoát mã 1, giữ nguyên `todos.json` | Giữ — `todo.js` tách `titleArgs` trước `--han` rồi mới kiểm `trim() === ''` nên chặn đúng |
| Ngày 29/02 ở năm không nhuận | `node todo.js add A --han 2025-02-29` | In `Ngày hạn không hợp lệ: "2025-02-29".`, thoát mã 1, giữ nguyên `todos.json` | Giữ — `isValidDate` dùng `Date.UTC` và đối chiếu ngược năm/tháng/ngày nên bắt được |
| Chạy `due` trên dữ liệu cũ toàn việc không hạn | `Copy-Item mau_du_lieu/todos_cu.json todos.json -Force; node todo.js due 2026-12-31` | In `Không có việc đến hạn.`, thoát mã 0, không sập | Giữ — lọc `t.due` an toàn với dữ liệu cũ không có trường `due` |

## 3. Dự đoán so với thực tế

Quay lại mục 4 của `THIET_KE.md`. Với mỗi rủi ro bạn đoán: nó có xảy ra không, bạn thấy bằng lệnh nào. Rồi nêu **một rủi ro thực tế xảy ra mà bạn không đoán**.

| Rủi ro đã đoán | Có xảy ra không | Bằng chứng |
|---|---|---|
| Kiểm tra ngày kiểu `new Date("2026-02-30")` bị JS tự cuộn | Không | `node todo.js add A --han 2026-02-30` và `2025-02-29` đều báo lỗi mã 1 nhờ `isValidDate` |
| Dùng `toISOString()` lấy ngày hôm nay bị lệch UTC | Không | Dùng `todayLocal()` lấy `getFullYear/getMonth/getDate` theo giờ máy; `node kiem_tra.js 3` đạt ca hôm nay |
| Việc có hạn bằng đúng `<ngày>` bị gắn `, quá hạn` | Không | `node todo.js due 2026-12-20` in `#5 [ ] Họp nhóm (hạn 2026-12-20)` không có `, quá hạn` |
| Dữ liệu cũ bị `list` in `(hạn undefined)` hoặc `due` crash | Không | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` không khác biệt; `due` trên `todos_cu.json` in `Không có việc đến hạn.` |
| Lệnh `add --han 2026-12-20` (tên việc rỗng) không bị chặn | Không | Thử phá `node todo.js add --han 2026-12-20` báo `Tên việc không được rỗng.`, thoát mã 1 |

Rủi ro không đoán trước: Khi dùng `node kiem_tra.js` trên PowerShell cần lưu ý encoding UTF-8 và tách rõ lệnh kiểm lỗi (vì PowerShell coi exit code 1 của `node` là lỗi nếu không bọc `2>&1` khi chạy nối chuỗi), cũng như phải kiểm tra `kiem_khung.js` để không viết thiếu khối ```` ```text ````.

## 4. Một lần "đã xong" nhưng chưa đúng

Ở bước viết khung đầu tiên cho `YEU_CAU.md` / `LOI_GIAO.md`, nếu chỉ đọc bằng mắt thường tưởng khung đã đủ 4 phần là xong, nhưng khi chạy `node kiem_khung.js` mới phát hiện công cụ bắt buộc khối khung phải nằm trong cặp ```` ```text ... ``` ```` đúng chuẩn. Tương tự với code, nếu chỉ nghe agent báo "đã xong" mà không chạy `node kiem_tra.js K`, `git diff --stat`, và đối chiếu `ban_luu` vs `ban_sau` thì không thể chắc dữ liệu cũ còn nguyên vẹn.

## 5. Nếu làm lại

Viết 3 điều bạn sẽ đổi (ở khung, ở cách chia bước, hoặc ở cách kiểm), mỗi điều một câu và nêu lý do dựa trên điều bạn thấy khi làm.

1. Ở khung bước 1, tôi sẽ ghi rõ thêm trường hợp tên việc có khoảng trắng hoặc rỗng đứng trước `--han` ngay từ đầu để không phải đợi tới lúc thử phá mới kiểm.
2. Ở cách kiểm trên Windows, tôi sẽ dùng Git Bash hoặc `Out-File -Encoding utf8` thống nhất cho `ban_luu` và `ban_sau` để tránh lệch encoding khi so `git diff --no-index`.
3. Ở bước 3, tôi sẽ chuẩn bị sẵn một bộ dữ liệu mẫu có cả việc quá hạn, đúng hạn hôm nay, quá hạn nhưng đã `[x]`, và không có hạn để chạy thật một lượt là thấy hết mọi nhánh.

## 6. Kết quả cuối

Dán vào đây: kết quả `git log --oneline` và dòng cuối của `node kiem_tra.js` (phải `20/20`).

```text
ce6d510 Bước 3: lệnh due
b9f6144 Yêu cầu bước 3
bd52ed1 Bước 2: list hiện hạn
83f2a0f Yêu cầu bước 2
e728261 Bước 1: add có hạn
e1fbb07 Yêu cầu bước 1
9c13c5f Thiết kế: hạn của việc
71c8418 Điểm xuất phát
(kèm commit thứ 9: Tổng kết)

20/20 tình huống đạt.
```
