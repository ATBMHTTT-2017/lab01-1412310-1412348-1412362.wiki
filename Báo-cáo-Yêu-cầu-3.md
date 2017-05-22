Yêu cầu 3
Giải pháp:
-	Ta đã có Role trưởng phòng là truongPhong
-	Cấp quyền cho truongPhong được xem thông tin (select), cập nhật (update) và thêm thông tin (insert) vào bảng dự án (bảng DuAn).
grant select, update, insert on system.DuAn to truongPhong;
