Câu 04: Giám đốc được phép xem thông tin dự án gồm (mã dự án, tên dự án, kinh phí, tên phòng chủ trì, tên chi nhánh chủ trì, tên trưởng dự án và tổng chi) (DAC).

Nhìn vào câu này tôi nghĩ rằng mình cần làm:
1. Tạo view để show dữ liệu ra do kết nhiều bàng.
2. Grant quyền cho role giamDoc để chạy được.

Lý giải:
1. Ở tạo view thì mình kết bản Dự án với: 
            + Nhân viên qua maNV = truongDA: do nhu cầu lấy tên trường dự án.
            + Phòng ban qua phongChuTri = maPhong do nhu cầu lấy tên phòng ban.
            + Chi tiêu qua maDa = duAn do nhu cầu tính tổng tiền chi tiêu.
            + PhongBan kết với ChiNhanh qua chiNhanh = maCN do nhu cầu lấy tên chi nhánh của phòng ban ra.

Ở đây ta group by theo maDA, tenDA, kinhPhi, tenPhong, tenCN, hoTen. Ở select chúng ta sum soTien trong ban chi tiêu. Từ đó lấy ra được yêu cầu của đề bài.
View này tôi đặt tên là: thongTinChiTietDuAn
2. Grant quyền cho role giamDoc view này:
Để grant quyền cho role giám đốc lấy view này ra ta thực hiện câu lệnh có cú pháp sau:
GRANT [Loại truy vấn: select, insert hay update] ON [tên view] TO [tên role];
Ở đây ta làm cụ thể như sau:
GRANT SELECT ON system.thongTinChiTietDuAn to giamDoc;

Khi đăng nhập với user là giamDoc thì bây giờ có thể select ra dữ liệu trên view.
VD: GD001 truy vấn là: select* from system.thongTinChiTietDuAn; thì cho ra kết quả.
    NV001 truy vấn như trên trả ra kết quả Bảng hay view không tồn tại.
