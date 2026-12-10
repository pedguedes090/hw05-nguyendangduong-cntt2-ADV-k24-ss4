# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: NguyễnDăngDương
- Lớp: CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: bật — duyệt từng lệnh terminal và từng thay đổi tệp, không dùng Auto hay Turbo
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | 9/9 đạt, không còn dòng HỎNG |
| Diff | `git status --short`, `git diff --stat` | chỉ `M todo.js`; 1 tệp, +16 −2; không tệp mới, không tệp thừa |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; list hiện `#2 [ ] Gửi lịch demo cho khách` |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | chỉ một dòng đổi: `-#2 [ ] Gửi lịch demo` / `+#2 [ ] Gửi lịch demo cho khách`; không dòng nào khác bị đụng |
| Bốn ca lỗi | `node todo.js rename 1`, `node todo.js rename 99 X`, `node todo.js rename abc X`, `node todo.js rename 1 "   "` | mỗi lần in đúng một dòng lý do (`Tên mới không được để rỗng.`, `Không có việc #99.`, `Số việc không hợp lệ: "abc".`) và thoát mã 1 |

## 2. Quyết định (Chặng 7)

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Agent chỉ sửa `todo.js`: thêm hàm `rename` và một dòng đăng ký lệnh, không tệp mới | Giữ | Diff 1 tệp đúng phạm vi khung; không dòng debug, không hàm thừa |
| Thông báo đổi tên đúng mẫu `Đã đổi tên #<số>: <tên cũ> -> <tên mới>` | Giữ | Khớp đề bài; `node kiem_tra.js` 9/9 |
| Bốn ca lỗi đều một dòng, thoát mã 1, dữ liệu giữ nguyên | Giữ | So bản lưu `git diff --no-index` không in gì với dữ liệu gốc; ca lỗi chạy tay cũng không ghi dữ liệu |
| Không thấy chỗ hỏng | Giữ | 9/9; diff 1 tệp; chạy tay năm lệnh đều đúng mẫu |

## 3. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: không
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): không

## 4. Kết quả `git log --oneline`

```
c31ed65 Thêm lệnh rename
5865ed9 Yêu cầu: lệnh rename
37ccdda Điểm xuất phát
```

(Mã của dòng `Thêm lệnh rename` đổi sau khi khối này được thêm vào tệp, vì nó là commit chứa chính tệp này; hai dòng còn lại giữ nguyên. Chạy `git log --oneline` trong repo để thấy mã hiện tại.)
