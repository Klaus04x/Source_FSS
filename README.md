# 📖 HƯỚNG DẪN CÀI ĐẶT WEBSITE LOCAL (LARAGON)

Tài liệu này hướng dẫn nhanh cách thiết lập website WordPress trên máy tính cá nhân sử dụng Laragon và khôi phục dữ liệu từ file backup `.wpress`.

## 🛠 CÔNG NGHỆ SỬ DỤNG
- **Ngôn ngữ:** PHP
- **Cơ sở dữ liệu:** MySQL (MariaDB)
- **Frontend:** HTML5, CSS3, JavaScript
- **Môi trường Local:** Laragon

---

## 📥 TẢI VỀ CÁC FILE CẦN THIẾT
- **Link Google Drive (Source):** [Tải về tại đây](https://drive.google.com/drive/folders/1LgUATtpHgYfs_7r5t9QKohbnP9KzQw93?usp=drive_link)
  *(Thư mục này bao gồm core wordpress, file `.wpress`,plugin all-in-one wp migration unlimited, file database)*

---

## 🚀 QUY TRÌNH 4 BƯỚC THỰC HIỆN

### 1. Cài đặt Laragon
1. Tải bản **Laragon Full** tại: [laragon.org/download](https://laragon.org/download/)
2. Chạy file cài đặt, nhấn **Next** liên tục (khuyến nghị giữ đường dẫn mặc định `C:\laragon`).
3. Mở Laragon và nhấn **Start All** để khởi động Apache & MySQL.

### 2. Tạo Database bằng phpMyAdmin
1. Trên trình duyệt, truy cập: `http://localhost/phpmyadmin`
   - *Nếu chưa có phpMyAdmin, bạn có thể nhấn chuột phải vào giao diện Laragon -> MySQL -> phpMyAdmin để cài đặt nhanh.*
   ![Đăng nhập phpMyAdmin](assets/dang_nhap_phpmyadmin.jpg)
2. Đăng nhập với:
   - **User:** `root`
   - **Password:** *(để trống)*
3. Chọn tab **Databases** (Cơ sở dữ liệu).
4. Nhập tên database mới (ví dụ: `fss_db`) và chọn collation `utf8mb4_unicode_ci`.
5. Nhấn **Create** (Tạo).
   ![Tạo Database](assets/tao_bang_database_moi.jpg)

### 3. Giải nén WordPress Core
1. Tải bản WordPress mới nhất tại [wordpress.org](https://wordpress.org/download/).
2. Giải nén file `.zip` vào thư mục: `C:\laragon\www\` (Hãy đảm bảo thư mục `www` trống hoặc xóa các file không liên quan).
3. Đảm bảo các file như `index.php`, `wp-admin/`, `wp-content/` nằm trực tiếp trong thư mục `www`.
   ![Cấu trúc thư mục WordPress](assets/giai_nen_core_wp.jpg)
4. Truy cập `http://localhost` để cài đặt WordPress:
   - Chọn ngôn ngữ và nhấn **Let's go**.
   - Điền thông tin kết nối Database như sau:
     - **Database Name:** `fss_db` (Tên bạn đã tạo ở Bước 2)
     - **Username:** `root`
     - **Password:** *(để trống)*
     - **Database Host:** `localhost`
     - **Table Prefix:** `wp_`
   ![Cấu hình WordPress Core](assets/config_web_wp_moi.jpg)
   - Nhấn **Submit** -> **Run the installation** để hoàn tất cài đặt WordPress cơ bản.

### 4. Import file .wpress bằng All-in-One WP Migration
Khi đã vào được giao diện quản trị WordPress (`wp-admin`):

1. **Cài đặt Plugin:** Vào **Plugins** -> **Add New**, tìm và cài đặt **All-in-One WP Migration**.
   ![Cài đặt All-in-One WP Migration](assets/cai_dat_plugin_allinone.jpg)
2. **Xóa giới hạn upload (nếu file .wpress lớn):** 
   - Cài đặt thêm plugin mở rộng **Unlimited Extension** (file `.zip` có sẵn trong thư mục dự án).
   ![Cài đặt Unlimited Extension](assets/cai_dat_plugin_allinone_unlimited.jpg)
3. **Tiến hành Import:**
   - Vào menu **All-in-One WP Migration** -> **Import**.
   - Chọn **Import From** -> **File** và chọn file backup có đuôi `.wpress`.
   - Khi hiện thông báo xác nhận, nhấn **TIẾP TỤC** (Proceed).
   ![Xác nhận Import](assets/import_file_wpress.jpg)
   - Chờ quá trình chạy xong, nhấn **HOÀN TẤT** (Close/Finish).
   ![Hoàn tất Import](assets/import_file_wpress_2.jpg)
4. **Hoàn tất:** Sau khi xong, hãy vào **Settings** -> **Permalinks** và nhấn **Save Changes** 2 lần để cập nhật đường dẫn.

---

## 🛠 XỬ LÝ LỖI THƯỜNG GẶP

### 1. Lỗi 404 khi vào các trang con (Sửa Permalinks)
Nếu bạn có thể vào trang chủ nhưng các trang con (Bài viết, Sản phẩm) đều báo lỗi 404:
- Truy cập vào **Dashboard** -> **Settings** -> **Permalinks**.
- Không cần thay đổi gì, chỉ cần cuộn xuống và nhấn **Save Changes** (nên nhấn 2 lần).
- Việc này sẽ yêu cầu WordPress tự động tạo lại file cấu hình `.htaccess`.

### 2. Cấu hình file .htaccess thủ công
Nếu bước trên vẫn không hiệu quả, hãy tạo/sửa file `.htaccess` nằm trực tiếp trong thư mục dự án (`C:\laragon\www\.htaccess`) với nội dung chuẩn:

```apache
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
# END WordPress
```

### 3. Lỗi AllowOverride (Apache)
Để file `.htaccess` hoạt động, Apache cần được cấu hình `AllowOverride All`. 
- Trong Laragon, thông thường cấu hình này đã được bật sẵn. 
- Nếu bạn tự cài đặt môi trường khác, hãy kiểm tra file cấu hình Apache (`httpd.conf`) và đảm bảo thư mục dự án có dòng:
  ```apache
  <Directory "C:/laragon/www/">
      AllowOverride All
      Require all granted
  </Directory>
  ```
  Sau đó khởi động lại Apache.
  ![Cấu hình AllowOverride All trong httpd.conf](assets/sua_httpd.conf.jpg)

---

## 🔐 THÔNG TIN ĐĂNG NHẬP (DEMO)

Sau khi khôi phục thành công, bạn có thể đăng nhập vào trang quản trị (`/wp-admin`) bằng tài khoản sau:
- **User/Email:** `info.hbweb@gmail.com`
- **Password:** `demo501.khoweb.top12345@`

---
> **Lưu ý:** Tài khoản đăng nhập website sau khi khôi phục sẽ luôn là tài khoản có trong bản backup.
