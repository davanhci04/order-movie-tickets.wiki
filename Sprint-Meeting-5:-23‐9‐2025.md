# User story 11: CRUD

## Khái niệm:

- CRUD là tập hợp các thao tác cơ bản trên dữ liệu: Create (Tạo), Read (Đọc), Edit/Update (Sửa), Delete (Xóa).
- Trong ứng dụng: CRUD được triển khai qua Controller (logic), Model (dữ liệu), View (form/bảng), và Route (điểm vào HTTP).

## Phạm vi trong ứng dụng:

* Movies (khu vực Admin): CRUD đầy đủ qua resource controller. Route `/admin/movies`(nhóm middleware: auth, admin)
```php
class AdminMovieController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate($this->rules());
        Movie::create($validated);

        return redirect()->route('admin.movies.index')
            ->with('success', 'Phim đã được tạo thành công!');
    }

    public function edit(Movie $movie)
    {
        return view('admin.movies.edit', compact('movie'));
    }

    public function update(Request $request, Movie $movie)
    {
        $validated = $request->validate($this->rules());
        $movie->update($validated);

        return redirect()->route('admin.movies.index')
            ->with('success', 'Phim đã được cập nhật thành công!');
    }

    public function destroy(Movie $movie)
    {
        $movie->delete();

        return redirect()->route('admin.movies.index')
            ->with('success', 'Phim đã được xóa thành công!');
    }
}
```

* Users (khu vực Admin): CRUD đầy đủ qua resource controller. Route `/admin/users`(nhóm middleware: auth, admin)
```php
class UserManagementController extends Controller
{
    public function store(Request $request)
    {
        $request->validate([
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'string', 'lowercase', 'email', 'max:255', 'unique:users'],
            'password' => ['required', 'confirmed', Rules\Password::defaults()],
            'role' => ['required', 'in:user,admin'],
            'phone' => ['nullable', 'string', 'max:20'],
            'birth_date' => ['nullable', 'date', 'before:today'],
            'gender' => ['nullable', 'in:male,female,other'],
        ]);

        User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password),
            'role' => $request->role,
            'phone' => $request->phone,
            'birth_date' => $request->birth_date,
            'gender' => $request->gender,
        ]);

        return redirect()->route('admin.users.index')
            ->with('success', 'Người dùng đã được tạo thành công.');
    }

    public function update(Request $request, User $user)
    {
        $request->validate([
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'string', 'lowercase', 'email', 'max:255', 'unique:users,email,' . $user->id],
            'role' => ['required', 'in:user,admin'],
            'phone' => ['nullable', 'string', 'max:20'],
            'birth_date' => ['nullable', 'date', 'before:today'],
            'gender' => ['nullable', 'in:male,female,other'],
        ]);

        $user->update([
            'name' => $request->name,
            'email' => $request->email,
            'role' => $request->role,
            'phone' => $request->phone,
            'birth_date' => $request->birth_date,
            'gender' => $request->gender,
        ]);

        return redirect()->route('admin.users.index')
            ->with('success', 'Thông tin người dùng đã được cập nhật.');
    }

    public function destroy(User $user)
    {
        if ($user->isAdmin() && User::where('role', 'admin')->count() <= 1) {
            return redirect()->route('admin.users.index')
                ->with('error', 'Không thể xóa admin cuối cùng trong hệ thống.');
        }

        $user->delete();

        return redirect()->route('admin.users.index')
            ->with('success', 'Người dùng đã được xóa.');
    }
}
```

* Ratings: Create/Delete đánh giá phim (middleware: auth). Route POST `/movies/{movie}/rate`, DELETE `/movies/{movie}/rate`
```php
class RatingController extends Controller
{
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

* Comments: Create/Update/Delete đối với bình luận phim (middleware: auth). Route POST `/movies/{movie}/comments`, PUT `/comments/{comment}`, DELETE `/comments/{comment}`
```php
class CommentController extends Controller
{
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

* Watchlists (khu vực Admin): Read + Delete (đơn giản hóa theo người dùng). Route GET `/admin/watchlists`, DELETE `/admin/watchlists/remove`
```php
class WatchlistManagementController extends Controller
{
    public function byUser()
    {
        $users = User::withCount('watchlist')
            ->orderBy('watchlist_count', 'desc')
            ->orderBy('name', 'asc')
            ->paginate(20);

        return view('admin.watchlists.by-user', compact('users'));
    }

    public function removeItem(Request $request)
    {
        $request->validate([
            'user_id' => 'required|exists:users,id',
            'movie_id' => 'required|exists:movies,id',
        ]);

        $watchlistItem = Watchlist::where('user_id', $request->user_id)
            ->where('movie_id', $request->movie_id)
            ->first();

        if ($watchlistItem) {
            $watchlistItem->delete();
            return response()->json([
                'success' => true,
                'message' => 'Đã xóa phim khỏi watchlist của người dùng!'
            ]);
        }

        return response()->json([
            'success' => false,
            'message' => 'Không tìm thấy item trong watchlist!'
        ]);
    }
}
```

## Review

* Trang CRUD quản lý phim
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/e67364ba-2fe2-4ccd-868d-2bb67ed6d196" />

* Trang CRUD quản lý watchlist
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/6a9ce223-0d26-49b5-81a9-80633337f684" />


# User story 12: Authentication
## Breeze + Khái niệm

- Repo sử dụng Laravel Breeze cho scaffolding xác thực (thư mục views/auth và controllers trong app/Http/Controllers/Auth).
- Cung cấp đăng ký, đăng nhập, xác minh email, quên/đặt lại mật khẩu, đổi mật khẩu, đăng xuất.

## An toàn session

- Regenerate session ID khi đăng nhập/đăng xuất (mặc định Breeze thực hiện trong AuthenticatedSessionController).
- CSRF protection: middleware VerifyCsrfToken và @csrf trong form Blade.
- Cookie bảo mật: thiết lập HttpOnly, Secure, SameSite trong config/session.php; khuyến nghị bật Secure trên môi trường HTTPS.
- Throttle đăng nhập: sử dụng rate limiting mặc định của Laravel cho login; cân nhắc tăng cường với throttle middleware nếu cần.
- Email verification: bắt buộc middleware 'verified' với các route yêu cầu (ví dụ dashboard).
- Logout dùng POST để tránh CSRF trên GET.

## [User]Validation
- Đăng ký: xác thực tên, email unique, mật khẩu tối thiểu/confirmed (trong RegisteredUserController).
- Đăng nhập: xác thực email, password; thông báo lỗi chung để tránh lộ thông tin tài khoản.
- Đổi/đặt lại mật khẩu: xác thực current_password (khi đổi), token (khi reset), password confirmation.
- Cập nhật hồ sơ: xác thực các trường cho phép (tên, email…) và xử lý re-verify khi đổi email.

```php
class ProfileController extends Controller
{
    public function edit(Request $request): View
    {
        return view('profile.edit', [
            'user' => $request->user(),
        ]);
    }

    public function update(ProfileUpdateRequest $request): RedirectResponse
    {
        $request->user()->fill($request->validated());

        if ($request->user()->isDirty('email')) {
            $request->user()->email_verified_at = null;
        }

        $request->user()->save();

        return Redirect::route('profile.edit')->with('status', 'profile-updated');
    }

    public function destroy(Request $request): RedirectResponse
    {
        $request->validateWithBag('userDeletion', [
            'password' => ['required', 'current_password'],
        ]);

        $user = $request->user();

        Auth::logout();

        $user->delete();

        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return Redirect::to('/');
    }
}
```
- Gợi ý: tách rules sang Form Request (ví dụ: StoreMovieRequest, UpdateMovieRequest, UpdateProfileRequest) để controller mỏng hơn; chuẩn hóa thông báo lỗi bằng lang/messages.