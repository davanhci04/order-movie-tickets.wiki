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
### Review
## User Story 7: View
### Khái niệm:
* View chịu trách nhiệm hiển thị dữ liệu cho người dùng.
* Nhận dữ liệu từ Controller và render thành HTML, JSON, XML...
### Code
### Review

