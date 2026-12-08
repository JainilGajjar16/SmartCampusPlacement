# Complete Screen Inventory & Role-Based Interface Catalog
**Project:** Smart Campus Placement & Career Preparation System  
**Framework:** Flutter (Channel stable, 3.44.8) • Dart SDK ^3.12.2  
**Generated Date:** October 2026  
**Status:** 100% Verified against workspace repository source files  

---

## Executive Summary of Discovered Screens

The inspection of the codebase identified **29 distinct user interface screen experiences** and **2 major analytical widgets** organized across 4 primary functional domains:
1. **Common & Authentication Screens:** 5 screens (Splash, Login, Register, Forgot Password, Reset Password)
2. **Student Role Screens:** 9 screens (Dashboard, Profile, Resume Upload, Available Jobs, Job Details, Skill Gap Analysis, My Applications, Placement Readiness & Insights, Notifications)
3. **Company / Recruiter Role Screens:** 6 screens (Company Dashboard, Post Job Form, Manage Jobs / Active Drives, Applicants & Candidate Ranking, Student Resumes Explorer, Company Profile)
4. **Admin Role Screens:** 9 screens (Admin Portal Dashboard, Student Directory Analytics Detail, Active Drives Detail, Platform Applications Detail, Placement Rate Detail, User Management, Student Details & Edit/Delete, System Broadcast Composer & History, Admin Manage Company Jobs)
5. **Specialized Reusable System Widgets:** 2 widgets (`AnalyticsReportsWidget` with 4 graphical charts, `ApplicationTimelineWidget` with 4-stage pipeline stepper)

---

## Screen Inventory Table of Contents

| ID | Screen Name | Role | File Path | Route |
|---|---|---|---|---|
| **COM-01** | [Welcome / Splash Screen](#com-01-welcome--splash-screen) | Common | `lib/screens/welcome_screen.dart` | `/` |
| **COM-02** | [Login Screen](#com-02-login-screen) | Common | `lib/screens/auth/login_screen.dart` | `/login` |
| **COM-03** | [Registration Screen](#com-03-registration-screen) | Common (Student / HR) | `lib/screens/auth/register_screen.dart` | `/register` |
| **COM-04** | [Forgot Password Screen](#com-04-forgot-password-screen) | Common | `lib/screens/auth/forgot_password_screen.dart` | `/forgot-password` |
| **COM-05** | [Reset Password Screen](#com-05-reset-password-screen) | Common | `lib/screens/auth/reset_password_screen.dart` | `/reset-password` |
| **STU-01** | [Student Dashboard Screen](#stu-01-student-dashboard-screen) | Student | `lib/screens/dashboard/student_dashboard_screen.dart` | `/dashboard` |
| **STU-02** | [Student Profile Screen](#stu-02-student-profile-screen) | Student | `lib/screens/student/student_profile_screen.dart` | `/profile` |
| **STU-03** | [Resume Upload & Management Screen](#stu-03-resume-upload--management-screen) | Student | `lib/screens/student/resume_screen.dart` | `/resume` |
| **STU-04** | [Available Jobs Directory Screen](#stu-04-available-jobs-directory-screen) | Student | `lib/screens/student/jobs_screen.dart` | `/jobs` |
| **STU-05** | [Job Details Screen](#stu-05-job-details-screen) | Student | `lib/screens/student/job_details_screen.dart` | `/job-details` |
| **STU-06** | [Job Skill Gap Analysis Screen](#stu-06-job-skill-gap-analysis-screen) | Student | `lib/screens/student/skill_gap_analysis_screen.dart` | `/skill-gap-analysis` |
| **STU-07** | [My Applications Screen (ATS Pipeline)](#stu-07-my-applications-screen-ats-pipeline) | Student | `lib/screens/student/my_applications_screen.dart` | `/my-applications` |
| **STU-08** | [Placement Readiness & Recommendation Insights](#stu-08-placement-readiness--recommendation-insights) | Student | `lib/screens/student/placement_readiness_screen.dart` | `/placement-readiness` |
| **STU-09** | [Notifications Inbox Screen](#stu-09-notifications-inbox-screen) | Student | `lib/screens/student/notifications_screen.dart` | `/notifications` |
| **REC-01** | [Company Recruiter Dashboard Screen](#rec-01-company-recruiter-dashboard-screen) | Company / Recruiter | `lib/screens/dashboard/company_dashboard_screen.dart` | `/company-dashboard` |
| **REC-02** | [Post Job Form Screen](#rec-02-post-job-form-screen) | Company / Recruiter | `lib/screens/dashboard/company_dashboard_screen.dart` | Internal Navigation |
| **REC-03** | [Manage Jobs / My Active Drives Screen](#rec-03-manage-jobs--my-active-drives-screen) | Company / Recruiter | `lib/screens/dashboard/company_dashboard_screen.dart` | Internal Navigation |
| **REC-04** | [Applicants & Candidate Ranking Screen](#rec-04-applicants--candidate-ranking-screen) | Company / Recruiter | `lib/screens/dashboard/company_dashboard_screen.dart` | Internal Navigation |
| **REC-05** | [Company Resumes Screen](#rec-05-company-resumes-screen) | Company / Recruiter | `lib/screens/dashboard/company_dashboard_screen.dart` | Internal Navigation |
| **REC-06** | [Company Profile Screen](#rec-06-company-profile-screen) | Company / Recruiter | `lib/screens/dashboard/company_dashboard_screen.dart` | Internal Navigation |
| **ADM-01** | [Admin Dashboard & Control Center](#adm-01-admin-dashboard--control-center) | Administrator | `lib/screens/dashboard/admin_dashboard_screen.dart` | `/admin-dashboard` |
| **ADM-02** | [Admin Student Directory Analytics Detail Screen](#adm-02-admin-student-directory-analytics-detail-screen) | Administrator | `lib/screens/dashboard/admin_dashboard_screen.dart` | Metric Click-Through |
| **ADM-03** | [Admin Active Jobs Campus Drives Detail Screen](#adm-03-admin-active-jobs-campus-drives-detail-screen) | Administrator | `lib/screens/dashboard/admin_dashboard_screen.dart` | Metric Click-Through |
| **ADM-04** | [Admin Platform Applications Detail Screen](#adm-04-admin-platform-applications-detail-screen) | Administrator | `lib/screens/dashboard/admin_dashboard_screen.dart` | Metric Click-Through |
| **ADM-05** | [Admin Placement Rate & Placed Students Screen](#adm-05-admin-placement-rate--placed-students-screen) | Administrator | `lib/screens/dashboard/admin_dashboard_screen.dart` | Metric Click-Through |
| **ADM-06** | [User Management Screen](#adm-06-user-management-screen) | Administrator | `lib/screens/admin/user_management_screen.dart` | `/user-management` |
| **ADM-07** | [Student Details, Edit & Delete Screen](#adm-07-student-details-edit--delete-screen) | Administrator | `lib/screens/admin/student_details_screen.dart` | `/student-details` |
| **ADM-08** | [System Broadcast Composer & History Screen](#adm-08-system-broadcast-composer--history-screen) | Administrator | `lib/screens/admin/system_broadcast_screen.dart` | `/system-broadcast` |
| **ADM-09** | [Admin Manage Jobs Screen (Company-Isolated)](#adm-09-admin-manage-jobs-screen-company-isolated) | Administrator | `lib/screens/admin/admin_manage_jobs_screen.dart` | `/admin-manage-jobs` |

---

## Detailed Screen Specifications

### COM-01: Welcome / Splash Screen
- **User Role:** Common / Unauthenticated
- **Purpose:** First touchpoint displaying official application branding, title, and smooth micro-animations before transitioning to user authentication.
- **Main Features & Actions:**
  - Automated 4.5-second timer (`splashDuration = Duration(milliseconds: 4500)`).
  - Fade transition and spring-back scaling animation using `AnimationController` and `CurvedAnimation`.
  - Tap anywhere to immediately skip timer and transition to Login.
- **Important UI Components:** `AppLogo` widget (size 110), animated glowing container, app title, subtitle, indeterminate `LinearProgressIndicator`.
- **Data Handled:** None (pure UI state).
- **Backend Interaction:** None.
- **Source File Path:** [`lib/screens/welcome_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/welcome_screen.dart)
- **Navigation Path:** App launch -> Initial route `/`.
- **Screenshot Status:** Needs to be captured (`COM-01_welcome_splash.png`).

---

### COM-02: Login Screen
- **User Role:** Common (Student, Recruiter/HR, Administrator)
- **Purpose:** Secure multi-role user authentication and automatic role-based navigation.
- **Main Features & Actions:**
  - Input fields for User ID and Password with visibility toggle.
  - Role-based automatic redirector:
    - If role is `company`, `hr`, `recruiter`, or User ID starts with `COM` -> redirects to `/company-dashboard`.
    - If role is `admin` or User ID starts with `ADM` -> redirects to `/admin-dashboard`.
    - Otherwise (default `student`) -> redirects to `/dashboard`.
  - Active status validation: blocks login if account status is `inactive` or `disabled`.
  - Password recovery navigation via "Forgot Password?" link.
  - New account registration link.
- **Important UI Components:** `AppLogo`, `CustomTextField`, `CustomButton`, password reveal icon, theme toggle button.
- **Data Handled:** User ID, Password.
- **Backend Interaction:** `GoogleSheetsService.loginUser(userId, password)`. Expects query parameters `action=login&userId=...&password=...`.
- **Source File Path:** [`lib/screens/auth/login_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/login_screen.dart)
- **Navigation Path:** Splash -> `/login`.
- **Screenshot Status:** Needs to be captured (`COM-02_login_screen.png`).

---

### COM-03: Registration Screen
- **User Role:** Common (Student & Company HR)
- **Purpose:** Allows new students and company HR representatives to create accounts on the campus placement platform.
- **Main Features & Actions:**
  - Role selector chips (Student / HR).
  - Client-side validation: Full Name (required), User ID (min 3 chars), Email (regex format), Mobile (exact 10 digits), Password (min 6 chars), Confirm Password matching.
  - Immediate registration feedback via `AppSnackBar`.
  - Redirection to Login upon successful account creation.
- **Important UI Components:** Role toggle chips, segmented form inputs, loading indicator on submission button.
- **Data Handled:** Full Name, User ID, Email, 10-digit Mobile, Password, Role.
- **Backend Interaction:** `GoogleSheetsService.registerUser()`. Action `register`, records new user row in `Users` Google Sheet.
- **Source File Path:** [`lib/screens/auth/register_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/register_screen.dart)
- **Navigation Path:** Login -> "Create New Account" -> `/register`.
- **Screenshot Status:** Needs to be captured (`COM-03_register_screen.png`).

---

### COM-04: Forgot Password Screen
- **User Role:** Common
- **Purpose:** Verifies user identity before granting access to the password reset interface.
- **Main Features & Actions:**
  - Form requiring User ID and registered Email address.
  - Account verification against database records.
  - Passes verified credentials as route arguments to Reset Password screen upon success.
- **Important UI Components:** Key glyph icon container, guidance text, `CustomTextField` inputs, verification button.
- **Data Handled:** User ID, Email.
- **Backend Interaction:** `GoogleSheetsService.verifyResetUser(userId, email)`. Action `verify_reset_user`.
- **Source File Path:** [`lib/screens/auth/forgot_password_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/forgot_password_screen.dart)
- **Navigation Path:** Login -> "Forgot Password?" -> `/forgot-password`.
- **Screenshot Status:** Needs to be captured (`COM-04_forgot_password.png`).

---

### COM-05: Reset Password Screen
- **User Role:** Common
- **Purpose:** Securely updates user account password following successful identity verification.
- **Main Features & Actions:**
  - Displays verified User ID and masked email address in a read-only verified identity badge.
  - Inputs for New Password and Confirm New Password with obscure text toggle.
  - Validation: minimum 6 characters and matching confirmation.
  - Navigates back to Login upon success.
- **Important UI Components:** Verified identity card with green checkmark badge, password fields, submit button.
- **Data Handled:** User ID, Email, New Password.
- **Backend Interaction:** `GoogleSheetsService.resetPassword(userId, email, newPassword)`. Action `reset_password`.
- **Source File Path:** [`lib/screens/auth/reset_password_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/auth/reset_password_screen.dart)
- **Navigation Path:** Forgot Password -> `/reset-password`.
- **Screenshot Status:** Needs to be captured (`COM-05_reset_password.png`).

---

### STU-01: Student Dashboard Screen
- **User Role:** Student
- **Purpose:** Central student command center providing quick access to profile, resume, jobs, applications, readiness metrics, and notifications.
- **Main Features & Actions:**
  - Personalized welcome banner showing student full name and Student ID.
  - Live notification bell icon with dynamic unread notification badge counter.
  - Light/dark theme toggle button.
  - "Placement Readiness & Career Insights" highlighted gradient banner with direct navigation.
  - 4 primary modular navigation cards:
    1. **My Profile:** Manage personal, academic, skills, and certification details.
    2. **My Resume:** Pick, upload, and inspect resume PDF.
    3. **Available Jobs:** Browse active campus placement listings.
    4. **Applications:** Track multi-stage application pipeline.
  - Secure session termination via Logout icon dialog.
- **Important UI Components:** `AppLogo`, notification badge stack, deep navy slate hero card, grid/column navigation cards with distinct iconography.
- **Data Handled:** Student profile name, user ID, unread notification count.
- **Backend Interaction:** `GoogleSheetsService.getNotifications(userId)`, `GoogleSheetsService.getStudentProfile(userId)`.
- **Source File Path:** [`lib/screens/dashboard/student_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/student_dashboard_screen.dart)
- **Navigation Path:** Login -> `/dashboard`.
- **Screenshot Status:** Needs to be captured (`STU-01_student_dashboard.png`).

---

### STU-02: Student Profile Screen
- **User Role:** Student
- **Purpose:** Comprehensive profile editor allowing students to maintain rich academic and technical profiles for recruiter visibility.
- **Main Features & Actions:**
  - **Personal Information:** Full Name, Email, Mobile number.
  - **Professional Links:** GitHub profile URL, LinkedIn profile URL.
  - **Dynamic Multi-Row Education Manager:** Supports adding multiple educational qualifications with Degree, University/Board, CGPA/Percentage, and Year. Has Add (`+`) and Remove (`-`) buttons per row.
  - **Skills & Competencies:** Comma-separated technical skills input used by Skill Gap Analyzer.
  - **Key Projects:** Textarea for descriptions of major software projects.
  - **Dynamic Multi-Row Certifications Manager:** Supports adding multiple professional certifications with Course/Certificate name, Ranking/Percentage, and Completion Year. Has Add and Remove row controls.
  - Save button with progress spinner and automatic session state sync.
- **Important UI Components:** Section headers with colored icon tags, dynamic entry containers, outlined action buttons, floating save button.
- **Data Handled:** `StudentProfile` model containing personal info, structured `EducationItem` list, and structured `CertificationItem` list.
- **Backend Interaction:** `GoogleSheetsService.getStudentProfile(userId)` (fetch), `GoogleSheetsService.saveStudentProfile(profile)` (save action `save_student_profile` to `StudentProfiles` sheet).
- **Source File Path:** [`lib/screens/student/student_profile_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/student_profile_screen.dart)
- **Navigation Path:** Student Dashboard -> "My Profile" -> `/profile`.
- **Screenshot Status:** Needs to be captured (`STU-02_student_profile.png`).

---

### STU-03: Resume Upload & Management Screen
- **User Role:** Student
- **Purpose:** Enables students to upload, validate, inspect, and replace their official campus placement resume PDF.
- **Main Features & Actions:**
  - Device file selection via `file_picker`.
  - Strict client-side file validation:
    - Only `.pdf` extension permitted.
    - Strict 5 MB maximum size limit (`_maxFileSizeBytes = 5 * 1024 * 1024`).
  - Conservative chunked Base64 upload protocol: splits large files into 3,000-byte chunks to operate safely within Google Apps Script URL length limits.
  - Real-time animated percentage upload progress bar.
  - Error state handling with Retry Upload button.
  - Google Drive preview action button using `url_launcher` once uploaded.
- **Important UI Components:** File drop zone card, PDF file icon, file metadata display (filename, size in KB/MB), linear progress bar, Drive external link button.
- **Data Handled:** PDF binary bytes, Base64 chunks, filename, Google Drive file ID/URL.
- **Backend Interaction:** `GoogleSheetsService.uploadResumeChunk()`, `GoogleSheetsService.finishResumeUpload()` (uploads to Google Drive folder `14QNAfdFhtlC3OCQkgal_Jg50voIqxjGT` and updates `Resumes` sheet).
- **Source File Path:** [`lib/screens/student/resume_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/resume_screen.dart)
- **Navigation Path:** Student Dashboard -> "My Resume" -> `/resume`.
- **Screenshot Status:** Needs to be captured (`STU-03_resume_upload.png`).

---

### STU-04: Available Jobs Directory Screen
- **User Role:** Student
- **Purpose:** Searchable and filterable catalog of all active campus placement and internship job openings.
- **Main Features & Actions:**
  - Real-time search query matching across Job Title, Company Name, Location, and Required Skills.
  - Dynamic filter chips: Location, Job Type (Full-time, Internship), and Required Skills.
  - Sorting dropdown menu:
    - Newest First
    - Salary: High to Low
    - Salary: Low to High
    - Title: A to Z
  - Job card preview displaying title, company, location, salary badge, skills preview, hiring limit badge, and application count.
  - Empty state with "Reset Filters" action button when searches yield no matches.
- **Important UI Components:** Search text field with clear button, horizontal scrolling filter chips, sort dropdown, pull-to-refresh indicator.
- **Data Handled:** List of `Job` models.
- **Backend Interaction:** `GoogleSheetsService.getJobs()`. Action `get_jobs` fetching from `Jobs` sheet.
- **Source File Path:** [`lib/screens/student/jobs_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/jobs_screen.dart)
- **Navigation Path:** Student Dashboard -> "Jobs" -> `/jobs`.
- **Screenshot Status:** Needs to be captured (`STU-04_available_jobs.png`).

---

### STU-05: Job Details Screen
- **User Role:** Student
- **Purpose:** Displays in-depth job specifications and allows quota-aware job application submission.
- **Main Features & Actions:**
  - Full job specification: Company Name, Role Title, Location, Job Type, Salary/Stipend, Posted Date, Detailed Job Description.
  - Required Skills tag cloud displaying individual competencies.
  - Maximum Hiring quota indicator showing filled vs total capacity.
  - Quota and status restriction logic:
    - If job status is Closed or `applicationCount >= maxHiring`, the Apply button is disabled with notice: *"Maximum number of hiring for this job has been reached. Applications are closed."*
  - "Apply for this Job" submission action with duplicate application detection.
  - "Analyze Skill Gap" secondary action button navigating directly to Skill Gap Analysis for this specific job posting.
- **Important UI Components:** Company banner, metadata chips, skills flow layout, sticky bottom action bar.
- **Data Handled:** Single `Job` model instance, `jobId`, student session.
- **Backend Interaction:** `GoogleSheetsService.getJobDetails(jobId)`, `GoogleSheetsService.applyJob(jobId, userId, ...)`. Action `apply_job` records to `Applications` sheet.
- **Source File Path:** [`lib/screens/student/job_details_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/job_details_screen.dart)
- **Navigation Path:** Available Jobs -> Tap Job Card -> `/job-details`.
- **Screenshot Status:** Needs to be captured (`STU-05_job_details.png`).

---

### STU-06: Job Skill Gap Analysis Screen
- **User Role:** Student
- **Purpose:** Deterministic career preparation tool that compares a job's requirements against the student's profile competencies and outputs tailored learning roadmaps.
- **Main Features & Actions:**
  - Evaluates profile skills vs job skills using canonical normalization.
  - Calculates deterministic Job Readiness Match Score (0.0% to 100.0%).
  - 3 categorized skill lists:
    1. **Matched Required Skills:** Skills possessed by student and required by job (Green chips).
    2. **Missing Target Skills:** Required skills missing from student's profile (Amber/Red chips).
    3. **Additional Profile Competencies:** Bonus skills student has that aren't strictly required (Blue chips).
  - **Personalized Learning Roadmaps:** Synthesizes structured recommendation cards for each missing skill including Key Learning Topics, Recommended Study Resources, and a Practical Portfolio Project Idea.
  - Direct "Apply for this Job" button right from the analysis page.
- **Important UI Components:** Circular readiness percentage gauge, color-coded skill chips, expandable roadmap cards, direct apply button.
- **Data Handled:** `Job` model, `StudentProfile` model, `SkillGapResult` model.
- **Backend Interaction:** Fetches student profile if not cached (`GoogleSheetsService.getStudentProfile`). Pure deterministic client-side calculation using `SkillGapAnalyzer`.
- **Source File Path:** [`lib/screens/student/skill_gap_analysis_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/skill_gap_analysis_screen.dart)
- **Navigation Path:** Job Details -> "Analyze Skill Gap" -> `/skill-gap-analysis`.
- **Screenshot Status:** Needs to be captured (`STU-06_skill_gap_analysis.png`).

---

### STU-07: My Applications Screen (ATS Pipeline)
- **User Role:** Student
- **Purpose:** Full Application Tracking System (ATS) interface allowing students to monitor all submitted job applications across the placement pipeline.
- **Main Features & Actions:**
  - Filter summary chips showing real-time counts for every stage:
    - All (`_applications.length`)
    - Applied
    - Under Review
    - Shortlisted
    - Selected / Hired
    - Rejected
  - Search bar filtering by Job Title, Company Name, and Location.
  - Interactive application cards showing company, role, salary, location, application date, and normalized status badge.
  - Embedded `ApplicationTimelineWidget` displaying a 4-stage visual progress stepper (Applied -> Under Review -> Shortlisted -> Selected).
  - Bottom sheet modal displaying complete application details and link to view original job post.
- **Important UI Components:** Horizontal filter selector with badge counts, application card with chevron toggle, pipeline timeline stepper, bottom sheet.
- **Data Handled:** List of `Application` models.
- **Backend Interaction:** `GoogleSheetsService.getMyApplications(userId)`. Action `get_my_applications` reading from `Applications` sheet.
- **Source File Path:** [`lib/screens/student/my_applications_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/my_applications_screen.dart)
- **Navigation Path:** Student Dashboard -> "Applications" -> `/my-applications`.
- **Screenshot Status:** Needs to be captured (`STU-07_my_applications.png`).

---

### STU-08: Placement Readiness & Recommendation Insights
- **User Role:** Student
- **Purpose:** Macro-level placement readiness evaluation and skill-based job recommendation engine.
- **Main Features & Actions:**
  - **Overall Readiness Gauge:** Weighted 50% Profile Completeness and 50% Market Skill Alignment.
  - **Component Metrics:**
    - Profile Completeness breakdown (Personal Info, Education, Links, Skills >=5, Projects, Certifications).
    - Market Skill Alignment score across all campus job drives.
  - **Match Category Breakdown:**
    - Strong Matches (80%+ skill match)
    - Good Matches (50% - 79% skill match)
    - Needs Improvement (<50% skill match)
  - **Top Skills to Improve:** Aggregates and displays the most frequently missing skills across the campus job market with demand frequency count badges.
  - **Recommended Jobs List:** Campus jobs ranked descending by match percentage with one-tap "Analyze Skill Gap & Apply" button.
- **Important UI Components:** Visual circular progress rings, statistical summary counters, skill tag frequency chips, job recommendation cards.
- **Data Handled:** `StudentProfile`, `List<Job>`, `PlacementReadinessCalculator` outputs.
- **Backend Interaction:** Parallel fetch of profile and jobs (`Future.wait([getStudentProfile, getJobs])`).
- **Source File Path:** [`lib/screens/student/placement_readiness_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/placement_readiness_screen.dart)
- **Navigation Path:** Student Dashboard -> "Placement Readiness & Career Insights" -> `/placement-readiness`.
- **Screenshot Status:** Needs to be captured (`STU-08_placement_readiness.png`).

---

### STU-09: Notifications Inbox Screen
- **User Role:** Student
- **Purpose:** Centralized inbox for real-time placement alerts, application status changes, interview schedules, and campus announcements.
- **Main Features & Actions:**
  - Category filters: All, Unread, and Application updates.
  - "Mark all read" global action button.
  - Individual notification cards showing notification title, detailed message, timestamp, category icon, and unread indicator dot.
  - Tap card to mark as read.
- **Important UI Components:** App bar action button, filter pills, notification cards with dynamic icon color based on type, empty inbox graphic.
- **Data Handled:** List of `NotificationItem` models.
- **Backend Interaction:** `GoogleSheetsService.getNotifications(userId)`, `GoogleSheetsService.markNotificationAsRead()`, `GoogleSheetsService.markAllNotificationsAsRead()`. Actions `get_notifications`, `mark_notification_read`.
- **Source File Path:** [`lib/screens/student/notifications_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/student/notifications_screen.dart)
- **Navigation Path:** Student Dashboard -> Notification Bell Icon -> `/notifications`.
- **Screenshot Status:** Needs to be captured (`STU-09_notifications.png`).

---

### REC-01: Company Recruiter Dashboard Screen
- **User Role:** Company / Recruiter (HR)
- **Purpose:** Primary command center for campus recruiters to post jobs, track applicant pipelines, review candidates, and manage hiring drives.
- **Main Features & Actions:**
  - Recruiter welcome header with Company Name and Company ID.
  - 4 real-time placement drive metric cards:
    1. **Active Drives:** Number of active open job postings.
    2. **Total Applications:** All applications received across company jobs.
    3. **Shortlisted Candidates:** Candidates currently in shortlisted stage.
    4. **Selected / Hired Students:** Candidates selected for hiring.
  - 5 Quick Action modular navigation cards:
    1. **Post New Job:** Open job creation form.
    2. **Manage Jobs / Active Drives:** Control job statuses and hiring quotas.
    3. **Review Applicants:** Candidate ranking, review, and feedback interface.
    4. **Student Resumes:** Access candidate resume directory.
    5. **Company Profile:** Update recruiter contact and company details.
  - Logout confirmation dialog.
- **Important UI Components:** Metric summary grid, quick action navigation cards with colored icons, pull-to-refresh.
- **Data Handled:** Company jobs list, company applications list, calculated candidate statistics.
- **Backend Interaction:** `GoogleSheetsService.getCompanyJobs()`, `GoogleSheetsService.getCompanyApplications()`.
- **Source File Path:** [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) (Class: `CompanyDashboard`)
- **Navigation Path:** Login -> `/company-dashboard`.
- **Screenshot Status:** Needs to be captured (`REC-01_company_dashboard.png`).

---

### REC-02: Post Job Form Screen
- **User Role:** Company / Recruiter
- **Purpose:** Interface for recruiters to create and publish new campus placement and internship job openings.
- **Main Features & Actions:**
  - Form fields: Job Title, Company Name (pre-filled), Location, Job Type (Full-time / Internship dropdown), Salary / Stipend, Required Skills (comma-separated), Job Description.
  - **Maximum No. of Hiring Quota:** Numeric input field defining hiring capacity. Once this number of applications or selections is reached, the system automatically closes the job.
  - Form validation and direct backend submission.
- **Important UI Components:** Dropdown selector for job types, structured input fields, numeric quota stepper, submit button with loading state.
- **Data Handled:** Job posting parameters including `maxHiring`.
- **Backend Interaction:** `GoogleSheetsService.postJob()`. Action `post_job` appends row to `Jobs` Google Sheet.
- **Source File Path:** [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) (Class: `PostJobScreen`)
- **Navigation Path:** Company Dashboard -> "Post New Job" tile.
- **Screenshot Status:** Needs to be captured (`REC-02_post_job.png`).

---

### REC-03: Manage Jobs / My Active Drives Screen
- **User Role:** Company / Recruiter
- **Purpose:** Allows recruiters to manage all jobs posted by their organization, monitor applicant volume against quotas, and toggle drive statuses.
- **Main Features & Actions:**
  - Filter jobs by status: All, Active, Closed / Inactive.
  - Job card with applicant count badge and maximum hiring limit.
  - Automatic warning banner if hiring limit has been reached: *"Hiring limit reached. Applications closed."*
  - Toggle job status between `Active` and `Inactive` with instant backend persistence.
  - "View Applicants" direct shortcut filtering the applicant pool for this specific job.
- **Important UI Components:** Status filter pills, `CompanyJobCard` widgets, active status switch, warning alerts.
- **Data Handled:** List of company's `Job` models, status flags.
- **Backend Interaction:** `GoogleSheetsService.getCompanyJobs()`, `GoogleSheetsService.updateJobStatus()`. Action `update_job_status`.
- **Source File Path:** [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) (Class: `MyJobsScreen`)
- **Navigation Path:** Company Dashboard -> "Manage Jobs" tile.
- **Screenshot Status:** Needs to be captured (`REC-03_manage_jobs.png`).

---

### REC-04: Applicants & Candidate Ranking Screen
- **User Role:** Company / Recruiter
- **Purpose:** Comprehensive applicant review portal with deterministic candidate ranking, recruiter rating dialog, resume viewing, and status progression.
- **Main Features & Actions:**
  - Filter applicants by Job ID and status tabs:
    - All Applicants
    - Shortlisted
    - Selected / Placed
    - Under Review
    - Rejected
  - **Candidate Ranking Score (0 - 100):** Calculates an explainable score combining recruiter rating (up to 80 pts), application status weight (up to 10 pts), and CGPA bonus (up to 10 pts). Candidates are sorted descending by score.
  - **Recruiter Feedback Modal:** 5-star interactive rating bar + text feedback textarea. Submits review to backend.
  - **Resume Inspection:** One-tap action to view candidate's resume PDF in Google Drive via `url_launcher`.
  - **Status Management Actions:** Move candidate to Under Review, Shortlist, Select/Hire, or Reject with real-time UI update.
- **Important UI Components:** Job selector dropdown, status tabs with counters, candidate card with ranking score badge, star rating widget, Drive resume link button, status transition action sheet.
- **Data Handled:** Candidate application map, `RecruiterFeedback` model, candidate ranking score.
- **Backend Interaction:** `GoogleSheetsService.getCompanyApplications()`, `GoogleSheetsService.updateApplicationStatus()`, `GoogleSheetsService.submitRecruiterFeedback()`. Actions `update_application_status`, `submit_recruiter_feedback`.
- **Source File Path:** [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) (Class: `ApplicantsScreen`)
- **Navigation Path:** Company Dashboard -> "Review Applicants" tile.
- **Screenshot Status:** Needs to be captured (`REC-04_applicants_ranking.png`).

---

### REC-05: Company Resumes Screen
- **User Role:** Company / Recruiter
- **Purpose:** Dedicated resume repository allowing recruiters to browse, search, and view candidate resumes across all drives.
- **Main Features & Actions:**
  - Search applicants by student name, ID, or technical skills.
  - Candidate summary card showing key competencies and application date.
  - Direct "Open Resume in Drive" button.
- **Important UI Components:** Search bar, resume list cards, PDF attachment icon, Drive launcher.
- **Data Handled:** Applicant records, resume drive URLs.
- **Backend Interaction:** `GoogleSheetsService.getCompanyApplications()`.
- **Source File Path:** [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) (Class: `CompanyResumesScreen`)
- **Navigation Path:** Company Dashboard -> "Student Resumes" tile.
- **Screenshot Status:** Needs to be captured (`REC-05_company_resumes.png`).

---

### REC-06: Company Profile Screen
- **User Role:** Company / Recruiter
- **Purpose:** View and maintain company profile information, recruiter contact details, and organization description.
- **Main Features & Actions:**
  - Displays Company Name, Company ID, HR Contact Person Name, Email, and Phone.
  - Read/edit company profile details.
- **Important UI Components:** Profile header with company building glyph, structured form cards, edit button.
- **Data Handled:** Company profile metadata.
- **Backend Interaction:** Session metadata and company user record.
- **Source File Path:** [`lib/screens/dashboard/company_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/company_dashboard_screen.dart) (Class: `CompanyProfileScreen`)
- **Navigation Path:** Company Dashboard -> "Company Profile" tile.
- **Screenshot Status:** Needs to be captured (`REC-06_company_profile.png`).

---

### ADM-01: Admin Dashboard & Control Center
- **User Role:** Administrator
- **Purpose:** Central placement control center providing campus-wide oversight, administrative controls, approval workflows, and interactive graphical analytics.
- **Main Features & Actions:**
  - Slivers App Bar header with placement control center branding and admin ID badge.
  - **4 Campus-Wide Key Metric Cards:**
    1. **Total Registered Students:** Navigates to `AdminStudentsDetailScreen`.
    2. **Approved Companies:** Shows registered recruiter count.
    3. **Active Campus Drives:** Navigates to `AdminActiveJobsDetailScreen`.
    4. **Total Platform Applications:** Navigates to `AdminApplicationsDetailScreen`.
    5. **Overall Placement Rate %:** Navigates to `AdminPlacementRateDetailScreen`.
  - **Administrative Controls:**
    - "User Management" button -> opens `/user-management`.
    - "System Broadcast" button -> opens `/system-broadcast`.
  - **Persistent Slivers TabBar (3 Views):**
    1. **Company Approvals:** Review recruiter accounts, approve/reject companies, manage active status.
    2. **Active Drives:** Overview of ongoing recruitment drives with status toggles.
    3. **Analytics & Reports:** Hosts `AnalyticsReportsWidget` with 4 charts.
- **Important UI Components:** `NestedScrollView`, `SliverAppBar`, `SliverPersistentHeader`, metric cards with click-through indicators, tab bar with badge counters.
- **Data Handled:** Admin statistics summary, company list, student list, job list, application list.
- **Backend Interaction:** `GoogleSheetsService.getAdminStatistics()`, `GoogleSheetsService.getAdminCompanies()`, `GoogleSheetsService.getAdminStudents()`. Action `get_admin_statistics`.
- **Source File Path:** [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) (Class: `AdminDashboardScreen`)
- **Navigation Path:** Login -> `/admin-dashboard`.
- **Screenshot Status:** Needs to be captured (`ADM-01_admin_dashboard.png`).

---

### ADM-02: Admin Student Directory Analytics Detail Screen
- **User Role:** Administrator
- **Purpose:** Deep-dive student directory with search, branch filtering, CGPA sorting, and placement status tracking.
- **Main Features & Actions:**
  - Search by Student Name, ID, or Course.
  - Branch/course filter dropdown (All, BCA, MCA, B.Tech, etc.).
  - CGPA sorting (Highest First, Lowest First).
  - Student card showing placement status (Placed, Shortlisted, In Process, Unplaced).
  - Tap card to open full `StudentDetailsScreen`.
- **Important UI Components:** Filter dropdowns, search field, student analytics cards with placement status tags.
- **Data Handled:** Complete list of registered students.
- **Backend Interaction:** `GoogleSheetsService.getAdminStudents()`. Action `get_admin_students`.
- **Source File Path:** [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) (Class: `AdminStudentsDetailScreen`)
- **Navigation Path:** Admin Dashboard -> Click "Total Students" Metric Card.
- **Screenshot Status:** Needs to be captured (`ADM-02_admin_student_directory.png`).

---

### ADM-03: Admin Active Jobs Campus Drives Detail Screen
- **User Role:** Administrator
- **Purpose:** Campus-wide management of all active, closed, and pending recruitment drives across all hiring companies.
- **Main Features & Actions:**
  - View all campus placement postings.
  - Filter by Hiring Company or Job Status (Active, Inactive, Closed).
  - Search by role title or location.
  - Application count vs max hiring capacity indicator.
  - Instant job status toggle (Active <-> Inactive).
- **Important UI Components:** Company filter dropdown, status switch, application progress bars.
- **Data Handled:** All jobs posted on the platform.
- **Backend Interaction:** `GoogleSheetsService.getJobs()`, `GoogleSheetsService.updateJobStatus()`.
- **Source File Path:** [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) (Class: `AdminActiveJobsDetailScreen`)
- **Navigation Path:** Admin Dashboard -> Click "Active Drives" Metric Card.
- **Screenshot Status:** Needs to be captured (`ADM-03_admin_active_drives.png`).

---

### ADM-04: Admin Platform Applications Detail Screen
- **User Role:** Administrator
- **Purpose:** Global Application Tracking System allowing administrators to track every application submitted across all campus drives.
- **Main Features & Actions:**
  - Comprehensive listing of applications across all jobs.
  - Multi-status filter tabs (All, Applied, Under Review, Shortlisted, Selected, Rejected).
  - Search by student name, company, or job title.
  - Application date sorting.
- **Important UI Components:** Global ATS filter tabs with counters, application cards with full candidate and company badges.
- **Data Handled:** Platform-wide application records.
- **Backend Interaction:** Fetches platform applications via `GoogleSheetsService`.
- **Source File Path:** [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) (Class: `AdminApplicationsDetailScreen`)
- **Navigation Path:** Admin Dashboard -> Click "Total Applications" Metric Card.
- **Screenshot Status:** Needs to be captured (`ADM-04_admin_applications_detail.png`).

---

### ADM-05: Admin Placement Rate & Placed Students Screen
- **User Role:** Administrator
- **Purpose:** Detailed analytics breakdown of the campus placement rate and full directory of placed/selected students.
- **Main Features & Actions:**
  - Overall campus placement rate calculation and percentage breakdown.
  - Directory of all successfully placed students.
  - Detailed card showing Placed Student Name, Roll/User ID, Hiring Company, Offered Role, and Salary/Stipend.
  - Departmental / course-wise placement breakdown.
- **Important UI Components:** Placement rate hero card with circular percentage ring, placed student success cards with trophy icons, package badges.
- **Data Handled:** Placed students list, placement percentage metrics.
- **Backend Interaction:** `GoogleSheetsService.getAdminStatistics()`.
- **Source File Path:** [`lib/screens/dashboard/admin_dashboard_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/dashboard/admin_dashboard_screen.dart) (Class: `AdminPlacementRateDetailScreen`)
- **Navigation Path:** Admin Dashboard -> Click "Placement Rate %" Metric Card.
- **Screenshot Status:** Needs to be captured (`ADM-05_admin_placement_rate.png`).

---

### ADM-06: User Management Screen
- **User Role:** Administrator
- **Purpose:** Administrative user directory for inspecting, searching, and managing student accounts.
- **Main Features & Actions:**
  - Real-time search by Student Name, Email, User ID, or Course.
  - Status filter dropdown: All, Active, Pending, Inactive.
  - Summary count showing registered students.
  - Student card with initials avatar, status tag, course/semester info, and chevron navigation to details.
  - Pull-to-refresh student list.
- **Important UI Components:** Search bar with clear button, status dropdown chip, student list view with divider separators.
- **Data Handled:** Student account entities.
- **Backend Interaction:** `GoogleSheetsService.getAdminStudents()`. Action `get_admin_students`.
- **Source File Path:** [`lib/screens/admin/user_management_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/user_management_screen.dart)
- **Navigation Path:** Admin Dashboard -> "User Management" button -> `/user-management`.
- **Screenshot Status:** Needs to be captured (`ADM-06_user_management.png`).

---

### ADM-07: Student Details, Edit & Delete Screen
- **User Role:** Administrator
- **Purpose:** Full administrative inspection of a student's profile, with capabilities to edit student details or delete the student record.
- **Main Features & Actions:**
  - Complete profile inspection:
    - Personal Information (Name, Email, Mobile, User ID)
    - Academic Details (Course, Semester, CGPA, University)
    - Professional Links (GitHub, LinkedIn with clickable URL launcher)
    - Skills & Competencies list
    - Key Projects descriptions
    - Professional Certifications & Achievements
  - **Edit Student Profile:** Dialog allowing admin to update name, email, mobile, and course.
  - **Delete Student Account:** Dangerous action dialog with confirmation prompt. Deletes record from database and sheet.
- **Important UI Components:** Student header avatar, categorized info cards, edit floating action button, destructive delete button with red warning dialog.
- **Data Handled:** Complete `StudentProfile` model.
- **Backend Interaction:** `GoogleSheetsService.getStudentProfile(userId)`, `GoogleSheetsService.updateStudent()`, `GoogleSheetsService.deleteStudent()`. Actions `update_student`, `delete_student`.
- **Source File Path:** [`lib/screens/admin/student_details_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/student_details_screen.dart)
- **Navigation Path:** User Management -> Tap Student Card -> `/student-details`.
- **Screenshot Status:** Needs to be captured (`ADM-07_student_details.png`).

---

### ADM-08: System Broadcast Composer & History Screen
- **User Role:** Administrator
- **Purpose:** Central announcement broadcasting system enabling administrators to dispatch campus notices and review announcement history.
- **Main Features & Actions:**
  - Announcement Composer Form:
    - Announcement Title field (required)
    - Target Audience dropdown:
      - `all` (All Campus Users)
      - `student` (Students Only)
      - `company` (Recruiters Only)
    - Detailed Announcement Message textarea (required)
  - Broadcast dispatch button with progress spinner.
  - **Announcement History Log:**
    - Chronological list of previously sent broadcasts.
    - Displays Broadcast Title, Message, Date/Time, and Target Audience badge.
- **Important UI Components:** Broadcast composer card, audience dropdown selector with audience icons, broadcast history list cards with audience chips.
- **Data Handled:** `SystemBroadcastItem` models.
- **Backend Interaction:** `GoogleSheetsService.sendBroadcast()`, `GoogleSheetsService.getBroadcasts()`. Actions `send_broadcast`, `get_broadcasts`.
- **Source File Path:** [`lib/screens/admin/system_broadcast_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/system_broadcast_screen.dart)
- **Navigation Path:** Admin Dashboard -> "System Broadcast" button -> `/system-broadcast`.
- **Screenshot Status:** Needs to be captured (`ADM-08_system_broadcast.png`).

---

### ADM-09: Admin Manage Jobs Screen (Company-Isolated)
- **User Role:** Administrator
- **Purpose:** Specialized administrative screen for managing active drives of a single specific company with strict isolation.
- **Main Features & Actions:**
  - Isolated company job directory showing only jobs posted by the selected company.
  - Company header with company name, ID, and recruiter email.
  - Status filter (All, Active, Inactive).
  - Instant job toggle to activate or deactivate drives on behalf of the company.
- **Important UI Components:** Company badge header, status filter pills, isolated job cards with toggle switches.
- **Data Handled:** Jobs belonging strictly to target `companyId`.
- **Backend Interaction:** `GoogleSheetsService.getCompanyJobs()`, `GoogleSheetsService.updateJobStatus()`.
- **Source File Path:** [`lib/screens/admin/admin_manage_jobs_screen.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/screens/admin/admin_manage_jobs_screen.dart)
- **Navigation Path:** Admin Dashboard -> Company Approvals tab -> "Manage Jobs" -> `/admin-manage-jobs`.
- **Screenshot Status:** Needs to be captured (`ADM-09_admin_manage_jobs.png`).

---

## Specialized Analytical & Visual System Widgets

### WID-01: Analytics Reports Widget (4 Graphical Charts)
- **Role:** Administrator (embedded in Admin Dashboard Tab 3)
- **File Path:** [`lib/widgets/analytics_reports_widget.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/analytics_reports_widget.dart)
- **Library Used:** `fl_chart: ^1.2.0`
- **Charts Implemented:**
  1. **Most Demanded Skills (Bar Chart):** Renders vertical bar chart comparing demand frequency of top technical skills requested across campus job postings (`BarChartGroupData`, `BarChartRodData`).
  2. **Student Readiness Distribution (Pie Chart):** Renders interactive pie chart displaying student readiness breakdown: Ready (Green), Approaching (Amber), and Needs Improvement (Red) (`PieChart`, `PieChartSectionData`).
  3. **Top Recommended Jobs (Bar Chart + Compact List):** Displays job openings receiving the highest candidate recommendation match rates.
  4. **Placement Trends (Line Chart):** Renders dynamic line chart tracking monthly placement milestones across campus recruitment drives (`LineChart`, `LineChartData`, `FlSpot`).
- **Backend Endpoints:** `get_most_demanded_skills`, `get_readiness_distribution`, `get_top_recommended_jobs`, `get_placement_trends`.
- **Screenshot Status:** Needs to be captured as part of Admin Dashboard Tab 3 (`ADM-01c_admin_analytics_charts.png`).

---

### WID-02: Application Timeline Widget (Interactive Stepper)
- **Role:** Student (embedded in My Applications Screen)
- **File Path:** [`lib/widgets/application_timeline_widget.dart`](file:///c:/Users/jaini/Documents/Flutter%20Project/lib/widgets/application_timeline_widget.dart)
- **Purpose:** Renders an ATS progression timeline for any student application.
- **Stages Rendered:**
  - Stage 1: **Applied** (Blue)
  - Stage 2: **Under Review** (Amber)
  - Stage 3: **Shortlisted** (Purple)
  - Stage 4: **Selected / Hired** (Emerald Green) or **Rejected** (Red)
- **Visual Features:** Colored status glyph circles, connecting vertical/horizontal progress bars, completion checkmarks, normalized status timestamps.
- **Screenshot Status:** Needs to be captured as part of My Applications expanded card (`STU-07b_application_timeline.png`).
