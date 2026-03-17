# Flutter Mobile Skill Reference
> AI coding agent reference for HarmonyV4 Flutter mobile project.

## 1. Project Structure
Clean Architecture: `domain`, `infrastructure`, `application`, `presentation`.
Never import `data/` classes from `presentation/`.

```
lib/
├── main.dart
├── core/
│   ├── api/
│   │   ├── api_client.dart          (top-level apiClient instance — NOT singleton class)
│   │   ├── interceptors/
│   │   │   ├── auth_interceptor.dart
│   │   │   └── error_interceptor.dart
│   │   └── api_response.dart
│   ├── theme/
│   │   ├── app_colors.dart          (exact hex from DESIGN_SYSTEM.md)
│   │   ├── app_text_styles.dart
│   │   └── app_theme.dart           (light + dark ThemeData)
│   ├── router/
│   │   └── app_router.dart          (GoRouter)
│   ├── storage/
│   │   └── secure_storage.dart      (flutter_secure_storage)
│   └── utils/
│       ├── date_utils.dart
│       └── geo_utils.dart           (Haversine if needed on client)
├── features/
│   ├── auth/
│   │   ├── domain/models/
│   │   ├── infrastructure/repositories/
│   │   ├── application/notifiers/   (Riverpod Notifier<T>)
│   │   └── presentation/screens/
│   ├── home/
│   ├── attendance/
│   ├── leaves/
│   ├── notifications/
│   └── profile/
└── shared/
    ├── widgets/
    │   ├── app_bar.dart
    │   ├── status_chip.dart
    │   ├── primary_button.dart
    │   ├── input_field.dart
    │   └── leave_type_icon.dart
    └── models/
```

## 2. Dependencies & Packages
```yaml
dependencies:
  flutter_riverpod: ^2.x      # State management (Riverpod 3)
  riverpod_annotation: ^2.x
  dio: ^5.x                   # HTTP client
  go_router: ^14.x            # Navigation
  flutter_secure_storage: ^9.x
  shared_preferences: ^2.x
  local_auth: ^2.x            # Biometrics
  geolocator: ^13.x           # GPS
  intl: ^0.19.x               # Date formatting
  freezed_annotation: ^2.x
  json_annotation: ^4.x

dev_dependencies:
  riverpod_generator: ^2.x
  freezed: ^2.x
  json_serializable: ^6.x
  build_runner: ^2.x
```

## 3. Riverpod 3 Rules
- Use `@riverpod` annotation + `Notifier<T>` with `build()` method
- NEVER use `StateNotifier` (deprecated pattern)
- Provider naming: `featureNameProvider` (camelCase)
- AsyncNotifier for async state, Notifier for sync

```dart
// CORRECT
@riverpod
class AttendanceNotifier extends _$AttendanceNotifier {
  @override
  AttendanceState build() => const AttendanceState.initial();

  Future<void> checkIn(double lat, double lng) async { ... }
}

// WRONG — do not use
class AttendanceNotifier extends StateNotifier<AttendanceState> { ... }
```

## 4. API Client
- Use top-level `apiClient` instance (NOT `ApiClient.instance`)
- Dio base options: baseUrl from env, 30s timeout
- Auth interceptor: injects Bearer token from secure storage
- Refresh interceptor: auto-refreshes on 401

```dart
// CORRECT
final response = await apiClient.post('/attendance/check-in', data: body);

// WRONG
final response = await ApiClient.instance.post(...);
```

## 5. Theme / Design System
- AppColors must use EXACT values from `figma_specs/DESIGN_SYSTEM.md`
- NO `Colors.blue`, `Colors.green` etc. — always use AppColors tokens
- Dark theme is default; light theme toggleable

```dart
// AppColors aliases (both names valid)
static const background = bgPrimary;   // #151515
static const card = bgSecondary;       // #1F1F1F
static const surface = bgTertiary;     // #2A2A2A

// AppTextStyles aliases
static const bodyMedium = body;        // 14px/400
static const bodySmall = label;        // 12px/600
static const titleMedium = title;      // 16px/600
```

## 6. Code Generation
Run after modifying Freezed models, JSON serializable, or Riverpod providers:
```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

## 7. Business Logic Rules (Iraqi Calendar)
- Working days: Sunday–Thursday (exclude Friday=5 and Saturday=6)
- Weekend: Friday + Saturday
- Timezone: Asia/Baghdad (UTC+3)
- Late threshold: 15 minutes after work start (configurable from settings)
- Half-day threshold: 4 hours worked

## 8. AI Agent Rules
1. Read the feature folder if it exists — never assume structure.
2. Read `figma_specs/screens/[ScreenName].md` BEFORE writing any UI.
3. Take a fresh `figma_take_screenshot` if implementation fidelity is uncertain.
4. Always run build_runner after modifying annotated classes.
5. State shape: model the full loading/error/success states in each Notifier.
6. Never hardcode strings — use constants or localization keys.
