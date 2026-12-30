# Ghi chú cho lễ tân - xử lý cặp trùng lịch đã có

Bản sửa lỗi lịch lặp **không tự xóa** các cặp trùng đã có từ trước (ví dụ Phòng Sen ngày 29/03/2027 lúc 09:00 của anh Minh và chị Hà). Từ nay, khi đặt lịch lặp trùng một số tuần, web sẽ báo `Một số tuần đã có lịch đặt` và hỏi trước khi đặt các tuần còn lại.

Với cặp trùng cũ, lễ tân vui lòng:

1. Liên hệ anh Minh và chị Hà để thống nhất giữ một lịch.
2. Hủy hoặc đổi giờ lịch còn lại trên web (hủy chỉ đổi trạng thái thành `Đã hủy`, không mất lịch sử).
3. Chạy lại `node scripts/find-overlaps.js` trong thư mục `app`; kết quả phải là `0 overlapping pair(s)`.
4. Không tự xóa dữ liệu trong DB.
