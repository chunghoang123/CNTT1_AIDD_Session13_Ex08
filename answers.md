# Bài 08 - Lịch lặp hằng tuần vẫn chồng giờ với lịch lẻ

## 1. Tái hiện trên web (đúng hai bước)

DB sạch, chạy server bằng `DB_PATH` tạm, mở web `http://localhost:5191`:

1. **Bước 1 - Minh đặt lịch lẻ trước:** chọn Phòng Sen, nội dung `Lịch lẻ của anh Minh`, ngày `29/03/2027`, 09:00–10:00, bỏ chọn Lặp hằng tuần → bấm Đặt phòng. Web báo **`Đã đặt phòng`**.
2. **Bước 2 - Hà đặt lịch lặp sau:** chọn Phòng Sen, nội dung `Lịch lặp của chị Hà`, ngày `22/03/2027`, 09:00–10:00, chọn Lặp hằng tuần, số tuần 4 → bấm Đặt phòng. Web báo **`Đã đặt 4 buổi hằng tuần`**, **không hỏi gì** về việc trùng ngày 29/03.

Kết quả kiểm tra:

- Màn `Phòng họp` ngày 29/03/2027 thẻ Phòng Sen hiện **hai dòng `09:00–10:00 đã đặt`**.
- Màn `Lịch của tôi` có lịch lẻ của Minh ngày 29/03 và 4 buổi lặp của Hà (22/03, 29/03, 05/04, 12/04).
- `node scripts/find-overlaps.js` báo **1 cặp trùng**:

| firstId | secondId | roomId | date | firstSlot | secondSlot |
|---|---|---|---|---|---|
| 4 | 6 | 1 | 2027-03-29 | 09:00-10:00 | 09:00-10:00 |

Ảnh/evidence: `evidence/01-web-buoc1-dat-le.png`, `evidence/02-web-buoc2-dat-lap.png`, `evidence/03-web-phong-hop-29-03.png`, `evidence/04-web-lich-cua-toi.png`, `evidence/05-find-overlaps-truoc-sua.txt`.

## 2. Thử đảo thứ tự (lặp trước, lẻ sau)

Trên DB sạch khác: đặt lịch lặp từ 22/03/2027 09:00–10:00 phòng Sen (4 tuần) trước, rồi đặt lịch lẻ 29/03/2027 09:00–10:00 cùng phòng.

- Web từ chối lịch lẻ: **`Phòng đã có người đặt trong giờ này`** (HTTP 409).
- `node scripts/find-overlaps.js` báo **0 cặp trùng**.

Vì vậy lỗi chỉ xảy ra khi lịch **lẻ đã có trước**, rồi lịch **lặp được thêm sau**: lịch lẻ kiểm tra được từng ngày, còn lịch lặp chỉ kiểm tra đúng ngày bắt đầu.

Evidence: `evidence/06-web-dao-thu-tu-bi-tu-choi.png`, `evidence/07-dao-thu-tu-find-overlaps.txt`, `evidence/12-find-overlaps-db-dao-thu-tu.txt`.

## 3. Nguyên nhân, test trượt và cách sửa

- **Nguyên nhân:** Trong nhánh lịch lặp của `POST /api/bookings`, vòng lặp duyệt `candidateDates` nhưng câu truy vấn trùng lịch lại truyền `date` (ngày bắt đầu) thay vì `candidateDate`:
  ```js
  for (const candidateDate of candidateDates) {
    if (clashStmt.get(roomId, date, endTime, startTime)) { ... }
  }
  ```
  Vì vậy mọi tuần đều bị kiểm tra theo ngày bắt đầu; nếu ngày bắt đầu trống thì cả chuỗi được tạo, kể cả tuần trùng lịch lẻ.
- **Test trượt trước:** Thêm test vào `tests/booking.api.test.js`: đặt lẻ 16/06/2031 09:00–10:00 phòng Sen, sau đó đặt lặp từ 02/06/2031 3 tuần. Kỳ vọng `409`, `partialConflict: true`, `conflictDates: ["2031-06-16"]`, `availableDates: ["2031-06-02", "2031-06-09"]`; khi gửi `skipConflicts: true` chỉ tạo 2 tuần còn trống và ngày trùng chỉ có 1 slot. Trước khi sửa, test trượt: nhận `201` thay vì `409` (`evidence/09-test-do-truoc-khi-sua.txt`, tổng 27 qua / 1 trượt).
- **Sửa:** đổi `clashStmt.get(roomId, date, ...)` thành `clashStmt.get(roomId, candidateDate, ...)` tại `server/index.js:156`. Không sửa/xóa dữ liệu lịch nào.
- **Sau khi sửa:** `npm test` **28/28 qua** (`evidence/10-test-xanh-sau-khi-sua.txt`). Chạy lại kịch bản ngày 29/03/2027 trên DB sạch: bước 2 trả `409` với `conflictDates: ["2027-03-29"]`, `availableDates: ["2027-03-22", "2027-04-05", "2027-04-12"]`; khi xác nhận `skipConflicts: true` chỉ tạo 3 tuần còn trống, ngày 29/03 vẫn chỉ có 1 lịch booked (`evidence/13`).
- **Hai commit riêng:**
  - `06e24b1 test: cover weekly series clashing with existing later booking`
  - `f97904f fix: check recurring clash on each candidate week`

## 4. Chạy lại `find-overlaps.js` và ghi chú cho lễ tân

Chạy lại trên **DB đã có cặp trùng từ trước**: bản sửa **không làm mất cặp trùng đã có** — vẫn báo 1 cặp (id 4 và 6, 29/03/2027 09:00–10:00) vì bản sửa chỉ ngăn phát sinh cặp mới, không tự động xóa/đổi lịch của người dùng. Evidence: `evidence/11-find-overlaps-sau-sua-db-cu.txt`.

Ghi chú ngắn cho lễ tân (cũng lưu ở `docs/note-for-receptionist.md`):

> Bản sửa không tự xóa các cặp trùng đã có từ trước. Với cặp trùng ngày 29/03/2027 phòng Sen lúc 09:00, lễ tân vui lòng liên hệ anh Minh và chị Hà để thống nhất giữ một lịch, rồi hủy hoặc đổi giờ lịch còn lại trên web (hủy chỉ đổi trạng thái, không xóa lịch). Sau khi xử lý xong, chạy lại `node scripts/find-overlaps.js`, kết quả phải là `0 overlapping pair(s)`. Không tự xóa dữ liệu trong DB.

Đã kiểm chứng trên DB tái hiện: hủy một lịch của nhóm trùng (id 6, Hà, 29/03) bằng API với `scope: "single"` → chạy lại `find-overlaps.js` báo **0 cặp trùng** (`evidence/13-postfix-incident-va-don-cap-trung-cu.txt`).
