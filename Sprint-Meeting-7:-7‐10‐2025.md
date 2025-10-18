# User Story 14: Phát triển Restful API trong Laravel

## Khái niệm:

* RESTful API là kiến trúc xây dựng API dựa trên các phương thức HTTP (GET, POST, PUT, DELETE) để thực hiện CRUD.
* Trong Laravel, RESTful API giúp trao đổi dữ liệu giữa client và server theo chuẩn JSON, dễ dàng mở rộng và tích hợp với các ứng dụng khác.

## Code

* AuthApiController
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Comment;
use App\Models\Movie;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\Auth;

class CommentApiController extends Controller
{
    public function store(Request $request, Movie $movie): JsonResponse
    {
        if (!Auth::check()) {
            return response()->json([
                'success' => false,
                'message' => 'Authentication required'
            ], 401);
        }

        $request->validate([
            'content' => 'required|string|max:1000|min:3'
        ]);

        try {
            $comment = Comment::create([
                'user_id' => Auth::id(),
                'movie_id' => $movie->getKey(),
                'content' => $request->input('content')
            ]);

            $comment->load('user');

            return response()->json([
                'success' => true,
                'message' => 'Comment added successfully',
                'data' => $comment
            ], 201);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Failed to add comment'
            ], 500);
        }
    }

    //  Update the specified comment.
    public function update(Request $request, Comment $comment): JsonResponse
    {
        if (!Auth::check()) {
            return response()->json([
                'success' => false,
                'message' => 'Authentication required'
            ], 401);
        }

        if ($comment->user_id !== Auth::id()) {
            return response()->json([
                'success' => false,
                'message' => 'Unauthorized action'
            ], 403);
        }

        $request->validate([
            'content' => 'required|string|max:1000|min:3'
        ]);

        $comment->update([
            'content' => $request->input('content')
        ]);

        $comment->load('user');

        return response()->json([
            'success' => true,
            'message' => 'Comment updated successfully',
            'data' => $comment
        ]);
    }

    // Remove the specified comment.
    public function destroy(Comment $comment): JsonResponse
    {
        if (!Auth::check()) {
            return response()->json([
                'success' => false,
                'message' => 'Authentication required'
            ], 401);
        }

        // Check if user owns the comment or is admin (if admin role exists)
        if ($comment->user_id !== Auth::id()) {
            // You can add admin check here if you have admin role system
            // && !Auth::user()->hasRole('admin')
            return response()->json([
                'success' => false,
                'message' => 'Unauthorized action'
            ], 403);
        }

        $comment->delete();

        return response()->json([
            'success' => true,
            'message' => 'Comment deleted successfully'
        ]);
    }

    // Get comments for a specific movie.
    public function index(Movie $movie, Request $request): JsonResponse
    {
        $perPage = $request->get('per_page', 10);
        $comments = $movie->comments()
            ->with('user')
            ->orderBy('created_at', 'desc')
            ->paginate($perPage);

        return response()->json([
            'success' => true,
            'data' => $comments->items(),
            'pagination' => [
                'current_page' => $comments->currentPage(),
                'last_page' => $comments->lastPage(),
                'per_page' => $comments->perPage(),
                'total' => $comments->total(),
            ]
        ]);
    }
}
```

* MovieApiController
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Movie;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;

class MovieApiController extends Controller
{
    public function index(Request $request): JsonResponse
    {
        $perPage = $request->get('per_page', 10);
        $movies = Movie::with(['ratings', 'comments.user'])
            ->orderBy('created_at', 'desc')
            ->paginate($perPage);

        return response()->json([
            'success' => true,
            'data' => $movies->items(),
            'pagination' => [
                'current_page' => $movies->currentPage(),
                'last_page' => $movies->lastPage(),
                'per_page' => $movies->perPage(),
                'total' => $movies->total(),
            ]
        ]);
    }

    public function show(Movie $movie): JsonResponse
    {
        $movie->load(['ratings.user', 'comments.user']);
        
        return response()->json([
            'success' => true,
            'data' => $movie
        ]);
    }

    public function search(Request $request): JsonResponse
    {
        $query = $request->get('q');
        
        if (!$query) {
            return response()->json([
                'success' => false,
                'message' => 'Search query is required'
            ], 400);
        }

        $movies = Movie::where('title', 'LIKE', "%{$query}%")
            ->orWhere('description', 'LIKE', "%{$query}%")
            ->limit(20)
            ->get();

        return response()->json([
            'success' => true,
            'data' => $movies
        ]);
    }

    public function popular(): JsonResponse
    {
        $movies = Movie::withCount('ratings')
            ->having('ratings_count', '>', 0)
            ->orderBy('ratings_count', 'desc')
            ->limit(10)
            ->get();

        return response()->json([
            'success' => true,
            'data' => $movies
        ]);
    }
}
```

* RatingApiController
```php
class RatingApiController extends Controller
{
    public function store(Request $request, Movie $movie): JsonResponse
    {
        if (!Auth::check()) {
            return response()->json([
                'success' => false,
                'message' => 'Authentication required'
            ], 401);
        }

        $request->validate([
            'rating' => 'required|integer|min:1|max:5'
        ]);

        try {
            $rating = Rating::updateOrCreate(
                [
                    'user_id' => Auth::id(),
                    'movie_id' => $movie->getKey()
                ],
                [
                    'rating' => $request->input('rating')
                ]
            );

            $rating->load('user');

            // Calculate new average rating
            $averageRating = $movie->ratings()->avg('rating');
            $totalRatings = $movie->ratings()->count();

            return response()->json([
                'success' => true,
                'message' => 'Rating saved successfully',
                'data' => [
                    'rating' => $rating,
                    'movie_stats' => [
                        'average_rating' => round($averageRating, 1),
                        'total_ratings' => $totalRatings
                    ]
                ]
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Failed to save rating'
            ], 500);
        }
    }

    public function show(Movie $movie): JsonResponse
    {
        if (!Auth::check()) {
            return response()->json([
                'success' => false,
                'message' => 'Authentication required'
            ], 401);
        }

        $rating = Rating::where('user_id', Auth::id())
            ->where('movie_id', $movie->getKey())
            ->first();

        return response()->json([
            'success' => true,
            'data' => $rating
        ]);
    }

    /**
     * Remove user's rating for a movie.
     */
    public function destroy(Movie $movie): JsonResponse
    {
        if (!Auth::check()) {
            return response()->json([
                'success' => false,
                'message' => 'Authentication required'
            ], 401);
        }

        $deleted = Rating::where('user_id', Auth::id())
            ->where('movie_id', $movie->getKey())
            ->delete();

        if ($deleted) {
            // Calculate new average rating
            $averageRating = $movie->ratings()->avg('rating');
            $totalRatings = $movie->ratings()->count();

            return response()->json([
                'success' => true,
                'message' => 'Rating removed successfully',
                'data' => [
                    'movie_stats' => [
                        'average_rating' => $averageRating ? round($averageRating, 1) : 0,
                        'total_ratings' => $totalRatings
                    ]
                ]
            ]);
        }

        return response()->json([
            'success' => false,
            'message' => 'No rating found to remove'
        ], 404);
    }
}
```

* CommentApiController
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Comment;
use App\Models\Movie;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use Illuminate\Support\Facades\Auth;

class CommentApiController extends Controller
{
    /**
     * Store a new comment.
     */
    public function store(Request $request, Movie $movie): JsonResponse
    {
        if (!Auth::check()) {
            return response()->json([
                'success' => false,
                'message' => 'Authentication required'
            ], 401);
        }

        $request->validate([
            'content' => 'required|string|max:1000|min:3'
        ]);

        try {
            $comment = Comment::create([
                'user_id' => Auth::id(),
                'movie_id' => $movie->getKey(),
                'content' => $request->input('content')
            ]);

            $comment->load('user');

            return response()->json([
                'success' => true,
                'message' => 'Comment added successfully',
                'data' => $comment
            ], 201);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Failed to add comment'
            ], 500);
        }
    }

    /**
     * Update the specified comment.
     */
    public function update(Request $request, Comment $comment): JsonResponse
    {
        if (!Auth::check()) {
            return response()->json([
                'success' => false,
                'message' => 'Authentication required'
            ], 401);
        }

        if ($comment->user_id !== Auth::id()) {
            return response()->json([
                'success' => false,
                'message' => 'Unauthorized action'
            ], 403);
        }

        $request->validate([
            'content' => 'required|string|max:1000|min:3'
        ]);

        $comment->update([
            'content' => $request->input('content')
        ]);

        $comment->load('user');

        return response()->json([
            'success' => true,
            'message' => 'Comment updated successfully',
            'data' => $comment
        ]);
    }

    /**
     * Remove the specified comment.
     */
    public function destroy(Comment $comment): JsonResponse
    {
        if (!Auth::check()) {
            return response()->json([
                'success' => false,
                'message' => 'Authentication required'
            ], 401);
        }

        // Check if user owns the comment or is admin (if admin role exists)
        if ($comment->user_id !== Auth::id()) {
            // You can add admin check here if you have admin role system
            // && !Auth::user()->hasRole('admin')
            return response()->json([
                'success' => false,
                'message' => 'Unauthorized action'
            ], 403);
        }

        $comment->delete();

        return response()->json([
            'success' => true,
            'message' => 'Comment deleted successfully'
        ]);
    }

    /**
     * Get comments for a specific movie.
     */
    public function index(Movie $movie, Request $request): JsonResponse
    {
        $perPage = $request->get('per_page', 10);
        $comments = $movie->comments()
            ->with('user')
            ->orderBy('created_at', 'desc')
            ->paginate($perPage);

        return response()->json([
            'success' => true,
            'data' => $comments->items(),
            'pagination' => [
                'current_page' => $comments->currentPage(),
                'last_page' => $comments->lastPage(),
                'per_page' => $comments->perPage(),
                'total' => $comments->total(),
            ]
        ]);
    }
}
```

## User Story 15: API Controller
### Khái niệm:
* API Controller trong Laravel là lớp chịu trách nhiệm xử lý các request từ client, truy cập dữ liệu qua Model và trả về response dạng JSON.
* Giúp tách biệt rõ ràng giữa logic xử lý API và giao diện web, đảm bảo cấu trúc code gọn gàng, dễ bảo trì.
### Code
Controller chịu trách nhiệm quản lý và cung cấp dữ liệu phim (Movie) thông qua RESTful API.
 Bao gồm các chức năng:
 - Lấy danh sách phim kèm theo đánh giá (ratings) và bình luận (comments).
 - Hỗ trợ phân trang (pagination) để tối ưu hiệu suất khi truy xuất dữ liệu lớn.
```
class MovieApiController extends Controller
{
    /**
     * Display a listing of movies.
     */
    public function index(Request $request): JsonResponse
    {
        $perPage = $request->get('per_page', 10);
        $movies = Movie::with(['ratings', 'comments.user'])
            ->orderBy('created_at', 'desc')
            ->paginate($perPage);
        return response()->json([
            'success' => true,
            'data' => $movies->items(),
            'pagination' => [
                'current_page' => $movies->currentPage(),
                'last_page' => $movies->lastPage(),
                'per_page' => $movies->perPage(),
                'total' => $movies->total(),
            ]
        ]);
    }
}
```