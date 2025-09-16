Khách Hàng mua vé xem phim

## User Story 8: Database
### Khái niệm:

* Model

Là một Class, là kiểu một đối tượng.
Đối tượng được miêu tả thông qua các biến thành viên và các phương thức hoạt động

Ví dụ:

Khách Hàng, Vé, Phim




### Code
@nglthu ➜ /workspaces/freedomApp/myFreedom (main) $ php artisan make:model Khachhang

Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9000 (through xdebug.client_host/xdebug.client_port).

   INFO  Model [app/Models/Khachhang.php] created successfully.  

```
class Khachhang extends Model
{
    public $fillable = ['MaKhachHang', 'HovaTen', 'Diachi',];

}


```
### Review
## User Story 9: Migration
### Khái niệm:
* Controller là trung gian giữa Model và View.
* Nhận request từ Route, xử lý logic, gọi Model để thao tác dữ liệu.
* Trả về response hoặc render View.
### Code (Thực hiện Migration)
### Review
## User Story 10: EloquentORM
### Khái niệm:
* View chịu trách nhiệm hiển thị dữ liệu cho người dùng.
* Nhận dữ liệu từ Controller và render thành HTML, JSON, XML...
### Code (Thực hiện ORM)
### Review

