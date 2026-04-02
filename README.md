# 📖 HƯỚNG DẪN CÀI ĐẶT WEBSITE WORDPRESS TỪ FILE BACKUP

> **Dành cho người mới bắt đầu** — Hướng dẫn từng bước cài đặt website WordPress trên máy tính cá nhân sử dụng Laragon.

---

## 📋 MỤC LỤC

1. [Yêu cầu chuẩn bị](#-1-yêu-cầu-chuẩn-bị)
2. [Cài đặt Laragon](#-2-cài-đặt-laragon)
3. [Khởi động Laragon](#-3-khởi-động-laragon)
4. [Tạo Database (Cơ sở dữ liệu)](#-4-tạo-database-cơ-sở-dữ-liệu)
5. [Import file SQL vào Database](#-5-import-file-sql-vào-database)
6. [Cài đặt source WordPress](#-6-cài-đặt-source-wordpress)
7. [Tạo file wp-config.php](#-7-tạo-file-wp-configphp)
8. [Cập nhật URL website](#-8-cập-nhật-url-website)
9. [Khôi phục dữ liệu từ file .wpress (Tùy chọn)](#-9-khôi-phục-dữ-liệu-từ-file-wpress-tùy-chọn)
10. [Truy cập website](#-10-truy-cập-website)
11. [Xử lý lỗi thường gặp](#-11-xử-lý-lỗi-thường-gặp)

---

## 📦 1. YÊU CẦU CHUẨN BỊ

### Phần cứng
- Máy tính chạy **Windows 10/11** (64-bit)
- RAM tối thiểu **4GB** (khuyến nghị 8GB)
- Ổ cứng còn trống ít nhất **5GB**

### Phần mềm cần tải
| Phần mềm | Link tải | Ghi chú |
|-----------|----------|---------|
| Laragon Full | [https://laragon.org/download/](https://laragon.org/download/) | Chọn bản **Laragon Full** (bao gồm Apache, MySQL, PHP) |
| 7-Zip (nếu chưa có) | [https://www.7-zip.org/](https://www.7-zip.org/) | Để giải nén file nếu cần |

### 🔗 Link tải Source Dữ Liệu (Google Drive)
Bạn có thể tải toàn bộ các file cần thiết tại đây:
[Link Google Drive](https://drive.google.com/drive/u/1/folders/1LgUATtpHgYfs_7r5t9QKohbnP9KzQw93)

**Các file có trong link:**
1. `wordpress-6.x.x.zip` — Core WordPress (mã nguồn sạch).
2. `demo_fss501.sql` — File cơ sở dữ liệu (~491MB).
3. `fssdemo-....wpress` — File backup website (~1.6GB).
4. `all-in-one-wp-migration-unlimited-extension-zip` — Plugin mở rộng để xóa giới hạn import.

### File dữ liệu có sẵn
Sau khi tải về, hãy sắp xếp vào thư mục source như sau:
- 📁 `Source_All_In_One/` — Chứa file backup `.wpress` (~1.6GB)
- 📁 `database/` — Chứa file database SQL (~491MB)
- 📁 `plugins/` — Chứa plugin `all-in-one-wp-migration-unlimited-extension` (v2.83)
- 📦 `wordpress-6.9.4.zip` — File core WordPress (theo bản bạn có)

---

## 🔧 2. CÀI ĐẶT LARAGON

### Bước 2.1: Tải Laragon
1. Truy cập [https://laragon.org/download/](https://laragon.org/download/)
2. Nhấn nút **Download** bản **Laragon Full** (khoảng 180MB)
3. Chờ tải xong

### Bước 2.2: Cài đặt Laragon
1. **Chạy file** `laragon-wamp.exe` vừa tải về
2. Chọn ngôn ngữ → **English** → nhấn **OK**
3. Chọn thư mục cài đặt → giữ mặc định `C:\laragon` → nhấn **Next**

   > ⚠️ **QUAN TRỌNG**: Nên giữ đường dẫn mặc định `C:\laragon`. Nếu đổi đường dẫn khác, hãy nhớ đường dẫn đó vì sẽ cần dùng sau này.

4. Các tùy chọn cài đặt → **giữ nguyên mặc định** → nhấn **Next**
5. Nhấn **Install** → chờ cài đặt hoàn tất
6. Nhấn **Finish**

### Bước 2.3: Kiểm tra sau cài đặt
Sau khi cài xong, kiểm tra thư mục `C:\laragon\www\` đã tồn tại — đây là nơi chứa các website.

---

## 🚀 3. KHỞI ĐỘNG LARAGON

1. Mở **Laragon** từ Desktop hoặc Start Menu
2. Nhấn nút **Start All** (nút lớn màu xanh lá ở giữa cửa sổ Laragon)

   ```
   ┌─────────────────────────────────┐
   │          LARAGON                │
   │                                 │
   │      [ 🟢 Start All ]          │
   │                                 │
   │  Apache ●  MySQL ●  PHP 8.x    │
   └─────────────────────────────────┘
   ```

3. Chờ đến khi cả **Apache** và **MySQL** đều chuyển sang ✅ (chấm xanh)
4. Kiểm tra: Mở trình duyệt → nhập `http://localhost` → nếu thấy trang Laragon là thành công

   > 💡 **Mẹo**: Nếu lần đầu chạy, Windows có thể hỏi cho phép tường lửa → nhấn **Allow access** / **Cho phép**.

---

## 🗄️ 4. TẠO DATABASE (CƠ SỞ DỮ LIỆU)

### Cách 1: Tạo qua HeidiSQL (Đi kèm Laragon — KHUYÊN DÙNG)

1. Trong cửa sổ Laragon → nhấn nút **Database** (ở thanh ngang phía dưới)
2. Cửa sổ **HeidiSQL** sẽ mở ra
3. Nhấn **Open** (hoặc **Mở**) để kết nối đến MySQL

   > Thông tin kết nối mặc định:
   > - **Hostname**: `127.0.0.1`
   > - **User**: `root`
   > - **Password**: _(để trống)_
   > - **Port**: `3306`

4. Sau khi kết nối thành công, **chuột phải** vào panel bên trái → chọn **Create new** → **Database**
5. Nhập tên database: **`demo_fss501`**
6. Collation chọn: **`utf8mb4_unicode_ci`**
7. Nhấn **OK**

### Cách 2: Tạo qua phpMyAdmin

1. Mở trình duyệt → truy cập: `http://localhost/phpmyadmin`

   > Nếu chưa có phpMyAdmin, xem phần [Cài thêm phpMyAdmin](#cài-thêm-phpmyadmin-nếu-chưa-có) ở cuối tài liệu.

2. Đăng nhập:
   - **Username**: `root`
   - **Password**: _(để trống)_
3. Click tab **Databases** (Cơ sở dữ liệu) ở trên cùng
4. Ở ô **Create database**:
   - Nhập tên: **`demo_fss501`**
   - Chọn Collation: **`utf8mb4_unicode_ci`**
5. Nhấn nút **Create** (Tạo)

   ```
   ✅ Database "demo_fss501" đã được tạo thành công!
   ```

---

## 📥 5. IMPORT FILE SQL VÀO DATABASE

> ⚠️ **LƯU Ý**: File SQL có dung lượng ~491MB, khá lớn. phpMyAdmin có giới hạn upload mặc định. Nên dùng HeidiSQL hoặc command line để import.

### Cách 1: Import qua HeidiSQL (KHUYÊN DÙNG cho file lớn)

1. Mở **HeidiSQL** (nút **Database** trong Laragon)
2. Kết nối vào MySQL (nhấn **Open**)
3. Ở panel bên trái → click chọn database **`demo_fss501`**
4. Vào menu **File** → **Run SQL file...** (hoặc nhấn tổ hợp phím `Ctrl + Shift + O`)
5. Duyệt đến file: `C:\laragon\www\FSS\database\demo_fss501.sql`

   > Nếu source nằm ở thư mục khác, hãy duyệt đến đúng vị trí chứa file `demo_fss501.sql`

6. Chọn **Encoding**: `UTF-8`
7. Nhấn **Open** → chờ import hoàn tất

   > ⏳ Quá trình này có thể mất **5-15 phút** tùy cấu hình máy. Hãy kiên nhẫn chờ!

8. Khi xong, ở panel bên trái → nhấn **F5** để refresh → sẽ thấy nhiều bảng (tables) với tiền tố `wpz_`

### Cách 2: Import qua Command Line (Nhanh nhất)

1. Mở **Terminal** trong Laragon (nhấn nút **Terminal** trong cửa sổ Laragon)
2. Chạy lệnh sau:

   ```bash
   mysql -u root demo_fss501 < C:\laragon\www\FSS\database\demo_fss501.sql
   ```

3. Chờ cho đến khi lệnh hoàn tất (con trỏ quay lại dấu nhắc lệnh `>`)

   > ⏳ Quá trình này có thể mất **3-10 phút** tùy cấu hình máy.

### Cách 3: Import qua phpMyAdmin (Chỉ cho file nhỏ < 50MB)

> ⚠️ **KHÔNG KHUYÊN DÙNG** cho file lớn 491MB. Cần tăng giới hạn upload. Xem phần [Tăng giới hạn upload phpMyAdmin](#tăng-giới-hạn-upload-phpmyadmin) nếu muốn dùng cách này.

1. Mở `http://localhost/phpmyadmin`
2. Click vào database **`demo_fss501`** ở bên trái
3. Click tab **Import** (Nhập)
4. Nhấn **Choose File** → chọn file `demo_fss501.sql`
5. Giữ nguyên các tùy chọn mặc định → nhấn **Go** (Thực hiện)

### ✅ Kiểm tra import thành công

Sau khi import, kiểm tra trong HeidiSQL hoặc phpMyAdmin:
- Database `demo_fss501` phải có nhiều bảng (tables)
- Các bảng bắt đầu bằng tiền tố **`wpz_`** (ví dụ: `wpz_posts`, `wpz_options`, `wpz_users`...)

---

## 📂 6. GIẢI NÉN CORE WORDPRESS

Nếu bạn bắt đầu từ file ZIP (ví dụ `wordpress-6.9.4.zip`), hãy làm theo các bước sau:

### Bước 6.1: Chuẩn bị thư mục
1. Vào thư mục `C:\laragon\www\`
2. Tạo thư mục tên **`FSS`** (nếu chưa có).

### Bước 6.2: Giải nén Core
1. Click chuột phải vào file `wordpress-6.9.4.zip` → Chọn **7-Zip** → **Extract files...** (Giải nén tập tin...)
2. Chọn đường dẫn giải nén đến: `C:\laragon\www\FSS\`
3. **LƯU Ý QUAN TRỌNG**: Sau khi giải nén, nếu thấy thư mục `C:\laragon\www\FSS\wordpress\`, hãy vào bên trong đó, **cắt (Cut)** toàn bộ file và thư mục con rồi **dán (Paste)** ngược lại ra thư mục `C:\laragon\www\FSS\`.

   > Mục tiêu là các file `index.php`, `wp-admin/`, `wp-content/` phải nằm trực tiếp trong `C:\laragon\www\FSS\`.

### Bước 6.3: Kiểm tra cấu trúc thư mục
Đảm bảo trong `C:\laragon\www\FSS\` có các file/thư mục sau:
- ✅ `index.php`
- ✅ `wp-admin/`
- ✅ `wp-content/`
- ✅ `wp-includes/`
- ✅ `wp-config-sample.php`

---

## ⚙️ 7. TẠO FILE WP-CONFIG.PHP

Đây là bước **RẤT QUAN TRỌNG** — file này chứa thông tin kết nối database.

### Bước 7.1: Tạo file cấu hình

1. Vào thư mục `C:\laragon\www\FSS\`
2. **Copy** file `wp-config-sample.php`
3. **Đổi tên** bản copy thành `wp-config.php`

   > Hoặc: Chuột phải vào `wp-config-sample.php` → **Copy** → **Paste** tại cùng thư mục → Đổi tên thành `wp-config.php`

### Bước 7.2: Chỉnh sửa file wp-config.php

1. Mở file `wp-config.php` bằng **Notepad** hoặc **Notepad++** (khuyên dùng)

   > Chuột phải vào file → **Open with** → chọn **Notepad** (hoặc Notepad++)

2. Tìm và **sửa các dòng sau**:

#### 🔹 Thông tin Database (khoảng dòng 23-38)

**Tìm:**
```php
define( 'DB_NAME', 'database_name_here' );
```
**Sửa thành:**
```php
define( 'DB_NAME', 'demo_fss501' );
```

---

**Tìm:**
```php
define( 'DB_USER', 'username_here' );
```
**Sửa thành:**
```php
define( 'DB_USER', 'root' );
```

---

**Tìm:**
```php
define( 'DB_PASSWORD', 'password_here' );
```
**Sửa thành:**
```php
define( 'DB_PASSWORD', '' );
```
> ⚠️ Để **trống** giữa hai dấu nháy đơn `''` vì Laragon mặc định không đặt mật khẩu cho MySQL.

---

**Tìm:**
```php
define( 'DB_HOST', 'localhost' );
```
**Giữ nguyên** — không cần sửa.

---

**Tìm:**
```php
define( 'DB_CHARSET', 'utf8mb4' );
```
**Giữ nguyên** — không cần sửa.

#### 🔹 Table Prefix (khoảng dòng 74)

**Tìm:**
```php
$table_prefix = 'wp_';
```
**Sửa thành:**
```php
$table_prefix = 'wpz_';
```

> ⚠️ **RẤT QUAN TRỌNG**: Tiền tố bảng trong database là `wpz_`, PHẢI sửa cho khớp, nếu không website sẽ báo lỗi "cần cài đặt lại".

#### 🔹 Thêm dòng Debug (tùy chọn — hữu ích khi gặp lỗi)

**Tìm:**
```php
define( 'WP_DEBUG', false );
```
**Có thể sửa thành** (nếu cần debug):
```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
```

### Bước 7.3: Lưu file

Nhấn **Ctrl + S** để lưu file `wp-config.php`.

---

## 🔗 8. CẬP NHẬT URL WEBSITE

Database gốc chứa URL `https://demo_fss501.khoweb.top`. Ta cần đổi thành URL local.

### Bước 8.1: Xác định URL local

URL website trên máy local sẽ là: **`http://FSS.test`** (Laragon tự tạo) hoặc **`http://localhost/FSS`**

> 💡 **Laragon tự động tạo Pretty URL**: Nếu bạn đặt thư mục tên `FSS` trong `C:\laragon\www\`, Laragon sẽ tự tạo URL `http://FSS.test`. Để kích hoạt tính năng này:
> 1. Trong Laragon → chuột phải vào cửa sổ → **Preferences** → tab **General**
> 2. Tick chọn **Auto virtual hosts** ☑️
> 3. Nhấn **OK** → Restart Laragon (nhấn **Stop All** rồi **Start All**)

### Bước 8.2: Cập nhật URL trong Database

#### Cách nhanh nhất: Thêm vào wp-config.php

Mở file `wp-config.php` và thêm 2 dòng này **NGAY SAU** dòng `define( 'DB_COLLATE', '' );`:

```php
define( 'WP_HOME', 'http://FSS.test' );
define( 'WP_SITEURL', 'http://FSS.test' );
```

> 📝 **Nếu không dùng Pretty URL**, thay thành:
> ```php
> define( 'WP_HOME', 'http://localhost/FSS' );
> define( 'WP_SITEURL', 'http://localhost/FSS' );
> ```

#### Cách thay thế: Cập nhật trực tiếp trong Database (qua HeidiSQL)

1. Mở **HeidiSQL** → Kết nối MySQL
2. Click chọn database **`demo_fss501`** ở bên trái
3. Click tab **Query** (ở trên)
4. Nhập câu lệnh SQL sau:

```sql
UPDATE wpz_options SET option_value = 'http://FSS.test' WHERE option_name = 'siteurl';
UPDATE wpz_options SET option_value = 'http://FSS.test' WHERE option_name = 'home';
```

> 📝 **Nếu dùng `localhost/FSS`**, thay `http://FSS.test` thành `http://localhost/FSS`

5. Nhấn nút ▶️ **Run** (hoặc F9) để thực thi
6. Phải thấy thông báo "2 row(s) affected" → thành công

### Bước 8.3: Thay thế URL trong toàn bộ Database (KHUYÊN LÀM)

Để tất cả link trong bài viết, hình ảnh, menu... đều hoạt động, cần thay thế URL cũ trong toàn bộ database.

#### Sử dụng plugin Better Search Replace

1. Tải plugin: [https://wordpress.org/plugins/better-search-replace/](https://wordpress.org/plugins/better-search-replace/)
2. Giải nén vào `C:\laragon\www\FSS\wp-content\plugins\`
3. Đăng nhập WordPress Admin → **Plugins** → **Activate** plugin Better Search Replace
4. Vào **Tools** → **Better Search Replace**
5. Thiết lập:
   - **Search for**: `https://demo_fss501.khoweb.top`
   - **Replace with**: `http://FSS.test` (hoặc `http://localhost/FSS`)
   - **Select tables**: Chọn **tất cả** bảng (Ctrl + A)
   - **Run as dry run**: ☑️ Tick để chạy thử trước
6. Nhấn **Run Search/Replace** → xem kết quả
7. Nếu kết quả OK → **bỏ tick** "Run as dry run" → nhấn **Run Search/Replace** lần nữa

---

## 📦 9. KHÔI PHỤC DỮ LIỆU TỪ FILE .WPRESS (TÙY CHỌN)

> 💡 **KHI NÀO CẦN BƯỚC NÀY?**
> - Nếu source WordPress đã đầy đủ (đã có thư mục `wp-content/themes`, `wp-content/plugins`, `wp-content/uploads` với dữ liệu) → **BỎ QUA** bước này.
> - Nếu `wp-content/` trống hoặc thiếu dữ liệu → cần import file `.wpress` để khôi phục themes, plugins, và media.

### File .wpress là gì?

File `.wpress` là file backup được tạo bởi plugin **All-in-One WP Migration**. Nó chứa:
- Themes (giao diện)
- Plugins
- Media/Uploads (hình ảnh, video)
- Database (nhưng ta đã import riêng ở bước 5)

### Cách import file .wpress

#### Bước 9.1: Cài đặt Plugin All-in-One WP Migration (Bản gốc)
1. Truy cập WordPress Admin: `http://FSS.test/wp-admin`
2. Vào **Plugins** → **Add New** → Tìm **"All-in-One WP Migration"**
3. Nhấn **Install Now** → Sau đó nhấn **Activate**.

#### Bước 9.2: Cài đặt Plugin Unlimited Extension (v2.83)
> 💡 Đây là phần quan trọng nhất để bạn có thể import file 1.6GB mà không bị giới hạn.

1. Vào **Plugins** → **Add New** → **Upload Plugin**.
2. Chọn file `all-in-one-wp-migration-unlimited-extension.zip` (bạn đã tải từ Drive).
3. Nhấn **Install Now** → Sau đó nhấn **Activate**.
4. Sau khi cài xong, bạn sẽ thấy thông báo giới hạn upload đã tăng lên **Unlimited** (Vô hạn).

#### Bước 9.3: Tăng giới hạn upload (Dự phòng)
> 💡 Nếu bạn đã cài **Unlimited Extension** ở bước 9.2, bạn thường không cần làm bước này. Tuy nhiên, nếu vẫn gặp lỗi "File is too large", hãy thực hiện:

1. Tìm file `php.ini` của Laragon:
   - Đường dẫn thường là: `C:\laragon\bin\php\php-8.x.x\php.ini`
   - Hoặc: Trong Laragon → chuột phải → **PHP** → **php.ini**

2. Mở file `php.ini` bằng Notepad/Notepad++

3. Tìm và sửa các giá trị sau:
   ```ini
   upload_max_filesize = 2048M
   post_max_size = 2048M
   memory_limit = 512M
   max_execution_time = 600
   max_input_time = 600
   ```

4. **Lưu file** → **Restart Laragon** (Stop All → Start All).

5. Ngoài ra cần thêm đoạn code sau vào file `.htaccess` trong thư mục `C:\laragon\www\FSS\`:
   ```apache
   php_value upload_max_filesize 2048M
   php_value post_max_size 2048M
   php_value memory_limit 512M
   php_value max_execution_time 600
   php_value max_input_time 600
   ```

#### Bước 9.4: Tăng giới hạn cho plugin All-in-One WP Migration (Dự phòng)
Mở file `C:\laragon\www\FSS\wp-content\plugins\all-in-one-wp-migration\constants.php`

Tìm dòng:
```php
define( 'AI1WM_MAX_FILE_SIZE', 2 << 28 );
```
Sửa thành:
```php
define( 'AI1WM_MAX_FILE_SIZE', 536870912 * 4 );
```

#### Bước 9.5: Import file .wpress
1. Trong WordPress Admin → **All-in-One WP Migration** → **Import**.
2. Nhấn **Import From** → chọn **File**.
3. Duyệt đến file `.wpress` trong thư mục `Source_All_In_One`.
4. Chờ quá trình upload và import hoàn tất.

   > ⏳ Với file 1.6GB, quá trình này có thể mất **10-30 phút**.

5. Khi hoàn tất → nhấn **Finish** hoặc **Close**.

> ⚠️ **CHÚ Ý QUAN TRỌNG**: Sau khi import file `.wpress`, database sẽ bị **GHI ĐÈ**. Bạn sẽ cần:
> - Đăng nhập lại WordPress Admin
> - Cập nhật lại URL trong database (lặp lại Bước 8)
> - Cập nhật Permalinks: **Settings** → **Permalinks** → nhấn **Save Changes**

---

## 🌐 10. TRUY CẬP WEBSITE

### Truy cập trang chủ
- URL: **`http://FSS.test`** hoặc **`http://localhost/FSS`**

### Truy cập trang quản trị (Admin)
- URL: **`http://FSS.test/wp-admin`** hoặc **`http://localhost/FSS/wp-admin`**
- Đăng nhập bằng tài khoản WordPress trong database

### Sau khi đăng nhập thành công

1. **Cập nhật Permalinks**:
   - Vào **Settings** → **Permalinks**
   - Nhấn **Save Changes** (không cần thay đổi gì, chỉ cần nhấn Save)
   - Việc này giúp tái tạo file `.htaccess` và sửa lỗi 404

2. **Kiểm tra website**:
   - Xem trang chủ có hiển thị đúng không
   - Kiểm tra các trang con
   - Kiểm tra hình ảnh có load được không

---

## 🔧 11. XỬ LÝ LỖI THƯỜNG GẶP

### ❌ Lỗi "Error establishing a database connection"

**Nguyên nhân**: Thông tin kết nối database sai.

**Cách sửa**:
1. Kiểm tra file `wp-config.php`:
   - `DB_NAME` phải là `demo_fss501`
   - `DB_USER` phải là `root`
   - `DB_PASSWORD` phải là `''` (trống)
   - `DB_HOST` phải là `localhost`
2. Kiểm tra MySQL đã chạy (đèn xanh trong Laragon)
3. Kiểm tra database `demo_fss501` đã tồn tại

---

### ❌ Lỗi trang trắng (White Screen of Death)

**Cách sửa**:
1. Bật debug trong `wp-config.php`:
   ```php
   define( 'WP_DEBUG', true );
   define( 'WP_DEBUG_DISPLAY', true );
   ```
2. Refresh trang → đọc thông báo lỗi
3. Thường do thiếu plugin hoặc theme → cài lại từ file `.wpress`

---

### ❌ Lỗi 404 trên tất cả các trang (trừ trang chủ)

**Cách sửa**:
1. Vào **WordPress Admin** → **Settings** → **Permalinks**
2. Nhấn **Save Changes**
3. Kiểm tra file `.htaccess` trong `C:\laragon\www\FSS\` có nội dung:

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

---

### ❌ Lỗi "Your PHP installation appears to be missing the MySQL extension"

**Cách sửa**:
1. Laragon → nhấn chuột phải → **PHP** → **Extensions**
2. Tick chọn **mysqli** và **pdo_mysql**
3. Restart Laragon

---

### ❌ Hình ảnh không hiển thị

**Nguyên nhân**: URL trong database vẫn trỏ về domain cũ.

**Cách sửa**:
- Dùng plugin **Better Search Replace** (xem Bước 8.3)
- Tìm: `https://demo_fss501.khoweb.top`
- Thay bằng: `http://FSS.test` hoặc `http://localhost/FSS`

---

### ❌ Không biết mật khẩu WordPress Admin

<a id="reset-mật-khẩu-wordpress"></a>

**Cách reset mật khẩu**:

1. Mở **HeidiSQL** (nút Database trong Laragon)
2. Chọn database `demo_fss501` → chạy câu lệnh SQL:

```sql
UPDATE wpz_users SET user_pass = MD5('matkhaumoi123') WHERE user_login = 'admin';
```

> Thay `admin` bằng tên đăng nhập thật (nếu khác).
> Thay `matkhaumoi123` bằng mật khẩu bạn muốn đặt.

3. Nếu không biết username, chạy lệnh này trước để xem:

```sql
SELECT user_login, user_email FROM wpz_users;
```

4. Đăng nhập lại với mật khẩu mới

---

### ❌ Lỗi import SQL: "Unknown storage engine 'InnoDB'"

**Cách sửa**:
1. Mở file `demo_fss501.sql` bằng Notepad++ (hoặc text editor hỗ trợ file lớn)
2. Dùng **Find & Replace** (Ctrl + H):
   - Tìm: `ENGINE=InnoDB`
   - Thay bằng: `ENGINE=MyISAM`
3. Lưu file → import lại

---

### Tăng giới hạn upload phpMyAdmin

<a id="tăng-giới-hạn-upload-phpmyadmin"></a>

Nếu muốn dùng phpMyAdmin để import file SQL lớn:

1. Mở file `php.ini`: Laragon → chuột phải → **PHP** → **php.ini**
2. Sửa:
   ```ini
   upload_max_filesize = 1024M
   post_max_size = 1024M
   max_execution_time = 600
   max_input_time = 600
   memory_limit = 512M
   ```
3. Restart Laragon

---

### Cài thêm phpMyAdmin (nếu chưa có)

<a id="cài-thêm-phpmyadmin-nếu-chưa-có"></a>

1. Tải phpMyAdmin: [https://www.phpmyadmin.net/downloads/](https://www.phpmyadmin.net/downloads/)
2. Giải nén vào `C:\laragon\etc\apps\phpMyAdmin\`
3. Restart Laragon
4. Truy cập: `http://localhost/phpmyadmin`

---

## 📋 TÓM TẮT CÁC BƯỚC CHÍNH

```
┌──────────────────────────────────────────────────────────────┐
│  TỔNG QUAN QUY TRÌNH CÀI ĐẶT                                │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. ✅ Cài đặt Laragon                                       │
│  2. ✅ Khởi động Apache + MySQL                              │
│  3. ✅ Tạo database "demo_fss501"                            │
│  4. ✅ Import file demo_fss501.sql                           │
│  5. ✅ Copy source WordPress vào C:\laragon\www\FSS\         │
│  6. ✅ Tạo wp-config.php (table_prefix = 'wpz_')            │
│  7. ✅ Cập nhật URL (siteurl + home)                         │
│  8. ✅ Import file .wpress (nếu cần thêm dữ liệu)          │
│  9. ✅ Truy cập http://FSS.test → Hoàn tất!                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 📞 THÔNG TIN HỖ TRỢ

- **Laragon Documentation**: [https://laragon.org/docs/](https://laragon.org/docs/)
- **WordPress Codex**: [https://codex.wordpress.org/](https://codex.wordpress.org/)
- **All-in-One WP Migration**: [https://wordpress.org/plugins/all-in-one-wp-migration/](https://wordpress.org/plugins/all-in-one-wp-migration/)

---

> 📅 *Tài liệu được tạo ngày: 02/04/2026*
> 
> 💾 *Thông tin source:*
> - Database: `demo_fss501.sql` (~491MB)
> - Backup: `fssdemo-khoweb-top-20260302-155440-pky9t7kz5db4.wpress` (~1.6GB)
> - Table prefix: `wpz_`
> - URL gốc: `https://demo_fss501.khoweb.top`
