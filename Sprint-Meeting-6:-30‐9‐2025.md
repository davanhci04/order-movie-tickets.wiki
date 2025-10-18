# User Story 13: Kết nối Aiven, Cloudinary và Deploy với Railway

## Kết nối Aiven (Database đám mây)

Dự án sử dụng **Aiven** làm dịch vụ database đám mây cho MySQL, thay vì database local. Aiven cung cấp database managed, scalable, bảo mật cao và dễ dàng tích hợp với Laravel.

### Tại sao dùng Aiven?

-   **Managed Service**: Không cần quản lý server database, Aiven tự động backup, scale và bảo mật.
-   **Scalability**: Dễ dàng nâng cấp plan khi ứng dụng phát triển.
-   **Security**: Hỗ trợ SSL, encryption, và tuân thủ GDPR.
-   **Integration**: Tích hợp dễ dàng với Laravel qua PDO.

### Quy trình kết nối chi tiết:

1. **Tạo instance MySQL trên Aiven**:

    - Đăng nhập Aiven console (https://console.aiven.io/).
    - Chọn "Create a new service" > MySQL.
    - Chọn plan (ví dụ: Startup-4 cho development, Business-4 cho production).
    - Chọn region gần nhất (ví dụ: eu-west-1 cho Europe).
    - Đặt tên service (ví dụ: davanhci).
    - Click "Create service". Aiven sẽ provision trong vài phút.

2. **Lấy thông tin kết nối**:

    - Sau khi tạo, vào tab "Overview" của service.
    - Sao chép thông tin:
        - Host: Ví dụ `mysql-XXXXXX-davanhci.aivencloud.com`
        - Port: 3306 (mặc định)
        - Username: Ví dụ `avnadmin`
        - Password: Sao chép từ "Service password" (hoặc tạo mới).
        - Database name: Ví dụ `defaultdb` hoặc custom.

3. **Cập nhật file .env**:
    - Trong dự án, tạo hoặc chỉnh sửa `.env` (cho local) hoặc `.env.production` (cho Railway).
    - Thêm cấu hình:

```env
DB_CONNECTION=mysql
DB_HOST=mysql-XXXXXX-davanhci.aivencloud.com
DB_PORT=3306
DB_DATABASE=defaultdb
DB_USERNAME=avnadmin
DB_PASSWORD=your-secure-password-here
```

4. **Chạy migration để tạo bảng**:

    - Trong terminal, chạy:
        ```bash
        php artisan migrate
        ```
    - Laravel sẽ kết nối Aiven qua PDO, tạo các bảng từ file migration (User, Movie, Rating, v.v.).
    - Nếu có lỗi SSL, Aiven hỗ trợ tự động; thêm `DB_SSL_MODE=require` nếu cần.

5. **Kiểm tra kết nối**:
    - Chạy `php artisan tinker` và test query:
        ```php
        DB::select('SELECT 1');
        ```
    - Hoặc truy cập ứng dụng và kiểm tra data từ database.

### Lưu ý bảo mật:

-   Sử dụng password mạnh, rotate định kỳ.
-   Enable SSL mode trong Aiven settings.
-   Trong production, sử dụng environment variables của Railway để tránh hardcode.

Trong dự án, Aiven đảm bảo database production bền vững, không phụ thuộc local, và hỗ trợ high availability.

### Sau khi kết nối thành công trên Aiven, cơ sở dữ liệu đã khởi tạo sẽ được hiển thị ở trạng thái `Running`:

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/66d7df7c-ea62-46ef-8c3f-5a05c833ed80" />

## Kết nối Cloudinary (Upload và quản lý ảnh)

Dự án sử dụng **Cloudinary** để upload poster phim, ảnh người dùng, và các media khác. Cloudinary là dịch vụ cloud chuyên xử lý ảnh/video, tối ưu hóa hiển thị, và hỗ trợ responsive.

### Tại sao dùng Cloudinary?

- Managed CDN: Ảnh được phân phối qua CDN, load nhanh toàn cầu.
- On-the-fly Transformations: Resize, crop, optimize mà không cần can thiệp local.
- Secure Upload: Hỗ trợ API Key và HTTPS.
- Integration Laravel: Có package cloudinary-labs/cloudinary-laravel hoặc SDK PHP.

### Quy trình kết nối Cloudinary:
1. Tạo tài khoản Cloudinary https://cloudinary.com/)
2. Lấy thông tin API:
Trong Cloudinary Dashboard → Settings → API, lấy:
- CLOUDINARY_CLOUD_NAME
- CLOUDINARY_API_KEY
- CLOUDINARY_API_SECRET
3. Cập nhật `.env`:
```env
CLOUDINARY_URL=cloudinary://API_KEY:API_SECRET@CLOUD_NAME
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```
4. Cài đặt package Laravel:
```bash
composer require cloudinary-labs/cloudinary-laravel
```
5. Cấu hình upload trong Laravel:
Ví dụ upload poster phim:
```php
use Cloudinary\Cloudinary;

$cloudinary = new Cloudinary([
    'cloud' => [
        'cloud_name' => env('CLOUDINARY_CLOUD_NAME'),
        'api_key'    => env('CLOUDINARY_API_KEY'),
        'api_secret' => env('CLOUDINARY_API_SECRET'),
    ],
]);

$uploadedFileUrl = $cloudinary->uploadApi()->upload($file->getRealPath(), [
    'folder' => 'movies/posters'
])['secure_url'];
```
Sau khi upload thành công, ảnh được lưu trên Cloudinary và trả về URL an toàn (HTTPS) để dùng trong app.

## Deploy với Railway

**Railway** là nền tảng deploy ứng dụng web serverless, hỗ trợ Laravel dễ dàng qua GitHub integration. Dự án được deploy trên Railway để tận dụng auto-scaling, zero-config, và tích hợp mượt mà.

### Tại sao dùng Railway?

-   **GitHub Integration**: Deploy tự động từ push code.
-   **Serverless**: Không quản lý server, Railway tự scale.
-   **Laravel Support**: Hỗ trợ PHP, Composer, và database external như Aiven.
-   **Security**: HTTPS tự động, environment isolation.

### Quy trình deploy chi tiết:

1. **Chuẩn bị dự án**:

    - Đảm bảo `composer.json` có dependencies đúng (Laravel, v.v.).
    - Tạo file `Profile` (tùy chọn, Railway tự detect Laravel):
        ```
        web: vendor/bin/heroku-php-apache2 public/
        ```
    - Commit và push code lên GitHub.

2. **Kết nối Railway**:

    - Đăng nhập Railway (https://railway.app/).
    - Click "New Project" > "Deploy from GitHub repo".
    - Chọn repository `order-movie-tickets`.
    - Railway sẽ clone và build tự động.

3. **Cấu hình Environment Variables**:

    - Trong Railway dashboard, vào tab "Variables" của project.
    - Thêm các biến từ `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=mysql-XXXXX-davanhci.d.aivencloud.com
DB_PORT=3306
DB_DATABASE=defaultdb
DB_USERNAME=avnadmin
DB_PASSWORD=db_password
CLOUDINARY_URL=cloudinary://<API_KEY>:<API_SECRET>@<CLOUD_NAME>
CLOUDINARY_CLOUD_NAME= your cloud name
CLOUDINARY_API_KEY= API Key
CLOUDINARY_API_SECRET= API Secret
APP_ENV=production
APP_DEBUG=false
APP_KEY=(chạy `php artisan key:generate --show` lấy key)
APP_URL=https://your-railway-app-url
```

    - Railway sẽ restart app sau khi update vars.

4. **Build và Deploy**:

    - Railway tự động chạy `composer install`, `php artisan migrate` (nếu cấu hình).
    - Theo dõi logs trong tab "Logs".
    - Nếu lỗi, check PHP version (Railway dùng PHP 8+), hoặc add `composer.json` scripts.

5. **Xử lý HTTPS và Proxies**:

    - Railway cung cấp HTTPS tự động.
    - Để tránh lỗi CSRF 419, thêm `TrustProxies` middleware (đã có trong dự án):
        - File `app/Http/Middleware/TrustProxies.php`:
            ```php
            protected $proxies = '*';  // Trust all proxies
            ```
    - Đăng ký trong `app/Http/Kernel.php`:
        ```php
        protected $middleware = [
            \App\Http\Middleware\TrustProxies::class,
            // ...
        ];
        ```

6. **Test và Monitor**:
    - Truy cập URL Railway để test app.
    - Kiểm tra database connection qua Aiven.
    - Monitor trong Railway dashboard: CPU, memory, logs.
    - Scale nếu cần (Railway hỗ trợ horizontal scaling).

### Sau khi kết nối với Railway thành công, trang dashboard của Railway sẽ hiển thị như sau:

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/14bba58f-de93-4d70-a11b-ffb2f199bb31" />


### Lưu ý:

-   **Cost**: Railway free tier cho small apps, upgrade cho production.
-   **Rollback**: Dễ rollback qua Git commits.
-   **CI/CD**: Tích hợp với GitHub Actions nếu cần custom build.

Trong dự án, Railway + Aiven tạo hệ thống production ổn định, bảo mật, và dễ maintain.