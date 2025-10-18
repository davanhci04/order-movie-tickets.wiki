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

# User Story 4: Cấu trúc code Laravel

## Mục tiêu:
Hiểu thư mục, luồng xử lý request, các thành phần chính, và gợi ý tổ chức code dễ bảo trì.

## Tổng quan thư mục
- app/
  - Http/
    - Controllers/: Controller xử lý request
    - Middleware/: Lọc request/response
    - Requests/: Form Request để validate
  - Models/: Eloquent models
  - Policies/, Providers/, Jobs/, Events/, Listeners/, Notifications/
- bootstrap/: bootstrapping, cache framework
- config/: file cấu hình theo component
- database/
  - migrations/, seeders/, factories/
- public/: entrypoint web (index.php), assets build
- resources/
  - views/ (Blade), js/, css/, lang/
- routes/
  - web.php (route web), api.php (API), console.php (CLI), channels.php (broadcast)
- storage/
  - app/, framework/, logs/
- tests/
  - Feature/, Unit/
- vendor/: dependencies (Composer)

## Luồng request
Client -> routes (web/api) -> middleware -> controller -> service (nếu có) -> model/DB -> response (view/json)
- Validation nên tách sang Form Request
- Dùng Route Model Binding để lấy model theo ID/slug
- Trả về View (Blade) hoặc JSON (API Resource)

## Routes
- web.php: session, cookies, CSRF
- api.php: stateless, thường prefix /api
Ví dụ:
```php
// routes/web.php
use App\Http\Controllers\PostController;

Route::get('/', fn () => view('welcome'));
Route::resource('posts', PostController::class);

// routes/api.php
use App\Http\Controllers\Api\PostApiController;

Route::apiResource('posts', PostApiController::class);
```

Route Model Binding:
```php
// routes/web.php
Route::get('/posts/{post}', [PostController::class, 'show']);
```
```php
// app/Http/Controllers/PostController.php
public function show(\App\Models\Post $post) {
    return view('posts.show', compact('post'));
}
```

## Controller, Form Request, Validation
Tách validation khỏi controller:
```php
// app/Http/Requests/StorePostRequest.php
class StorePostRequest extends FormRequest {
    public function rules() {
        return [
            'title' => ['required','string','max:255'],
            'body'  => ['required','string'],
        ];
    }
}
```
```php
// app/Http/Controllers/PostController.php
public function store(StorePostRequest $request) {
    $post = Post::create($request->validated());
    return redirect()->route('posts.show', $post);
}
```

## Models & Eloquent
Model đại diện bảng, định nghĩa fillable, cast, quan hệ:
```php
// app/Models/Post.php
class Post extends Model {
    protected $fillable = ['title','body','user_id'];

    public function author() {
        return $this->belongsTo(User::class, 'user_id');
    }

    public function comments() {
        return $this->hasMany(Comment::class);
    }
}
```

Scopes & accessor/mutator:
```php
public function scopePublished($query) {
    return $query->whereNotNull('published_at');
}

protected function title(): Attribute {
    return Attribute::make(
        get: fn ($value) => ucfirst($value),
    );
}
```

## Migration/Seeder/Factory
- Migration: thay đổi schema có thể versioning
- Seeder: đổ dữ liệu mẫu
- Factory: tạo dữ liệu giả cho test/seeding

Ví dụ migration:
```php
// database/migrations/xxxx_xx_xx_create_posts_table.php
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('title');
    $table->text('body');
    $table->timestamp('published_at')->nullable();
    $table->timestamps();
});
```

## Blade & Views
Blade giúp tái sử dụng layout, component:
```php
// resources/views/layouts/app.blade.php
<!doctype html>
<html>
  <head>
    <title>@yield('title','App')</title>
    @vite(['resources/js/app.js','resources/css/app.css'])
  </head>
  <body>
    @include('partials.nav')
    <main class="container">
      @yield('content')
    </main>
  </body>
</html>
```
```php
// resources/views/posts/index.blade.php
@extends('layouts.app')

@section('title','Danh sách bài viết')

@section('content')
  <h1>Bài viết</h1>
  @foreach($posts as $post)
    <a href="{{ route('posts.show',$post) }}">{{ $post->title }}</a>
  @endforeach
@endsection
```

## Service Layer & Repository (tuỳ chọn)
Khi logic phức tạp, tạo lớp service để:
- Gom logic nghiệp vụ
- Dễ test hơn controller
Ví dụ:
```php
// app/Services/PostService.php
class PostService {
    public function publish(Post $post): Post {
        $post->update(['published_at' => now()]);
        event(new PostPublished($post));
        return $post;
    }
}
```

## Events, Listeners, Jobs, Queue
- Events tách biệt “cái gì xảy ra” khỏi “xử lý thế nào”
- Jobs đẩy vào queue để xử lý nền

Ví dụ:
```php
// app/Events/PostPublished.php
class PostPublished {
    public function __construct(public Post $post) {}
}
```
```php
// app/Listeners/NotifySubscribers.php
class NotifySubscribers {
    public function handle(PostPublished $event) {
        dispatch(new SendPostNotification($event->post));
    }
}
```
```php
// app/Jobs/SendPostNotification.php
class SendPostNotification implements ShouldQueue {
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public function __construct(public Post $post) {}

    public function handle() {
        // gửi email/notification
    }
}
```

## Authorization: Policies & Gates
- Gate: check quyền mức hành động
- Policy: gắn với model, tổ chức quyền mạch lạc

Ví dụ Policy:
```php
// app/Policies/PostPolicy.php
class PostPolicy {
    public function update(User $user, Post $post): bool {
        return $user->id === $post->user_id;
    }
}
```
Đăng ký trong `AuthServiceProvider` hoặc auto-discover.

## API Resources
Chuẩn hoá JSON response cho API:
```php
// app/Http/Resources/PostResource.php
class PostResource extends JsonResource {
    public function toArray($request) {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'author' => new UserResource($this->author),
            'published_at' => optional($this->published_at)->toIso8601String(),
        ];
    }
}
```

## Config & Env
- Cấu hình trong `config/*.php`, đọc từ `.env`
- Cache config cho production:
```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

## Logging & Caching
- `config/logging.php`, log ra file, stderr, stack, daily…
- Cache drivers: file, redis, memcached…
```php
Cache::remember('posts.home', 600, fn () => Post::published()->latest()->take(10)->get());
```

## Testing
- tests/Feature: test luồng end-to-end
- tests/Unit: test đơn vị
- DatabaseMigrations/RefreshDatabase trait để quản lý DB trong test
```php
public function test_guest_can_view_posts_index(): void {
    $posts = Post::factory()->count(3)->create();
    $this->get('/posts')->assertOk()->assertSee($posts[0]->title);
}
```

## Tổ chức theo domain (gợi ý)
Khi lớn dần, nhóm code theo bối cảnh nghiệp vụ:
- app/Domain/Post/
  - Models, Policies, Services, Actions, DTOs
- app/Http/Controllers/Post/
- routes/post.php (load trong RouteServiceProvider)

## Quy ước & Best Practices
- Tuân thủ PSR-12, đặt tên rõ nghĩa
- Tránh “fat controller”, đẩy vào Service/Action
- Sử dụng Form Request cho validation
- Eager load quan hệ để tránh N+1
- Dùng DTO/Resource cho API output
- Bọc truy cập external API trong lớp riêng (Adapter)
- Viết test cho logic quan trọng
- Sử dụng env khác nhau: local, staging, production
- Sử dụng queue cho tác vụ nặng/IO

## Ví dụ mini: Tạo bài viết
Route:
```php
Route::post('/posts', [PostController::class, 'store'])->name('posts.store');
```
Form Request:
```php
class StorePostRequest extends FormRequest {
    public function rules() {
        return ['title'=>'required','body'=>'required'];
    }
}
```
Controller:
```php
public function store(StorePostRequest $request, PostService $service) {
    $post = Post::create($request->validated() + ['user_id'=>auth()->id()]);
    $service->publish($post);
    return redirect()->route('posts.show', $post)->with('status','Đã tạo & publish!');
}
```