# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Tái hiện đúng hai bước trên web: bước 1 Minh đặt lịch lẻ ngày 29/03/2027 09:00–10:00 phòng Sen; bước 2 Hà đặt lịch lặp hằng tuần từ 22/03/2027 09:00–10:00 phòng Sen (4 tuần). Ghi lại web có hỏi gì không, sau đó chạy `node scripts/find-overlaps.js` và ghi kết quả. | Web báo `Đã đặt phòng` ở bước 1 và `Đã đặt 4 buổi hằng tuần` ở bước 2, không hỏi gì; màn Phòng họp ngày 29/03 hiện hai dòng `09:00–10:00 đã đặt`; `find-overlaps.js` báo 1 cặp trùng (id 4 và 6, phòng 1, ngày 2027-03-29, 09:00-10:00). | Ảnh chụp từng bước trong trình duyệt (`evidence/01`–`04`), output `find-overlaps.js` (`evidence/05`); mở `Lịch của tôi` thấy đủ lịch lẻ của Minh và 4 buổi lặp của Hà. |
| 2 | Thử đảo thứ tự trên DB sạch: đặt lịch lặp từ 22/03/2027 trước, sau đó đặt lịch lẻ 29/03/2027 09:00–10:00 phòng Sen. Ghi lại web phản hồi thế nào và chạy lại `node scripts/find-overlaps.js`. | Web từ chối lịch lẻ bằng thông báo `Phòng đã có người đặt trong giờ này`; `find-overlaps.js` báo 0 cặp trùng. | Ảnh chụp thông báo lỗi trên web (`evidence/06`) và output `find-overlaps.js` (`evidence/07`). |
| 3 | Viết test trượt trước cho trường hợp lịch lặp trùng một tuần với lịch lẻ đã có (kể cả luồng xác nhận chỉ đặt các tuần còn trống), chỉ ra nguyên nhân, sửa tối thiểu, không tự xóa lịch người dùng. Tách 2 commit: test rồi fix. | Test mới trượt (`actual 201`, `expected 409`); nguyên nhân do vòng lặp kiểm tra trùng dùng `date` thay vì `candidateDate`; sửa đúng một dòng ở `server/index.js:156`; 28/28 test qua; commit `06e24b1` (test) và `f97904f` (fix). | Chạy lại `npm test` thấy đỏ trước khi sửa (`evidence/09`) và xanh sau khi sửa (`evidence/10`); `git show --stat` từng commit xác nhận chỉ `tests/booking.api.test.js` rồi `server/index.js`; chạy lại kịch bản ngày 29/03/2027 trên DB sạch thấy trả `409 partialConflict`, `conflictDates: ["2027-03-29"]` (`evidence/13`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch. Bản sửa chỉ đổi một dòng, không tự xóa hay sửa dữ liệu lịch đã có; cặp trùng cũ vẫn còn sau khi sửa (đúng yêu cầu "không tự xóa lịch người dùng").
- Phát hiện bằng cách nào: Chạy `find-overlaps.js` trên DB tái hiện sau khi sửa: vẫn báo 1 cặp trùng (`evidence/11`); chạy `git diff 06e24b1 f97904f` chỉ thấy đổi `date` thành `candidateDate`; `npm test` 28/28 qua.
- Đã xử lý và kiểm lại ra sao: Không cần sửa thêm. Để chứng minh cách dọn cặp trùng cũ, đã hủy một lịch của nhóm trùng bằng API (scope `single`) trên DB tái hiện rồi chạy lại `find-overlaps.js`: còn 0 cặp (`evidence/13`).

Evidence: `evidence/01`–`14` (gồm `14-final-test.txt`: 28/28 pass); các mục trước sửa và sau sửa được ghi rõ trong tên file.
