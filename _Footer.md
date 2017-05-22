Báo Cáo yêu cầu 3 và yêu cầu 6
3.	Yêu cầu 3
Giải pháp:
-	Ta đã có Role trưởng phòng là truongPhong
-	Cấp quyền cho truongPhong được xem thông tin (select), cập nhật (update) và thêm thông tin (insert) vào bảng dự án (bảng DuAn).
grant select, update, insert on system.DuAn to truongPhong;

6.	Yêu cầu 6
Giải pháp:
-	Đầu tiên tạo một view gồm thông tin thông tin của tất cả các nhân viên ( trừ Trưởng Phòng, Trưởng Dự Án, Trưởng Chi Nhánh). Sau đó, viết policy function kiểm tra điều kiện manv trùng với manv của người dùng. Ta đặt policy trên cột LUONG, để chỉ hiện LUONG của người dùng đó thôi, còn số lương của nhân viên khác thì hiện NULL.

Các bước giải quyết:
-	Tạo view view_nhanvien1 gồm thông tin từ bảng NhanVien trừ Trưởng Phòng, Trường Dự Án, Trưởng Chi Nhánh
create view view_nhanvien1 as
select * 
from  nhanvien 
where manv not in (select truongphong from phongban) and manv not in (select truongda from duan) and manv not in (select truongchinhanh from chinhanh) and maphong in (select maphong from nhanvien where manv=user)
-	Cấp quyền select view vừa tạo cho vai trò nhanvien.
grant select on view_nhanvien1 to nhanvien;
-	Tạo policy function để thêm điều kiện nhân viên không chứ vụ gì là người dùng hiện tại
create or replace function xemluong ( p_schema varchar2, p_obj varchar2)
return varchar2
as
  user varchar2(100);
begin
 user := sys_context('userenv', 'session_user');
  return 'manv = lower('''||user||''')';
end;
-	Ta áp dụng policy vào view sử dụng policy function vừa tạo ở trên. Ở đây ta muốn áp dụng trên cột lương, nên đặt thuộc tính sec_relevant_cols = ‘LUONG’, và sec_relevant_cols_opt là dbms_rls.ALL_ROWS để các dòng không thỏa policy vẫn xuất hiện trong câu truy vấn, nhưng cột LUONG hiện NULL.

begin
dbms_rls.add_policy (
  object_schema => 'system',
  object_name => 'view_nhanvien1',
  policy_name => 'xemluongnhanvien',
  function_schema => 'system',
  policy_function => 'xemluong',
sec_relevant_cols=>'LUONG',sec_relevant_cols_opt=>dbms_rls.ALL_ROWS;
end;
