# SMART CAMPUS PLACEMENT & CAREER PREPARATION SYSTEM
## Comprehensive Academic Project Report & System Documentation

---

### SECTION 1: COVER PAGE

```text
========================================================================================
                  SMART CAMPUS PLACEMENT & CAREER PREPARATION SYSTEM
                  A Cross-Platform Recruitment Automation & Skill Analytics Platform
========================================================================================

Submitted in partial fulfillment of the requirements for the Degree of
[Bachelor / Master of Computer Applications / Technology in Computer Science & Engineering]

Submitted By:
  Lead Developer: Jainil Gajjar (Enrollment / Roll No: [Insert Enrollment No])
  Team Member 2:  [Insert Name] (Enrollment / Roll No: [Insert Enrollment No])
  Team Member 3:  [Insert Name] (Enrollment / Roll No: [Insert Enrollment No])
  Team Member 4:  [Insert Name] (Enrollment / Roll No: [Insert Enrollment No])

Under the Guidance of:
  Project Mentor / Faculty Guide: [Insert Faculty Mentor Name & Designation]

Department of Computer Science & Engineering / Computer Applications
[Insert Institution / College / University Name]
Academic Year: 2026
========================================================================================
```

---

### SECTION 2: PROJECT ABSTRACT

Campus recruitment drives represent a pivotal milestone in collegiate education, yet traditional campus placement procedures remain fragmented, labor-intensive, and prone to communication breakdowns. Universities commonly rely on ad-hoc spreadsheets, dispersed email threads, unmoderated messaging groups, and physical paperwork. This traditional model suffers from critical inefficiencies: student profiles lack standardization, resume documents are lost or outdated, candidate job applications exceed employer hiring capacities without warning, recruiter evaluations remain unrecorded, and students receive zero analytical feedback regarding technical skill deficiencies.

To resolve these institutional bottlenecks, this project presents the **Smart Campus Placement & Career Preparation System**, a comprehensive cross-platform application developed using **Flutter 3.44.8** and **Dart 3.12.2**, integrated with a serverless **Google Apps Script REST API**, **Google Sheets relational database**, and **Google Drive cloud storage**. 

The platform supports three distinct role-based domains:
1. **Student Module:** Empowers students to manage multi-row academic profiles and professional certifications, reliably upload resumes using a 3 KB Base64 chunked protocol, discover jobs with real-time keyword search and dynamic filtering, submit applications with duplicate prevention, track application progress through an interactive 4-stage visual ATS pipeline (Applied, Under Review, Shortlisted, Selected/Rejected), and access deterministic **Job Skill Gap Analysis** and **Placement Readiness Insights**.
2. **Company / Recruiter Module:** Equips corporate recruiters with an autonomous hiring command center to publish jobs with **Maximum Hiring Quotas**, manage active drives, evaluate applicants through a transparent **Candidate Ranking Algorithm** (0-100 score combining ratings, status, and CGPA), submit 5-star recruiter ratings with interview commentary, and inspect candidate PDF resumes via secure Google Drive integration.
3. **Administrator Module:** Gives institutional placement officers complete oversight via a collapsible Slivers-based control center, company verification and approval workflows, searchable student directories, campus-wide drive controllers, and **Graphical Recruitment Analytics** rendered via `fl_chart` (Most Demanded Skills Bar Chart, Student Readiness Distribution Pie Chart, Top Recommended Jobs Bar Chart, and Monthly Placement Trends Line Chart), alongside a campus-wide **System Announcement Broadcaster**.

The application has been verified through an automated test suite comprising **124 passing automated tests** across 4 test suites covering date formatting, multi-width layout responsiveness (320px to 768px with zero RenderFlex overflow), sliver scrolling, and complete end-to-end ATS workflows.

---

### SECTION 3: TABLE OF CONTENTS

1. Cover Page
2. Project Abstract
3. Table of Contents
4. Project Introduction
5. Background and Problem Statement
6. Aim and Objectives
7. Project Scope
8. Existing System vs Proposed System
9. User Roles and Permissions
10. Functional Requirements
11. Non-Functional Requirements
12. Technology Stack & Component Libraries
13. System Architecture & Data Flow
14. Database and API Design
15. Complete Module Description
16. Student Module
17. Company / Recruiter Module
18. Administrator Module
19. Common & Authentication Screens
20. Complete Screen-by-Screen Documentation (29 Screens)
21. Screenshot Inventory & Presentation Captions
22. Main System Workflows
23. UI/UX Design System & Responsive Behavior
24. Testing & Quality Assurance Verification
25. Actual Results & Empirical Evidence
26. Known Issues & Operational Limitations
27. Future Enhancements & Roadmap
28. Conclusion
29. References & Technical Documentation
30. Appendix: File Mapping, API Inventory & Verification Checklist

---

### SECTION 4: PROJECT INTRODUCTION

In higher education institutions, the Training and Placement Cell (T&P Cell) serves as the primary bridge connecting students with corporate recruiters. Despite technological advancements in other academic domains, campus recruitment coordination remains hindered by legacy operational practices. 

The **Smart Campus Placement & Career Preparation System** is an enterprise-grade mobile and desktop solution created to streamline, automate, and modernize institutional placement operations. Built on Google's cross-platform UI framework, Flutter, the system provides a responsive, role-differentiated experience that connects Students, Recruiters, and Placement Administrators into a unified digital ecosystem.

Unlike commercial recruitment portals that treat hiring purely as transaction matching, this system integrates career preparation directly into the placement workflow. Students can compare their technical competencies against active job postings, receive immediate deterministic match scores, and explore structured learning roadmaps to bridge skill gaps before sitting for corporate placement interviews.

---

### SECTION 5: BACKGROUND AND PROBLEM STATEMENT

#### Traditional Placement Management Problems
1. **Data Fragmentation:** Student academic records, resumes, and contact details are scattered across disparate Google Forms, local spreadsheets, and email inboxes.
2. **Quota & Hiring Oversubscription:** Traditional Google Forms or job boards do not support maximum hiring quotas. Once a company advertises 3 openings, hundreds of students apply, creating administrative backlogs for recruiters and leaving students without status visibility.
3. **Lack of Candidate Feedback:** Students who are eliminated in screening or interviews rarely receive constructive feedback regarding why they were rejected.
4. **Subjective Candidate Evaluation:** Recruiters lack standardized, explainable scoring metrics, making shortlisting difficult to audit or explain.
5. **No Preparation Guidance:** Traditional portals present job listings passively without diagnosing whether the student possesses the required technical toolset.
6. **Administrative Overhead:** Placement officers spend hundreds of hours manually compiling placement percentages, department-wise hiring counts, and company approval logs.

---

### SECTION 6: AIM AND OBJECTIVES

#### Primary Aim
To design, engineer, and deploy an automated, cross-platform placement automation and career readiness platform that eliminates administrative friction, enforces hiring quotas, provides transparent candidate ranking, and offers deterministic skill-gap diagnostics.

#### Specific Key Objectives
1. **Multi-Role Security:** Implement role-differentiated authentication automatically routing users to dedicated Student, Recruiter, or Administrator portals.
2. **Dynamic Profile Management:** Enable students to manage multi-row academic qualifications and professional certifications with persistent cloud synchronization.
3. **Chunked Resume Upload:** Engineer a reliable 3 KB Base64 chunked upload protocol transmitting PDF resumes to Google Drive within Google Apps Script URL constraints.
4. **Quota-Aware Job Management:** Provide corporate recruiters with automated hiring limits that close job postings once target hiring thresholds are met.
5. **Interactive ATS Pipeline:** Give students a 4-stage visual timeline tracking application progress from submission to selection.
6. **Deterministic Skill Gap Diagnostics:** Deliver conservative canonical skill comparisons between job requirements and student profiles, providing actionable learning roadmaps.
7. **Explainable Candidate Ranking:** Formulate a deterministic scoring algorithm combining recruiter ratings, application statuses, and CGPA bonuses.
8. **Institutional Analytics:** Supply placement officers with real-time interactive charts (Demanded Skills, Student Readiness, Placement Trends).

---

### SECTION 7: PROJECT SCOPE

#### In-Scope Functional Capabilities
- Role-based self-registration (Student & HR) and account authentication.
- Password recovery via User ID and registered email verification.
- Dynamic student profile creation (Education, Links, Skills, Projects, Certifications).
- PDF resume file picking, client validation, chunked upload, and Google Drive link preview.
- Active campus job catalog with live search, dynamic filtering, and salary sorting.
- Job application submission with duplicate detection and maximum hiring quota enforcement.
- Student ATS pipeline with interactive visual stage stepper (`ApplicationTimelineWidget`).
- Recruiter job creation form with maximum hiring limit controls.
- Recruiter drive manager with active status toggles.
- Applicant ranking portal with 5-star recruiter ratings and candidate score calculation.
- Recruiter student resume directory with one-tap Drive file opening.
- Admin dashboard with sliver header, campus metric cards, and company approvals tab.
- Admin student directory with branch filtering and CGPA sorting.
- Admin platform-wide application tracking and placement success ledger.
- System broadcast announcement composer with audience targeting (`all`, `student`, `company`).
- Graphical analytics suite utilizing `fl_chart` (Bar, Pie, Line charts).
- Dark and Light theme runtime switching with persistent state.

#### Out-of-Scope (Marked for Future Development)
- Black-box AI or Machine Learning resume parsing (currently uses deterministic rule-based algorithms).
- Automated SMS/WhatsApp notifications (currently uses in-app notification inbox).
- Payment gateway integration (campus recruitment operations are free for enrolled students).
- Video conferencing or native interview video calling (relies on institutional meeting links).

---

### SECTION 8: EXISTING SYSTEM VS PROPOSED SYSTEM

| Parameter | Traditional / Existing System | Proposed Smart Campus Placement System |
|---|---|---|
| **Platform** | Fragmented spreadsheets, Google Forms, paper notices | Unified cross-platform Flutter application (Android, iOS, Web, Windows) |
| **Profile Management** | Static, unformatted text entries; paper biodata | Dynamic multi-row structured academic & certification builders |
| **Resume Handling** | Scattered email attachments prone to loss | 3 KB Base64 chunked upload storing files securely in Google Drive |
| **Application Tracking** | Unannounced lists posted on bulletin boards | Real-time 4-stage visual ATS pipeline with normalized timestamps |
| **Hiring Quota Control** | Non-existent; over-subscription causes recruiter backlog | Automated Maximum Hiring Quota closing jobs when limits are met |
| **Candidate Ranking** | Unstructured, subjective manual screening | Transparent deterministic algorithm combining ratings, status & CGPA |
| **Recruiter Feedback** | Infrequent, verbal, or completely absent | 5-star rating system with qualitative interview commentary |
| **Career Preparation** | Zero automated guidance | Job-Aware Skill Gap Analyzer generating learning roadmaps |
| **Administrative Metrics**| Manual spreadsheet calculation of placement rates | Live graphical analytics suite powered by `fl_chart` |
| **Announcements** | WhatsApp groups and physical notice boards | Targeted System Broadcast console (`all`, `student`, `company`) |
| **Theme & Accessibility**| Static desktop layouts prone to mobile overflow | Material 3 Light/Dark modes verified zero-overflow (320px to 768px) |

---

### SECTION 9: USER ROLES AND PERMISSIONS

The platform enforces strict role-based access control (RBAC):

```text
+-------------------+---------------------------------------------------------------------------------+
| USER ROLE         | SYSTEM PERMISSIONS & CAPABILITIES                                               |
+-------------------+---------------------------------------------------------------------------------+
| Student           | - Register account and authenticate.                                            |
|                   | - Manage academic profile, professional links, skills, and projects.           |
|                   | - Upload and preview PDF resume via Google Drive.                               |
|                   | - Search, filter, and view active campus job postings.                          |
|                   | - Submit job applications (restricted to open quotas & non-duplicate entries).   |
|                   | - Track application progress through visual ATS timeline.                       |
|                   | - Run Job Skill Gap Analysis and view personalized learning roadmaps.           |
|                   | - View overall Placement Readiness scores and market-demanded skill insights.   |
|                   | - Receive and mark in-app notifications as read.                                |
+-------------------+---------------------------------------------------------------------------------+
| Company /         | - Register company recruiter account (subject to admin approval).               |
| Recruiter (HR)    | - Authenticate and access Recruiter Command Center.                             |
|                   | - Post new recruitment drives specifying Maximum Hiring Quotas.                 |
|                   | - Manage active company drives (toggle Active / Inactive / Closed).             |
|                   | - Review candidate applications with deterministic Candidate Ranking Scores.    |
|                   | - Submit 5-star candidate ratings and structured interview feedback.            |
|                   | - Update application pipeline stages (Under Review, Shortlist, Select, Reject). |
|                   | - Browse and open candidate PDF resumes directly in Google Drive.               |
|                   | - Maintain company organizational profile.                                      |
+-------------------+---------------------------------------------------------------------------------+
| Administrator     | - Authenticate via administrative credentials.                                  |
| (Placement Cell)  | - Access central Placement Control Center with overall institutional metrics.   |
|                   | - Review and approve incoming company recruiter registrations.                  |
|                   | - Supervise and toggle all campus recruitment drives.                           |
|                   | - Audit platform-wide applications and placed students ledger.                  |
|                   | - Search, inspect, edit, or delete student user records.                        |
|                   | - Dispatch targeted system broadcast announcements.                             |
|                   | - Inspect real-time graphical analytics (Demanded Skills, Readiness, Trends).   |
+-------------------+---------------------------------------------------------------------------------+
```

---

### SECTION 10: FUNCTIONAL REQUIREMENTS

- **FR-01 (Authentication):** The system shall authenticate users and route them automatically to the appropriate role dashboard based on role tags or User ID prefixes (`COM` for recruiters, `ADM` for administrators).
- **FR-02 (Account Protection):** The system shall block authentication attempts for accounts marked `inactive` or `disabled`.
- **FR-03 (Profile Builder):** The system shall allow students to dynamically add, edit, and remove multiple education entries and professional certifications.
- **FR-04 (Resume Upload):** The system shall restrict resume uploads to PDF files under 5 MB, upload them in 3 KB chunks, and generate a viewable Google Drive link.
- **FR-05 (Job Catalog):** The system shall support real-time keyword search across job titles, companies, locations, and skills, with dynamic filtering and salary sorting.
- **FR-06 (Quota Enforcement):** The system shall reject applications and disable the apply action when a job's application count equals or exceeds its `maxHiring` limit.
- **FR-07 (ATS Tracking):** The system shall visually render application progression across 4 stages: Applied, Under Review, Shortlisted, and Selected/Rejected.
- **FR-08 (Skill Gap Diagnostics):** The system shall normalize technical skills, compute match percentages, and synthesize learning roadmaps for missing competencies.
- **FR-09 (Candidate Ranking):** The system shall rank applicants using an explainable formula combining recruiter ratings (80 pts), application status (10 pts), and CGPA bonuses (10 pts).
- **FR-10 (Recruiter Feedback):** The system shall record 5-star ratings and text feedback per application.
- **FR-11 (Graphical Analytics):** The system shall display graphical charts for Demanded Skills, Readiness Distribution, Recommended Jobs, and Placement Trends.
- **FR-12 (Broadcasting):** The system shall dispatch targeted announcements to `all`, `student`, or `company` audiences with audit logging.

---

### SECTION 11: NON-FUNCTIONAL REQUIREMENTS

- **NFR-01 (Responsiveness):** The user interface shall render with zero RenderFlex overflow across screen widths ranging from 320px (compact mobile) to 768px (tablet/desktop), verified by automated responsive tests.
- **NFR-02 (Reliability & Zero Fallbacks):** The application shall communicate directly with the live Google Sheets API without fabricating fallback data.
- **NFR-03 (Performance):** Network requests shall execute with a 20-second timeout safeguard, with typical API response times under 1200ms.
- **NFR-04 (Maintainability):** UI literals, color tokens, and route paths shall be centralized in dedicated constant files (`AppStrings`, `AppColors`, `AppRoutes`).
- **NFR-05 (State Isolation):** Company data shall be strictly filtered client-side and backend-side to prevent cross-company data leakage.
- **NFR-06 (Usability & Accessibility):** The interface shall support seamless runtime light/dark theme toggling adhering to Material 3 standards.

---

### SECTION 12: TECHNOLOGY STACK & COMPONENT LIBRARIES

```text
+-----------------------------------------------------------------------------------------+
| LAYER               | TECHNOLOGY / PACKAGE           | VERSION      | PURPOSE / ROLE    |
+-----------------------------------------------------------------------------------------+
| Frontend Framework  | Flutter SDK                    | 3.44.8       | Cross-platform UI |
| Programming Language| Dart SDK                       | 3.12.2       | Client logic      |
| Design Language     | Material Design 3              | Latest       | Theme & UI tokens |
| Networking          | http                           | ^1.2.0       | REST API requests |
| File Selection      | file_picker                    | ^8.0.0       | PDF resume picker |
| External URL Launch | url_launcher                   | ^6.3.0       | Drive file viewer |
| Graphical Charts    | fl_chart                       | ^1.2.0       | Bar/Pie/Line chart|
| Local Persistence   | shared_preferences             | ^2.2.2       | Theme persistence |
| Iconography         | cupertino_icons / Icons        | ^1.0.8       | Semantic glyphs   |
| Backend API Engine  | Google Apps Script Web App     | V8 Runtime   | Serverless REST   |
| Cloud Database      | Google Sheets                  | Cloud v4     | Relational tables |
| File Storage        | Google Drive API (DriveApp)    | Cloud v3     | Resume PDF storage|
| Quality Assurance   | flutter_test                   | Flutter SDK  | Automated testing |
| Static Analysis     | flutter_lints                  | ^6.0.0       | Code quality      |
+-----------------------------------------------------------------------------------------+
```

---

### SECTION 13: SYSTEM ARCHITECTURE & DATA FLOW

#### High-Level System Architecture Diagram

```mermaid
graph TD
    subgraph "Client Layer (Flutter Cross-Platform)"
        A1[Student UI Module]
        A2[Company Recruiter UI Module]
        A3[Administrator UI Module]
        A4[ThemeProvider & Session Manager]
    end

    subgraph "API Gateway Layer (Google Apps Script)"
        B1[doGet / doPost Dispatcher]
        B2[Action Router: login, register, get_jobs...]
        B3[Chunked Base64 Resume Assembler]
        B4[Quota & Max Hiring Verification Engine]
        B5[Candidate Scoring & Ranking Aggregator]
    end

    subgraph "Persistence & Cloud Storage Layer"
        C1[(Users Sheet)]
        C2[(StudentProfiles Sheet)]
        C3[(Jobs Sheet - Quotas)]
        C4[(Applications Sheet - ATS)]
        C5[(RecruiterFeedback Sheet)]
        C6[(SystemBroadcasts Sheet)]
        C7[Google Drive Folder: 14QNA...xGT]
    end

    A1 -->|HTTPS TLS 1.3| B1
    A2 -->|HTTPS TLS 1.3| B1
    A3 -->|HTTPS TLS 1.3| B1

    B1 --> B2
    B2 --> B3
    B2 --> B4
    B2 --> B5

    B2 -->|SpreadsheetApp API| C1
    B2 -->|SpreadsheetApp API| C2
    B2 -->|SpreadsheetApp API| C3
    B2 -->|SpreadsheetApp API| C4
    B2 -->|SpreadsheetApp API| C5
    B2 -->|SpreadsheetApp API| C6
    B3 -->|DriveApp API| C7
```

---

### SECTION 14: DATABASE AND API DESIGN

#### Relational Data Model Schema

```mermaid
erDiagram
    USERS ||--o| STUDENT_PROFILES : "has profile"
    USERS ||--o{ RESUMES : "uploads"
    USERS ||--o{ APPLICATIONS : "submits"
    USERS ||--o{ RECRUITER_FEEDBACK : "evaluated in"
    JOBS ||--o{ APPLICATIONS : "receives"
    JOBS ||--o{ RECRUITER_FEEDBACK : "associated with"
    USERS ||--o{ SYSTEM_BROADCASTS : "created by"

    USERS {
        string userId PK
        string name
        string email
        string mobile
        string password
        string role
        string status
        string createdAt
    }

    STUDENT_PROFILES {
        string userId PK,FK
        string name
        string email
        string mobile
        string github
        string linkedin
        string education "Structured Pipe-Delimited"
        string skills "Comma-Separated"
        string projects
        string certifications "Structured Pipe-Delimited"
    }

    RESUMES {
        string userId FK
        string fileName
        string fileUrl
        string fileId
        string uploadedAt
    }

    JOBS {
        string jobId PK
        string title
        string company
        string location
        string jobType
        string skills
        string salary
        string description
        string status
        string postedDate
        int maxHiring "Quota Limit"
        int applicationCount "Current Count"
    }

    APPLICATIONS {
        string applicationId PK
        string jobId FK
        string userId FK
        string appliedDate
        string status "Applied|Under Review|Shortlisted|Selected|Rejected"
        string title
        string company
        string location
        string jobType
        string salary
    }

    RECRUITER_FEEDBACK {
        string feedbackId PK
        string applicationId FK
        string jobId FK
        string studentId FK
        string companyId FK
        double rating "1.0 - 5.0 Stars"
        string feedback
        string createdAt
    }

    SYSTEM_BROADCASTS {
        string broadcastId PK
        string title
        string message
        string audience "all|student|company"
        string createdBy FK
        string date
        string status
    }
```

---

### SECTION 15: COMPLETE MODULE DESCRIPTION

The application is structured into four distinct modules:
1. **Common & Authentication Module:** Handles app initialization, splash animations, user credential validation, role-based routing, self-registration, and identity-verified password reset.
2. **Student Module:** Houses student dashboard navigation, profile maintenance, chunked resume uploads, active job search, quota-aware application submission, ATS pipeline monitoring, skill gap analysis, and placement readiness evaluation.
3. **Company / Recruiter Module:** Provides recruitment drive creation with maximum hiring limits, drive status management, applicant ranking, candidate evaluations with 5-star ratings, and candidate resume viewing.
4. **Administrator Module:** Provides institutional placement oversight, company approvals, campus-wide drive controllers, user management, profile editing and account deletion, targeted broadcasting, and graphical recruitment analytics.

---

### SECTION 16: STUDENT MODULE

The Student Module equips campus students with a complete career preparation and job application toolset:
- **Dashboard (`STU-01`):** Shows student credentials, unread alert counter, theme toggle, and fast navigation cards.
- **Profile Manager (`STU-02`):** Allows students to record personal information, social links, multi-row education entries, technical skills, projects, and multi-row certifications.
- **Resume Manager (`STU-03`):** Validates PDF documents and transmits them in 3 KB Base64 chunks to Google Drive with progress feedback.
- **Job Discovery (`STU-04`):** Real-time search across titles, locations, and skills, with filtering and salary sorting.
- **Job Details & Application (`STU-05`):** Displays job requirements and enforces maximum hiring quotas, preventing applications once quotas are filled.
- **Skill Gap Analyzer (`STU-06`):** Compares student skills against job prerequisites, producing match scores and actionable learning roadmaps.
- **Application Tracking (`STU-07`):** Displays submitted applications with an interactive 4-stage visual stepper (`ApplicationTimelineWidget`).
- **Placement Readiness Insights (`STU-08`):** Calculates overall readiness from profile completeness (50%) and market skill alignment (50%), identifying top skills to improve.
- **Notification Inbox (`STU-09`):** Alerts students to status updates and campus broadcasts.

---

### SECTION 17: COMPANY / RECRUITER MODULE

The Recruiter Module allows corporate partners to manage campus recruitment drives:
- **Recruiter Dashboard (`REC-01`):** Displays metrics for active drives, total applications, shortlisted candidates, and placed students.
- **Job Creation with Quotas (`REC-02`):** Form capturing job specifications and enforcing a `maxHiring` quota limit.
- **Drive Management (`REC-03`):** Lists company postings, displays application counts against quotas, and enables active/inactive status toggling.
- **Applicant Review & Candidate Ranking (`REC-04`):** Sorts applicants using an explainable candidate score (0-100 pts) based on recruiter ratings, status, and CGPA. Includes an interactive 5-star rating dialog.
- **Resume Explorer (`REC-05`):** Direct link opening candidate resumes stored in Google Drive.
- **Company Profile (`REC-06`):** View and update recruiter contact details.

---

### SECTION 18: ADMINISTRATOR MODULE

The Administrator Module gives the Training & Placement Cell institutional control:
- **Placement Control Center (`ADM-01`):** Slivers-based dashboard displaying total students, approved companies, active drives, total applications, and overall placement rate.
- **Company Approvals (`ADM-01b`):** Tab to review and verify company accounts.
- **Graphical Analytics (`ADM-01c`):** Renders 4 graphical charts via `fl_chart` (Demanded Skills, Student Readiness, Recommended Jobs, Placement Trends).
- **Student Directory (`ADM-02`):** Searchable student database with branch filtering and CGPA sorting.
- **Active Drives Controller (`ADM-03`):** Campus-wide job drive supervision with status toggling.
- **Platform Applications (`ADM-04`):** Institutional ATS monitoring all campus applications.
- **Placement Rate Ledger (`ADM-05`):** Placed students success directory with company and package details.
- **User Management (`ADM-06`):** Search, filter, and audit student accounts.
- **Student Profile Inspection (`ADM-07`):** View complete student profile, edit student info, or delete accounts.
- **System Broadcast Console (`ADM-08`):** Compose and dispatch announcements to `all`, `student`, or `company` audiences.
- **Company-Isolated Drive Controller (`ADM-09`):** Manage drives for specific companies.

---

### SECTION 19: COMMON & AUTHENTICATION SCREENS

1. **Welcome / Splash Screen (`COM-01`):** Animated 4.5s branding screen with tap-to-skip.
2. **Login Screen (`COM-02`):** Multi-role authentication with automatic routing and inactive account checks.
3. **Registration Screen (`COM-03`):** Dual-role registration for Students and HR Recruiters.
4. **Forgot Password Screen (`COM-04`):** Identity verification using User ID and registered email.
5. **Reset Password Screen (`COM-05`):** Password reset form with masked verification badge.

---

### SECTION 20: COMPLETE SCREEN-BY-SCREEN DOCUMENTATION

*(Detailed specifications for all 29 screens are cataloged in [`project_documentation/Complete_Screen_Inventory.md`](file:///c:/Users/jaini/Documents/Flutter%20Project/project_documentation/Complete_Screen_Inventory.md).)*

---

### SECTION 21: SCREENSHOT INVENTORY & PRESENTATION CAPTIONS

*(The complete screenshot capture checklist, naming convention, and professional presentation captions are detailed in [`project_documentation/Screenshot_Capture_Checklist.md`](file:///c:/Users/jaini/Documents/Flutter%20Project/project_documentation/Screenshot_Capture_Checklist.md).)*

---

### SECTION 22: MAIN SYSTEM WORKFLOWS

#### Workflow A: Student Registration & Authentication
1. Student accesses Registration Screen (`/register`), selects "Student" role, enters details, and submits.
2. Google Apps Script appends record to `Users` sheet with status `Active`.
3. Student logs in via Login Screen (`/login`).
4. System validates credentials, initializes `UserSession`, and routes student to Student Dashboard (`/dashboard`).

#### Workflow B: Dynamic Profile & Chunked Resume Upload
1. Student opens Profile Screen (`/profile`), adds education and certification rows, and saves.
2. Backend serializes data into `StudentProfiles` sheet.
3. Student navigates to Resume Screen (`/resume`) and selects a PDF file (< 5 MB).
4. Client splits file into 3,000-byte Base64 chunks and transmits them sequentially via `upload_resume_chunk`.
5. Upon final chunk transmission, `finish_resume_upload` reassembles the PDF in Google Drive folder `14QNAfdFhtlC3OCQkgal_Jg50voIqxjGT` and saves the file URL to `Resumes` sheet.

#### Workflow C: Quota-Aware Job Application & ATS Pipeline
1. Student browses jobs on Available Jobs Screen (`/jobs`), using keyword search and filters.
2. Student opens Job Details Screen (`/job-details`).
3. System checks if `applicationCount >= maxHiring`. If true, the Apply button is disabled.
4. If open, student taps "Apply for this Job".
5. Backend verifies non-duplicate submission, appends row to `Applications` sheet, increments `applicationCount` in `Jobs` sheet, and generates a student notification.
6. Student tracks progress on My Applications Screen (`/my-applications`) using `ApplicationTimelineWidget`.

#### Workflow D: Recruiter Job Posting, Applicant Review & Candidate Ranking
1. Recruiter logs in and opens Post Job Form (`PostJobScreen`).
2. Recruiter enters role details and specifies `maxHiring` (e.g. 3).
3. Job is published to `Jobs` sheet.
4. When candidates apply, recruiter opens Applicants Screen (`ApplicantsScreen`).
5. Candidate Ranking Calculator computes scores (0-100 pts) based on recruiter rating (80%), status (10%), and CGPA (10%), sorting candidates descending.
6. Recruiter opens candidate resume directly in Google Drive, assigns a 5-star rating with text feedback, and advances status to Shortlisted or Selected.

#### Workflow E: Admin Oversight & System Broadcasting
1. Administrator logs in and views overall metrics on Admin Dashboard (`/admin-dashboard`).
2. Admin reviews pending companies in the Approvals tab.
3. Admin inspects recruitment trends via `AnalyticsReportsWidget` (4 charts).
4. Admin navigates to System Broadcast Screen (`/system-broadcast`), selects target audience (`all`, `student`, `company`), enters message, and dispatches notice to `SystemBroadcasts` sheet.

---

### SECTION 23: UI/UX DESIGN SYSTEM & RESPONSIVE BEHAVIOR

- **Color Palette:** Curated HSL-derived palette featuring Indigo primary (`#4F46E5`), Slate background, Emerald Green for success/selection (`#059669`), Amber for reviews/quotas (`#D97706`), and Red for errors/rejections (`#DC2626`).
- **Typography:** Clear hierarchy spanning display headlines, section titles, body text, and caption labels.
- **Material 3 Theme:** Complete Light and Dark ThemeData implementations with dynamic contrast.
- **Micro-Animations:** Smooth fade and slide transitions (`FadeSlideTransition`) on card renders and dialog popups.
- **Responsive Architecture:** Built with `LayoutBuilder`, `SingleChildScrollView`, `Flexible`, and `Wrap` widgets to eliminate overflow errors across viewports from 320px to 768px.

---

### SECTION 24: TESTING & QUALITY ASSURANCE VERIFICATION

The codebase was validated using automated tests executed on Flutter stable:
- **Timestamp Formatting Suite (`test/date_formatting_test.dart`):** 5 tests passed verifying JavaScript and ISO timestamp formatting.
- **Admin Dashboard Scrolling Suite (`test/admin_dashboard_scrolling_test.dart`):** 11 tests passed verifying sliver collapse, tab switching, and multi-width rendering.
- **Responsive Overflow Suite (`test/responsive_ui_overflow_test.dart`):** 28 tests passed verifying candidate, application, and broadcast cards across 7 screen widths (320px, 360px, 375px, 390px, 412px, 600px, 768px).
- **System & Widget Suite (`test/widget_test.dart`):** 80 tests passed verifying authentication, skill gap algorithms, candidate ranking formulas, quota enforcement, and ATS pipelines.
- **Total:** **124 automated tests executed, 124 passed (0 failures).**

*(Detailed test execution evidence is available in [`project_documentation/Testing_Report.md`](file:///c:/Users/jaini/Documents/Flutter%20Project/project_documentation/Testing_Report.md).)*

---

### SECTION 25: ACTUAL RESULTS & EMPIRICAL EVIDENCE

1. **Automated Quota Enforcement:** When a job with `maxHiring = 3` receives 3 applications, the 4th application is blocked, and the job automatically switches to `Closed`.
2. **Chunked Upload Success:** PDF resumes up to 5 MB upload reliably in 3 KB chunks to Google Drive without URL truncation.
3. **Responsive Stability:** All screens render with zero RenderFlex overflow across compact phone screens (320px) up to tablet displays (768px).
4. **Deterministic Accuracy:** Skill gap comparisons accurately normalize synonyms (`js` -> `javascript`) while preserving technological boundaries (`Flutter` != `React`).

---

### SECTION 26: KNOWN ISSUES & OPERATIONAL LIMITATIONS

1. **Apps Script Execution Quota:** Google Apps Script imposes a maximum execution runtime of 6 minutes per request.
2. **Network Dependency:** Real-time data synchronization requires active internet connectivity (no offline SQLite caching currently implemented).
3. **Rule-Based Algorithms:** Candidate ranking and skill matching are deterministic and rule-based; no machine learning or LLM models are currently deployed.

---

### SECTION 27: FUTURE ENHANCEMENTS & ROADMAP

1. **AI Resume Parsing:** Integrate Gemini API / LLMs for automated resume keyword extraction and profile population.
2. **Automated Communication:** Connect SendGrid / Twilio for automated email and SMS interview alerts.
3. **Interview Calendar Integration:** Implement automated Google Calendar slot booking for shortlisted candidates.
4. **Offline Database Sync:** Introduce local SQLite storage with background sync for intermittent connectivity.

---

### SECTION 28: CONCLUSION

The **Smart Campus Placement & Career Preparation System** demonstrates a modern, scalable approach to collegiate placement management. By replacing manual paperwork and unmonitored spreadsheets with a cross-platform Flutter application backed by Google Apps Script, Google Sheets, and Google Drive, the platform eliminates recruitment friction, prevents quota over-subscription, provides transparent candidate scoring, and empowers students with actionable skill gap diagnostics.

Supported by an automated test suite of **124 passing tests**, the system provides a reliable, professional foundation suitable for college presentation and practical institutional deployment.

---

### SECTION 29: REFERENCES & TECHNICAL RESOURCES

1. Flutter Framework Documentation: [https://docs.flutter.dev](https://docs.flutter.dev)
2. Dart Language Tour & Specification: [https://dart.dev/guides](https://dart.dev/guides)
3. Google Apps Script Web App Reference: [https://developers.google.com/apps-script/guides/web](https://developers.google.com/apps-script/guides/web)
4. Google Sheets API v4 Reference: [https://developers.google.com/sheets/api](https://developers.google.com/sheets/api)
5. `fl_chart` Flutter Package Documentation: [https://pub.dev/packages/fl_chart](https://pub.dev/packages/fl_chart)
6. Material Design 3 Guidelines: [https://m3.material.io](https://m3.material.io)

---

### SECTION 30: APPENDIX

- **Source File Map:** [`project_documentation/Project_File_Map.md`](file:///c:/Users/jaini/Documents/Flutter%20Project/project_documentation/Project_File_Map.md)
- **Screen Inventory:** [`project_documentation/Complete_Screen_Inventory.md`](file:///c:/Users/jaini/Documents/Flutter%20Project/project_documentation/Complete_Screen_Inventory.md)
- **Screenshot Checklist:** [`project_documentation/Screenshot_Capture_Checklist.md`](file:///c:/Users/jaini/Documents/Flutter%20Project/project_documentation/Screenshot_Capture_Checklist.md)
- **API & Database Guide:** [`project_documentation/API_and_Database_Documentation.md`](file:///c:/Users/jaini/Documents/Flutter%20Project/project_documentation/API_and_Database_Documentation.md)
- **Testing Verification Report:** [`project_documentation/Testing_Report.md`](file:///c:/Users/jaini/Documents/Flutter%20Project/project_documentation/Testing_Report.md)
- **Presentation Slide Plan:** [`project_documentation/PPT_Slide_Plan.md`](file:///c:/Users/jaini/Documents/Flutter%20Project/project_documentation/PPT_Slide_Plan.md)
