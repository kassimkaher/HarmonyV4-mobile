# HarmonyV4 Mobile — TASKS.md
**Stack**: Flutter 3 + Riverpod 3 + GoRouter + Dio
**Design**: figma_specs/screens/*.md + DESIGN_SYSTEM.md
**Standards**: FLUTTER_STANDARDS.md | CONSTITUTION.md

---

## Phase 0: Project Scaffold
- [ ] 0.1 `flutter create mobile --org com.harmonyv4` — with null safety
- [ ] 0.2 Add pubspec.yaml dependencies: flutter_riverpod, riverpod_annotation, riverpod_generator, dio, go_router, flutter_secure_storage, shared_preferences, local_auth, geolocator, intl, freezed_annotation, json_annotation, build_runner, freezed, json_serializable
- [ ] 0.3 Create folder structure per FLUTTER_STANDARDS.md: `core/`, `features/`, `shared/`
- [ ] 0.4 `core/api/api_client.dart` — Dio instance with base URL, auth interceptor (inject Bearer), error interceptor, 30s timeout
- [ ] 0.5 `core/storage/secure_storage.dart` — read/write accessToken, refreshToken
- [ ] 0.6 `core/router/app_router.dart` — GoRouter with routes: /, /login, /biometrics, /home, /attendance, /attendance/:date, /attendance/correction, /leaves, /leaves/:id, /leaves/new, /notifications, /profile
- [ ] 0.7 Auth redirect: if no token → /login, else → /home
- [ ] 0.8 `core/theme/app_colors.dart` — exact hex values from DESIGN_SYSTEM.md
- [ ] 0.9 `core/theme/app_text_styles.dart` — Inter font, all tokens from DESIGN_SYSTEM.md
- [ ] 0.10 `core/theme/app_theme.dart` — light ThemeData + dark ThemeData using AppColors
- [ ] 0.11 `main.dart` — ProviderScope, MaterialApp.router with GoRouter, theme toggle support

---

## Phase 1: Shared Widgets
> Read DESIGN_SYSTEM.md before each widget.

- [ ] 1.1 `shared/widgets/primary_button.dart` — full width, 52px height, 12px radius, primary color, loading state
- [ ] 1.2 `shared/widgets/secondary_button.dart` — outline/dark style per theme
- [ ] 1.3 `shared/widgets/input_field.dart` — 52px height, 12px radius, label above, leading icon, password toggle
- [ ] 1.4 `shared/widgets/status_chip.dart` — Present/Late/Absent/Approved/Pending/Rejected, correct bg+text colors
- [ ] 1.5 `shared/widgets/app_bar_widget.dart` — back arrow + title + optional right action
- [ ] 1.6 `shared/widgets/leave_type_icon.dart` — 44×44px colored tile per leave type
- [ ] 1.7 `shared/widgets/file_upload_row.dart` — "Add Supporting Files" + Upload button + caption
- [ ] 1.8 `shared/widgets/bottom_nav_bar.dart` — 5 tabs: Home | Attendance | Leaves | Notifications | Profile, active: primary color
- [ ] 1.9 `shared/widgets/section_header.dart` — title (left) + optional action link (right)

---

## Phase 2: Auth Feature
> Design ref: `figma_specs/screens/Login.md`

- [ ] 2.1 `features/auth/domain/models/auth_models.dart` — User, LoginRequest, LoginResponse (Freezed)
- [ ] 2.2 `features/auth/infrastructure/repositories/auth_repository.dart` — login(), refresh(), logout()
- [ ] 2.3 `features/auth/application/notifiers/auth_notifier.dart` — Riverpod Notifier, login(), logout(), loadFromStorage()
- [ ] 2.4 `features/auth/presentation/screens/login_screen.dart`:
  - GradientHeader: 135deg `#A78BFA → #F9A8D4 → #FDE68A`, height: ~220px, radius BL 32px
  - Harmony logo + "Your HR portal" subtitle
  - "Welcome" (28px/700) + "Sign in to your account" (14px/400)
  - EmailInput + PasswordInput (with eye toggle)
  - "Forgot password?" right-aligned, primary color
  - Login button (full width, primary, 52px)
  - "Or use biometrics" row (fingerprint icon + text)
- [ ] 2.5 `features/auth/presentation/screens/biometrics_screen.dart`:
  - Fingerprint icon box (96px, radius 24px, bgTertiary bg)
  - "Enable Biometrics" title + subtitle
  - Enable button (primary) + Maybe Later button (secondary)
- [ ] 2.6 `core/utils/biometric_service.dart` — local_auth wrapper
- [ ] 2.7 Run build_runner after Freezed models

---

## Phase 3: Home Feature
> Design ref: `figma_specs/screens/Home.md`

- [ ] 3.1 `features/home/domain/models/home_models.dart` — TodayStatus, UpcomingEvent, QuickTile (Freezed)
- [ ] 3.2 `features/home/infrastructure/repositories/home_repository.dart` — getTodayStatus(), getUpcomingEvents()
- [ ] 3.3 `features/home/application/notifiers/home_notifier.dart`
- [ ] 3.4 `features/home/presentation/screens/home_screen.dart`:
  - AppBar: Avatar (40px circle) + Name + Role subtitle + BellIcon (40×40, bgSecondary, radius 12px)
  - TodayStatusCard: teal bg (`#0D9488`), "Today's Status", "Not Clocked In", LocationChip (GPS icon + "Within Radius", rgba white 20%), ClockIn button + History button row
  - UpcomingSection: horizontal scroll, EventCards (160px wide, bgSecondary, radius 16px)
  - QuickAccessSection: 2×2 grid, each tile 72px height, bgSecondary, colored icon boxes
    - Payslips (#15803D) | Calendar (#B45309) | Team (#86198F) | Leaves (#0E7490)
- [ ] 3.5 Navigation: bottom nav integration

---

## Phase 4: Attendance Feature
> Design ref: `figma_specs/screens/Attendance.md`

- [ ] 4.1 `features/attendance/domain/models/` — AttendanceRecord, AttendanceSummary, DayDetails, CorrectionRequest (Freezed)
- [ ] 4.2 `features/attendance/infrastructure/repositories/attendance_repository.dart`:
  - checkIn(), checkOut(), getHistory(), getDayDetails(), submitCorrection()
- [ ] 4.3 `features/attendance/application/notifiers/attendance_notifier.dart`
- [ ] 4.4 `features/attendance/presentation/screens/attendance_list_screen.dart`:
  - AppBar: ← "Attendance"
  - MonthSelector row (dropdown + View toggle + refresh icon)
  - SummaryRow: 3 chips (Present/Late/Absent counts)
  - View toggle: List ↔ Calendar
  - AttendanceCards: bgSecondary, radius 16px, date + IN/OUT/HOURS + StatusChip
- [ ] 4.5 `features/attendance/presentation/screens/attendance_calendar_screen.dart`:
  - Same header as list
  - Calendar grid: 7 columns, colored circle dots per status
  - Multi-month scrollable
- [ ] 4.6 `features/attendance/presentation/screens/day_details_screen.dart`:
  - DateHeader + StatusChip
  - TimeGrid: Clock In | Clock Out | Total Hours (teal) | Difference (amber)
  - LocationCard: Clock In/Out locations + GPS+WiFi badge
  - "Request Adjustment" secondary button
- [ ] 4.7 `features/attendance/presentation/screens/correction_request_screen.dart`:
  - DateHeader + form: Correct Clock-In, Correct Clock-Out (time pickers), Reason textarea, FileUpload
  - Submit button (disabled until form valid)
- [ ] 4.8 Geo-fence: `core/utils/geo_service.dart` — geolocator getCurrentPosition(), compare to settings
- [ ] 4.9 Run build_runner

---

## Phase 5: Leaves Feature
> Design ref: `figma_specs/screens/Leaves.md`

- [ ] 5.1 `features/leaves/domain/models/` — LeaveRequest, LeaveBalance, LeaveDetail, Timeline (Freezed)
- [ ] 5.2 `features/leaves/infrastructure/repositories/leave_repository.dart`:
  - getLeaves(), getBalance(), submitLeave(), withdrawLeave(), getDetail()
- [ ] 5.3 `features/leaves/application/notifiers/leave_notifier.dart`
- [ ] 5.4 `features/leaves/presentation/screens/leaves_list_screen.dart`:
  - AppBar + Policy button (right)
  - FilterRow (month dropdown + View + sort)
  - LeaveBalanceBar (progress segments: teal/amber/blue, 6px height)
  - LeaveCards: TypeIconBox (44px, colored per type) + name + date + StatusChip
  - NewRequestFAB (purple, radius 24px, fixed bottom right)
- [ ] 5.5 `features/leaves/presentation/screens/leave_calendar_screen.dart`
- [ ] 5.6 `features/leaves/presentation/screens/leave_detail_screen.dart`:
  - DateRange header + StatusChip
  - DetailsSection: key-value rows with dividers (Leave Type, From, To, Duration, Reason)
  - Timeline: 3-step vertical (submitted → review → decision) with left colored border
  - Withdraw button (crimson/rose) — shown only for PENDING leaves
- [ ] 5.7 `features/leaves/presentation/screens/new_leave_request_screen.dart`:
  - Leave Type dropdown
  - Balance banner: teal bg, "12 Days available" — fetch from API
  - From/To date pickers (calendar icon trailing)
  - Reason textarea + FileUpload
  - Submit button (disabled if dates not selected)
- [ ] 5.8 Run build_runner

---

## Phase 6: Notifications Feature
> Design ref: `figma_specs/screens/Notifications.md`

- [ ] 6.1 `features/notifications/domain/models/` — Notification, NotificationSettings (Freezed)
- [ ] 6.2 `features/notifications/infrastructure/repositories/notification_repository.dart`
- [ ] 6.3 `features/notifications/application/notifiers/notification_notifier.dart`
- [ ] 6.4 `features/notifications/presentation/screens/notifications_screen.dart`:
  - FilterTabs: All | Personal | General (active: purple pill)
  - NotificationCards: IconBox (44px, colored per type) + title + body (2 lines max) + timestamp
  - Group headers: "Today", "Last 7 Days"
- [ ] 6.5 `features/notifications/presentation/screens/notification_history_screen.dart`
- [ ] 6.6 `features/notifications/presentation/screens/notification_settings_screen.dart`:
  - Section: General — SettingRows with Toggle switches (active: primary purple)
  - Section: Attendance (clock reminder, reminder type)
  - Section: Email (receive emails toggle)
- [ ] 6.7 Bottom sheet overlays: Notifications panel, Emails panel, Team panel (list with checkboxes)
- [ ] 6.8 Run build_runner

---

## Phase 7: Profile Feature
- [ ] 7.1 `features/profile/presentation/screens/profile_screen.dart`
  - Avatar, name, role, department, job title
  - Settings: Theme toggle (light/dark), Biometrics toggle, Change password
  - Logout button

---

## Phase 8: Polish & QA
- [ ] 8.1 Verify all colors match DESIGN_SYSTEM.md exactly (search for `Colors.` and replace with AppColors)
- [ ] 8.2 Verify all font sizes/weights match DESIGN_SYSTEM.md
- [ ] 8.3 Test dark ↔ light theme switching (all screens)
- [ ] 8.4 Test geo-fence: within radius → Clock In enabled | outside → error message
- [ ] 8.5 Test biometrics: enable/disable flow
- [ ] 8.6 Loading states: shimmer/skeleton on list screens
- [ ] 8.7 Error states: snackbar on API errors, empty state widgets
- [ ] 8.8 Run `flutter pub run build_runner build --delete-conflicting-outputs`
- [ ] 8.9 `flutter analyze` — zero warnings
- [ ] 8.10 Write `README.md`: setup, env config, flavor build commands
