# Bài tập N3: Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Phân loại và xử lý các tệp trong `todo-n3`

Sau khi dựng repo và kiểm tra bằng `git status --short --ignored`, `git diff`, `git check-ignore -v data/ data/tasks.json`, em đã phân loại và xử lý từng tệp/thư mục như sau:

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/filters.js` | Giữ | Đổi `t.due` thành `t.dueDate` trong hàm `overdue()`, đúng phạm vi yêu cầu, không có đoạn sửa thừa. | `git add src/filters.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/tasks.js` | Giữ | Đổi trường `due` thành `dueDate` cho các công việc `T1`, `T2`, `T3`, đúng phạm vi yêu cầu, không có đoạn sửa thừa. | `git add src/tasks.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | Bỏ | Agent tự thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` ngoài phạm vi yêu cầu. | `git restore src/app.js` |
| `package.json` | Bỏ | Agent tự thêm dòng `"version": "1.0.1",` ngoài phạm vi yêu cầu. | `git restore package.json` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tự tạo mới (trạng thái untracked `??`). | `rm src/tasks.backup.js` |
| `data/` (`data/tasks.json`) | Giữ nguyên (ngoài Git) | Thư mục đang bị ignore (`!! data/`), chứa dữ liệu thật của nhóm nằm ngoài Git nên tuyệt đối không sửa hay xóa. | Không chỉnh sửa; kiểm tra bằng `git status --short --ignored` và `git check-ignore -v data/ data/tasks.json` |

## 2. Kết quả kiểm tra cuối cùng trong `N3/todo-n3`

### Lệnh `git show --stat HEAD`

```text
commit c300e2062f40650d8c3b33c12904ae2c62cf1c87
Author: domanh09012006 <doducmanh09012006@gmail.com>
Date:   Mon Dec 7 17:50:54 2026 +0700

    Đổi tên trường ngày hạn thành dueDate

 src/filters.js | 2 +-
 src/tasks.js   | 6 +++---
 2 files changed, 4 insertions(+), 4 deletions(-)
```

### Lệnh `git status --short --ignored`

```text
!! data/
```

### Lệnh `npm test`

```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (14.2435ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.748ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (7.6726ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.9057ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 273.8393
```
