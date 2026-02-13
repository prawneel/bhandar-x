# Bhandar X Frontend

Flutter cross-platform app for Bhandar X Inventory Management System.

## Quick Start

```bash
# Install dependencies
flutter pub get

# Run on Android
flutter run

# Run on iOS (macOS only)
flutter run -d ios

# Run on Web
flutter run -d chrome
```

## Project Structure

```
lib/
├── core/                    # Core functionality
│   ├── constants/           # API constants, app constants
│   ├── cubits/              # Global state (theme, etc.)
│   ├── router/              # GoRouter configuration
│   └── services/            # API service, storage service
│
├── features/                # Feature modules
│   ├── auth/                # Authentication
│   ├── dashboard/           # Dashboard
│   ├── products/            # Product management
│   ├── sales/               # Sales management
│   ├── stock/               # Stock management
│   └── ...
│
└── main.dart                # Application entry point
```

## State Management

The app uses BLoC (Business Logic Component) pattern for state management:

- **AuthBloc**: Authentication state
- **ThemeCubit**: Theme mode (light/dark)
- Feature-specific blocs for each screen

## Navigation

Uses `go_router` for declarative routing:

```dart
// Navigate to screen
context.push('/products');

// Navigate with parameters
context.push('/products/123');

// Go back
context.pop();
```

## API Integration

The `ApiService` class handles all API communication:

```dart
final apiService = ApiService();

// GET request
final response = await apiService.get('/products');

// POST request
final response = await apiService.post('/products', data: {...});
```

## Local Storage

Uses Hive and SharedPreferences for local storage:

```dart
// Save data
await storageService.saveUser(userData);

// Get data
final user = storageService.getUser();

// Cache data
await storageService.cacheData('key', data, expiry: Duration(hours: 1));
```

## Theming

Supports light and dark themes with Material Design 3:

```dart
// Toggle theme
context.read<ThemeCubit>().toggleTheme();

// Set specific theme
context.read<ThemeCubit>().setTheme(ThemeMode.dark);
```

## Building

### Android
```bash
flutter build apk --release
flutter build appbundle --release
```

### iOS
```bash
flutter build ios --release
```

### Web
```bash
flutter build web --release
```

## Testing

```bash
# Run unit tests
flutter test

# Run integration tests
flutter drive --target=test_driver/app.dart
```

## Code Generation

```bash
# Generate Hive adapters
flutter packages pub run build_runner build
```
