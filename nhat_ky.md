# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `d5a3433` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`, không sửa hàm cũ; 3 test phần A và 4 test cũ qua; thử bằng `node -e` với `' Done '` ra `['T3']`, không truyền tham số trả mảng mới 6 việc, dữ liệu xấu `done: 'false'`, `done: 1`, thiếu `done` đều tính chưa xong |
| 2 | B | `35cf1a4` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa `src/report.js`, lấy ngày giờ máy bằng `getFullYear/getMonth/getDate` (tránh lệch múi giờ của `toISOString`); 2 test phần B qua; thử `node -e` lúc `00:30` ngày 08/12 ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, tên thừa khoảng trắng được trim, `now` không hợp lệ ném lỗi `Thời điểm không hợp lệ` |
| 3 | C | `4f6d5f9` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` ở `src/tasks.js`, không đụng dữ liệu `tasks` và `markDone`; 3 test phần C qua; thử `node -e` với chuỗi toàn dấu cách, `null`, số đều ném `Tiêu đề phải là chuỗi khác rỗng`, chuỗi 61 ký tự sau trim ném `Tiêu đề tối đa 60 ký tự`, mã `T99` ném `Không có việc T99`, danh sách gốc giữ nguyên |
| - | D | `5c17647` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` trong `src/tabs.js`; đủ 14/14 test qua; thử `node -e` với `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)`, `'  Done  '` chọn `Đã xong`, `null` và giá trị lạ chọn `Tất cả`, dữ liệu xấu `done: 'false'`, `done: 1` tính vào `Đang làm` |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa các hàm hay tệp khác và không cài gói npm.
Quy tắc:
- Một việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, không có trường `done`, chuỗi `'false'`, số `1`) là chưa xong.
- `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường (`'all'` trả mọi việc, `'active'` trả việc chưa xong, `'done'` trả việc đã xong). Giá trị khác (kể cả không truyền, `null`, số) trả mọi việc, không báo lỗi.
- Luôn trả mảng mới, giữ đúng thứ tự và không làm thay đổi danh sách hay đối tượng truyền vào.

### Lượt 2
Chỉ sửa hàm `countOverdueByAssignee(tasks, now)` trong tệp `src/report.js`, không sửa tệp khác và không cài gói npm.
Quy tắc:
- Trả đối tượng có khóa là tên người phụ trách, giá trị là số việc quá hạn tại `now`; chỉ giữ người có ít nhất 1 việc quá hạn, không ai thì trả `{}`.
- Việc quá hạn là việc chưa xong (`done !== true`) và có hạn `due` dạng `YYYY-MM-DD` trước ngày của `now` theo giờ máy (hạn đúng hôm nay chưa quá hạn; `due` là `null`, rỗng hoặc thiếu thì bỏ qua).
- Tên người bỏ khoảng trắng hai đầu; trống, `null` hoặc thiếu thì ghi `'Chưa giao'`.
- Dùng đúng `now` theo giờ máy để đúng ở mọi múi giờ; nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`. Không đổi dữ liệu đầu vào.

### Lượt 3
Chỉ sửa hàm `renameTask(list, id, newTitle)` trong tệp `src/tasks.js`, không sửa dữ liệu hay hàm khác và không cài gói npm.
Quy tắc:
- Trả danh sách mới trong đó việc có mã `id` mang tiêu đề mới đã bỏ khoảng trắng hai đầu; các trường khác và việc khác giữ nguyên, không sửa danh sách gốc.
- Nếu `newTitle` không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu: ném `Error('Tiêu đề phải là chuỗi khác rỗng')`.
- Nếu dài hơn 60 ký tự sau khi bỏ khoảng trắng hai đầu: ném `Error('Tiêu đề tối đa 60 ký tự')`.
- Nếu không có việc mã `id`: ném `Error(\`Không có việc ${id}\`)`.
