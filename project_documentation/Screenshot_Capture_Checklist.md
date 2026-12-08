# Screenshot Capture Checklist & Presentation Guide
**Project:** Smart Campus Placement & Career Preparation System  
**Framework:** Flutter (Channel stable, 3.44.8) • Dart SDK ^3.12.2  
**Generated Date:** October 2026  
**Status:** Verification complete — 0 mockups fabricated. All 29 screens cataloged for capture.

---

## 1. Capture Environment & Setup Instructions

Since no pre-existing application screenshots were bundled in the repository root or assets folder, all project screenshots must be captured directly from the live running Flutter application.

### Recommended Capture Platforms
1. **Desktop / Chrome Web (Recommended for College Presentations):**  
   Provides high-resolution (1080p / 1920x1080 or 1440x900) crisp captures with zero scaling blur.  
   Command:
   ```bash
   flutter run -d chrome
   # Or for Windows native desktop:
   flutter run -d windows
   ```
2. **Mobile / Android Virtual Device (AVD):**  
   Ideal for demonstrating native mobile layout and overflow-safe mobile cards.  
   Command:
   ```bash
   flutter run -d <emulator-id>
   ```

### Recommended Test Credentials for Screen Capture
The authentication system verifies users against the Google Sheets backend and applies role-based routing based on User ID prefixes and role tags:

| Role to Demonstrate | Suggested User ID | Suggested Password | Expected Landing Screen |
|---|---|---|---|
| **Student** | `STU001` (or any registered student) | `password123` | Student Dashboard (`/dashboard`) |
| **Company / Recruiter** | `COM001` (or ID starting with `COM`) | `password123` | Company Dashboard (`/company-dashboard`) |
| **Administrator** | `ADM001` (or ID starting with `ADM`) | `password123` | Admin Dashboard (`/admin-dashboard`) |

> [!TIP]
> **Capture Resolution & Format:** Save all screenshots as `.png` files with a consistent 16:9 or native mobile aspect ratio. Store them in a dedicated presentation folder such as `project_documentation/screenshots/`.

---

## 2. Screenshot Capture Checklist (All 29 Screens + 2 Widgets)

### Group A: Common & Authentication Screens

| Status | Screenshot ID | Screen Name | Role | File Path | What to Show | Professional PPT Caption | Suggested PPT Slide |
|:---:|---|---|---|---|---|---|:---:|
| [ ] | `COM-01` | Welcome / Splash Screen | Common | [`lib/screens/welcome_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/welcome_screen.dart) | Centered graduation cap branding logo with pulsing glow, app title, subtitle, and progress bar. | *"Animated onboarding splash screen introducing the Smart Campus Placement platform with graduation branding."* | Slide 3 |
| [ ] | `COM-02` | Login Screen | Common | [`lib/screens/auth/login_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/login_screen.dart) | User ID and password inputs, role-aware login button, forgot password link, and registration prompt. | *"Unified multi-role authentication interface routing Students, Recruiters, and Admins to dedicated dashboards."* | Slide 4 |
| [ ] | `COM-03` | Registration Screen | Common | [`lib/screens/auth/register_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/register_screen.dart) | Role selector chips (Student / HR), 10-digit mobile field, email validation, and registration form. | *"Dual-role self-registration form allowing prospective students and campus recruiters to create platform accounts."* | Slide 5 |
| [ ] | `COM-04` | Forgot Password Screen | Common | [`lib/screens/auth/forgot_password_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/forgot_password_screen.dart) | User ID and registered email inputs with account verification action button. | *"Self-service account verification interface ensuring secure credential recovery before password reset."* | Slide 6 |
| [ ] | `COM-05` | Reset Password Screen | Common | [`lib/screens/auth/reset_password_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/reset_password_screen.dart) | Verified account identity badge, new password, confirm password, and save action. | *"Secure credential reset form with complexity validation enforcing updated password encryption."* | Slide 6 |

---

### Group B: Student Role Screens

| Status | Screenshot ID | Screen Name | Role | File Path | What to Show | Professional PPT Caption | Suggested PPT Slide |
|:---:|---|---|---|---|---|---|:---:|
| [ ] | `STU-01` | Student Dashboard Screen | Student | [`lib/screens/dashboard/student_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/student_dashboard_screen.dart) | Hero greeting card with student name/ID, unread notification badge, 4 quick navigation cards, readiness banner. | *"Student Command Center featuring quick access to profile management, resume upload, jobs, applications, and readiness insights."* | Slide 7 |
| [ ] | `STU-02` | Student Profile Screen | Student | [`lib/screens/student/student_profile_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/student_profile_screen.dart) | Personal info, professional links, dynamic multi-row education table, skills, and certifications. | *"Comprehensive student profile editor supporting dynamic multi-row academic qualifications and professional certifications."* | Slide 8 |
| [ ] | `STU-03` | Resume Upload & Management | Student | [`lib/screens/student/resume_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/resume_screen.dart) | File drop zone, PDF validation indicator, chunked Base64 upload progress bar, Drive link launcher. | *"Reliable resume upload manager utilizing 3 KB Base64 chunking for safe cloud storage in Google Drive."* | Slide 9 |
| [ ] | `STU-04` | Available Jobs Directory | Student | [`lib/screens/student/jobs_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/jobs_screen.dart) | Real-time search bar, dynamic filter chips (Location, Job Type, Skills), sorting menu, job cards. | *"Campus job directory offering instant keyword search, dynamic multi-criteria filtering, and quota limit previews."* | Slide 10 |
| [ ] | `STU-05` | Job Details Screen | Student | [`lib/screens/student/job_details_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/job_details_screen.dart) | Job specifications, required skill tags, max hiring limit indicator, Apply button, Skill Gap action. | *"Detailed job overview enforcing maximum hiring quotas and offering one-tap job-aware skill gap analysis."* | Slide 11 |
| [ ] | `STU-06` | Job Skill Gap Analysis | Student | [`lib/screens/student/skill_gap_analysis_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/skill_gap_analysis_screen.dart) | Match percentage score badge, Matched/Missing/Extra skill chips, personalized learning roadmap cards. | *"Deterministic skill gap analyzer comparing profile skills against job requirements and generating learning roadmaps."* | Slide 12 |
| [ ] | `STU-07` | My Applications Screen | Student | [`lib/screens/student/my_applications_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/my_applications_screen.dart) | Status summary filter pills with counts, application cards with color-coded status badges. | *"Student Application Tracking System (ATS) showing submitted applications organized by pipeline stages."* | Slide 13 |
| [ ] | `STU-07b`| Application Progress Timeline | Student | [`lib/widgets/application_timeline_widget.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/application_timeline_widget.dart) | Expanded application card showing 4-stage pipeline stepper (Applied -> Review -> Shortlist -> Selected). | *"Interactive 4-stage application progress stepper rendering real-time recruitment progression milestones."* | Slide 13 |
| [ ] | `STU-08` | Placement Readiness & Insights | Student | [`lib/screens/student/placement_readiness_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/placement_readiness_screen.dart) | Overall readiness circular gauge, completeness vs market alignment, top skills to improve, ranked jobs. | *"Holistic placement readiness dashboard combining profile completeness and market skill alignment metrics."* | Slide 14 |
| [ ] | `STU-09` | Notifications Inbox Screen | Student | [`lib/screens/student/notifications_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/notifications_screen.dart) | Categorized alerts (All/Unread/Applications), mark all read button, notification cards with timestamps. | *"Real-time placement notification inbox alerting students to application updates, drive schedules, and broadcasts."* | Slide 15 |

---

### Group C: Company / Recruiter Role Screens

| Status | Screenshot ID | Screen Name | Role | File Path | What to Show | Professional PPT Caption | Suggested PPT Slide |
|:---:|---|---|---|---|---|---|:---:|
| [ ] | `REC-01` | Company Dashboard Screen | Company / Recruiter | [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) | Recruiter header, 4 metric cards (Active Drives, Applications, Shortlisted, Placed), 5 quick action tiles. | *"Recruiter Command Center providing drive statistics and fast navigation to job posting and applicant reviews."* | Slide 16 |
| [ ] | `REC-02` | Post Job Form Screen | Company / Recruiter | [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) | Form fields for Title, Type, Salary, Skills, Description, and Maximum Hiring quota input. | *"Campus job creation form featuring maximum hiring limit controls to prevent candidate over-subscription."* | Slide 17 |
| [ ] | `REC-03` | Manage Jobs / Active Drives | Company / Recruiter | [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) | List of company jobs, applicant count badges, active status toggle switches, hiring limit alerts. | *"Drive management portal allowing recruiters to monitor candidate volume, toggle statuses, and enforce quotas."* | Slide 18 |
| [ ] | `REC-04` | Applicants & Ranking Screen | Company / Recruiter | [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) | Job selector, status tabs (All, Shortlisted, Selected), Candidate Ranking Score, candidate cards. | *"Applicant management portal displaying deterministic candidate ranking scores based on ratings and academic criteria."* | Slide 19 |
| [ ] | `REC-04b`| Recruiter Feedback Dialog | Company / Recruiter | [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) | 5-star interactive rating bar, qualitative interview feedback textarea, submit button. | *"Recruiter candidate evaluation modal capturing 5-star ratings and structured interview feedback."* | Slide 19 |
| [ ] | `REC-05` | Student Resumes Screen | Company / Recruiter | [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) | Candidate search bar, student resume preview cards, direct Google Drive launcher button. | *"Recruiter resume directory enabling one-click opening of candidate PDF resumes stored securely in Google Drive."* | Slide 20 |
| [ ] | `REC-06` | Company Profile Screen | Company / Recruiter | [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) | Organization overview, HR contact person, verified recruiter email, and contact numbers. | *"Company profile management view displaying verified organizational details and placement coordinator contacts."* | Slide 20 |

---

### Group D: Admin Role Screens & Analytics

| Status | Screenshot ID | Screen Name | Role | File Path | What to Show | Professional PPT Caption | Suggested PPT Slide |
|:---:|---|---|---|---|---|---|:---:|
| [ ] | `ADM-01` | Admin Dashboard Control Center | Administrator | [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) | Placement Control Center slivers header, 4 metric cards, administrative control buttons, TabBar. | *"Central Placement Control Center giving college administrators complete oversight of students, drives, and analytics."* | Slide 21 |
| [ ] | `ADM-01b`| Admin Company Approvals Tab | Administrator | [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) | List of registered companies, approval status toggles, recruiter verification badges. | *"Recruiter verification and company approval tab managing organizational access to campus hiring drives."* | Slide 22 |
| [ ] | `ADM-01c`| Admin Analytics & Reports Charts | Administrator | [`lib/widgets/analytics_reports_widget.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/analytics_reports_widget.dart) | Most Demanded Skills bar chart, Readiness pie chart, Top Recommended Jobs bar chart, Placement Trends line chart. | *"Interactive recruitment analytics powered by fl_chart visualizing demanded skills, readiness, and placement trends."* | Slide 23 |
| [ ] | `ADM-02` | Admin Student Directory Screen | Administrator | [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) | Searchable student list, branch filter, CGPA sorting, placement status tags. | *"Administrative student directory with multi-parameter filtering and placement status tracking."* | Slide 24 |
| [ ] | `ADM-03` | Admin Active Drives Detail | Administrator | [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) | All campus jobs across companies, active/closed toggles, applicant counts vs quotas. | *"Campus-wide recruitment drive controller allowing administrators to monitor and toggle all active company openings."* | Slide 25 |
| [ ] | `ADM-04` | Admin Platform Applications Detail | Administrator | [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) | Comprehensive platform-wide ATS application tracker with multi-status tabs. | *"Institutional ATS tracking platform-wide application progression across all participating campus recruiters."* | Slide 26 |
| [ ] | `ADM-05` | Admin Placement Rate Breakdown | Administrator | [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) | Placement rate percentage gauge, placed students list with company and salary packages. | *"Campus placement rate analytics and success ledger displaying placed students and hiring packages."* | Slide 27 |
| [ ] | `ADM-06` | User Management Screen | Administrator | [`lib/screens/admin/user_management_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/user_management_screen.dart) | Registered students list, search by ID/name/course, status filter dropdown, student cards. | *"Centralized user management portal for searching, filtering, and auditing registered student accounts."* | Slide 28 |
| [ ] | `ADM-07` | Student Details, Edit & Delete | Administrator | [`lib/screens/admin/student_details_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/student_details_screen.dart) | Full student profile inspection, Edit Student dialog, Delete Student confirmation modal. | *"Granular student inspection interface providing administrative profile editing and account deletion capabilities."* | Slide 29 |
| [ ] | `ADM-08` | System Broadcast Composer & History | Administrator | [`lib/screens/admin/system_broadcast_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/system_broadcast_screen.dart) | Announcement composer (Title, Audience dropdown, Message), Broadcast History log with badges. | *"Campus announcement broadcasting console supporting targeted notifications to all users, students, or recruiters."* | Slide 30 |
| [ ] | `ADM-09` | Admin Manage Jobs (Company-Isolated) | Administrator | [`lib/screens/admin/admin_manage_jobs_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/admin_manage_jobs_screen.dart) | Isolated jobs list for a single selected company, status filter, drive activate/deactivate switches. | *"Strictly isolated company drive manager allowing administrators to supervise and toggle specific recruiter drives."* | Slide 31 |

---

## 3. Recommended Screenshot Naming Convention

When saving captured files for presentation slides and documentation:
```text
project_documentation/screenshots/
├── COM-01_welcome_splash.png
├── COM-02_login_screen.png
├── COM-03_register_screen.png
├── COM-04_forgot_password.png
├── COM-05_reset_password.png
├── STU-01_student_dashboard.png
├── STU-02_student_profile.png
├── STU-03_resume_upload.png
├── STU-04_available_jobs.png
├── STU-05_job_details.png
├── STU-06_skill_gap_analysis.png
├── STU-07_my_applications.png
├── STU-07b_application_timeline.png
├── STU-08_placement_readiness.png
├── STU-09_notifications.png
├── REC-01_company_dashboard.png
├── REC-02_post_job.png
├── REC-03_manage_jobs.png
├── REC-04_applicants_ranking.png
├── REC-04b_recruiter_feedback.png
├── REC-05_company_resumes.png
├── REC-06_company_profile.png
├── ADM-01_admin_dashboard.png
├── ADM-01b_company_approvals.png
├── ADM-01c_admin_analytics_charts.png
├── ADM-02_admin_student_directory.png
├── ADM-03_admin_active_drives.png
├── ADM-04_admin_applications_detail.png
├── ADM-05_admin_placement_rate.png
├── ADM-06_user_management.png
├── ADM-07_student_details.png
├── ADM-08_system_broadcast.png
└── ADM-09_admin_manage_jobs.png
```
