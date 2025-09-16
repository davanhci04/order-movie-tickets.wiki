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
* Migration là cơ chế quản lý phiên bản (version control) cho schema cơ sở dữ liệu.
* Giúp định nghĩa, thay đổi cấu trúc bảng bằng PHP thay vì thủ công SQL, đảm bảo đồng bộ giữa môi trường dev/test/prod.
### Code (Thực hiện Migration)
```
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });
    }
```
### Review
## User Story 10: Eloquent ORM (Object-Relational Mapping)
### Khái niệm:
* Eloquent là ORM (Object-Relational Mapping) mặc định của Laravel, triển khai theo mô hình Active Record: mỗi model tương ứng một bản ghi (record) và chứa luôn logic thao tác trên chính nó.
### Code (Thực hiện ORM)
### Review

