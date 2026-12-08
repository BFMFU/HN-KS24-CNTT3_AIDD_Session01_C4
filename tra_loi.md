# C4 — Khôi phục repo và giữ dòng của Nam

## Kiểm tra trước khi khôi phục

Thư mục `todo-c4` đã có sẵn ở đúng trạng thái luyện tập, nên em dùng repo đó. `node --version` in `v24.8.0` và `git --version` in `git version 2.51.0.windows.1`.

Trong `todo-c4`, `git log --oneline` in một commit gốc `96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)`. `git status --short` in ba tệp đã sửa:

```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Em chạy `git diff` để xác định phần thay đổi của từng người.

- `src/app.js` có thêm dòng của Nam `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));`.
- `src/tasks.js` bị agent đổi trường `due` thành `dueDate`, trong khi bộ lọc vẫn đọc `due`.
- `test/filters.test.js` bị agent đổi kết quả mong đợi của ca 09:00 ngày 07/12 từ `'T1'` thành `''`.

Em chạy `npm test` và thấy 4 test, 2 qua, 2 lỗi. Hai test lỗi là ca lọc quá hạn lúc 06:30 ngày 08/12 và ca đếm việc quá hạn trong tiêu đề.

## Khôi phục và tạo commit

| Lệnh chạy trong `todo-c4` | Kết quả |
| --- | --- |
| `git restore -- src/tasks.js test/filters.test.js` | Git khôi phục hai tệp do agent sửa. |
| `git diff` | Diff chỉ còn một dòng in thời điểm cập nhật trong `src/app.js`. |
| `git add src/app.js` | Đưa `src/app.js` vào vùng chờ commit. |
| `git diff --cached` | Phần chờ commit chỉ có dòng in thời điểm cập nhật. |
| `git commit -m "In thời điểm cập nhật"` | Tạo commit `f7a300b` với một tệp thay đổi và một dòng thêm. |

Em chỉ định đúng hai tệp cho `git restore` để giữ dòng chưa commit của Nam. Lần sau em sẽ commit phần việc của mình trước khi giao việc để có mốc quay về.

## Kiểm tra sau khi tạo commit

`git log --oneline` in đúng hai dòng:

```text
f7a300b In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

- `git status --short` không in gì.
- `git show --stat --oneline HEAD` xác nhận commit mới chỉ thêm một dòng trong `src/app.js`.
- `npm test` báo 4 test, 4 qua, 0 lỗi.
- `node kiem_tra.js` chạy từ thư mục bài `C4` báo **9/9 mục đạt**.
