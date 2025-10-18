# User Story 8: Database

## Database Model là gì?
là một lớp (class) dùng để tương tác với bảng dữ liệu trong cơ sở dữ liệu (database). Mỗi model thường ánh xạ tới **một bảng** trong database, giúp lập trình viên:

- Thực hiện các truy vấn (SELECT, INSERT, UPDATE, DELETE) một cách dễ dàng mà không cần viết SQL thủ công.
- Quản lý **quan hệ** giữa các bảng (ví dụ: one-to-many, many-to-many, belongsTo...).
- Định nghĩa các **quy ước đặc biệt** như: tên bảng, khóa chính, timestamp.
- Tách biệt rõ ràng giữa **business logic** và **cấu trúc dữ liệu**, giúp mã nguồn dễ bảo trì.

### Model 1: User
```terminal
PS C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:model User
INFO  Model [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Models\User.php] created successfully.
```
```php
```
### Model 2: Movie
```terminal
PS C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:model Movie
INFO  Model [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Models\Movie.php] created successfully.
```
```php
```
### Model 3: Rating
```terminal
PS C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:model Rating
INFO  Model [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Models\Rating.php] created successfully.
```
```php
```
### Model 4: Comment
```terminal
PS C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:model Comment
INFO  Model [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Models\Comment.php] created successfully.
```
```php
```
### Model 5: Watchlist
```terminal
PS C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:model Watchlist
INFO  Model [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Models\Watchlist.php] created successfully.
```
```php
```
### Review
## User Story 9: Migration
### Khái niệm:
* Migration là cơ chế quản lý phiên bản (version control) cho schema cơ sở dữ liệu.
* Giúp định nghĩa, thay đổi cấu trúc bảng bằng PHP thay vì thủ công SQL, đảm bảo đồng bộ giữa môi trường dev/test/prod.
### Code (Thực hiện Migration)
```
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });
    }
```
### Review
## User Story 10: Eloquent ORM (Object-Relational Mapping)
### Khái niệm:
* Eloquent là ORM (Object-Relational Mapping) mặc định của Laravel, triển khai theo mô hình Active Record: mỗi model tương ứng một bản ghi (record) và chứa luôn logic thao tác trên chính nó.
### Code (Thực hiện ORM)
### Review

