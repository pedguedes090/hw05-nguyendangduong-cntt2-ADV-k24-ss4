# Yêu cầu cho lệnh `rename`

Họ tên: NguyễnDăngDương
Lớp: CNTT2

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` đổi tên một việc đã có.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal; tệp chính `todo.js` đã có `add`, `list`, `done`; dữ liệu trong `todos.json` gồm `nextId` và `tasks` dạng `{ id, title, done }`; lỗi in một dòng ra stderr và thoát mã 1.

Ràng buộc: Chỉ sửa `todo.js`; không cài gói npm; không đổi cách lưu `todos.json`; số của việc và trạng thái xong / chưa xong giữ nguyên; việc khác không bị đụng; ba lệnh cũ giữ nguyên; mọi lỗi: một dòng lý do, mã thoát 1, dữ liệu giữ nguyên.

Tiêu chí hoàn thành:
- Việc #1 tên `Đặt phòng họp`, chạy `node todo.js rename 1 "Đặt phòng họp lớn"` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn`, rồi `node todo.js list` hiện tên mới.
- Gõ không dấu nháy, chạy `node todo.js rename 1 Gửi lịch demo` vẫn nhận đủ tên mới `Gửi lịch demo`.
- Việc #1 đã xong, chạy `node todo.js rename 1 A mới` rồi `node todo.js list` vẫn hiện `#1 [x] A mới` (giữ trạng thái).
- Chạy `node todo.js rename 99 X` in một dòng lý do và thoát mã 1, dữ liệu giữ nguyên.
- Chạy `node todo.js rename abc X`, `node todo.js rename 1` (thiếu tên mới) và `node todo.js rename 1 "   "` (tên rỗng) mỗi lần in một dòng lý do và thoát mã 1.
- Ba lệnh cũ `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` vẫn in đúng như trước khi thêm `rename`.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` — đã chạy, đạt cả 12 dòng.
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
