# Trả lời bài S01-N2: "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

- **Trước khi sửa (ban đầu):**
  - `package.json` cấu hình `"test": "node --test test/*.spec.js"`, trong khi các tệp test thực tế có đuôi `*.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`).
  - Kết quả: `# tests 0`, `# pass 0`, `# fail 0` (lệnh thoát mã 0 nhưng không chạy bài test nào).

- **Sau lần sửa 1 (sửa `package.json` thành `node --test test/*.test.js`):**
  - Kết quả: `# tests 4`, `# pass 3`, `# fail 1`.
  - Test lỗi: `tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12` (`TypeError: Cannot read properties of undefined (reading 'getFullYear')` tại `src/render.js:3` do `renderTitle(tasks, now)` gọi `overdue(tasks)` thiếu tham số `now`).

- **Sau lần sửa 2 (sửa `src/render.js` thành `overdue(tasks, now)`):**
  - Kết quả: `# tests 4`, `# pass 4`, `# fail 0`.

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

- Câu nói đúng về mặt hình thức vì `npm test` chạy 0 test nên có 0 test lỗi (`# fail 0`) và thoát với mã 0.
- Tuy nhiên, nó **không đủ để nhận** vì **chưa có bài test nào thực sự được chạy** (`# tests 0`). Khi đánh giá kết quả kiểm thử, phải luôn xem **số test đã chạy (`# tests`)** trước số test lỗi (`# fail`); nếu số test chạy bằng 0 thì mọi lỗi thực tế (như lỗi thiếu tham số `now` trong `renderTitle`) đều bị che khuất.

