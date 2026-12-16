# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `d5a3433` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`, không sửa hàm cũ; 3 test phần A và 4 test cũ qua; thử bằng `node -e` với `' Done '` ra `['T3']`, không truyền tham số trả mảng mới 6 việc, dữ liệu xấu `done: 'false'`, `done: 1`, thiếu `done` đều tính chưa xong |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa các hàm hay tệp khác và không cài gói npm.
Quy tắc:
- Một việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, không có trường `done`, chuỗi `'false'`, số `1`) là chưa xong.
- `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường (`'all'` trả mọi việc, `'active'` trả việc chưa xong, `'done'` trả việc đã xong). Giá trị khác (kể cả không truyền, `null`, số) trả mọi việc, không báo lỗi.
- Luôn trả mảng mới, giữ đúng thứ tự và không làm thay đổi danh sách hay đối tượng truyền vào.
