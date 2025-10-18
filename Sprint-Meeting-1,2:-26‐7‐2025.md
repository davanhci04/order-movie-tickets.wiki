# User Story 1: Giới thiệu PHP

## Mục tiêu
Hiểu tổng quan về ngôn ngữ **PHP**, nắm được **cú pháp cơ bản**, **cấu trúc điều khiển**, **hàm**, và **vai trò của PHP trong phát triển ứng dụng web**.

---

## 1.1. Giới thiệu PHP

**PHP (Hypertext Preprocessor)** là một ngôn ngữ lập trình **mã nguồn mở** được thiết kế đặc biệt cho **phát triển web** và có thể được nhúng trực tiếp vào mã HTML.  

### Đặc điểm nổi bật:
- Dễ học, dễ triển khai trên máy chủ web.  
- Tương thích cao với nhiều hệ điều hành như **Windows, Linux, macOS**.  
- Hỗ trợ hầu hết các **cơ sở dữ liệu phổ biến**: MySQL, PostgreSQL, MongoDB, v.v.  
- Có **cộng đồng lớn**, nhiều **framework mạnh mẽ** (Laravel, Symfony, CodeIgniter…).  
- Là **ngôn ngữ phía server (server-side scripting)**, giúp xử lý logic và tương tác với cơ sở dữ liệu trước khi gửi kết quả cho trình duyệt.  

### Ví dụ đầu tiên:
```php
<?php
  echo "Hello World!";
?>
```

## 1.2. Cú pháp PHP

### Cấu trúc cơ bản:
- Mã PHP được đặt trong cặp thẻ:
```php
<?php ... ?>
``` 
- Mỗi lệnh trong PHP kết thúc bằng dấu chấm phẩy (;).  
- Có thể nhúng PHP vào trong file HTML:
```html
<html>
<body>
  <h1><?php echo "Xin chào, PHP trong HTML!"; ?></h1>
</body>
</html>
``` 
### Biến và kiểu dữ liệu:
- Biến bắt đầu bằng ký tự $.
- PHP là **ngôn ngữ kiểu động** – không cần khai báo kiểu trước.
```php
<?php
  $ten = "Việt Anh";
  $tuoi = 21;
  $diem = 8.5;
  echo "Xin chào, tôi là $ten, $tuoi tuổi, điểm trung bình: $diem";
?>
``` 

## 1.3: Cấu trúc điều khiển

### Cấu trúc rẽ nhánh:
```php
if ($tuoi >= 18) {
    echo "Bạn đã đủ tuổi trưởng thành.";
} elseif ($tuoi >= 13) {
    echo "Bạn là thiếu niên.";
} else {
    echo "Bạn còn nhỏ.";
}
```
### Cấu trúc lặp:
```php
// Vòng lặp for
for ($i = 1; $i <= 5; $i++) {
    echo "Số: $i <br>";
}

// Vòng lặp while
$count = 1;
while ($count <= 3) {
    echo "Lặp lần thứ $count <br>";
    $count++;
}

// Vòng lặp foreach
$mang = ["PHP", "JavaScript", "Python"];
foreach ($mang as $ngonngu) {
    echo "Ngôn ngữ: $ngonngu <br>";
}
```

## 1.4: Hàm

### Khai báo và sử dụng hàm:
```php
<?php
function tong($a, $b) {
    return $a + $b;
}

echo "Tổng là: " . tong(5, 3);
?>
```
### Hàm có giá trị mặc định:
```php
function chao($ten = "bạn") {
    echo "Xin chào, $ten!";
}

chao();          // Kết quả: Xin chào, bạn!
chao("Việt Anh"); // Kết quả: Xin chào, Việt Anh!
```
### Hàm ẩn danh và arrow function:
```php
$tich = fn($x, $y) => $x * $y;
echo $tich(3, 4); // 12
```

## 1.5: Vai trò của PHP trong phát triển ứng dụng web

PHP đóng vai trò là **ngôn ngữ xử lý phía máy chủ (Server-side)** trong mô hình **Client–Server.**

### Vai trò chính:
1. **Xử lý logic nghiệp vụ** (business logic).
2. **Tương tác với cơ sở dữ liệu** (CRUD: Create, Read, Update, Delete).
3. **Quản lý phiên làm việc (session, cookie)** của người dùng.
4. **Sinh động nội dung web** – tạo ra HTML động thay vì trang tĩnh.
5. **Xử lý form và xác thực dữ liệu người dùng.**
6. **Tích hợp API, dịch vụ web, thanh toán, email, v.v.**

### Ví dụ quy trình:
1. Người dùng gửi yêu cầu qua trình duyệt (HTTP request).
2. Máy chủ chạy mã PHP, xử lý logic và truy xuất dữ liệu.
3. PHP trả về kết quả dưới dạng HTML, JSON hoặc XML.
4. Trình duyệt hiển thị kết quả cho người dùng.

## User Story 2: Giới thiệu Laravel
### Khái niệm:
* Controller là trung gian giữa Model và View.
* Nhận request từ Route, xử lý logic, gọi Model để thao tác dữ liệu.
* Trả về response hoặc render View.
### Code
### Review
## User Story 3: Cài đặt môi trường phát triển Laravel
### Khái niệm:
* View chịu trách nhiệm hiển thị dữ liệu cho người dùng.
* Nhận dữ liệu từ Controller và render thành HTML, JSON, XML...
### Code
### Review
## User Story 4: Cấu trúc code Laravel
### Khái niệm:
* View chịu trách nhiệm hiển thị dữ liệu cho người dùng.
* Nhận dữ liệu từ Controller và render thành HTML, JSON, XML...
### Code
### Review