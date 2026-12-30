# Tiến độ đồ án

## 1. Supabase
1. Tạo project tại supabase.com.
2. SQL Editor: dán toàn bộ `schema.sql` và bấm Run.
3. Authentication > phần cài đặt Email: tắt "Confirm email".
4. Authentication > Users > Add user: tạo tài khoản giảng viên (chọn Auto Confirm).
5. SQL Editor, thay email rồi Run:

        insert into public.teachers
        select id from auth.users where email = 'giangvien@truong.edu.vn';

6. Lấy Project URL và khóa anon/publishable, dán vào `config.js`.

## 2. GitHub Pages
1. Tạo repository mới (Public nếu dùng gói miễn phí).
2. Add file > Upload files: tải lên các file trong thư mục này (không tải file zip).
3. Settings > Pages > Deploy from a branch > `main`, thư mục `/ (root)` > Save.
4. Đợi vài phút, web ở địa chỉ https://TEN-CUA-BAN.github.io/TEN-REPO/

## Lưu ý
- Ai có link đều đăng ký được tài khoản sinh viên, và email không được xác minh.
- Chưa có chức năng quên mật khẩu.

