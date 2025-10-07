## User Story 14: Phát triển Restful API trong Laravel
### Khái niệm:
* RESTful API là kiến trúc xây dựng API dựa trên các phương thức HTTP (GET, POST, PUT, DELETE) để thực hiện CRUD.
* Trong Laravel, RESTful API giúp trao đổi dữ liệu giữa client và server theo chuẩn JSON, dễ dàng mở rộng và tích hợp với các ứng dụng khác.
### Code

### Review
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
### Review