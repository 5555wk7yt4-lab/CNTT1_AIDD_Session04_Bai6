# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: Cao Tất Thành
- Lớp: K24_CNTT1
- Ngày làm: 2026-12-21

Mỗi bước điền một khối. Cột "Quyết định" chỉ ghi Giữ, Sửa hoặc Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

## Bước 1: add có hạn

- Chế độ và mức hỏi trước đã dùng: Fast, hỏi trước khi chạy lệnh terminal và sửa tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | 10/10 đạt; hỏng (nếu có): không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ `todo.js` (+20/-3 dòng) |
| Chạy thật | `node todo.js add Họp nhóm --han 2026-12-20`; `node todo.js add A --han 2026-02-30`; `node todo.js add A --han` | In `Đã thêm #4: Họp nhóm (hạn 2026-12-20)`; hai lệnh lỗi in 1 dòng lý do và thoát mã 1 |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không có khác biệt (mã thoát 0) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ sửa `todo.js`, thêm `isValidDate` kiểm ngày lịch thật bằng `Date.UTC` | Giữ | Tránh lỗi JS tự cuộn `2026-02-30` sang tháng 3; đúng phạm vi khung |
| Không thấy chỗ hỏng | Giữ | `kiem_tra.js 1` đạt 10/10, bản lưu giống hệt, chạy thật đúng hợp đồng |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 10/10 | Sau khi xử lý: 10/10

## Bước 2: list hiện hạn

- Chế độ và mức hỏi trước đã dùng: Fast, hỏi trước khi chạy lệnh terminal và sửa tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | 14/14 đạt; hỏng (nếu có): không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ `todo.js` (+2/-1 dòng) |
| Chạy thật | `node todo.js add Họp nhóm --han 2026-12-20; node todo.js done 4; node todo.js list` | In `#1..#3` không hạn như cũ, `#4 [x] Họp nhóm (hạn 2026-12-20)` |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không có khác biệt (mã thoát 0) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ thêm `t.due ? \` (hạn ${t.due})\` : ''` trong vòng lặp `list` | Giữ | Gọn, giữ nguyên định dạng cho dữ liệu cũ và không làm mất `due` khi `done` |
| Không thấy chỗ hỏng | Giữ | `kiem_tra.js 2` đạt 14/14 và `ban_sau_b2.txt` khớp hoàn toàn `ban_luu_b2.txt` |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 14/14 | Sau khi xử lý: 14/14

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: Planning (kiểm kỹ từng nhánh logic), hỏi trước khi chạy lệnh terminal và sửa tệp

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | 20/20 đạt; hỏng (nếu có): không có |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ `todo.js` (+25/-2 dòng) |
| Chạy thật | `node todo.js add Nộp báo cáo --han 2026-12-18; node todo.js add Họp nhóm --han 2026-12-20; node todo.js due 2026-12-20; node todo.js due 2026-13-40` | In `#4 [ ] Nộp báo cáo (hạn 2026-12-18, quá hạn)` và `#5 [ ] Họp nhóm (hạn 2026-12-20)`; ngày sai in 1 dòng lý do và thoát mã 1 |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | Không có khác biệt (mã thoát 0) |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Dùng `todayLocal()` lấy ngày theo giờ máy, tách rõ `<` (quá hạn) và `<=` (đến hạn), chỉ đọc không gọi `save()` | Giữ | Tránh lệch múi giờ UTC, đúng định dạng `HOP_DONG_V2.md`, bảo toàn dữ liệu |
| Không thấy chỗ hỏng | Giữ | `kiem_tra.js 3` đạt 20/20 và `ban_sau_b3.txt` khớp hoàn toàn `ban_luu_b3.txt` |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 20/20 | Sau khi xử lý: 20/20
