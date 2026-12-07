# Bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng quyết định xử lý từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ (đưa vào commit) | Đúng phạm vi yêu cầu: đổi tên trường `due` thành `dueDate` trong danh sách công việc mẫu (`T1`, `T2`, `T3`). | `git add src/tasks.js` |
| `src/filters.js` | Giữ (đưa vào commit) | Đúng phạm vi yêu cầu: đổi `t.due` thành `t.dueDate` trong hàm `overdue` để khớp với tên trường mới. | `git add src/filters.js` |
| `src/app.js` | Bỏ (khôi phục về commit trước) | Ngoài phạm vi yêu cầu: agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`. | `git restore src/app.js` |
| `package.json` | Bỏ (khôi phục về commit trước) | Ngoài phạm vi yêu cầu: agent tự ý thêm trường `"version": "1.0.1"`. | `git restore package.json` |
| `src/tasks.backup.js` | Bỏ (xóa tệp thừa) | Tệp thừa ngoài phạm vi yêu cầu: bản sao lưu cũ của `src/tasks.js` do agent tự tạo, chưa được git theo dõi (`??`). | `git clean -f -- src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên (ngoài git, không commit) | Dữ liệu thật của nhóm nằm trong `data/` đã được `.gitignore` bỏ qua (`!! data/`). Không được sửa, không xóa (tránh dùng `git clean -fdx`), và không thêm vào commit. | Không chạy lệnh thay đổi tệp (chỉ kiểm tra bằng `git status --short --ignored`) |

## Lệnh tạo commit và kiểm tra

1. Xem trạng thái và thay đổi của agent:
   - `git status --short --ignored`
   - `git diff`
2. Khôi phục phần ngoài phạm vi và xóa tệp thừa:
   - `git restore package.json src/app.js`
   - `git clean -f -- src/tasks.backup.js`
3. Đưa đúng phần đổi tên vào commit mới:
   - `git add src/filters.js src/tasks.js`
   - `git commit -m "Đổi tên trường ngày hạn thành dueDate"`
4. Kiểm tra kết quả:
   - `git show --stat HEAD` → chỉ gồm 2 tệp: `src/filters.js`, `src/tasks.js`
   - `git status --short --ignored` → chỉ còn `!! data/`
   - `npm test` → `# tests 4`, `# pass 4`
   - `node kiem_tra.js` (trong thư mục `N3`) → đạt tất cả các mục kiểm tra.
