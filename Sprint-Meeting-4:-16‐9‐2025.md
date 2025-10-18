# User Story 8: Database

## Database Model là gì?
là một lớp (class) dùng để tương tác với bảng dữ liệu trong cơ sở dữ liệu (database). Mỗi model thường ánh xạ tới **một bảng** trong database, giúp lập trình viên:

- Thực hiện các truy vấn (SELECT, INSERT, UPDATE, DELETE) một cách dễ dàng mà không cần viết SQL thủ công.
- Quản lý **quan hệ** giữa các bảng (ví dụ: one-to-many, many-to-many, belongsTo...).
- Định nghĩa các **quy ước đặc biệt** như: tên bảng, khóa chính, timestamp.
- Tách biệt rõ ràng giữa **business logic** và **cấu trúc dữ liệu**, giúp mã nguồn dễ bảo trì.

### Model 1: User
Được tạo thông qua Breeze.
```php
class User extends Authenticatable
{
    use HasFactory, Notifiable;

    protected $fillable = [
        'name', 'email', 'password', 'role',
        'phone', 'birth_date', 'gender'
    ];

    protected $hidden = ['password', 'remember_token'];

    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
            'birth_date' => 'date',
        ];
    }

    // Phân quyền
    public function isAdmin(): bool { return $this->role === 'admin'; }
    public function isUser(): bool  { return $this->role === 'user'; }

    // Quan hệ với các bảng khác
    public function ratings()        { return $this->hasMany(Rating::class); }
    public function comments()       { return $this->hasMany(Comment::class); }
    public function watchlist()      { return $this->hasMany(Watchlist::class); }
    public function watchlistMovies(){ 
        return $this->belongsToMany(Movie::class, 'watchlists')
                    ->withTimestamps()
                    ->withPivot('created_at', 'updated_at');
    }

    // Kiểm tra phim có trong watchlist không
    public function hasInWatchlist($movieId): bool {
        return $this->watchlist()->where('movie_id', $movieId)->exists();
    }
}

```
### Model 2: Movie
```terminal
PS C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:model Movie
INFO  Model [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Models\Movie.php] created successfully.
```
```php
class Movie extends Model
{
    protected $fillable = [
        'title', 'description', 'poster_url', 'release_year',
        'genre', 'duration', 'director', 'average_rating'
    ];

    protected $casts = [
        'release_year' => 'integer',
        'duration' => 'integer',
        'average_rating' => 'decimal:2'
    ];

    // Quan hệ 1-n với Rating, Comment, Watchlist
    public function ratings()   { return $this->hasMany(Rating::class); }
    public function comments()  { return $this->hasMany(Comment::class); }
    public function watchlists(){ return $this->hasMany(Watchlist::class); }

    // Người dùng đã thêm phim vào watchlist
    public function watchlistUsers() {
        return $this->belongsToMany(User::class, 'watchlists');
    }

    // Cập nhật điểm trung bình
    public function updateAverageRating() {
        $avg = $this->ratings()->avg('score') ?: 0;
        $this->update(['average_rating' => round($avg, 2)]);
    }

    // Lấy đánh giá của người dùng cụ thể
    public function getUserRating($userId) {
        return $this->ratings()->where('user_id', $userId)->first();
    }
}
```
### Model 3: Rating
```terminal
PS C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:model Rating
INFO  Model [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Models\Rating.php] created successfully.
```
```php
class Rating extends Model
{
    use HasFactory;

    protected $fillable = ['user_id', 'movie_id', 'score'];
    protected $casts = ['score' => 'integer'];

    // Quan hệ ngược với User và Movie
    public function user()  { return $this->belongsTo(User::class); }
    public function movie() { return $this->belongsTo(Movie::class); }

    // Tự động cập nhật điểm trung bình phim khi thêm/xóa đánh giá
    protected static function booted()
    {
        static::saved(fn($rating) => $rating->movie->updateAverageRating());
        static::deleted(fn($rating) => $rating->movie->updateAverageRating());
    }
}
```
### Model 4: Comment
```terminal
PS C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:model Comment
INFO  Model [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Models\Comment.php] created successfully.
```
```php
class Comment extends Model
{
    use HasFactory;

    protected $fillable = ['user_id', 'movie_id', 'content'];

    // Quan hệ ngược với User và Movie
    public function user()  { return $this->belongsTo(User::class); }
    public function movie() { return $this->belongsTo(Movie::class); }
}

```
### Model 5: Watchlist
```terminal
PS C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:model Watchlist
INFO  Model [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Models\Watchlist.php] created successfully.
```
```php
class Watchlist extends Model
{
    protected $fillable = ['user_id', 'movie_id'];

    // Quan hệ với User
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    // Quan hệ với Movie
    public function movie(): BelongsTo
    {
        return $this->belongsTo(Movie::class);
    }
}

```

# User Story 9: Migration
## Khái niệm:
* Migration là cơ chế quản lý phiên bản (version control) cho schema cơ sở dữ liệu.
* Giúp định nghĩa, thay đổi cấu trúc bảng bằng PHP thay vì thủ công SQL, đảm bảo đồng bộ giữa môi trường dev/test/prod.
## Code (Thực hiện Migration)

* Tạo bảng Movie
```php
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('movies', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->text('description');
            $table->string('poster_url')->nullable();
            $table->integer('release_year');
            $table->string('genre')->nullable();
            $table->integer('duration')->nullable(); // in minutes
            $table->string('director')->nullable();
            $table->decimal('average_rating', 4, 2)->default(0);
            $table->timestamps();
        });
    }
    public function down(): void
    {
        Schema::dropIfExists('movies');
    }
};
```

* Tạo bảng Rating
```php
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('ratings', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->foreignId('movie_id')->constrained()->onDelete('cascade');
            $table->integer('score'); // 1-10
            $table->timestamps();
            // Ensure one user can only rate one movie once
            $table->unique(['user_id', 'movie_id']);
        });
    }
    public function down(): void
    {
        Schema::dropIfExists('ratings');
    }
};
```

* Tạo bảng Comment
```php
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('comments', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->foreignId('movie_id')->constrained()->onDelete('cascade');
            $table->text('content');
            $table->timestamps();
        });
    }
    public function down(): void
    {
        Schema::dropIfExists('comments');
    }
};
```

* Tạo bảng Watchlist
```php
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('watchlists', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->foreignId('movie_id')->constrained()->onDelete('cascade');
            $table->timestamps();
            
            // Đảm bảo một user không thể thêm cùng một phim vào watchlist 2 lần
            $table->unique(['user_id', 'movie_id']);
        });
    }
    public function down(): void
    {
        Schema::dropIfExists('watchlists');
    }
};
```

```terminal
C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan migrate

   INFO  Running migrations.

  2025_09_27_145252_create_movies_table ............................................................................................... 70.27ms DONE
  2025_09_27_145345_create_ratings_table ............................................................................................. 154.33ms DONE
  2025_09_27_145357_create_comments_table ............................................................................................ 106.21ms DONE
```

### Review

* Bảng data User trong MySQL
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/f4622a0e-adf8-4eaa-b7b4-92aefe726740" />

* Bảng data Movie trong MySQL
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/49c41f0b-14a6-4cd7-83e4-ea023043ae98" />

# User Story 10: Eloquent ORM (Object-Relational Mapping)

## Khái niệm:

**Eloquent** là ORM (Object-Relational Mapping) mặc định của Laravel, triển khai theo mô hình **Active Record:**
- Mỗi model tương ứng với một bản ghi (record) trong cơ sở dữ liệu.
- Model không chỉ lưu trữ dữ liệu mà còn chứa logic thao tác trên chính bản ghi đó, ví dụ: tạo, đọc, cập nhật, xóa (CRUD).
- Eloquent giúp viết code truy xuất dữ liệu ngắn gọn, rõ ràng và dễ bảo trì.

## Code (Thực hiện ORM)

1. Model Movie
```php
use Illuminate\Database\Eloquent\Model;

class Movie extends Model
{
    protected $fillable = [
        'title', 'description', 'poster_url', 'release_year', 
        'genre', 'duration', 'director', 'average_rating'
    ];

    // Casting dữ liệu
    protected $casts = [
        'release_year' => 'integer',
        'duration' => 'integer',
        'average_rating' => 'decimal:2'
    ];

    // Quan hệ
    public function ratings() { return $this->hasMany(Rating::class); }
    public function comments() { return $this->hasMany(Comment::class); }
    public function watchlists() { return $this->hasMany(Watchlist::class); }

    // Tính trung bình điểm đánh giá
    public function updateAverageRating()
    {
        $average = $this->ratings()->avg('score') ?: 0;
        $this->update(['average_rating' => round($average, 2)]);
    }
}
```

2. Model User
```php
use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{
    protected $fillable = ['name', 'email', 'password', 'role'];

    // Quan hệ
    public function ratings() { return $this->hasMany(Rating::class); }
    public function comments() { return $this->hasMany(Comment::class); }
    public function watchlist() { return $this->hasMany(Watchlist::class); }

    // Kiểm tra movie có trong watchlist không
    public function hasInWatchlist($movieId)
    {
        return $this->watchlist()->where('movie_id', $movieId)->exists();
    }
}
```

3. Model Rating
```php
use Illuminate\Database\Eloquent\Model;

class Rating extends Model
{
    protected $fillable = ['user_id', 'movie_id', 'score'];

    public function user() { return $this->belongsTo(User::class); }
    public function movie() { return $this->belongsTo(Movie::class); }

    // Tự động cập nhật điểm trung bình khi thêm/sửa/xóa
    protected static function booted()
    {
        static::saved(function ($rating) { $rating->movie->updateAverageRating(); });
        static::deleted(function ($rating) { $rating->movie->updateAverageRating(); });
    }
}
```

4. Model Comment
```php
use Illuminate\Database\Eloquent\Model;

class Comment extends Model
{
    protected $fillable = ['user_id', 'movie_id', 'content'];

    public function user() { return $this->belongsTo(User::class); }
    public function movie() { return $this->belongsTo(Movie::class); }
}
```

5. Model Watchlist
```php
use Illuminate\Database\Eloquent\Model;

class Watchlist extends Model
{
    protected $fillable = ['user_id', 'movie_id'];

    public function user() { return $this->belongsTo(User::class); }
    public function movie() { return $this->belongsTo(Movie::class); }
}

```

6. Sử dụng Eloquent trong Controller
```php
// Lấy danh sách phim mới thêm, phân trang
$movies = Movie::orderBy('created_at', 'desc')->paginate(10);

// Thêm phim mới
Movie::create([
    'title' => 'Inception',
    'description' => 'Một bộ phim khoa học viễn tưởng...',
    'release_year' => 2010
]);

// Cập nhật phim
$movie = Movie::find(1);
$movie->update(['title' => 'Inception 2']);

// Xóa phim
$movie->delete();

// Lấy tất cả comment của phim
$comments = $movie->comments;

// Kiểm tra phim có trong watchlist của user
$inWatchlist = $user->hasInWatchlist($movie->id);
```

### Review

Sơ đồ mối quan hệ Eloquent giữa các model (User, Movie, Rating, Comment, Watchlist)
<img width="80%" height="auto" alt="image" src="https://github.com/user-attachments/assets/65f4ee24-ae9b-43a2-9189-3ef9de09d506" />
