# 📖 QUICK REFERENCE GUIDE - Ứng Dụng Hiển Thị Sản Phẩm

**Ngô Quý Kiên - 2351060457**

---

## 🚀 KHỞI ĐỘNG NHANH

```bash
# 1. Cài dependencies
flutter pub get

# 2. Chạy ứng dụng
flutter run

# 3. Hot reload (khi coding)
# Nhấn 'r' trong terminal
```

---

## 📁 CẤU TRÚC DỰ ÁN

```
lib/
├── main.dart                  # Entry point (24 lines)
├── models/
│   └── product.dart          # Product & Rating models (60 lines)
├── services/
│   └── product_service.dart  # API calls (104 lines)
├── screens/
│   └── product_list_screen.dart  # Main UI (227 lines)
└── widgets/
    └── product_card.dart     # Product card widget (93 lines)
```

---

## 🎯 CHỨC NĂNG CHÍNH

### 1. AppBar
```dart
// File: lib/screens/product_list_screen.dart (line 63-67)
appBar: AppBar(
  title: const Text('TH3 – Ngô Quý Kiên -2351060457'),
  backgroundColor: Colors.blue[700],
),
```

### 2. API Call
```dart
// File: lib/services/product_service.dart (line 8-36)
Future<List<Product>> fetchProducts() async {
  try {
    // GET https://fakestoreapi.com/products
    // Returns: List<Product>
    // Timeout: 10 seconds
  } catch (e) {
    // Error handling
  }
}
```

### 3. Search (Real-time)
```dart
// File: lib/screens/product_list_screen.dart (line 31-46)
void _filterProducts() {
  final query = _searchController.text.toLowerCase();
  _filteredProducts = _allProducts.where((product) =>
    product.title.toLowerCase().contains(query) ||
    product.description.toLowerCase().contains(query)
  ).toList();
}
```

### 4. 3 States Handling
```dart
// File: lib/screens/product_list_screen.dart (line 95-200)

// LOADING (line 100-115)
if (snapshot.connectionState == ConnectionState.waiting) {
  return CircularProgressIndicator();
}

// ERROR (line 118-160)
else if (snapshot.hasError) {
  return ElevatedButton(label: 'Thử lại');
}

// SUCCESS (line 180-200)
else {
  return ListView.builder(...);
}
```

---

## 🔧 DEPENDENCIES

```yaml
# pubspec.yaml
dependencies:
  http: ^1.1.0    # HTTP requests
```

---

## 📝 YÊUTHIẾT DỮ LIỆU (Product Model)

```dart
// File: lib/models/product.dart
class Product {
  final int id;              // 1, 2, 3, ...
  final String title;        // "Product name"
  final double price;        // 29.99
  final String description;  // "Long description"
  final String category;     // "electronics"
  final String image;        // "https://..."
  final Rating rating;       // {rate: 3.5, count: 120}
}
```

---

## 🎨 UI COMPONENTS

### ProductCard Layout
```
┌─────────────────────────────┐
│ [Image] Title               │
│ 80x80  Category  Price  ⭐  │
└─────────────────────────────┘
```

### States
- **Loading**: Vòng xoay + "Đang tải dữ liệu..."
- **Success**: ListView của ProductCard
- **Error**: Icon + Thông báo + Nút "Thử lại"

---

## 🔄 ERROR HANDLING

```dart
// File: lib/services/product_service.dart
try {
  // API call
} on http.ClientException catch (e) {
  throw Exception('Network error: ${e.message}');
} catch (e) {
  throw Exception('Error: ${e.toString()}');
}
```

---

## 🔍 API ENDPOINTS

| Endpoint | Method | Mô Tả |
|----------|--------|-------|
| /products | GET | Tất cả sản phẩm |
| /products/category/{cat} | GET | Sản phẩm theo danh mục |
| /products/categories | GET | Danh sách danh mục |

**Base**: https://fakestoreapi.com

---

## ⚙️ CONFIGURATION

### Timeout
```dart
.timeout(const Duration(seconds: 10))
```

### Search
```dart
_searchController.addListener(_filterProducts);
```

### Retry
```dart
void _retryFetch() {
  setState(() => _loadProducts());
}
```

---

## 📱 TESTING

### Test Loading
1. Run app
2. See CircularProgressIndicator
3. Wait for data

### Test Search
1. Type in search bar
2. List updates instantly
3. Try keywords

### Test Error
1. Turn off internet
2. Click "Thử lại"
3. See error state
4. Turn on internet
5. Click "Thử lại" again

---

## 🐛 TROUBLESHOOTING

| Lỗi | Giải Pháp |
|-----|----------|
| Package not found | `flutter pub get` |
| Connection refused | Kiểm tra Internet |
| Images not showing | Check connection |
| Slow search | Normal with ~20 items |

---

## 📚 KEY FILES

- **Main**: [lib/main.dart](lib/main.dart)
- **Model**: [lib/models/product.dart](lib/models/product.dart)
- **Service**: [lib/services/product_service.dart](lib/services/product_service.dart)
- **Screen**: [lib/screens/product_list_screen.dart](lib/screens/product_list_screen.dart)
- **Widget**: [lib/widgets/product_card.dart](lib/widgets/product_card.dart)

---

## 📖 DOCUMENTATION

- **README**: [README.md](README.md)
- **Implementation**: [IMPLEMENTATION.md](IMPLEMENTATION.md)
- **Usage**: [USAGE_GUIDE.md](USAGE_GUIDE.md)
- **Summary**: [PROJECT_SUMMARY.md](PROJECT_SUMMARY.md)
- **Verification**: [VERIFICATION.md](VERIFICATION.md)
- **Report**: [COMPLETION_REPORT.md](COMPLETION_REPORT.md)

---

## ✅ CHECKLIST

- [x] AppBar: "TH3 – Ngô Quý Kiên -2351060457"
- [x] API: https://fakestoreapi.com/products
- [x] Model: Product (7 fields)
- [x] Search: Real-time filtering
- [x] States: Loading, Success, Error
- [x] Retry: Button & logic
- [x] Code: Modular (5 files)
- [x] Errors: Try-catch
- [x] Timeout: 10 seconds

---

## 🎉 STATUS: COMPLETE ✅

**Tất cả yêu cầu hoàn thành!**

- ✅ Code ready
- ✅ Docs complete
- ✅ Production ready

---

**Chúc mừng! 🎊**
