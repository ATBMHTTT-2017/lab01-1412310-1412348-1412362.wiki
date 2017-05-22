Giải pháp: DÙng cơ chế VPD trên cột

Bước 1: Tạo view chitieu_phongban gồm thông tin chi tiêu và trường phòng của phòng ban chủ trì dự án đó:

create or replace view chitieu_phongban

as

select maChiTieu, tenChTieu, soTien, duAn, truongPhong

from (ChiTieu join DuAn on (ChiTieu.duAn = DuAn.maDA))

join PhongBan on DuAn.phongChuTri = PhongBan.maPhong;

Bước 2: Cấp quyền cho trưởng phòng đọc thông tin view chitieu_phongban:

grant select on chitieu_phongban to truongPhong;

Bước 3: Tạo function để lấy tên user hiện tại vào điều kiện where truongPhong = ...:

create or replace function xem_chitieu_truongphong (

p_schema varchar2, p_obj varchar2)

return varchar2

as

  user varchar2(100);

begin

  user := sys_context('userenv', 'session_user');

  return 'truongPhong = ' || q'[']' || user  ||  q'[']';

end;

Bước 4: Gắn policy vào view chitieu_phongban sử dụng policy_function xem_chitieu_phongban áp dụng lên cột soTien và trả về tất cả các record thỏa câu truy vấn, tuy nhiên giá trị cột soTien tại những user khác có giá trị là NULL:

begin
  dbms_rls.add_policy (

  object_schema => 'system',

  object_name => 'chitieu_phongban',

  policy_name => 'my_policy',

  function_schema => 'system',

  policy_function => 'xem_chitieu_truongphong',

  sec_relevant_cols => 'soTien', 

  sec_relevant_cols_opt => dbms_rls.ALL_ROWS);

end;