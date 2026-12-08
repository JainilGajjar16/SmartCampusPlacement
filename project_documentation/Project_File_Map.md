# Project File Map & Architecture Responsibility Matrix
**Project:** Smart Campus Placement & Career Preparation System  
**Framework:** Flutter (Channel stable, 3.44.8) • Dart SDK ^3.12.2  
**Generated Date:** October 2026  
**Status:** Verified against repository source files  

---

## 1. Directory Structure Overview

```text
smart_campus_placement/
├── analysis_options.yaml           # Lint and static analysis configuration (flutter_lints 6.0.0)
├── pubspec.yaml                    # Project metadata, dependencies, assets configuration
├── pubspec.lock                    # Dependency lockfile
├── SPREAD_SHEET_ID.txt             # Google Sheets backend configuration & Google Drive folder ID
├── google_apps_script_additions.js # Google Apps Script backend implementation code (Code.gs)
├── android code.txt                # Reference Google Apps Script deployment source
├── lib/                            # Application Dart source files
│   ├── main.dart                   # Application entry point, global ThemeProvider & root widget
│   ├── core/                       # Core application utilities, constants, and themes
│   │   ├── constants/
│   │   │   ├── app_colors.dart     # Dynamic theme-aware color palettes (light & dark modes)
│   │   │   ├── app_strings.dart    # Centralized UI string constants preventing magic literals
│   │   │   └── app_text_styles.dart# Consistent typography styles across screens
│   │   ├── theme/
│   │   │   └── app_theme.dart      # Material 3 Light and Dark ThemeData configurations
│   │   └── utils/
│   │       ├── app_snackbar.dart   # Unified snackbar feedback utility
│   │       ├── app_validators.dart # Form input regex and business validation logic
│   │       ├── application_status_helper.dart # ATS status normalization, colors, icons, dates
│   │       ├── candidate_ranking_calculator.dart # Deterministic rule-based candidate scoring
│   │       ├── placement_readiness_calculator.dart # Readiness score & job recommendation engine
│   │       └── skill_gap_analyzer.dart # Job-aware skill comparison & learning roadmaps
│   ├── models/                     # Immutable data models and JSON deserializers
│   │   ├── application.dart        # Student job application entity
│   │   ├── job.dart                # Job posting entity with max hiring & quota logic
│   │   ├── notification_item.dart  # Student notification and alert entity
│   │   ├── recruiter_feedback.dart # Recruiter rating & interview feedback entity
│   │   ├── skill_gap_result.dart   # Skill match, missing skills, and roadmap container
│   │   ├── student_profile.dart    # Student profile with structured Education & Certifications
│   │   ├── system_broadcast.dart   # Campus announcement and broadcast entity
│   │   └── user_session.dart       # In-memory singleton session manager
│   ├── providers/
│   │   └── theme_provider.dart     # ChangeNotifier for runtime light/dark theme toggling
│   ├── routes/
│   │   └── app_routes.dart         # Centralized named route table and argument parsers
│   ├── screens/                    # User interface screens organized by module
│   │   ├── welcome_screen.dart     # 4.5s animated branding splash screen
│   │   ├── admin/
│   │   │   ├── admin_manage_jobs_screen.dart # Company-isolated job drive controller
│   │   │   ├── student_details_screen.dart   # Admin full student inspection, edit & delete
│   │   │   ├── system_broadcast_screen.dart  # Campus announcement composer & dispatch
│   │   │   └── user_management_screen.dart   # Student directory with search & status filters
│   │   ├── auth/
│   │   │   ├── forgot_password_screen.dart   # User verification for password recovery
│   │   │   ├── login_screen.dart             # Role-based credential authentication
│   │   │   ├── register_screen.dart          # Student & Recruiter user registration
│   │   │   └── reset_password_screen.dart    # New password submission
│   │   ├── dashboard/
│   │   │   ├── admin_dashboard_screen.dart   # Admin portal, metrics, tabs, & sub-screens
│   │   │   ├── company_dashboard_screen.dart # Recruiter portal, jobs, applicants, & feedback
│   │   │   └── student_dashboard_screen.dart # Student portal, metrics, & quick navigation
│   │   └── student/
│   │       ├── job_details_screen.dart       # Detailed job view & quota-aware application
│   │       ├── jobs_screen.dart              # Searchable, filterable campus job directory
│   │       ├── my_applications_screen.dart   # Multi-stage ATS application tracker
│   │       ├── notifications_screen.dart     # Placement notification inbox
│   │       ├── placement_readiness_screen.dart # Profile completeness & job recommendations
│   │       ├── resume_screen.dart            # PDF picking, chunked Base64 upload & Drive link
│   │       ├── skill_gap_analysis_screen.dart# Job vs profile skill comparison & roadmaps
│   │       └── student_profile_screen.dart   # Dynamic multi-section student profile form
│   ├── services/
│   │   └── google_sheets_service.dart        # Unified HTTP client for Google Apps Script Web App
│   └── widgets/                              # Reusable UI widgets and custom components
│       ├── analytics_reports_widget.dart     # 4 fl_chart graphical analytics (Skills, Pie, Trends)
│       ├── app_logo.dart                     # Consistent branding icon & badge
│       ├── application_timeline_widget.dart  # 4-stage visual ATS pipeline progress stepper
│       ├── custom_button.dart                # Styled primary and outlined buttons
│       ├── custom_text_field.dart            # Standardized text input with validation styling
│       ├── fade_slide_transition.dart        # Entry micro-animations for cards and pages
│       └── theme_toggle_button.dart          # One-tap dark/light mode switcher
└── test/                                     # Automated test suites
    ├── admin_dashboard_scrolling_test.dart   # Slivers scrolling and responsive layout tests (11 tests)
    ├── date_formatting_test.dart             # Date formatting and timezone parsing unit tests (5 tests)
    ├── responsive_ui_overflow_test.dart      # Multi-device width zero-overflow tests (28 tests)
    └── widget_test.dart                      # Comprehensive unit, widget, and ATS flow tests (80 tests)
```

---

## 2. Source File Responsibilities & Architecture Mapping

### A. Root & Core Configuration

| File Path | Lines | Primary Responsibility | Key Classes / Constants |
|---|---|---|---|
| [`lib/main.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/main.dart) | 42 | Application bootstrap, sets up `WidgetsFlutterBinding`, initializes `ThemeProvider`, binds Material 3 light/dark themes, and loads `AppRoutes.welcome`. | `SmartCampusApp`, `globalThemeProvider`, `main()` |
| [`lib/routes/app_routes.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/routes/app_routes.dart) | 123 | Central routing registry mapping named string constants to widget builders with safe argument extraction. | `AppRoutes` (20 route constants & builders) |
| [`lib/core/constants/app_colors.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/constants/app_colors.dart) | 165 | Semantic color tokens for Indigo primary, Emerald success, Amber warning, and Red error across light and dark themes. | `AppColors` (getBackground, getSurface, getTextPrimary, etc.) |
| [`lib/core/constants/app_strings.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/constants/app_strings.dart) | 286 | Centralized UI string constants for titles, form hints, validation error messages, and ATS status labels. | `AppStrings` |
| [`lib/core/constants/app_text_styles.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/constants/app_text_styles.dart) | 35 | Typography hierarchy including headers, body styles, and caption styles. | `AppTextStyles` |
| [`lib/core/theme/app_theme.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/theme/app_theme.dart) | 260 | Complete Material 3 Light and Dark ThemeData configurations including card, button, and input themes. | `AppTheme.lightTheme`, `AppTheme.darkTheme` |
| [`lib/providers/theme_provider.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/providers/theme_provider.dart) | 55 | Runtime theme state management using `ChangeNotifier` and persistence via `SharedPreferences`. | `ThemeProvider`, `themeMode`, `toggleTheme()` |

---

### B. Core Business Logic & Algorithms

| File Path | Lines | Primary Responsibility | Key Classes / Algorithms |
|---|---|---|---|
| [`lib/core/utils/application_status_helper.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/utils/application_status_helper.dart) | 244 | Normalizes arbitrary status strings from backend into 5 standard pipeline stages (Applied, Under Review, Shortlisted, Selected, Rejected). Formats JavaScript and ISO-8601 timestamps. Provides status colors and icons. | `ApplicationStatusHelper`, `pipelineStages`, `normalizeStatus()`, `formatDisplayDateTime()` |
| [`lib/core/utils/candidate_ranking_calculator.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/utils/candidate_ranking_calculator.dart) | 88 | Deterministic, explainable candidate scoring algorithm (0-100 pts) combining Recruiter Feedback Rating (up to 80 pts), Application Status (up to 10 pts), and CGPA Bonus (up to 10 pts). Sorts candidates descending. | `CandidateRankingCalculator`, `CandidateRankingItem`, `calculateCandidateScore()`, `sortCandidatesByRanking()` |
| [`lib/core/utils/placement_readiness_calculator.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/utils/placement_readiness_calculator.dart) | 139 | Calculates Student Profile Completeness (0-100%), Market Skill Alignment across all jobs (0-100%), Overall Readiness Score, classifies match category (Strong/Good/Improve), sorts recommended jobs, and aggregates missing skills frequency. | `PlacementReadinessCalculator`, `JobRecommendationItem`, `calculateProfileCompleteness()`, `calculateMarketAlignment()`, `calculateOverallReadiness()` |
| [`lib/core/utils/skill_gap_analyzer.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/utils/skill_gap_analyzer.dart) | 259 | Job-aware skill comparison engine. Uses conservative canonical normalization without false equivalence. Calculates match percentage `(matched / total_required) * 100`. Synthesizes personalized learning roadmaps with topics, resources, and project ideas. | `SkillGapAnalyzer`, `normalizeSkill()`, `extractSkills()`, `analyze()` |
| [`lib/core/utils/app_validators.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/utils/app_validators.dart) | 82 | Reusable client-side input validators for User ID, Email, Password, Mobile (10 digits), and Name. | `AppValidators` |
| [`lib/core/utils/app_snackbar.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/core/utils/app_snackbar.dart) | 24 | Unified user feedback snackbar with standard colors, icons, and auto-dismiss timing. | `AppSnackBar.show()` |

---

### C. Data Models

| File Path | Lines | Primary Responsibility | Key Fields / Methods |
|---|---|---|---|
| [`lib/models/application.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/models/application.dart) | 59 | Student job application entity containing job metadata and status. | `applicationId`, `jobId`, `userId`, `status`, `appliedDate`, `title`, `company`, `fromJson()`, `toJson()` |
| [`lib/models/job.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/models/job.dart) | 120 | Job posting entity with quota management logic. Evaluates `isClosed` and `isHiringLimitReached` when `applicationCount >= maxHiring`. | `jobId`, `title`, `company`, `location`, `jobType`, `skills`, `salary`, `description`, `status`, `maxHiring`, `applicationCount`, `isClosed` |
| [`lib/models/notification_item.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/models/notification_item.dart) | 70 | Student notification entity with read/unread status. | `id`, `userId`, `title`, `message`, `type`, `date`, `isRead`, `fromJson()`, `toJson()` |
| [`lib/models/recruiter_feedback.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/models/recruiter_feedback.dart) | 78 | Candidate evaluation model storing 5-star recruiter ratings and qualitative interview comments. | `feedbackId`, `applicationId`, `jobId`, `studentId`, `companyId`, `rating`, `feedback`, `createdAt`, `toQueryParameters()` |
| [`lib/models/skill_gap_result.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/models/skill_gap_result.dart) | 40 | Analysis result container holding skill lists and learning roadmaps. | `SkillGapResult`, `SkillRecommendation` (skillName, keyTopics, learningResources, projectIdea) |
| [`lib/models/student_profile.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/models/student_profile.dart) | 332 | Rich student profile model with nested structured models for Education and Certifications with pipe-delimited serialization. | `StudentProfile`, `EducationItem` (degree, uniBoard, cgpaPercentage, year), `CertificationItem` (courseCertificate, rankingPercentage, year) |
| [`lib/models/system_broadcast.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/models/system_broadcast.dart) | 69 | Campus announcement model supporting targeted audiences (`all`, `student`, `company`). | `SystemBroadcastItem`, `broadcastId`, `title`, `message`, `audience`, `date`, `audienceLabel` |
| [`lib/models/user_session.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/models/user_session.dart) | 42 | In-memory singleton state holder for authenticated user details. | `UserSession`, `userId`, `role`, `name`, `email`, `isLoggedIn`, `setSession()`, `clearSession()` |

---

### D. Services & API Client

| File Path | Lines | Primary Responsibility | Key Methods |
|---|---|---|---|
| [`lib/services/google_sheets_service.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/services/google_sheets_service.dart) | 1261 | Unified REST API client connecting Flutter to Google Apps Script Web App. Implements 35 methods for authentication, profile management, chunked resume upload (3 KB chunks), jobs, applications, recruiter feedback, admin statistics, and system broadcasts. | `loginUser()`, `registerUser()`, `uploadResumeChunk()`, `finishResumeUpload()`, `getJobs()`, `applyJob()`, `getMyApplications()`, `submitRecruiterFeedback()`, `getAdminStatistics()`, `sendBroadcast()`, etc. |

---

### E. User Interface Screens

| File Path | Lines | Role | Screen(s) Defined | Key UI Components |
|---|---|---|---|---|
| [`lib/screens/welcome_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/welcome_screen.dart) | 162 | All | `WelcomeScreen` | Animated logo, 4.5s timer, tap-to-skip, progress bar |
| [`lib/screens/auth/login_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/login_screen.dart) | 336 | All | `LoginScreen` | User ID & password fields, role redirector, forgot password link |
| [`lib/screens/auth/register_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/register_screen.dart) | 440 | Student / Recruiter | `RegisterScreen` | Form with role chips (Student / HR), 10-digit mobile check |
| [`lib/screens/auth/forgot_password_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/forgot_password_screen.dart) | 225 | All | `ForgotPasswordScreen` | Identity verification form (User ID + registered email) |
| [`lib/screens/auth/reset_password_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/reset_password_screen.dart) | 280 | All | `ResetPasswordScreen` | Verified badge, new password, confirm password |
| [`lib/screens/dashboard/student_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/student_dashboard_screen.dart) | 707 | Student | `StudentDashboardScreen` | Hero greeting card, notification bell badge, 4 quick navigation cards, readiness banner |
| [`lib/screens/student/student_profile_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/student_profile_screen.dart) | 1052 | Student | `StudentProfileScreen` | Dynamic multi-row Education & Certification managers, links, skills textarea, save button |
| [`lib/screens/student/resume_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/resume_screen.dart) | 706 | Student | `ResumeScreen` | PDF file picker, validation banners, chunked upload progress bar, Drive link launcher |
| [`lib/screens/student/jobs_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/jobs_screen.dart) | 1056 | Student | `JobsScreen` | Search bar, dynamic filter chips (Location, Type, Skills), sorting menu, job cards |
| [`lib/screens/student/job_details_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/job_details_screen.dart) | 618 | Student | `JobDetailsScreen` | Detailed job specification, quota indicator, apply button, analyze skill gap action |
| [`lib/screens/student/skill_gap_analysis_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/skill_gap_analysis_screen.dart) | 731 | Student | `SkillGapAnalysisScreen` | Score badge, Matched/Missing/Extra skill chips, personalized learning roadmap cards, Apply button |
| [`lib/screens/student/my_applications_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/my_applications_screen.dart) | 993 | Student | `MyApplicationsScreen` | Filter summary chips with live counts, search bar, expandable cards with `ApplicationTimelineWidget` |
| [`lib/screens/student/placement_readiness_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/placement_readiness_screen.dart) | 1023 | Student | `PlacementReadinessScreen` | Readiness gauge, profile vs market alignment, match category counters, top skills to improve, ranked jobs |
| [`lib/screens/student/notifications_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/notifications_screen.dart) | 618 | Student | `NotificationsScreen` | Unread filter, mark all read button, notification cards with type icons and dates |
| [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) | 2789 | Company / Recruiter | `CompanyDashboard`, `PostJobScreen`, `MyJobsScreen`, `ApplicantsScreen`, `CompanyResumesScreen`, `CompanyProfileScreen` | Recruiter metric cards, job creation form with max hiring quota, active drive toggles, applicant review tabs, 5-star feedback dialog, candidate ranking score, resume viewer, company profile editor |
| [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) | 3380 | Admin | `AdminDashboardScreen`, `AdminStudentsDetailScreen`, `AdminActiveJobsDetailScreen`, `AdminApplicationsDetailScreen`, `AdminPlacementRateDetailScreen` | Placement Control Center slivers header, 4 metric cards with click-through sub-screens, administrative action buttons, tabbed views (Company Approvals, Active Drives, Analytics & Reports) |
| [`lib/screens/admin/user_management_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/user_management_screen.dart) | 563 | Admin | `UserManagementScreen` | Searchable registered students list, status filter dropdown, student card navigation to details |
| [`lib/screens/admin/student_details_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/student_details_screen.dart) | 870 | Admin | `StudentDetailsScreen` | Detailed student inspection (personal, education, skills, certs), edit student dialog, delete student account |
| [`lib/screens/admin/admin_manage_jobs_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/admin_manage_jobs_screen.dart) | 696 | Admin | `AdminManageJobsScreen` | Strict company-isolated drive manager, job status toggles (Active <-> Inactive) |
| [`lib/screens/admin/system_broadcast_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/system_broadcast_screen.dart) | 726 | Admin | `SystemBroadcastScreen` | Announcement composer (Title, Message, Audience dropdown), broadcast dispatcher, announcement history table |

---

### F. Reusable Widgets

| File Path | Lines | Primary Responsibility |
|---|---|---|
| [`lib/widgets/analytics_reports_widget.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/analytics_reports_widget.dart) | 1017 | Renders 4 graphical analytics charts using `fl_chart`: Most Demanded Skills (Bar Chart), Student Readiness Distribution (Pie Chart), Top Recommended Jobs (Bar Chart + List), Placement Trends (Line Chart). |
| [`lib/widgets/application_timeline_widget.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/application_timeline_widget.dart) | 358 | Renders an interactive 4-stage visual stepper for job applications (Applied -> Under Review -> Shortlisted -> Selected / Rejected) with timestamps, color-coded node icons, and connecting progress bars. |
| [`lib/widgets/app_logo.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/app_logo.dart) | 52 | Consistent campus placement branding logo with graduation cap glyph and layered gradient container. |
| [`lib/widgets/custom_button.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/custom_button.dart) | 134 | Standardized primary, secondary, and outlined button widget with loading spinner state and icon support. |
| [`lib/widgets/custom_text_field.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/custom_text_field.dart) | 78 | Standardized text form field with theme-aware borders, prefix icons, and error decoration. |
| [`lib/widgets/fade_slide_transition.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/fade_slide_transition.dart) | 58 | Subtle entry micro-animation applying smooth vertical slide and opacity fade to screen widgets. |
| [`lib/widgets/theme_toggle_button.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/theme_toggle_button.dart) | 38 | App bar action button toggling between light and dark themes with sun/moon icon transitions. |

---

### G. Test Suite Files

| File Path | Lines | Primary Responsibility | Test Count |
|---|---|---|---|
| [`test/date_formatting_test.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/test/date_formatting_test.dart) | 43 | Validates parsing and display formatting of JavaScript date strings, ISO timestamps, YYYY-MM-DD dates, and empty fallbacks. | 5 tests (All Passed) |
| [`test/admin_dashboard_scrolling_test.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/test/admin_dashboard_scrolling_test.dart) | 216 | Validates sliver header behavior, vertical scrolling, tab gestures, and layout integrity across 8 device widths (320px to 768px). | 11 tests (All Passed) |
| [`test/responsive_ui_overflow_test.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/test/responsive_ui_overflow_test.dart) | 507 | Validates candidate cards, platform application cards, placement rate breakdown, and system broadcast cards for zero overflow across 7 device widths. | 28 tests (All Passed) |
| [`test/widget_test.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/test/widget_test.dart) | 2895 | Exhaustive test suite covering full authentication flow, models, skill gap analyzer, ATS timeline, placement readiness, candidate ranking, recruiter feedback, admin statistics, and max hiring limit logic. | 80 tests (All Passed) |
