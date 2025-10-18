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
## User story 12: Authentication
### Breeze
### An toàn session
### [User]Validation