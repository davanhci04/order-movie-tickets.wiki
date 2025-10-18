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

### Review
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

