# Ứng Dụng Hiển Thị Sản Phẩm - TH3 Ngô Quý Kiên

## 📋 Tổng Quan
Ứng dụng Flutter hiển thị danh sách sản phẩm từ FakeStore API với các tính năng đầy đủ:
- Thanh AppBar với định dạng bắt buộc
- Tìm kiếm sản phẩm theo tên (real-time)
- Xử lý 3 trạng thái: Loading, Success, Error
- Nút Retry khi gặp lỗi
- Cấu trúc code modular, dễ bảo trì

---

## 📁 Cấu Trúc Thư Mục

```
lib/
├── main.dart                           # Điểm vào ứng dụng
├── models/
│   └── product.dart                    # Model dữ liệu sản phẩm
├── services/
│   └── product_service.dart            # Dịch vụ gọi API
├── screens/
│   └── product_list_screen.dart        # Màn hình danh sách sản phẩm
└── widgets/
    └── product_card.dart               # Widget hiển thị thẻ sản phẩm
```

---

## 📝 Chi Tiết Các File

### 1. **lib/models/product.dart**
Định nghĩa cấu trúc dữ liệu sản phẩm:
```dart
class Product {
  - id: int
  - title: String
  - price: double
  - description: String
  - category: String
  - image: String
  - rating: Rating (rate, count)
}
```
- Phương thức `fromJson()` để parse dữ liệu từ API
- Phương thức `toJson()` để chuyển đổi ngược

### 2. **lib/services/product_service.dart**
Dịch vụ xử lý các yêu cầu API:
- `fetchProducts()` - Lấy tất cả sản phẩm
- `fetchProductsByCategory()` - Lấy sản phẩm theo danh mục
- `fetchCategories()` - Lấy danh sách danh mục
- **Try-catch** bắt tất cả các ngoại lệ
- Timeout 10 giây cho mỗi yêu cầu

### 3. **lib/widgets/product_card.dart**
Widget hiển thị một sản phẩm:
- Hình ảnh sản phẩm (80x80px)
- Tên sản phẩm (tối đa 2 dòng, cắt gọn)
- Danh mục
- Giá tiền (màu xanh)
- Đánh giá (sao, điểm, số lượng)

### 4. **lib/screens/product_list_screen.dart**
Màn hình chính với:
- **AppBar**: "TH3 – Ngô Quý Kiên -2351060457"
- **Search Bar**: Bo góc tròn, icon kính lúp, tìm kiếm real-time
- **FutureBuilder** để xử lý 3 trạng thái:
  - **Loading**: CircularProgressIndicator + Văn bản
  - **Success**: ListView của ProductCard
  - **Error**: Thông báo lỗi + nút "Thử lại"
- Lọc sản phẩm theo từ khóa (tiêu đề + mô tả)

### 5. **lib/main.dart**
Điểm vào ứng dụng, cấu hình Material Theme

---

## 🔧 Cách Cài Đặt

### 1. Đảm bảo pubspec.yaml đã cập nhật
```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.1.0
  cupertino_icons: ^1.0.8
```

### 2. Cài đặt dependencies
```bash
flutter pub get
```

### 3. Chạy ứng dụng
```bash
flutter run
```

---

## 🎨 Giao Diện & UX

### AppBar
- Tiêu đề: "TH3 – Ngô Quý Kiên -2351060457"
- Màu: Xanh dương (Colors.blue[700])

### Search Bar
- Bo góc: 12px
- Icon: search
- Hỗ trợ tìm kiếm real-time

### Product Card
- Bố cục: Hình ảnh + Thông tin ngang
- Hình ảnh: 80x80px, bo góc
- Nội dung: Tên (cắt gọn 2 dòng), danh mục, giá, đánh giá
- Margin: 12px ngang, 8px dọc
- Elevation: 2

### Trạng thái Loading
- CircularProgressIndicator
- Văn bản: "Đang tải dữ liệu..."

### Trạng thái Error
- Icon lỗi (error_outline)
- Thông báo lỗi chi tiết
- Nút "Thử lại" (ElevatedButton)

---

## ⚠️ Xử Lý Lỗi

### Try-Catch trong ProductService
```dart
try {
  // Gọi API
} on http.ClientException catch (e) {
  throw Exception('Network error: ${e.message}');
} catch (e) {
  throw Exception('Error: ${e.toString()}');
}
```

### Timeout Xử Lý
- Mỗi request có timeout 10 giây
- Thông báo lỗi rõ ràng: "Request timeout. Please check your connection."

### Error UI
- Hiển thị thông báo lỗi từ exception
- Nút "Thử lại" để tải lại dữ liệu

---

## 🔍 Tính Năng Tìm Kiếm

- Tìm kiếm theo **Tên sản phẩm** (title)
- Tìm kiếm theo **Mô tả** (description)
- Không phân biệt hoa/thường
- Cập nhật ngay khi gõ (real-time)

---

## 📦 Dependencies

| Package | Phiên bản | Mục đích |
|---------|----------|---------|
| flutter | SDK | Framework chính |
| http | ^1.1.0 | Gọi API REST |
| cupertino_icons | ^1.0.8 | Icon iOS |

---

## 🚀 API Endpoints

| Endpoint | Mô tả |
|----------|-------|
| GET /products | Lấy tất cả sản phẩm |
| GET /products/category/{category} | Lấy sản phẩm theo danh mục |
| GET /products/categories | Lấy danh sách danh mục |

**Base URL**: https://fakestoreapi.com

---

## 📱 Danh Mục Hàng Hóa

1. **electronics** - Điện tử
2. **jewelery** - Trang sức
3. **men's clothing** - Thời trang nam
4. **women's clothing** - Thời trang nữ

---

## ✅ Yêu Cầu Đã Thực Hiện

- ✅ Thanh AppBar với định dạng bắt buộc
- ✅ Gọi dữ liệu từ FakeStore API
- ✅ Model Product với đầy đủ thông tin
- ✅ Search Bar bo góc tròn, icon kính lúp
- ✅ Tìm kiếm real-time
- ✅ Xử lý 3 trạng thái: Loading, Success, Error
- ✅ Nút "Thử lại" khi gặp lỗi
- ✅ Tách code thành các file riêng biệt
- ✅ Try-catch bắt ngoại lệ an toàn

---

## 📞 Thông Tin Tác Giả

- **Họ tên**: Ngô Quý Kiên
- **MSSV**: 2351060457
- **Bài tập**: TH3

---

## 📄 License

Dự án này là bài tập học tập, không có license cụ thể.
