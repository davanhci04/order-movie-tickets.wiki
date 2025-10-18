# Product Backlog
## User Story 5: Route
### Khái niệm:
* Route định nghĩa cách URL được ánh xạ đến các Controller và Action cụ thể.
* Là cầu nối giữa URL request từ client và logic xử lý trong ứng dụng.
* Ví dụ đơn giản:
```php
Route::get('/hello', function() { return 'Xin chào'; });
```
### Code
* Route cho Hệ thống:
```php
// Landing page route
Route::get('/', [HomeController::class, 'index'])->name('home');

// Public movie routes
Route::get('/movies', [MovieController::class, 'index'])->name('movies.index');
Route::get('/movies/{movie}', [MovieController::class, 'show'])->name('movies.show');

// Dashboard redirect to home for authenticated users
Route::get('/dashboard', function () {
    return redirect()->route('home');
})->middleware(['auth', 'verified'])->name('dashboard');

// Profile routes
Route::middleware('auth')->group(function () {
    Route::get('/profile', [ProfileController::class, 'edit'])->name('profile.edit');
    Route::patch('/profile', [ProfileController::class, 'update'])->name('profile.update');
    Route::delete('/profile', [ProfileController::class, 'destroy'])->name('profile.destroy');
    
    // Rating routes (authenticated users only)
    Route::post('/movies/{movie}/rate', [RatingController::class, 'store'])->name('movies.rate');
    Route::delete('/movies/{movie}/rate', [RatingController::class, 'destroy'])->name('movies.rate.destroy');
    
    // Comment routes (authenticated users only)
    Route::post('/movies/{movie}/comments', [CommentController::class, 'store'])->name('movies.comments.store');
    Route::put('/comments/{comment}', [CommentController::class, 'update'])->name('comments.update');
    Route::delete('/comments/{comment}', [CommentController::class, 'destroy'])->name('comments.destroy');
    
    // Watchlist routes (authenticated users only)
    Route::get('/watchlist', [WatchlistController::class, 'index'])->name('watchlist.index');
    Route::post('/movies/{movie}/watchlist', [WatchlistController::class, 'toggle'])->name('movies.watchlist.toggle');
    Route::post('/movies/{movie}/watchlist/add', [WatchlistController::class, 'add'])->name('movies.watchlist.add');
    Route::delete('/movies/{movie}/watchlist', [WatchlistController::class, 'remove'])->name('movies.watchlist.remove');
});

// Admin routes
Route::middleware(['auth', 'admin'])->prefix('admin')->name('admin.')->group(function () {
    Route::get('/dashboard', function () {
        return view('admin.dashboard');
    })->name('dashboard');

    // Movie management
    Route::resource('movies', AdminMovieController::class);
    
    // User management
    Route::resource('users', UserManagementController::class);
    Route::get('/users/{user}/watchlist', [UserManagementController::class, 'watchlist'])->name('users.watchlist');
    
    // Watchlist management (simplified - only by user)
    Route::get('/watchlists', [App\Http\Controllers\Admin\WatchlistManagementController::class, 'byUser'])->name('watchlists.index');
    Route::delete('/watchlists/remove', [App\Http\Controllers\Admin\WatchlistManagementController::class, 'removeItem'])->name('watchlists.remove');
});
```

* Route cho Authentication do Breeze tạo:
```php
Route::middleware('guest')->group(function () {
    Route::get('register', [RegisteredUserController::class, 'create'])
        ->name('register');

    Route::post('register', [RegisteredUserController::class, 'store']);

    Route::get('login', [AuthenticatedSessionController::class, 'create'])
        ->name('login');

    Route::post('login', [AuthenticatedSessionController::class, 'store']);

    Route::get('forgot-password', [PasswordResetLinkController::class, 'create'])
        ->name('password.request');

    Route::post('forgot-password', [PasswordResetLinkController::class, 'store'])
        ->name('password.email');

    Route::get('reset-password/{token}', [NewPasswordController::class, 'create'])
        ->name('password.reset');

    Route::post('reset-password', [NewPasswordController::class, 'store'])
        ->name('password.store');
});

Route::middleware('auth')->group(function () {
    Route::get('verify-email', EmailVerificationPromptController::class)
        ->name('verification.notice');

    Route::get('verify-email/{id}/{hash}', VerifyEmailController::class)
        ->middleware(['signed', 'throttle:6,1'])
        ->name('verification.verify');

    Route::post('email/verification-notification', [EmailVerificationNotificationController::class, 'store'])
        ->middleware('throttle:6,1')
        ->name('verification.send');

    Route::get('confirm-password', [ConfirmablePasswordController::class, 'show'])
        ->name('password.confirm');

    Route::post('confirm-password', [ConfirmablePasswordController::class, 'store']);

    Route::put('password', [PasswordController::class, 'update'])->name('password.update');

    Route::post('logout', [AuthenticatedSessionController::class, 'destroy'])
        ->name('logout');
});
```
### Review

Khi truy cập route `/` chương trình sẽ chuyển người dùng tới trang chính:
<img src="https://github.com/user-attachments/assets/deb98b38-dfe0-4540-8c19-26fd7e64fc38" 
     alt="Trang chính"
     style="max-width:100%; height:auto; border-radius:8px; display:block; margin:auto;" />

Truy cập `/login` đưa người dùng tới trang đăng nhập
<img src="https://github.com/user-attachments/assets/c58478f1-0220-445a-830a-5958c632afa3" 
     alt="Trang đăng nhập"
     style="max-width:100%; height:auto; border-radius:8px; display:block; margin:auto;" />


## User Story 6: Controller

### Khái niệm:

* Controller là trung gian giữa Model và View.
* Nhận request từ Route, xử lý logic, gọi Model để thao tác dữ liệu.
* Trả về response hoặc render View.

### Code

* HomeController cho Trang chủ:
```terminal
C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:controller HomeController
INFO  Controller [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Http\Controllers\HomeController.php] created successfully.
```
```php
class HomeController extends Controller
{
    public function index()
    {
        // Featured Movies (Top 5 rated for carousel)
        $featuredMovies = Movie::where('average_rating', '>', 0)
            ->orderBy('average_rating', 'desc')
            ->take(5)
            ->get();
        // Top Rated Movies (grid display)
        $topRatedMovies = Movie::where('average_rating', '>', 0)
            ->orderBy('average_rating', 'desc')
            ->take(8)
            ->get();
        // Recently Added Movies
        $recentMovies = Movie::orderBy('created_at', 'desc')
            ->take(8)
            ->get();
        // Recommendations based on user ratings (if authenticated)
        $recommendedMovies = collect();
        if (Auth::check()) {
            // Get genres of movies the user has rated highly (4+ stars)
            $userRatedGenres = Movie::join('ratings', 'movies.id', '=', 'ratings.movie_id')
                ->where('ratings.user_id', Auth::id())
                ->where('ratings.score', '>=', 4)
                ->pluck('movies.genre')
                ->unique()
                ->filter();
            if ($userRatedGenres->isNotEmpty()) {
                // Get movies from those genres that user hasn't rated yet
                $ratedMovieIds = Movie::join('ratings', 'movies.id', '=', 'ratings.movie_id')
                    ->where('ratings.user_id', Auth::id())
                    ->pluck('movies.id');
                $recommendedMovies = Movie::whereIn('genre', $userRatedGenres)
                    ->whereNotIn('id', $ratedMovieIds)
                    ->orderBy('average_rating', 'desc')
                    ->take(8)
                    ->get();
            }
        }
        return view('welcome', compact('featuredMovies', 'topRatedMovies', 'recentMovies', 'recommendedMovies'));
    }
}
```

* MovieController cho Danh sách phim:
```terminal
C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:controller MovieController --resource
INFO  Controller [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Http\Controllers\MovieController.php] created successfully.
```
```php
class MovieController extends Controller
{
    // Display a listing of movies.
    public function index(Request $request)
    {
        $query = Movie::query();
        $search = $request->get('search');

        // Apply search if provided - search across multiple fields
        if ($search) {
            $query->where(function($q) use ($search) {
                $q->where('title', 'like', '%' . $search . '%')
                  ->orWhere('description', 'like', '%' . $search . '%')
                  ->orWhere('director', 'like', '%' . $search . '%')
                  ->orWhere('genre', 'like', '%' . $search . '%');
            });
        }
        // Handle sorting
        $sort = $request->get('sort', 'created_desc');
        switch ($sort) {
            case 'title':
                $query->orderBy('title', 'asc');
                break;
            case 'rating_desc':
                $query->withAvg('ratings', 'score')
                      ->orderByDesc('ratings_avg_score')
                      ->orderBy('title', 'asc'); // Secondary sort by title
                break;
            case 'rating_asc':
                $query->withAvg('ratings', 'score')
                      ->orderBy('ratings_avg_score', 'asc')
                      ->orderBy('title', 'asc'); // Secondary sort by title
                break;
            case 'year_desc':
                $query->orderByDesc('release_year')
                      ->orderBy('title', 'asc'); // Secondary sort by title
                break;
            case 'year_asc':
                $query->orderBy('release_year', 'asc')
                      ->orderBy('title', 'asc'); // Secondary sort by title
                break;
            case 'created_desc':
            default:
                $query->orderByDesc('created_at')
                      ->orderBy('title', 'asc'); // Secondary sort by title
                break;
        }
        
        $movies = $query->paginate(12)->appends($request->query());

        return view('movies.index', compact('movies'));
    }
    /**
     * Display the specified movie.
     */
    public function show(Movie $movie)
    {
        $movie->load(['ratings.user', 'comments.user']);
        
        $userRating = null;
        if (Auth::check()) {
            $userRating = $movie->getUserRating(Auth::id());
        }
        
        return view('movies.show', compact('movie', 'userRating'));
    }
}
```

* RatingController cho chức năng đánh giá phim:
```terminal
C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:controller RatingController
INFO  Controller [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Http\Controllers\RatingController.php] created successfully.
```
```php
class RatingController extends Controller
{
    // Store or update a rating.
    public function store(Request $request, Movie $movie)
    {
        $request->validate([
            'score' => 'required|integer|min:1|max:10'
        ]);
        $userId = Auth::id();
        // Check if user already rated this movie
        $existingRating = Rating::where('user_id', $userId)
            ->where('movie_id', $movie->id)
            ->first();
        if ($existingRating) {
            // Update existing rating
            $existingRating->update(['score' => $request->score]);
            $message = 'Cập nhật đánh giá thành công!';
        } else {
            // Create new rating
            Rating::create([
                'user_id' => $userId,
                'movie_id' => $movie->id,
                'score' => $request->score
            ]);
            $message = 'Thêm đánh giá thành công!';
        }

        return back()->with('success', $message);
    }

    // Remove the specified rating.
    public function destroy(Movie $movie)
    {
        $userId = Auth::id();
        $rating = Rating::where('user_id', $userId)
            ->where('movie_id', $movie->id)
            ->first();
        if ($rating) {
            $rating->delete();
            return back()->with('success', 'Rating removed successfully!');
        }
        return back()->with('error', 'Rating not found!');
    }
}
```

* CommentController cho chức năng bình luận phim:
```terminal
C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:controller CommentController
INFO  Controller [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Http\Controllers\CommentController.php] created successfully.
```
```php
class CommentController extends Controller
{
    // Store a new comment.
    public function store(Request $request, Movie $movie)
    {
        $request->validate([
            'content' => 'required|string|max:1000'
        ]);
        Comment::create([
            'user_id' => Auth::id(),
            'movie_id' => $movie->id,
            'content' => $request->input('content')
        ]);
        return back()->with('success', 'Thêm bình luận thành công!');
    }
    // Update the specified comment.
    public function update(Request $request, Comment $comment)
    {
        // Check if the comment belongs to the authenticated user
        if ($comment->user_id !== Auth::id()) {
            return back()->with('error', 'Unauthorized action!');
        }
        $request->validate([
            'content' => 'required|string|max:1000'
        ]);
        $comment->update([
            'content' => $request->input('content')
        ]);
        return back()->with('success', 'Cập nhật bình luận thành công!');
    }

    // Remove the specified comment.
    public function destroy(Comment $comment)
    {
        // Check if the comment belongs to the authenticated user or user is admin
        if ($comment->user_id !== Auth::id() && !Auth::user()->isAdmin()) {
            return back()->with('error', 'Unauthorized action!');
        }
        $comment->delete();
        return back()->with('success', 'Comment deleted successfully!');
    }
}
```

* WatchlistController cho danh sách phim muốn xem:
```terminal
C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets> php artisan make:controller WatchlistController
INFO  Controller [C:\Users\vieta\OneDrive\Desktop\UniClass\webnangcao\order-movie-tickets\app\Http\Controllers\WatchlistController.php] created successfully.
```
```php
class WatchlistController extends Controller
{
    // Display user's watchlist
    public function index()
    {
        /** @var User $user */
        $user = Auth::user();
        
        $watchlistMovies = $user->watchlistMovies()
            ->withCount('ratings')
            ->withAvg('ratings', 'score')
            ->orderBy('watchlists.created_at', 'desc')
            ->paginate(12);

        return view('movies.watchlist', compact('watchlistMovies'));
    }

    // Add movie to watchlist
    public function add(Request $request, Movie $movie)
    {
        /** @var User $user */
        $user = Auth::user();
        
        // Kiểm tra nếu phim đã có trong watchlist
        if ($user->hasInWatchlist($movie->id)) {
            return response()->json([
                'success' => false,
                'message' => 'Phim đã có trong danh sách xem của bạn!'
            ]);
        }

        // Thêm vào watchlist
        Watchlist::create([
            'user_id' => $user->id,
            'movie_id' => $movie->id,
        ]);

        return response()->json([
            'success' => true,
            'message' => 'Đã thêm phim vào danh sách xem!',
            'inWatchlist' => true
        ]);
    }
    // Remove movie from watchlist
    public function remove(Request $request, Movie $movie)
    {
        /** @var User $user */
        $user = Auth::user();
        $watchlistItem = Watchlist::where('user_id', $user->id)
            ->where('movie_id', $movie->id)
            ->first();
        if ($watchlistItem) {
            $watchlistItem->delete();
            return response()->json([
                'success' => true,
                'message' => 'Đã xóa phim khỏi danh sách xem!',
                'inWatchlist' => false
            ]);
        }
        return response()->json([
            'success' => false,
            'message' => 'Phim không có trong danh sách xem của bạn!'
        ]);
    }
    // Toggle movie in watchlist (add if not exists, remove if exists)
    public function toggle(Request $request, Movie $movie)
    {
        /** @var User $user */
        $user = Auth::user();
        if ($user->hasInWatchlist($movie->id)) {
            return $this->remove($request, $movie);
        } else {
            return $this->add($request, $movie);
        }
    }
}
```

### Review

Đánh giá phim thành công!
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/5009183e-3a0d-4453-818e-a24c51728d8a" />

Thêm vào danh sách phim muốn xem
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/d19784ca-f967-452d-8cf9-5cfedb9c6f11" />

Bình luận phim
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/b8c7af9f-f47a-4ee0-a823-dac273862844" />

## User Story 7: View
### Khái niệm:
* View chịu trách nhiệm hiển thị dữ liệu cho người dùng.
* Nhận dữ liệu từ Controller và render thành HTML, JSON, XML...
### Code
### Review

