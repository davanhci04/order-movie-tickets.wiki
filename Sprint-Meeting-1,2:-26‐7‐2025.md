# User Story 1: Giới thiệu PHP

## Mục tiêu
Hiểu tổng quan về ngôn ngữ **PHP**, nắm được **cú pháp cơ bản**, **cấu trúc điều khiển**, **hàm**, và **vai trò của PHP trong phát triển ứng dụng web**.

---

## 1.1. Giới thiệu PHP

**PHP (Hypertext Preprocessor)** là một ngôn ngữ lập trình **mã nguồn mở** được thiết kế đặc biệt cho **phát triển web** và có thể được nhúng trực tiếp vào mã HTML.  

### Đặc điểm nổi bật:
- Dễ học, dễ triển khai trên máy chủ web.  
- Tương thích cao với nhiều hệ điều hành như **Windows, Linux, macOS**.  
- Hỗ trợ hầu hết các **cơ sở dữ liệu phổ biến**: MySQL, PostgreSQL, MongoDB, v.v.  
- Có **cộng đồng lớn**, nhiều **framework mạnh mẽ** (Laravel, Symfony, CodeIgniter…).  
- Là **ngôn ngữ phía server (server-side scripting)**, giúp xử lý logic và tương tác với cơ sở dữ liệu trước khi gửi kết quả cho trình duyệt.  

### Ví dụ đầu tiên:
```php
<?php
  echo "Hello World!";
?>
```

## 1.2. Cú pháp PHP

### Cấu trúc cơ bản:
- Mã PHP được đặt trong cặp thẻ:
```php
<?php ... ?>
``` 
- Mỗi lệnh trong PHP kết thúc bằng dấu chấm phẩy (;).  
- Có thể nhúng PHP vào trong file HTML:
```html
<html>
<body>
  <h1><?php echo "Xin chào, PHP trong HTML!"; ?></h1>
</body>
</html>
``` 
### Biến và kiểu dữ liệu:
- Biến bắt đầu bằng ký tự $.
- PHP là **ngôn ngữ kiểu động** – không cần khai báo kiểu trước.
```php
<?php
  $ten = "Việt Anh";
  $tuoi = 21;
  $diem = 8.5;
  echo "Xin chào, tôi là $ten, $tuoi tuổi, điểm trung bình: $diem";
?>
``` 

## 1.3: Cấu trúc điều khiển

### Cấu trúc rẽ nhánh:
```php
if ($tuoi >= 18) {
    echo "Bạn đã đủ tuổi trưởng thành.";
} elseif ($tuoi >= 13) {
    echo "Bạn là thiếu niên.";
} else {
    echo "Bạn còn nhỏ.";
}
```
### Cấu trúc lặp:
```php
// Vòng lặp for
for ($i = 1; $i <= 5; $i++) {
    echo "Số: $i <br>";
}

// Vòng lặp while
$count = 1;
while ($count <= 3) {
    echo "Lặp lần thứ $count <br>";
    $count++;
}

// Vòng lặp foreach
$mang = ["PHP", "JavaScript", "Python"];
foreach ($mang as $ngonngu) {
    echo "Ngôn ngữ: $ngonngu <br>";
}
```

## 1.4: Hàm

### Khai báo và sử dụng hàm:
```php
<?php
function tong($a, $b) {
    return $a + $b;
}

echo "Tổng là: " . tong(5, 3);
?>
```
### Hàm có giá trị mặc định:
```php
function chao($ten = "bạn") {
    echo "Xin chào, $ten!";
}

chao();          // Kết quả: Xin chào, bạn!
chao("Việt Anh"); // Kết quả: Xin chào, Việt Anh!
```
### Hàm ẩn danh và arrow function:
```php
$tich = fn($x, $y) => $x * $y;
echo $tich(3, 4); // 12
```

## 1.5: Vai trò của PHP trong phát triển ứng dụng web

PHP đóng vai trò là **ngôn ngữ xử lý phía máy chủ (Server-side)** trong mô hình **Client–Server.**

### Vai trò chính:
1. **Xử lý logic nghiệp vụ** (business logic).
2. **Tương tác với cơ sở dữ liệu** (CRUD: Create, Read, Update, Delete).
3. **Quản lý phiên làm việc (session, cookie)** của người dùng.
4. **Sinh động nội dung web** – tạo ra HTML động thay vì trang tĩnh.
5. **Xử lý form và xác thực dữ liệu người dùng.**
6. **Tích hợp API, dịch vụ web, thanh toán, email, v.v.**

### Ví dụ quy trình:
1. Người dùng gửi yêu cầu qua trình duyệt (HTTP request).
2. Máy chủ chạy mã PHP, xử lý logic và truy xuất dữ liệu.
3. PHP trả về kết quả dưới dạng HTML, JSON hoặc XML.
4. Trình duyệt hiển thị kết quả cho người dùng.

# User Story 2: Giới thiệu Laravel

## Mục tiêu: 
Trang này giúp bạn nắm tổng quan về Laravel, kiến trúc, hệ sinh thái và khi nào nên sử dụng.

## Laravel là gì?
Laravel là một framework PHP hiện đại theo kiến trúc MVC giúp xây dựng ứng dụng web nhanh chóng, bảo trì tốt, và có hệ sinh thái phong phú. Laravel nổi bật nhờ cú pháp “expressive”, tập trung vào developer experience (DX), và các công cụ tích hợp sẵn cho hầu hết nhu cầu phổ biến.

### Điểm nổi bật
- Routing đơn giản, linh hoạt
- Eloquent ORM: làm việc với DB theo mô hình ActiveRecord, hỗ trợ quan hệ, scope, casting
- Blade Template: engine template nhẹ, bảo mật, dễ mở rộng
- Authentication & Authorization: sẵn sàng dùng, hỗ trợ policies/gates
- Validation mạnh mẽ, Form Request tách biệt
- Queue & Job: xử lý bất đồng bộ, retry, backoff
- Events & Listeners: hướng sự kiện, tách biệt logic
- Storage & Filesystem: local, S3, FTP… thông qua một API thống nhất
- Caching: hỗ trợ nhiều driver (file, redis, memcached…)
- Testing: PHPUnit/Pest tích hợp, helpers cho HTTP/Database
- Artisan CLI: scaffold, migrate, seed, key:generate…

### Kiến trúc cốt lõi
- MVC: Model (Eloquent), View (Blade), Controller (HTTP)
- Service Container: IoC container hỗ trợ dependency injection
- Service Providers: khởi động dịch vụ, binding vào container
- Middleware: xử lý trước/sau request (auth, throttle, cors…)
- Contracts & Facades: abstraction các dịch vụ + API tiện dụng
- Config & Environment: tách cấu hình theo `.env` và `config/*.php`

### Hệ sinh thái
- Laravel Breeze/Jetstream/Fortify: auth scaffolding
- Laravel Sanctum/Passport: API auth (token/jwt-like hoặc OAuth2)
- Laravel Horizon: dashboard cho queue (Redis)
- Laravel Telescope: debug/inspect request, query, log…
- Laravel Socialite: đăng nhập mạng xã hội
- Livewire/Inertia: xây dựng SPA/interactive UI theo hướng server-driven

### Lựa chọn phiên bản
- Dùng bản mới nhất ổn định (LTS nếu bạn cần vòng đời hỗ trợ dài)
- Kiểm tra yêu cầu PHP (ví dụ: Laravel 11 yêu cầu PHP 8.2+)
- Theo dõi changelog để biết breaking changes

### Thuật ngữ quan trọng
- Artisan: CLI của Laravel (`php artisan`)
- Eloquent: ORM của Laravel
- Migration/Seeder/Factory: quản lý schema, dữ liệu mẫu
- Facade: lớp tĩnh “giả” đại diện cho service trong container
- Policy/Gate: phân quyền
- Job/Queue: tác vụ nền
- Resource: chuẩn hóa output API
- Form Request: validate đầu vào tách khỏi controller

# User Story 3: Cài đặt môi trường phát triển Laravel

## Mục tiêu: 
Thiết lập nhanh môi trường dev để chạy được ứng dụng Laravel trên máy bạn theo 2 hướng:
- Native (PHP/Composer/Node)
- Docker (Laravel Sail)

## Yêu cầu hệ thống
- PHP: phiên bản phù hợp với bản Laravel (khuyến nghị PHP 8.2+)
  - Extensions thường dùng: OpenSSL, PDO, Mbstring, Tokenizer, XML, Ctype, JSON, BCMath, Fileinfo
- Composer: https://getcomposer.org/
- Node.js & npm: dùng cho Vite (build assets)
- Database: MySQL/MariaDB, PostgreSQL, SQLite, SQL Server (tùy chọn)
- Git
- Tùy chọn: Docker Desktop (nếu dùng Laravel Sail)

Kiểm tra nhanh:
```bash
php -v
composer -V
node -v && npm -v
```

## Cách 1: Dùng Laravel Sail (Docker)
Phù hợp khi không muốn cài PHP/DB cục bộ hoặc muốn môi trường đồng nhất.

1) Tạo project:
```bash
curl -s https://laravel.build/my-app | bash
cd my-app
```

2) Khởi động dịch vụ:
```bash
./vendor/bin/sail up -d
```

3) Cấu hình môi trường:
- Mặc định `.env` đã được tạo từ `.env.example`
- Cập nhật `APP_NAME`, `APP_URL` (thường là `http://localhost`)
- DB dùng service trong docker-compose (`DB_HOST=mysql`, `DB_PASSWORD=password` theo mặc định của Sail)

4) Sinh APP_KEY, migrate, seed:
```bash
./vendor/bin/sail php artisan key:generate
./vendor/bin/sail php artisan migrate --seed
```

5) Chạy app và assets:
- App: http://localhost
- Vite:
```bash
./vendor/bin/sail npm install
./vendor/bin/sail npm run dev
```

6) Liên kết storage:
```bash
./vendor/bin/sail php artisan storage:link
```

Dừng dịch vụ:
```bash
./vendor/bin/sail down
```

## Cách 2: Cài native (không Docker)
Phù hợp khi bạn đã có PHP/DB cục bộ.

1) Tạo project:
- Qua Composer:
```bash
composer create-project laravel/laravel my-app
cd my-app
```
- Hoặc Laravel Installer:
```bash
composer global require laravel/installer
laravel new my-app
cd my-app
```

2) Cấu hình `.env`:
- Tạo `.env` từ `.env.example` (nếu chưa có):
```bash
cp .env.example .env
```
- Cập nhật:
  - `APP_NAME`, `APP_URL=http://localhost:8000`
  - Kết nối DB:
    - MySQL: `DB_CONNECTION=mysql`, `DB_HOST=127.0.0.1`, `DB_PORT=3306`, `DB_DATABASE=laravel`, `DB_USERNAME=root`, `DB_PASSWORD=...`
    - PostgreSQL: `DB_CONNECTION=pgsql`, `DB_PORT=5432`, …
    - SQLite: tạo file `database/database.sqlite` và set `DB_CONNECTION=sqlite`

3) Sinh APP_KEY:
```bash
php artisan key:generate
```

4) Migrate & Seed:
```bash
php artisan migrate --seed
```

5) Chạy server dev:
```bash
php artisan serve
# Truy cập: http://127.0.0.1:8000
```

6) Cài & chạy Vite:
```bash
npm install
npm run dev
```

7) Liên kết storage:
```bash
php artisan storage:link
```

## Gợi ý cấu hình Web Server (tuỳ chọn)
- Nginx/Apache trỏ DocumentRoot tới thư mục `public/`
- Bật HTTPS cục bộ (mkcert/valet) cho trải nghiệm gần môi trường production

## Xdebug (tuỳ chọn)
- Cài extension Xdebug theo OS
- Cấu hình `xdebug.client_host`, `xdebug.mode=debug,develop` trong `php.ini`
- Tích hợp IDE (VS Code/PhpStorm) để debug breakpoints

## Troubleshooting
- Composer memory limit:
```bash
COMPOSER_MEMORY_LIMIT=-1 composer update
```
- Lỗi OpenSSL/SSL: cập nhật CA, PHP cURL
- Lỗi PDO: cài extension pdo_mysql/pdo_pgsql
- Cổng 80/8000 bận: đổi port hoặc tắt tiến trình chiếm dụng
- `.env` không đọc: đảm bảo file tồn tại, cache config đã xoá:
```bash
php artisan config:clear && php artisan cache:clear
```

## Checklist xác nhận
- Truy cập trang chủ app OK
- `php artisan migrate` chạy thành công
- `npm run dev` build assets OK và hiển thị giao diện
- `storage:link` tạo symlink thành công
- Log ghi vào `storage/logs/laravel.log`

Xem thêm: [Giới thiệu Laravel](./01-gioi-thieu-laravel.md), [Cấu trúc code Laravel](./03-cau-truc-code-laravel.md)

# User Story 4: Cấu trúc code Laravel
