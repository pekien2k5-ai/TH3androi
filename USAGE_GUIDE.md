## 🎯 Hướng Dẫn Sử Dụng Ứng Dụng

### 1. Khởi Động Ứng Dụng
```bash
flutter run
```

### 2. Giao Diện Chính

#### Bước 1: Tải Dữ Liệu
- Khi ứng dụng khởi động, bạn sẽ thấy:
  - CircularProgressIndicator (vòng xoay)
  - Văn bản: "Đang tải dữ liệu..."

#### Bước 2: Hiển Thị Danh Sách Sản Phẩm
- Sau khi tải xong, danh sách sản phẩm sẽ hiển thị
- Mỗi item là một ProductCard chứa:
  - 🖼️ Hình ảnh sản phẩm
  - 📝 Tên sản phẩm (tối đa 2 dòng)
  - 🏷️ Danh mục
  - 💰 Giá tiền (màu xanh)
  - ⭐ Đánh giá (sao + số điểm + số lượt đánh giá)

#### Bước 3: Tìm Kiếm Sản Phẩm
- Nhập từ khóa trong Search Bar
- Danh sách tự động cập nhật (real-time)
- Tìm kiếm theo tên sản phẩm hoặc mô tả

#### Bước 4: Xử Lý Lỗi
- Nếu mất mạng hoặc lỗi kết nối:
  - ❌ Hiển thị icon lỗi
  - 📋 Thông báo lỗi chi tiết
  - 🔄 Nút "Thử lại"
- Bấm nút "Thử lại" để tải lại dữ liệu

---

## 🔧 Cấu Hình Chi Tiết

### Product Service Configuration

**ProductService** cung cấp các phương thức:

```dart
// 1. Lấy tất cả sản phẩm
List<Product> products = await productService.fetchProducts();

// 2. Lấy sản phẩm theo danh mục
List<Product> electronicsProducts = 
  await productService.fetchProductsByCategory('electronics');

// 3. Lấy danh sách danh mục
List<String> categories = await productService.fetchCategories();
```

### Error Handling

**Tất cả các lỗi được bắt an toàn:**

```dart
try {
  // Gọi API
  final response = await http.get(url);
} on http.ClientException catch (e) {
  throw Exception('Network error: ${e.message}');
} catch (e) {
  throw Exception('Error: ${e.toString()}');
}
```

### Timeout Configuration

**Mỗi request có timeout 10 giây:**

```dart
.timeout(
  const Duration(seconds: 10),
  onTimeout: () {
    throw Exception('Request timeout. Please check your connection.');
  },
)
```

---

## 📊 Dữ Liệu Sản Phẩm

### Cấu Trúc JSON từ API

```json
{
  "id": 1,
  "title": "Fjallraven - Foldsack No. 1 Backpack, Fits 15 Laptops",
  "price": 109.95,
  "description": "Your perfect pack for everyday...",
  "category": "electronics",
  "image": "https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg",
  "rating": {
    "rate": 3.9,
    "count": 120
  }
}
```

### Model Dart

```dart
class Product {
  final int id;
  final String title;
  final double price;
  final String description;
  final String category;
  final String image;
  final Rating rating;
}

class Rating {
  final double rate;
  final int count;
}
```

---

## 🎨 Tùy Chỉnh Giao Diện

### Thay Đổi Màu Chủ Đề

**File: lib/screens/product_list_screen.dart**

```dart
// Thay đổi màu AppBar
backgroundColor: Colors.blue[700],  // Đổi thành Colors.red[700], vv

// Thay đổi màu nút
style: ElevatedButton.styleFrom(
  backgroundColor: Colors.green[700],  // Đổi màu tại đây
)
```

### Tùy Chỉnh Kích Thước Card

**File: lib/widgets/product_card.dart**

```dart
// Thay đổi kích thước hình ảnh
width: 100,  // Từ 80 thành 100
height: 100,

// Thay đổi padding
padding: const EdgeInsets.all(16),  // Từ 12 thành 16
```

---

## 🐛 Khắc Phục Sự Cố

### Vấn đề: Ứng dụng không tải được sản phẩm

**Giải pháp:**
1. Kiểm tra kết nối Internet
2. Bấm nút "Thử lại"
3. Nếu vẫn lỗi, kiểm tra URL API

### Vấn đề: Hình ảnh sản phẩm không hiển thị

**Giải pháp:**
1. Kiểm tra kết nối Internet
2. URL hình ảnh có thể không hợp lệ
3. App sẽ hiển thị icon thay thế

### Vấn đề: Tìm kiếm không hoạt động

**Giải pháp:**
1. Kiểm tra xem đã nhập đúng từ khóa chưa
2. Tìm kiếm không phân biệt hoa/thường
3. Tìm kiếm trong cả tên và mô tả sản phẩm

---

## 📈 Hiệu Năng

- **Số sản phẩm**: ~20 sản phẩm (từ API)
- **Tìm kiếm**: Thực time mà không lag
- **Timeout**: 10 giây mỗi request
- **Hình ảnh**: Được cache bởi Flutter

---

## 📚 Tài Liệu Tham Khảo

### FakeStore API Documentation
- **URL**: https://fakestoreapi.com
- **Endpoints**: /products, /products/category, /products/categories

### Flutter Documentation
- **FutureBuilder**: https://flutter.dev/docs/cookbook/lists/mixed-list
- **ListView**: https://flutter.dev/docs/cookbook/lists/basic-list
- **HTTP Package**: https://pub.dev/packages/http

---

## 💡 Mẹo & Thủ Thuật

### Mẹo 1: Hot Reload
```bash
# Trong terminal, nhấn 'r' để hot reload
# Hoặc nhấn 'R' để hot restart (reset state)
```

### Mẹo 2: Debug Mode
```bash
# Xem console để debug
flutter run --verbose
```

### Mẹo 3: Mô Phỏng Mất Mạng
- Tắt WiFi/Mobile Data
- Bấm "Thử lại" để xem UI lỗi

---

## ✨ Tính Năng Nổi Bật

1. **Xử lý 3 Trạng Thái**: Loading, Success, Error
2. **Tìm Kiếm Real-time**: Cập nhật tức thì khi gõ
3. **Retry Logic**: Thử lại khi gặp lỗi
4. **Safe Error Handling**: Try-catch toàn diện
5. **Responsive Design**: Thích ứng với mọi kích thước màn hình
6. **Modular Code**: Dễ bảo trì và mở rộng

---

## 🎓 Bài Học

Qua bài tập này, bạn đã học được:
- ✅ Gọi API RESTful từ Flutter
- ✅ Xử lý lỗi an toàn với try-catch
- ✅ Tách code thành các module riêng biệt
- ✅ Xử lý các trạng thái khác nhau (Loading, Success, Error)
- ✅ Tìm kiếm real-time
- ✅ Tạo giao diện hấp dẫn với Flutter widgets

---

## 📞 Liên Hệ & Hỗ Trợ

Nếu có vấn đề, hãy kiểm tra:
1. Kết nối Internet
2. Phiên bản Flutter: `flutter --version`
3. Logs: `flutter run --verbose`
4. API Status: https://fakestoreapi.com

---

**Chúc mừng! 🎉 Bạn đã hoàn thành bài tập thành công!**
