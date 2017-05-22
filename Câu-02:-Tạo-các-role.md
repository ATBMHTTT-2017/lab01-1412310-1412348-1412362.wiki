Câu 02: Tạo các role #ddd# 
Như mô tả trong bài tập thì yêu cầu là tạo ra 5 role tương ứng. Thế nên trong câu 02 tôi thực hiện tạo 5 role tương ứng với 5 loại nhóm người dùng là: giám đốc, trường phòng, trưởng chi nhánh, trưởng dự án, nhân viên bằng cầu lệnh:
Cú pháp: CREATE ROLE [Tên role mình muốn tạo];
Các role nhóm đã tạo:
CREATE ROLE giamDOc;
CREATE ROLE truongPhong;
CREATE ROLE truongChiNhanh;
CREATE ROLE truongDuAn;
CREATE ROLE nhanVien;

Sau đó, tôi tiến hành thêm các nhân viên vào các role bằng cách thực hiện thủ công câu lệnh sau:
GRANT [1 role đã tạo] to [user mà muốn thêm vào role]
VD ở đây muốn thêm user có mã là GD001 vào role giám đốc ta viết như sau:
GRANT giamDoc to GD001;
Khi tô đen rồi thực thi, báo thành công có nghĩa là tài khoản GD001 là tài khoản thuộc về role Giám đốc.
Tương tự ta làm thủ công hết tất cả các tải khoản. Để mỗi tài khoản thuộc về 1 rolw nhắm dễ quản lý. 