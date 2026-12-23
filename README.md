# ShopSphere - Cross Platform Flutter E-Commerce App

A production-ready Flutter e-commerce application built with Clean Architecture, Riverpod state management, REST networking with offline-first caching, declarative routing, local persistence, and a Material 3 design system.

## 🚀 Features

### State Management
- **Riverpod (`flutter_riverpod`)** - Decoupled, reactive, and testable state management using `Notifier`, `AsyncNotifier`, `FutureProvider`, and derived `Provider`s
- **AsyncValue** - Built-in loading, error, and data state handling across products, details, addresses, and orders
- **Feature-Scoped Providers** - Clean separation of providers for auth, products, cart, wishlist, addresses, checkout, and orders

### Networking & API
- **Dio** - Configured HTTP client (`DioClient`) with centralized base URL, timeouts, and JSON headers
- **DummyJSON Integration** - Live product catalog and product detail fetching from `https://dummyjson.com`
- **DTO Mapping** - Clean separation between remote `ProductDto` models and domain `Product` entities
- **Error Handling** - Structured `NetworkException` and `ParseException` mapping for timeouts, HTTP errors, cancellations, and connectivity issues

### Local Persistence & Offline Caching
- **SharedPreferences** - Lightweight local persistence injected via `sharedPreferencesProvider`
- **Offline-First Product Cache** - Products are cached with timestamps (`CachedProduct`, 30-minute freshness TTL) with automatic stale-cache fallback when offline
- **Cart & Wishlist Persistence** - Cart entries (`CartEntry`) and wishlist IDs hydrate automatically on app startup
- **Address & Order Storage** - Delivery addresses and placed order snapshots persist locally across restarts
- **Session Persistence** - Authenticated user session restoration on launch

### Navigation & Routing
- **GoRouter (`go_router`)** - Declarative URL-based routing centralized in `AppRouter`
- **Dynamic Route Parameters** - Path-based navigation for `/products/:productId`, `/checkout/success/:orderId`, and `/orders/:orderId`
- **Fallback Handling** - Built-in 404 `_NotFoundPage` with quick navigation back to home

### E-Commerce Flows
- **Home Discovery** - Header, search bar, category browsing, and featured products section
- **Product Catalog** - Real-time search, category/price/rating/stock filter bottom sheet, and sorting (featured, price low-to-high, price high-to-low, rating)
- **Product Details** - Multi-image gallery, pricing/discount info, stock status, wishlist toggle, and add-to-cart controls
- **Shopping Cart** - Quantity increment/decrement/removal, subtotal & discount summaries, and instant badge counts
- **Wishlist** - Toggle favorite products with a dedicated wishlist view
- **Checkout & Addresses** - Full delivery address CRUD with validation, default address auto-selection, and payment method selection (Mock Online Payment / Cash on Delivery)
- **Order Placement & History** - 9-step order placement flow with concurrency lock, rollback on failure, authoritative pricing calculation (free delivery over ₹999, ₹49 flat charge below), immutable order snapshots, success confirmation, history, and detail pages

### Authentication & Profile
- **Mock Auth System** - Local development/demo auth repository with login, registration, logout, and automatic session restoration
- **Profile Management** - Edit user name, phone number, and avatar URL via `EditProfileSheet`
- **Demo Account Support** - Pre-seeded demo credentials with a salted password transformation for easy evaluation (not for production auth)

### Theming & Design System
- **Material 3** - Custom light and dark themes built with `ThemeData` and `ColorScheme`
- **Centralized Design Tokens** - Dedicated `AppColors`, `AppSpacing`, and `AppTypography` definitions
- **Consistent Components** - Unified styling for `AppBar`, `ElevatedButton`, `OutlinedButton`, `TextButton`, `InputDecoration`, and `Card`

## 📁 Project Structure

```
lib/
├── app/
│   ├── router/
│   │   └── app_router.dart                          # GoRouter routes & 404 fallback
│   ├── theme/
│   │   ├── app_colors.dart                          # Light, dark & semantic color tokens
│   │   ├── app_spacing.dart                         # Layout & spacing tokens
│   │   ├── app_theme.dart                           # Material 3 light & dark ThemeData
│   │   └── app_typography.dart                      # TextTheme configuration
│   └── app.dart                                     # ShopSphereApp root widget
├── core/
│   ├── network/
│   │   ├── dio_client.dart                          # Centralized Dio client & base URL
│   │   └── network_exceptions.dart                  # NetworkException & ParseException
│   ├── storage/
│   │   └── local_storage_service.dart               # SharedPreferences Riverpod provider
│   └── widgets/
│       ├── error_view.dart                          # Reusable error state widget
│       └── loading_view.dart                        # Reusable loading state widget
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   ├── datasources/auth_local_data_source.dart
│   │   │   └── repositories/mock_auth_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── models/{auth_state.dart, user.dart}
│   │   │   └── repositories/auth_repository.dart
│   │   └── presentation/
│   │       ├── pages/{login_page.dart, register_page.dart}
│   │       ├── providers/auth_providers.dart
│   │       └── widgets/demo_account_card.dart
│   ├── cart/
│   │   ├── data/
│   │   │   ├── datasources/cart_local_data_source.dart
│   │   │   └── models/{cart_entry.dart, cart_item.dart}
│   │   └── presentation/
│   │       ├── pages/cart_page.dart
│   │       ├── providers/cart_provider.dart
│   │       └── widgets/{cart_item_card.dart, cart_summary.dart}
│   ├── checkout/
│   │   ├── data/
│   │   │   ├── datasources/address_local_data_source.dart
│   │   │   └── repositories/address_repository.dart
│   │   ├── domain/models/delivery_address.dart
│   │   └── presentation/
│   │       ├── pages/{address_management_page.dart, checkout_page.dart}
│   │       ├── providers/{address_providers.dart, checkout_provider.dart}
│   │       └── widgets/
│   │           ├── address_card.dart
│   │           ├── address_form_sheet.dart
│   │           ├── order_items_preview.dart
│   │           ├── order_pricing_card.dart
│   │           └── payment_method_selector.dart
│   ├── home/
│   │   └── presentation/
│   │       ├── pages/home_page.dart
│   │       └── widgets/
│   │           ├── category_card.dart
│   │           ├── category_section.dart
│   │           ├── featured_products_section.dart
│   │           ├── home_header.dart
│   │           └── home_search_bar.dart
│   ├── orders/
│   │   ├── data/
│   │   │   ├── datasources/order_local_data_source.dart
│   │   │   └── repositories/order_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── models/
│   │   │   │   ├── order.dart
│   │   │   │   ├── order_item.dart
│   │   │   │   ├── order_pricing_calculator.dart
│   │   │   │   ├── order_status.dart
│   │   │   │   └── payment_method.dart
│   │   │   └── repositories/order_repository.dart
│   │   └── presentation/
│   │       ├── pages/
│   │       │   ├── order_details_page.dart
│   │       │   ├── order_history_page.dart
│   │       │   └── order_success_page.dart
│   │       └── providers/order_providers.dart
│   ├── products/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   ├── product_local_data_source.dart
│   │   │   │   └── product_remote_data_source.dart
│   │   │   ├── mock/mock_products.dart
│   │   │   ├── models/{cached_product.dart, product_dto.dart}
│   │   │   └── repositories/product_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── entities/product.dart
│   │   │   └── repositories/product_repository.dart
│   │   └── presentation/
│   │       ├── pages/{product_catalog_page.dart, product_details_page.dart}
│   │       ├── providers/product_providers.dart
│   │       └── widgets/
│   │           ├── product_card.dart
│   │           ├── product_filter_sheet.dart
│   │           ├── product_image_gallery.dart
│   │           ├── product_info.dart
│   │           └── product_sort_sheet.dart
│   ├── profile/
│   │   └── presentation/
│   │       ├── pages/profile_page.dart
│   │       └── widgets/edit_profile_sheet.dart
│   └── wishlist/
│       ├── data/datasources/wishlist_local_data_source.dart
│       └── presentation/
│           ├── pages/wishlist_page.dart
│           └── providers/wishlist_provider.dart
└── main.dart                                        # App entry point & ProviderScope

test/
├── features/
│   ├── auth/
│   │   ├── auth_notifier_test.dart
│   │   ├── mock_auth_repository_test.dart
│   │   └── user_model_test.dart
│   ├── checkout/
│   │   └── address_validation_test.dart
│   └── orders/
│       ├── order_placement_controller_test.dart
│       ├── order_pricing_calculator_test.dart
│       └── order_repository_test.dart
└── widget_test.dart
```

## 🛠 Setup & Installation

### Prerequisites
- Dart SDK (`^3.12.0`)
- Flutter SDK (compatible with Dart `^3.12.0`)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/bikashgupta-dev/flutter_ecommerce.git
   cd flutter_ecommerce
   ```

2. Install dependencies:
   ```bash
   flutter pub get
   ```

3. Run the app:
   ```bash
   flutter run
   ```

## 🔧 Configuration

### API Configuration
Update the REST API base URL and timeouts in:
- `lib/core/network/dio_client.dart` (currently `https://dummyjson.com` with 10s connect/receive/send timeouts)

### Cache Configuration
Adjust the product cache freshness TTL in:
- `lib/features/products/data/repositories/product_repository_impl.dart` (`productCacheDuration`, currently `Duration(minutes: 30)`)

### Pricing Configuration
Configure delivery charge and free-delivery threshold in:
- `lib/features/orders/domain/models/order_pricing_calculator.dart` (`freeDeliveryThreshold = 999.0`, `standardDeliveryCharge = 49.0`)

### Theme Mode
Switch default `ThemeMode` (`light`, `dark`, or `system`) in:
- `lib/app/app.dart`

### Demo Auth Credentials
A pre-seeded demo account is available in `lib/features/auth/data/repositories/mock_auth_repository_impl.dart` for testing login flows:
- **Email:** `alex.morgan@example.com`
- **Password:** `Password123`

## 📱 Usage Examples

### State Management with Riverpod
```dart
// Watch filtered catalog products
final products = ref.watch(filteredProductsAsyncProvider);

// Update search query or sort option
ref.read(productCatalogNotifierProvider.notifier).setSearchQuery('watch');
ref.read(productCatalogNotifierProvider.notifier).setSortOption(ProductSortOption.rating);

// Read total cart item count
final itemCount = ref.watch(cartItemCountProvider);
```

### Cart & Wishlist Actions
```dart
// Add or update cart items
ref.read(cartNotifierProvider.notifier).addToCart(product);
ref.read(cartNotifierProvider.notifier).increaseQuantity(product.id);
ref.read(cartNotifierProvider.notifier).decreaseQuantity(product.id);

// Toggle wishlist status
ref.read(wishlistNotifierProvider.notifier).toggleWishlist(product.id);
final isWishlisted = ref.watch(isWishlistedProvider(product.id));
```

### Authentication
```dart
// Sign in
final success = await ref.read(authNotifierProvider.notifier).login(
  email: 'alex.morgan@example.com',
  password: 'Password123',
);

// Update profile
await ref.read(authNotifierProvider.notifier).updateProfile(
  name: 'Alex Morgan',
  phoneNumber: '9876543210',
);

// Sign out
await ref.read(authNotifierProvider.notifier).logout();
```

### Placing an Order
```dart
// Runs validation, pricing calculation, persistence, rollback on error, and cart clearing
final order = await ref.read(orderPlacementControllerProvider).placeOrder();
if (order != null) {
  context.go('/checkout/success/${order.id}');
}
```

### Caching & API Fetching
```dart
// Automatically checks 30-min cache, fetches from DummyJSON, and falls back offline
final products = await ref.read(productRepositoryProvider).getProducts();

// Fetch a single product with offline cache fallback
final product = await ref.read(productRepositoryProvider).getProductById('1');
```

## 🧭 App Routes

| Route | Screen | Description |
| --- | --- | --- |
| `/` | `HomePage` | Landing page with search, categories & featured products |
| `/products` | `ProductCatalogPage` | Searchable, filterable & sortable catalog |
| `/products/:productId` | `ProductDetailsPage` | Product gallery, details, wishlist & add-to-cart |
| `/cart` | `CartPage` | Shopping cart & pricing summary |
| `/wishlist` | `WishlistPage` | Saved favorite products |
| `/checkout` | `CheckoutPage` | Address selection, payment method & order placement |
| `/checkout/addresses` | `AddressManagementPage` | Add, edit, delete & set default delivery address |
| `/checkout/success/:orderId` | `OrderSuccessPage` | Order confirmation view |
| `/orders` | `OrderHistoryPage` | Past placed orders list |
| `/orders/:orderId` | `OrderDetailsPage` | Individual order snapshot details |
| `/login` | `LoginPage` | Sign in with demo account support |
| `/register` | `RegisterPage` | Create a new local account |
| `/profile` | `ProfilePage` | Account overview, profile editing & sign out |

## 🎨 Theming

The app uses custom Material 3 themes defined in `lib/app/theme/app_theme.dart`:

```dart
MaterialApp.router(
  theme: AppTheme.light,
  darkTheme: AppTheme.dark,
  themeMode: ThemeMode.light,
  routerConfig: AppRouter.config,
);
```

Core palette tokens (`lib/app/theme/app_colors.dart`):
- **Light:** Primary `#2563EB` (Royal Blue), Secondary `#0F172A` (Slate 900), Background `#F8FAFC`
- **Dark:** Primary `#3B82F6`, Secondary `#F8FAFC`, Background `#0F172A`, Surface `#1E293B`
- **Status:** Success `#10B981`, Warning `#F59E0B`, Error `#EF4444`

## 🧪 Testing

Run the test suite with:
```bash
flutter test
```

Included tests cover:
- **Auth** - `auth_notifier_test.dart`, `mock_auth_repository_test.dart`, `user_model_test.dart`
- **Checkout** - `address_validation_test.dart`
- **Orders** - `order_placement_controller_test.dart`, `order_pricing_calculator_test.dart`, `order_repository_test.dart`
- **Widget** - `widget_test.dart`

## 📦 Dependencies

### Core Dependencies
- `flutter_riverpod` (`^3.4.3`) - State management & dependency injection
- `go_router` (`^18.0.1`) - Declarative routing & deep linking
- `dio` (`^5.11.1`) - HTTP client for REST API requests
- `shared_preferences` (`^2.5.5`) - Local persistence & offline caching
- `cupertino_icons` (`^1.0.8`) - iOS-style icon set

### Development Dependencies
- `flutter_test` - Unit and widget testing framework
- `flutter_lints` (`^6.0.0`) - Recommended Dart/Flutter lint rules

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run `flutter test` and `flutter analyze`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the source documentation inside `lib/`
- Review the unit tests in `test/`

---

**Built with ❤️ using Flutter, Riverpod, and Clean Architecture**
