Câu 07: Trưởng dự án chỉ được phép đọc, ghi thông tin chi tiêu của dự án mình quản lý (VPD).
Để làm được câu này ta phải trãi qua các bước.
1. Tạo view để cho người dùng xem dữ liệu.
2. Tạo function trả về điều kiện của mệnh đề where.
3. Gắn cái điều kiện mệnh đề where vô view, table hay store procedure.
Trở lại với câu 7:
1. Tạo view là xemChoTieu cho người dùng xem data khi đó kết maDA = duAn của 2 bảng Dự án và chi tiêu.
2. Tạo function cau07 trả về mệnh đề where là: truongDa = mã user đang đăng nhập. Còn nếu là ISDBA thì không trả về mệnh đề where.
3. Gắn mệnh đề đã được function trả về vô mệnh đề where lên view xemChiTieu để thỏa điều kiện. Qua policy có tên là:  cau07AddPolicy