## Kết quả `npm test` trước và sau mỗi lần sửa

| Giai đoạn | Thay đổi | Kết quả `npm test` |
|---|---|---|
| Trước khi sửa | Chưa sửa tệp nào (`package.json` chạy `node --test test/*.spec.js`) | `# tests 0`, `# pass 0`, `# fail 0` (thoát mã 0, không chạy test nào) |
| Sau lần sửa 1 | Sửa `package.json`: đổi `"test"` thành `"node --test"` | `# tests 4`, `# pass 3`, `# fail 1` (lỗi ở `test/render.test.js`: `TypeError` do `overdue(tasks)` thiếu `now`) |
| Sau lần sửa 2 | Sửa `src/render.js`: truyền đủ `overdue(tasks, now)` | `# tests 4`, `# pass 4`, `# fail 0` (cả 4 test đều qua) |

## Chi tiết đầu ra `npm test`

### 1. Trước khi sửa
- Lệnh: `node --test test/*.spec.js`
- Kết quả: `ℹ tests 0`, `ℹ suites 0`, `ℹ pass 0`, `ℹ fail 0`.

### 2. Sau lần sửa 1 (sửa `package.json`)
- Lệnh: `node --test`
- Kết quả: `ℹ tests 4`, `ℹ pass 3`, `ℹ fail 1`.
- Test lỗi: `test/render.test.js` (`tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12`) ném `TypeError: Cannot read properties of undefined (reading 'getFullYear')` tại `todayLocal` (`src/filters.js`) vì `renderTitle` gọi `overdue(tasks)` mà không truyền `now`.

### 3. Sau lần sửa 2 (sửa `src/render.js`)
- Lệnh: `node --test`
- Kết quả: `ℹ tests 4`, `ℹ pass 4`, `ℹ fail 0` (cả 3 tệp `filters.test.js`, `render.test.js`, `tasks.test.js` đều qua).

## Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận

Câu nói của agent đúng về mặt chữ vì `npm test` lúc đầu thực sự in `# fail 0` và kết thúc bình thường; nhưng nó không đủ để nhận bài vì `package.json` đang tìm `test/*.spec.js` trong khi các tệp test của dự án là `*.test.js`, dẫn tới `# tests 0` (không có test nào được chạy). Khi số test đã chạy bằng 0, `fail 0` chỉ phản ánh việc test chưa hề chạy chứ không chứng minh code đúng — bằng chứng là lỗi `overdue(tasks)` thiếu tham số `now` trong `src/render.js` đã không bị phát hiện cho đến khi sửa lệnh test để chạy đủ cả 4 test. Vì vậy, khi kiểm tra kết quả test luôn phải xem `# tests` (số test đã chạy) trước rồi mới xem `# pass` và `# fail`.
