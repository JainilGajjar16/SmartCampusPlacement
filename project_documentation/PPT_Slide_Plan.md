# Presentation Slide Plan & Viva Preparation Guide
**Project:** Smart Campus Placement & Career Preparation System  
**Framework:** Flutter (Channel stable, 3.44.8) • Dart SDK ^3.12.2  
**Format:** College PPT Presentation Format (35-Slide Master Plan)  
**Generated Date:** October 2026  

---

## 1. Master Slide Presentation Structure

```text
SLIDE 1  : Title Page & Group Credentials
SLIDE 2  : Project Introduction, Problem Statement & Objectives
SLIDE 3  : System Architecture & Data Flow Diagram
SLIDE 4  : Technology Stack & Implementation Highlights
SLIDES 5-7   : Common & Authentication Screens (Screenshots & Captions)
SLIDES 8-16  : Student Module Screens (Screenshots, Workflows & Captions)
SLIDES 17-22 : Company / Recruiter Module Screens (Screenshots & Captions)
SLIDES 23-31 : Admin Module & Graphical Analytics Screens (Screenshots & Captions)
SLIDE 32 : Testing Evidence & Quality Assurance (124 Automated Tests Passed)
SLIDE 33 : Limitations & Proposed Future Enhancements
SLIDE 34 : Project Conclusion & Key Takeaways
SLIDE 35 : Acknowledgments, Q&A / Viva Defense Preparation
```

---

## 2. Slide-by-Slide Content & Screenshot Plan

### SLIDE 1: Title Page & Academic Credentials
- **Slide Title:** Smart Campus Placement & Career Preparation System
- **Subtitle:** An Automated, Cross-Platform Campus Recruitment & Career Analytics Platform
- **Visual Elements:**
  - `[College Logo Placeholder: Insert Official Institution Logo Here]`
  - Graduation glyph badge / `AppLogo` widget
- **Group Credentials:**
  - **Project Name:** Smart Campus Placement & Career Preparation System
  - **Group / Team Number:** `[Insert Group Number, e.g., Group #16]`
  - **Team Members:**
    1. **Jainil Gajjar** (Lead Developer & System Architect)
    2. `[Team Member 2 Name & Enrollment Number Placeholder]`
    3. `[Team Member 3 Name & Enrollment Number Placeholder]`
    4. `[Team Member 4 Name & Enrollment Number Placeholder]`
  - **Project Guide / Faculty Mentor:** `[Insert Faculty Mentor Name & Designation Placeholder]`
  - **Department & Institution:** Department of Computer Applications / Engineering, `[Insert College Name Placeholder]`
  - **Academic Year:** 2026

---

### SLIDE 2: Project Introduction, Problem Statement & Objectives
- **Slide Title:** Project Background, Problem Statement & Main Objectives
- **Content Bullet Points:**
  - **Traditional Placement Challenges:** Fragmented paper resumes, unmonitored WhatsApp/email drives, manual spreadsheet tracking, candidate over-subscription, and zero student skill-gap feedback.
  - **Proposed Solution:** A unified, cross-platform Flutter application backed by Google Apps Script and Google Sheets providing real-time ATS tracking, automated candidate quota enforcement, and job-aware skill gap analytics.
  - **Core Aim & Objectives:**
    1. Provide seamless role-based authentication and navigation for Students, Recruiters, and Admins.
    2. Deliver self-service dynamic student profile management and reliable chunked PDF resume uploads.
    3. Automate job discovery with instant search, multi-criteria filtering, and quota enforcement.
    4. Provide objective, explainable candidate ranking and qualitative recruiter feedback.
    5. Empower institutional placement officers with live metrics and interactive graphical analytics.

---

### SLIDE 3: System Architecture & Data Flow
- **Slide Title:** System Architecture & Serverless Data Flow
- **Visual Content:** Text-based or Mermaid architecture diagram showing Flutter Client (Material 3) -> HTTPS TLS 1.3 -> Google Apps Script Web App -> Google Sheets Database & Google Drive Storage.
- **Viva Talking Points:**
  - *"Our system eliminates expensive cloud server hosting costs by deploying a serverless Google Apps Script REST backend connected to Google Sheets as a relational database."*
  - *"Resumes are uploaded via 3 KB Base64 chunks directly to Google Drive, ensuring zero query parameter truncation."*

---

### SLIDE 4: Technology Stack
- **Slide Title:** Technology Stack & Component Libraries
- **Visual Content:** 3-column table:
  - **Frontend:** Flutter 3.44.8, Dart 3.12.2, Material 3, `fl_chart: ^1.2.0`, `file_picker: ^8.0.0`, `url_launcher: ^6.3.0`, `shared_preferences: ^2.2.2`.
  - **Backend & Storage:** Google Apps Script Web App, Google Sheets Relational Database, Google Drive API.
  - **Algorithms:** Conservative Canonical Skill Gap Analyzer, Weighted Placement Readiness Calculator, Deterministic Candidate Ranking Calculator.

---

### SLIDE 5: Common Screens — Splash & Multi-Role Login
- **Slide Title:** Initial App Launch & Multi-Role Authentication
- **Screenshots to Include:**
  - Left: `COM-01_welcome_splash.png` (Welcome / Splash Screen)
  - Right: `COM-02_login_screen.png` (Login Screen)
- **Screenshot Captions:**
  - `COM-01`: *"Animated onboarding splash screen introducing the Smart Campus Placement platform with graduation branding."*
  - `COM-02`: *"Unified multi-role authentication interface routing Students, Recruiters, and Admins to dedicated dashboards."*
- **Viva Talking Points:**
  - Explain the 4.5-second splash timer with tap-to-skip gesture.
  - Explain role redirection: User ID prefix `COM` or role `HR` routes to Recruiter Dashboard; prefix `ADM` routes to Admin Dashboard. Inactive accounts are blocked.

---

### SLIDE 6: Common Screens — Registration & Password Recovery
- **Slide Title:** User Registration & Self-Service Password Recovery
- **Screenshots to Include:**
  - Left: `COM-03_register_screen.png` (Registration Screen)
  - Center: `COM-04_forgot_password.png` (Forgot Password Screen)
  - Right: `COM-05_reset_password.png` (Reset Password Screen)
- **Screenshot Captions:**
  - `COM-03`: *"Dual-role self-registration form allowing prospective students and campus recruiters to create platform accounts."*
  - `COM-04`: *"Self-service account verification interface ensuring secure credential recovery before password reset."*
  - `COM-05`: *"Secure credential reset form with complexity validation enforcing updated password encryption."*
- **Viva Talking Points:**
  - Highlight client-side regex validation (10-digit mobile, email format, password matching).

---

### SLIDE 7: Student Module — Student Command Center
- **Slide Title:** Student Command Center & Dashboard
- **Screenshots to Include:** `STU-01_student_dashboard.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `STU-01`: *"Student Command Center featuring quick access to profile management, resume upload, jobs, applications, and readiness insights."*
- **Viva Talking Points:**
  - Highlight personalized greeting, live unread notification badge counter, theme switcher, and the 4 modular navigation cards.

---

### SLIDE 8: Student Module — Profile Management
- **Slide Title:** Dynamic Multi-Row Academic & Technical Profile
- **Screenshots to Include:** `STU-02_student_profile.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `STU-02`: *"Comprehensive student profile editor supporting dynamic multi-row academic qualifications and professional certifications."*
- **Viva Talking Points:**
  - Explain how the dynamic education and certification builders allow students to add and remove rows (`+` / `-`) with pipe-delimited serialization to Google Sheets.

---

### SLIDE 9: Student Module — Resume Upload & Google Drive Integration
- **Slide Title:** Chunked Base64 Resume Upload & Drive Storage
- **Screenshots to Include:** `STU-03_resume_upload.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `STU-03`: *"Reliable resume upload manager utilizing 3 KB Base64 chunking for safe cloud storage in Google Drive."*
- **Viva Talking Points:**
  - Explain the 3 KB chunking protocol: standard Apps Script URLs fail on files > 1 MB if sent in a single query string. By splitting into 3,000-byte Base64 chunks with an assembler, PDFs up to 5 MB upload with 100% reliability.

---

### SLIDE 10: Student Module — Available Campus Jobs Directory
- **Slide Title:** Campus Job Directory with Real-Time Search & Filtering
- **Screenshots to Include:** `STU-04_available_jobs.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `STU-04`: *"Campus job directory offering instant keyword search, dynamic multi-criteria filtering, and quota limit previews."*
- **Viva Talking Points:**
  - Highlight live search across title, company, location, and skills. Mention dynamic filter chips and salary sorting.

---

### SLIDE 11: Student Module — Job Details & Quota-Aware Application
- **Slide Title:** Detailed Job Overview & Maximum Hiring Quota Enforcement
- **Screenshots to Include:** `STU-05_job_details.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `STU-05`: *"Detailed job overview enforcing maximum hiring quotas and offering one-tap job-aware skill gap analysis."*
- **Viva Talking Points:**
  - Point out the Maximum Hiring quota indicator. Explain duplicate application blocking and automatic button disabling when the hiring quota is reached.

---

### SLIDE 12: Student Module — Job Skill Gap Analysis & Roadmaps
- **Slide Title:** Job-Aware Skill Gap Analysis & Personalized Roadmaps
- **Screenshots to Include:** `STU-06_skill_gap_analysis.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `STU-06`: *"Deterministic skill gap analyzer comparing profile skills against job requirements and generating learning roadmaps."*
- **Viva Talking Points:**
  - Explain the canonical normalization algorithm (e.g. `js` -> `javascript`, `py` -> `python`).
  - Emphasize that for every missing skill, the app synthesizes Key Learning Topics, Study Resources, and a Portfolio Project Idea!

---

### SLIDE 13: Student Module — Application Tracking System (ATS Pipeline)
- **Slide Title:** Multi-Stage ATS Pipeline & Application Timeline
- **Screenshots to Include:**
  - Left: `STU-07_my_applications.png` (My Applications Screen with stage counters)
  - Right: `STU-07b_application_timeline.png` (Expanded `ApplicationTimelineWidget` Stepper)
- **Screenshot Captions:**
  - `STU-07`: *"Student Application Tracking System (ATS) showing submitted applications organized by pipeline stages."*
  - `STU-07b`: *"Interactive 4-stage application progress stepper rendering real-time recruitment progression milestones."*
- **Viva Talking Points:**
  - Explain the 4 stages: Applied -> Under Review -> Shortlisted -> Selected / Rejected with normalized timestamps.

---

### SLIDE 14: Student Module — Placement Readiness & Recommendation
- **Slide Title:** Macro-Level Placement Readiness & Job Recommendations
- **Screenshots to Include:** `STU-08_placement_readiness.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `STU-08`: *"Holistic placement readiness dashboard combining profile completeness and market skill alignment metrics."*
- **Viva Talking Points:**
  - Explain the 50/50 weighted formula: Profile Completeness (0-100%) + Market Skill Alignment across all jobs (0-100%).
  - Show the "Top Skills to Improve" chips aggregated across the campus job market.

---

### SLIDE 15: Student Module — Placement Notifications Inbox
- **Slide Title:** Real-Time Placement Alerts & Notification Inbox
- **Screenshots to Include:** `STU-09_notifications.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `STU-09`: *"Real-time placement notification inbox alerting students to application updates, drive schedules, and broadcasts."*
- **Viva Talking Points:**
  - Explain automated notification generation when students submit applications, when recruiters update statuses, or when admins dispatch broadcasts.

---

### SLIDE 16: Company Module — Recruiter Command Center
- **Slide Title:** Recruiter Command Center & Drive Dashboard
- **Screenshots to Include:** `REC-01_company_dashboard.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `REC-01`: *"Recruiter Command Center providing drive statistics and fast navigation to job posting and applicant reviews."*
- **Viva Talking Points:**
  - Highlight the 4 metric cards: Active Drives, Total Applications, Shortlisted Candidates, Selected Students. Show quick action navigation tiles.

---

### SLIDE 17: Company Module — Job Creation with Hiring Quotas
- **Slide Title:** Campus Job Creation Form & Maximum Hiring Quota
- **Screenshots to Include:** `REC-02_post_job.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `REC-02`: *"Campus job creation form featuring maximum hiring limit controls to prevent candidate over-subscription."*
- **Viva Talking Points:**
  - Explain the "Maximum No. of Hiring" field. It sets the hiring threshold that automates drive closure once the target quota of candidates is met.

---

### SLIDE 18: Company Module — Drive Management & Status Controls
- **Slide Title:** Manage Drives, Quota Tracking & Status Toggles
- **Screenshots to Include:** `REC-03_manage_jobs.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `REC-03`: *"Drive management portal allowing recruiters to monitor candidate volume, toggle statuses, and enforce quotas."*
- **Viva Talking Points:**
  - Show how recruiters can toggle jobs between Active and Closed, view applicant numbers against quota, and open applicants directly.

---

### SLIDE 19: Company Module — Applicant Ranking & Recruiter Feedback
- **Slide Title:** Deterministic Candidate Ranking & Recruiter Evaluation
- **Screenshots to Include:**
  - Left: `REC-04_applicants_ranking.png` (Applicants List with Candidate Scores)
  - Right: `REC-04b_recruiter_feedback.png` (5-Star Rating & Feedback Dialog)
- **Screenshot Captions:**
  - `REC-04`: *"Applicant management portal displaying deterministic candidate ranking scores based on ratings and academic criteria."*
  - `REC-04b`: *"Recruiter candidate evaluation modal capturing 5-star ratings and structured interview feedback."*
- **Viva Talking Points:**
  - Detail the Candidate Score calculation:
    - Recruiter Rating: up to 80 points (`(rating / 5.0) * 80.0`)
    - Application Status Weight: up to 10 points
    - CGPA Bonus: up to 10 points
  - Explain that this is completely transparent, deterministic, and explainable to both students and faculty.

---

### SLIDE 20: Company Module — Student Resumes & Company Profile
- **Slide Title:** Candidate Resume Explorer & Recruiter Profile
- **Screenshots to Include:**
  - Left: `REC-05_company_resumes.png` (Resume Directory)
  - Right: `REC-06_company_profile.png` (Company Profile Screen)
- **Screenshot Captions:**
  - `REC-05`: *"Recruiter resume directory enabling one-click opening of candidate PDF resumes stored securely in Google Drive."*
  - `REC-06`: *"Company profile management view displaying verified organizational details and placement coordinator contacts."*
- **Viva Talking Points:**
  - Show how recruiters can search resumes by student name or skills and open PDFs directly in Google Drive.

---

### SLIDE 21: Admin Module — Central Placement Control Center
- **Slide Title:** Central Placement Control Center & Dashboard
- **Screenshots to Include:** `ADM-01_admin_dashboard.png` (Full Screen Layout)
- **Screenshot Caption:**
  - `ADM-01`: *"Central Placement Control Center giving college administrators complete oversight of students, drives, and analytics."*
- **Viva Talking Points:**
  - Point out the Slivers collapsible header, key institutional metrics (Total Students, Companies, Drives, Applications, Placement Rate), and the persistent TabBar.

---

### SLIDE 22: Admin Module — Recruiter Verification & Approvals
- **Slide Title:** Company Approvals & Organizational Oversight
- **Screenshots to Include:** `ADM-01b_company_approvals.png` (Admin Dashboard Tab 1)
- **Screenshot Caption:**
  - `ADM-01b`: *"Recruiter verification and company approval tab managing organizational access to campus hiring drives."*
- **Viva Talking Points:**
  - Explain how administrators verify incoming HR registrations before granting drive-posting rights.

---

### SLIDE 23: Admin Module — Graphical Analytics & Placement Trends
- **Slide Title:** Graphical Analytics Powered by `fl_chart`
- **Screenshots to Include:** `ADM-01c_admin_analytics_charts.png` (Admin Dashboard Tab 3)
- **Screenshot Caption:**
  - `ADM-01c`: *"Interactive recruitment analytics powered by fl_chart visualizing demanded skills, readiness, and placement trends."*
- **Viva Talking Points:**
  - Detail the 4 charts rendered by `AnalyticsReportsWidget`:
    1. Most Demanded Skills (Bar Chart)
    2. Student Readiness Distribution (Pie Chart)
    3. Top Recommended Jobs (Bar Chart)
    4. Monthly Placement Trends (Line Chart)

---

### SLIDE 24: Admin Module — Student Directory & Analytics
- **Slide Title:** Administrative Student Directory & Performance
- **Screenshots to Include:** `ADM-02_admin_student_directory.png` (Click-through from Metric Card)
- **Screenshot Caption:**
  - `ADM-02`: *"Administrative student directory with multi-parameter filtering and placement status tracking."*
- **Viva Talking Points:**
  - Demonstrate search by student name/ID, branch filtering (BCA/MCA/B.Tech), and CGPA sorting.

---

### SLIDE 25: Admin Module — Campus Active Drives Controller
- **Slide Title:** Campus-Wide Recruitment Drives Overview
- **Screenshots to Include:** `ADM-03_admin_active_drives.png` (Click-through from Metric Card)
- **Screenshot Caption:**
  - `ADM-03`: *"Campus-wide recruitment drive controller allowing administrators to monitor and toggle all active company openings."*
- **Viva Talking Points:**
  - Show how admins can supervise drive health and toggle job statuses campus-wide.

---

### SLIDE 26: Admin Module — Platform Application Tracking
- **Slide Title:** Institutional ATS & Campus Applications
- **Screenshots to Include:** `ADM-04_admin_applications_detail.png` (Click-through from Metric Card)
- **Screenshot Caption:**
  - `ADM-04`: *"Institutional ATS tracking platform-wide application progression across all participating campus recruiters."*
- **Viva Talking Points:**
  - Explain platform-level application auditing across all companies and departments.

---

### SLIDE 27: Admin Module — Placement Rate & Placed Students Ledger
- **Slide Title:** Placement Rate Breakdown & Placed Students Success Ledger
- **Screenshots to Include:** `ADM-05_admin_placement_rate.png` (Click-through from Metric Card)
- **Screenshot Caption:**
  - `ADM-05`: *"Campus placement rate analytics and success ledger displaying placed students and hiring packages."*
- **Viva Talking Points:**
  - Highlight placed students directory with hiring companies and compensation packages.

---

### SLIDE 28: Admin Module — User Management Portal
- **Slide Title:** Centralized User Account Management
- **Screenshots to Include:** `ADM-06_user_management.png` (User Management Screen)
- **Screenshot Caption:**
  - `ADM-06`: *"Centralized user management portal for searching, filtering, and auditing registered student accounts."*
- **Viva Talking Points:**
  - Show search by student name, email, ID, or course, and status filtering.

---

### SLIDE 29: Admin Module — Student Details, Profile Editing & Account Deletion
- **Slide Title:** Student Profile Inspection, Edit & Delete Controls
- **Screenshots to Include:** `ADM-07_student_details.png` (Student Details Screen)
- **Screenshot Caption:**
  - `ADM-07`: *"Granular student inspection interface providing administrative profile editing and account deletion capabilities."*
- **Viva Talking Points:**
  - Demonstrate the full profile breakdown, profile update dialog, and the secure delete account confirmation modal.

---

### SLIDE 30: Admin Module — System Broadcast Dispatcher & History
- **Slide Title:** Campus Announcement Broadcasting Console
- **Screenshots to Include:** `ADM-08_system_broadcast.png` (System Broadcast Screen)
- **Screenshot Caption:**
  - `ADM-08`: *"Campus announcement broadcasting console supporting targeted notifications to all users, students, or recruiters."*
- **Viva Talking Points:**
  - Show how the administrator composes an announcement, selects the target audience (`all`, `student`, `company`), and reviews the audit log.

---

### SLIDE 31: Admin Module — Company-Isolated Drive Manager
- **Slide Title:** Company-Isolated Job Drive Supervision
- **Screenshots to Include:** `ADM-09_admin_manage_jobs.png` (Admin Manage Jobs Screen)
- **Screenshot Caption:**
  - `ADM-09`: *"Strictly isolated company drive manager allowing administrators to supervise and toggle specific recruiter drives."*
- **Viva Talking Points:**
  - Highlight administrative multi-tenancy and data isolation ensuring company drives are independently managed.

---

### SLIDE 32: Testing & Quality Assurance Evidence
- **Slide Title:** Quality Assurance & Automated Test Verification
- **Content:**
  - Summary table of empirical test execution:
    - 5 Date Formatting & Sanitization Unit Tests -> **PASSED**
    - 11 Admin Dashboard Scrolling & Tab Gesture Tests -> **PASSED**
    - 28 Multi-Device Overflow & Responsive Layout Tests (320px to 768px) -> **PASSED**
    - 80 Full System, Model, ATS, and Widget Tests -> **PASSED**
    - **Total: 124 Automated Tests Executed, 124 Passed, 0 Failures**
  - Highlight zero overflow errors across small screens (320px, 360px, 375px) and tablet viewports.

---

### SLIDE 33: System Limitations & Future Enhancements
- **Slide Title:** System Limitations & Future Enhancements
- **Content:**
  - **Honest Limitations:**
    - Google Apps Script execution quota (6 minutes max execution time per batch).
    - Requires active internet connectivity for live Google Sheets synchronization.
    - Deterministic rule-based algorithms (no machine learning model currently deployed).
  - **Planned Enhancements:**
    - AI-assisted resume keyword parsing and automated profile population using LLMs.
    - Automated email and SMS interview alerts via SendGrid or Twilio.
    - Native calendar integration for automated interview slot scheduling.
    - Offline-first SQLite database caching with background sync.

---

### SLIDE 34: Project Conclusion
- **Slide Title:** Project Conclusion & Key Takeaways
- **Content:**
  - Successfully designed, implemented, and verified a cross-platform campus placement management platform.
  - Replaced manual, error-prone placement spreadsheets with a real-time, quota-enforced ATS workflow.
  - Empowered students with deterministic skill gap analysis and personalized learning roadmaps.
  - Delivered institutional placement analytics and transparent candidate ranking.
  - Zero mockups — backed by 124 verified passing automated tests on Flutter stable.

---

### SLIDE 35: Acknowledgments & Viva Defense
- **Slide Title:** Acknowledgments, Q&A & Viva Defense
- **Content:**
  - Gratitude to Faculty Guide `[Insert Faculty Name]`, Department of Computer Applications, and College Authorities.
  - Open invitation for questions from external examiners and project jury.
  - *"Thank You!"*
