# 🔍 Xác Minh Yêu Cầu - Snippets Chính

## 1️⃣ AppBar với Tên Bắt Buộc

**File**: [lib/screens/product_list_screen.dart](lib/screens/product_list_screen.dart#L63-L67)

```dart
appBar: AppBar(
  title: const Text('TH3 – Ngô Quý Kiên -2351060457'),
  backgroundColor: Colors.blue[700],
  elevation: 0,
),
```

✅ **Yêu cầu**: Thanh AppBar bắt buộc hiển thị theo cú pháp: TH3 – Ngô Quý Kiên -2351060457
✅ **Trạng thái**: Hoàn thành

---

## 2️⃣ Gọi Dữ Liệu API

**File**: [lib/services/product_service.dart](lib/services/product_service.dart#L6-L36)

```dart
static const String baseUrl = 'https://fakestoreapi.com';

Future<List<Product>> fetchProducts() async {
  try {
    final response = await http.get(
      Uri.parse('$baseUrl/products'),
      headers: {
        'Content-Type': 'application/json',
      },
    ).timeout(
      const Duration(seconds: 10),
      onTimeout: () {
        throw Exception('Request timeout. Please check your connection.');
      },
    );

    if (response.statusCode == 200) {
      final List<dynamic> jsonData = jsonDecode(response.body);
      final products = jsonData
          .map((product) => Product.fromJson(product as Map<String, dynamic>))
          .toList();
      return products;
    }
  } on http.ClientException catch (e) {
    throw Exception('Network error: ${e.message}');
  } catch (e) {
    throw Exception('Error: ${e.toString()}');
  }
}
```

✅ **Yêu cầu**: Gọi dữ liệu API từ https://fakestoreapi.com/products
✅ **Trạng thái**: Hoàn thành

---

## 3️⃣ Cấu Trúc Dữ Liệu Sản Phẩm

**File**: [lib/models/product.dart](lib/models/product.dart#L15-L32)

```dart
class Product {
  final int id;                    // ✅ Số định danh duy nhất (Number)
  final String title;              // ✅ Tên sản phẩm (String)
  final double price;              // ✅ Giá bán (Number)
  final String description;        // ✅ Mô tả chi tiết (String)
  final String category;           // ✅ Danh mục (String)
  final String image;              // ✅ URL hình ảnh (String)
  final Rating rating;             // ✅ Đánh giá (rate + count)

  factory Product.fromJson(Map<String, dynamic> json) {
    return Product(
      id: json['id'] ?? 0,
      title: json['title'] ?? 'No title',
      price: (json['price'] ?? 0).toDouble(),
      description: json['description'] ?? 'No description',
      category: json['category'] ?? 'No category',
      image: json['image'] ?? '',
      rating: Rating.fromJson(json['rating'] ?? {'rate': 0, 'count': 0}),
    );
  }
}
```

✅ **Yêu cầu**: Cấu trúc dữ liệu sản phẩm đầy đủ
✅ **Trạng thái**: Hoàn thành

---

## 4️⃣ Các Danh Mục Hàng Hóa

**File**: [lib/services/product_service.dart](lib/services/product_service.dart#L73-L104)

```dart
Future<List<String>> fetchCategories() async {
  // API endpoint: /products/categories
  // Trả về: ["electronics", "jewelery", "men's clothing", "women's clothing"]
}
```

✅ **4 Danh Mục**:
1. **electronics** - Điện tử
2. **jewelery** - Trang sức
3. **men's clothing** - Thời trang nam
4. **women's clothing** - Thời trang nữ

✅ **Trạng thái**: Hỗ trợ qua API endpoint

---

## 5️⃣ Thanh Tìm Kiếm (Search Bar)

**File**: [lib/screens/product_list_screen.dart](lib/screens/product_list_screen.dart#L72-L91)

```dart
TextField(
  controller: _searchController,
  decoration: InputDecoration(
    hintText: 'Tìm kiếm sản phẩm...',
    prefixIcon: const Icon(Icons.search),  // ✅ Icon kính lúp
    border: OutlineInputBorder(
      borderRadius: BorderRadius.circular(12),  // ✅ Bo góc tròn
      borderSide: const BorderSide(color: Colors.grey),
    ),
    // ...
  ),
),
```

✅ **Yêu cầu**: 
- Nằm ngay dưới AppBar
- Bo góc tròn (12px)
- Icon kính lúp
- Kích hoạt tìm kiếm real-time

✅ **Trạng thái**: Hoàn thành

---

## 6️⃣ Tìm Kiếm Theo Tên Sản Phẩm (Real-time)

**File**: [lib/screens/product_list_screen.dart](lib/screens/product_list_screen.dart#L31-L46)

```dart
void _filterProducts() {
  final query = _searchController.text.toLowerCase();

  setState(() {
    if (query.isEmpty) {
      _filteredProducts = _allProducts;
    } else {
      _filteredProducts = _allProducts
          .where((product) =>
              product.title.toLowerCase().contains(query) ||  // ✅ Tìm theo title
              product.description.toLowerCase().contains(query))  // ✅ Tìm theo description
          .toList();
    }
  });
}

// Kích hoạt trong initState:
_searchController.addListener(_filterProducts);  // ✅ Real-time
```

✅ **Yêu cầu**:
- Tìm kiếm theo Tên sản phẩm
- Real-time (cập nhật khi gõ)
- Không phân biệt hoa/thường

✅ **Trạng thái**: Hoàn thành

---

## 7️⃣ Xử Lý 3 Trạng Thái

**File**: [lib/screens/product_list_screen.dart](lib/screens/product_list_screen.dart#L95-L200)

### 7.1 - Loading State

```dart
if (snapshot.connectionState == ConnectionState.waiting) {
  // Loading State
  return const Center(
    child: Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        CircularProgressIndicator(),  // ✅ Vòng xoay
        SizedBox(height: 16),
        Text(
          'Đang tải dữ liệu...',  // ✅ Văn bản
          style: TextStyle(
            fontSize: 16,
            fontWeight: FontWeight.w500,
          ),
        ),
      ],
    ),
  );
}
```

✅ **Yêu cầu**:
- CircularProgressIndicator (vòng xoay)
- Không để màn hình trắng tinh
- Thông báo rõ ràng

✅ **Trạng thái**: Hoàn thành

---

### 7.2 - Success State

```dart
else if (!snapshot.hasError && snapshot.hasData && snapshot.data!.isNotEmpty) {
  // Success State
  _allProducts = snapshot.data!;
  _filterProducts();

  if (_filteredProducts.isEmpty) {
    return Center(
      child: Text('Không tìm thấy sản phẩm nào'),
    );
  }

  return ListView.builder(  // ✅ ListView
    itemCount: _filteredProducts.length,
    itemBuilder: (context, index) {
      return ProductCard(product: _filteredProducts[index]);  // ✅ ProductCard
    },
  );
}
```

**ProductCard** - [lib/widgets/product_card.dart](lib/widgets/product_card.dart):

```dart
Card(
  margin: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
  elevation: 2,
  shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(8)),
  child: Padding(
    padding: const EdgeInsets.all(12),
    child: Row(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        // Image: 80x80px, bo góc
        // Title: maxLines 2, overflow ellipsis
        // Category, Price (xanh), Rating (sao)
      ],
    ),
  ),
)
```

✅ **Yêu cầu**:
- Dữ liệu được map vào Model
- Hiển thị ListView
- Card gọn gàng, khoảng cách hợp lý
- Text dài được cắt gọn

✅ **Trạng thái**: Hoàn thành

---

### 7.3 - Error State

```dart
else if (snapshot.hasError) {
  // Error State
  return Center(
    child: Padding(
      padding: const EdgeInsets.all(24),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(
            Icons.error_outline,  // ✅ Icon lỗi
            size: 64,
            color: Colors.red[300],
          ),
          const SizedBox(height: 16),
          Text(
            'Lỗi tải dữ liệu',
            style: TextStyle(
              fontSize: 18,
              fontWeight: FontWeight.bold,
              color: Colors.red[700],
            ),
          ),
          const SizedBox(height: 8),
          Text(
            snapshot.error.toString(),  // ✅ Thông báo lỗi
            textAlign: TextAlign.center,
            style: TextStyle(
              fontSize: 14,
              color: Colors.grey[600],
            ),
          ),
          const SizedBox(height: 24),
          ElevatedButton.icon(
            onPressed: _retryFetch,  // ✅ Nút "Thử lại"
            icon: const Icon(Icons.refresh),
            label: const Text('Thử lại'),
            style: ElevatedButton.styleFrom(
              backgroundColor: Colors.blue[700],
              padding: const EdgeInsets.symmetric(
                horizontal: 32,
                vertical: 12,
              ),
            ),
          ),
        ],
      ),
    ),
  );
}
```

```dart
void _retryFetch() {  // ✅ Hàm Retry
  setState(() {
    _loadProducts();
  });
}
```

✅ **Yêu cầu**:
- Thông báo lỗi rõ ràng
- Nút "Thử lại" (Retry)
- Gọi lại API khi bấm

✅ **Trạng thái**: Hoàn thành

---

## 8️⃣ Tách File (Modular Code)

**Cấu trúc:**

```
lib/
├── main.dart                          # ✅ Điểm vào
├── models/
│   └── product.dart                   # ✅ Model Product
├── services/
│   └── product_service.dart           # ✅ API Service
├── screens/
│   └── product_list_screen.dart       # ✅ Màn hình chính
└── widgets/
    └── product_card.dart              # ✅ Widget Card
```

✅ **Yêu cầu**:
- Không viết tất cả vào main.dart
- Tách riêng Model, Service, Screen, Widget
- Dễ bảo trì và mở rộng

✅ **Trạng thái**: Hoàn thành

---

## 9️⃣ Bắt Lỗi - Try-Catch

**File**: [lib/services/product_service.dart](lib/services/product_service.dart#L9-L36)

```dart
Future<List<Product>> fetchProducts() async {
  try {
    final response = await http
        .get(
          Uri.parse('$baseUrl/products'),
          headers: {
            'Content-Type': 'application/json',
          },
        )
        .timeout(
          const Duration(seconds: 10),  // ✅ Timeout 10 giây
          onTimeout: () {
            throw Exception('Request timeout. Please check your connection.');
          },
        );

    if (response.statusCode == 200) {
      // Xử lý dữ liệu
      return products;
    } else {
      throw Exception('Failed to load products. Status code: ${response.statusCode}');
    }
  } on http.ClientException catch (e) {  // ✅ Bắt ClientException
    throw Exception('Network error: ${e.message}');
  } catch (e) {  // ✅ Bắt ngoại lệ chung
    throw Exception('Error: ${e.toString()}');
  }
}
```

✅ **Yêu cầu**:
- Try-catch bắt tất cả ngoại lệ
- Timeout 10 giây
- Thông báo lỗi rõ ràng
- An toàn, không crash

✅ **Trạng thái**: Hoàn thành

---

## 📝 Tổng Kết

| Yêu Cầu | Trạng Thái | File/Vị Trí |
|---------|-----------|----------|
| AppBar bắt buộc | ✅ | [lib/screens/product_list_screen.dart#L65](lib/screens/product_list_screen.dart#L65) |
| Gọi API | ✅ | [lib/services/product_service.dart#L6](lib/services/product_service.dart#L6) |
| Model Product | ✅ | [lib/models/product.dart#L15](lib/models/product.dart#L15) |
| 4 Danh mục | ✅ | [lib/services/product_service.dart#L73](lib/services/product_service.dart#L73) |
| Search Bar | ✅ | [lib/screens/product_list_screen.dart#L72](lib/screens/product_list_screen.dart#L72) |
| Real-time Search | ✅ | [lib/screens/product_list_screen.dart#L31](lib/screens/product_list_screen.dart#L31) |
| Loading State | ✅ | [lib/screens/product_list_screen.dart#L100](lib/screens/product_list_screen.dart#L100) |
| Success State | ✅ | [lib/screens/product_list_screen.dart#L180](lib/screens/product_list_screen.dart#L180) |
| Error State | ✅ | [lib/screens/product_list_screen.dart#L118](lib/screens/product_list_screen.dart#L118) |
| Retry Button | ✅ | [lib/screens/product_list_screen.dart#L49](lib/screens/product_list_screen.dart#L49) |
| Modular Code | ✅ | lib/models, lib/services, lib/screens, lib/widgets |
| Try-Catch | ✅ | [lib/services/product_service.dart#L9](lib/services/product_service.dart#L9) |
| Timeout | ✅ | [lib/services/product_service.dart#L17](lib/services/product_service.dart#L17) |

**🎉 Tất cả 13 yêu cầu đều hoàn thành!**
