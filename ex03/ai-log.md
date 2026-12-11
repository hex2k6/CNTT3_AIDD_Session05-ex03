# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm lại lời “đã xong” trong bản bàn giao: đổi giờ phải lưu vào cơ sở dữ liệu, hủy lịch cũ bằng `cancelled_at` và tạo lịch mới; giờ trùng cùng phòng, cùng ngày phải báo lỗi. Chưa làm ô tìm kiếm. Kiểm bằng thao tác và `npm run show:bookings`. | Phát hiện thao tác đổi giờ ban đầu chỉ cập nhật state trên giao diện, không lưu xuống máy chủ. Đã bổ sung API đổi lịch với transaction SQLite và gọi API khi lưu từ giao diện. | Đổi lịch “Họp nhóm tuần” từ 09:00–10:00 sang 09:30–10:30, tải lại trang và thấy giờ mới vẫn còn. `npm run show:bookings` cho thấy bản ghi id 1 có `cancelled_at`, bản ghi mới id 4 có giờ 09:30–10:30 và `cancelled_at` là `null`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Bản bàn giao cũ nói chức năng đổi giờ đã xong, nhưng nút “Lưu giờ” chỉ sửa dữ liệu tạm trên giao diện. Lần lưu đầu sau khi bổ sung API còn làm tiến trình máy chủ dừng vì runtime SQLite không hỗ trợ `db.transaction()`.
- Phát hiện bằng cách nào: Thao tác đổi giờ rồi tải lại trang; đối chiếu với `npm run show:bookings` và thông báo lỗi trên giao diện.
- Đã xử lý và kiểm lại ra sao: Thay phần lưu bằng transaction SQLite tường minh (`BEGIN IMMEDIATE`, `COMMIT`, `ROLLBACK`), lưu lịch mới qua API, tải lại trang và xác nhận giờ mới còn trong danh sách; đối chiếu dữ liệu để xác nhận lịch cũ bị hủy và lịch mới đang hoạt động.

Chưa kiểm chứng quy tắc từ chối giờ trùng cùng phòng, cùng ngày. Chưa kiểm đủ ba quy tắc nghiệp vụ.
