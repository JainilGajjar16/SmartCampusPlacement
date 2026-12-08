# API & Database Architecture Documentation
**Project:** Smart Campus Placement & Career Preparation System  
**Backend:** Google Apps Script Web App (REST API) • Google Sheets (Relational Database)  
**File Storage:** Google Drive (Target Folder ID: `14QNAfdFhtlC3OCQkgal_Jg50voIqxjGT`)  
**Generated Date:** October 2026  
**Status:** 100% Verified against `google_apps_script_additions.js`, `android code.txt`, and `google_sheets_service.dart`.

---

## 1. Backend Architecture Overview

The Smart Campus Placement system operates a serverless micro-backend architecture leveraging:
1. **Google Sheets** as a lightweight, cloud-hosted relational database.
2. **Google Apps Script Web App** exposing a centralized HTTP REST endpoint (`doGet` & `doPost`) executing business logic and database CRUD operations.
3. **Google Drive API** for secure, persistent storage of student resume PDF documents.
4. **Flutter Mobile/Desktop Client** communicating over TLS 1.3 HTTPS via the `http` package with exponential backoff and timeout safeguards.

```text
+-----------------------------------------------------------------------------------+
|                            FLUTTER CLIENT APPLICATION                             |
|      (Student Role)           (Recruiter Role)             (Admin Role)           |
+-----------------------------------------------------------------------------------+
                                         |
                                         | HTTPS GET / POST (TLS 1.3)
                                         v
+-----------------------------------------------------------------------------------+
|                          GOOGLE APPS SCRIPT WEB APP API                           |
|       Endpoint: https://script.google.com/macros/s/[DEPLOYMENT_ID]/exec           |
|                                                                                   |
|  - Request Router (doGet / doPost by 'action' parameter)                          |
|  - Authentication & Session Verification                                          |
|  - Base64 Chunked Resume Assembler                                                |
|  - Candidate Quota & Max Hiring Logic                                             |
|  - Aggregation & Analytical Metrics Engine                                        |
+-----------------------------------------------------------------------------------+
         |                                                           |
         | Google Sheets API (SpreadsheetApp)                        | Google Drive API (DriveApp)
         v                                                           v
+-------------------------------------+             +-------------------------------+
|      GOOGLE SHEETS DATABASE         |             |      GOOGLE DRIVE STORAGE     |
|   Spreadsheet ID: 1kFW...Ll-c       |             |   Folder ID: 14QNA...xGT      |
|                                     |             |                               |
|   - Users (Auth & Profiles)         |             |   - Student Resume PDFs       |
|   - StudentProfiles (Academics)     |             |     (Named by Student ID      |
|   - Resumes (Drive Links & Meta)    |             |      e.g. STU001_Resume.pdf)  |
|   - Jobs (Postings & Quotas)        |             +-------------------------------+
|   - Applications (ATS Pipeline)     |
|   - RecruiterFeedback (Evaluations) |
|   - SystemBroadcasts (Announcements)|
+-------------------------------------+
```

---

## 2. Google Sheets Database Schema

The database is housed within Google Spreadsheet ID `1kFWw1KCBl_ZwCh8A5LfGzDkPjGHg3wlYylcgBhmLl-c`. It contains seven structured sheets acting as relational database tables.

### Table 1: `Users` Sheet (Authentication & Accounts)
Stores user credentials, contact details, account status, and role classification.

| Column Index | Field Name | Data Type | Description & Constraints |
|:---:|---|---|---|
| A | `userId` | String | **Primary Key.** Unique user identification (e.g. `STU001`, `COM001`, `ADM001`). |
| B | `name` | String | Full legal name of student or company recruiter. |
| C | `email` | String | Verified email address. |
| D | `mobile` | String | 10-digit mobile phone number. |
| E | `password` | String | Account authentication password. |
| F | `role` | String | System role: `Student`, `HR` / `Company`, or `Admin`. |
| G | `status` | String | Account access state: `Active`, `Pending`, or `Inactive`. |
| H | `createdAt` | String / DateTime | ISO-8601 or JavaScript timestamp of account creation. |

---

### Table 2: `StudentProfiles` Sheet (Academic & Professional Profile)
Stores comprehensive academic and portfolio information for registered students.

| Column Index | Field Name | Data Type | Description & Serialization Format |
|:---:|---|---|---|
| A | `userId` | String | **Primary / Foreign Key.** References `Users.userId`. |
| B | `name` | String | Student full name. |
| C | `email` | String | Student institutional or personal email. |
| D | `mobile` | String | Contact mobile number. |
| E | `github` | String | Public GitHub profile URL. |
| F | `linkedin` | String | Public LinkedIn profile URL. |
| G | `education` | String | Structured multi-row education entries. Serialized with newline delimiters `\n` and positional pipes `\|` (`Degree \| Uni/Board \| CGPA \| Year`). |
| H | `skills` | String | Comma-separated list of technical skills (e.g. `Flutter, Dart, Java, SQL, Python`). |
| I | `projects` | String | Text descriptions of key software development projects. |
| J | `certifications` | String | Structured multi-row certification entries. Serialized with newline delimiters `\n` and pipes `\|` (`Course \| Ranking/Percentage \| Year`). |

---

### Table 3: `Resumes` Sheet (Uploaded Resume Tracking)
Maintains references to student PDF files stored in Google Drive.

| Column Index | Field Name | Data Type | Description |
|:---:|---|---|---|
| A | `userId` | String | **Foreign Key.** References `Users.userId`. |
| B | `fileName` | String | Original uploaded filename (e.g. `Jainil_Gajjar_Resume.pdf`). |
| C | `fileUrl` | String | Publicly accessible Google Drive viewing URL. |
| D | `fileId` | String | Google Drive file ID inside folder `14QNAfdFhtlC3OCQkgal_Jg50voIqxjGT`. |
| E | `uploadedAt` | String | Timestamp of resume completion. |

---

### Table 4: `Jobs` Sheet (Campus Placement Postings & Quotas)
Stores recruitment drives created by verified company recruiters and administrators.

| Column Index | Field Name | Data Type | Description & Constraints |
|:---:|---|---|---|
| A | `jobId` | String | **Primary Key.** Unique job identifier (e.g. `JOB-2026-001`). |
| B | `title` | String | Position title (e.g. `Mobile App Developer`). |
| C | `company` | String | Hiring company name. |
| D | `location` | String | Work location (e.g. `Ahmedabad / Remote`). |
| E | `jobType` | String | Employment type: `Full-Time`, `Internship`, `Contract`. |
| F | `skills` | String | Comma-separated technical prerequisites. |
| G | `salary` | String | Compensation package or monthly stipend (e.g. `6.5 LPA`, `₹25,000 / mo`). |
| H | `description` | String | Detailed role description and qualifications. |
| I | `status` | String | State: `Active`, `Closed`, or `Inactive`. |
| J | `postedDate` | String | Date of posting creation. |
| K | `maxHiring` | Integer / Null | **Maximum Hiring Limit.** Once application/placed count reaches this quota, job automatically closes. |
| L | `applicationCount` | Integer | Dynamic counter of submitted applications. |

---

### Table 5: `Applications` Sheet (ATS Pipeline & Tracking)
Records candidate submissions and tracks multi-stage application progression.

| Column Index | Field Name | Data Type | Description & Pipeline Stages |
|:---:|---|---|---|
| A | `applicationId` | String | **Primary Key.** Unique application ID (e.g. `APP-172821...`). |
| B | `jobId` | String | **Foreign Key.** References `Jobs.jobId`. |
| C | `userId` | String | **Foreign Key.** References `Users.userId`. |
| D | `appliedDate` | String | Timestamp of application submission. |
| E | `status` | String | ATS pipeline status: `Applied`, `Under Review`, `Shortlisted`, `Selected`, `Rejected`. |
| F | `title` | String | Denormalized job title for high-speed retrieval. |
| G | `company` | String | Denormalized hiring company name. |
| H | `location` | String | Denormalized location. |
| I | `jobType` | String | Denormalized employment type. |
| J | `salary` | String | Denormalized compensation. |

---

### Table 6: `RecruiterFeedback` Sheet (Candidate Evaluations)
Captures recruiter ratings and qualitative interview notes.

| Column Index | Field Name | Data Type | Description |
|:---:|---|---|---|
| A | `feedbackId` | String | **Primary Key.** Unique feedback identifier. |
| B | `applicationId` | String | **Foreign Key.** References `Applications.applicationId`. |
| C | `jobId` | String | References `Jobs.jobId`. |
| D | `studentId` | String | References `Users.userId`. |
| E | `companyId` | String | References company recruiter User ID. |
| F | `rating` | Double | Numeric star rating (1.0 to 5.0). |
| G | `feedback` | String | Qualitative interviewer commentary. |
| H | `createdAt` | String | Evaluation timestamp. |

---

### Table 7: `SystemBroadcasts` Sheet (Campus Announcements)
Maintains audit log of institutional announcements dispatched by administrators.

| Column Index | Field Name | Data Type | Description |
|:---:|---|---|---|
| A | `broadcastId` | String | **Primary Key.** Unique announcement identifier. |
| B | `title` | String | Announcement headline. |
| C | `message` | String | Full message content. |
| D | `audience` | String | Target recipient filter: `all`, `student`, `company`. |
| E | `createdBy` | String | Admin User ID who dispatched the announcement. |
| F | `date` | String | Dispatch timestamp. |
| G | `status` | String | Announcement status (`Active`, `Archived`). |

---

## 3. Verified API Endpoint Catalog

All requests target the Google Apps Script Web App Base URL:  
`https://script.google.com/macros/s/AKfycbw_8wTp2w8_TPM_fCDKfrgyDwQHKa-K8_aW8x7lM1EvX83EIrkmssb871ScxOi1dJGs/exec`

The action dispatcher reads the `action` query parameter.

### Core API Actions

#### 1. Test Connectivity
- **Action:** (Default `GET /exec`)
- **Query Params:** None
- **Response Structure:**
  ```json
  {
    "success": true,
    "message": "Smart Campus Placement API is active",
    "timestamp": "2026-10-18T10:14:00Z"
  }
  ```

#### 2. User Authentication (`login`)
- **Action:** `login`
- **Method:** `GET`
- **Query Params:** `action=login`, `userId=[ID]`, `password=[PASS]`
- **Response (Success):**
  ```json
  {
    "success": true,
    "message": "Login successful",
    "userId": "STU001",
    "role": "Student",
    "name": "Jainil Gajjar",
    "email": "jainil@campus.edu",
    "status": "Active"
  }
  ```
- **Response (Failure):**
  ```json
  {
    "success": false,
    "message": "Invalid User ID or Password."
  }
  ```

#### 3. User Registration (`register`)
- **Action:** `register`
- **Method:** `GET`
- **Query Params:** `action=register`, `userId`, `name`, `email`, `mobile`, `password`, `role`, `github`, `linkedin`
- **Response:**
  ```json
  {
    "success": true,
    "message": "Registration successful. You can now log in."
  }
  ```

#### 4. Verify Account for Password Reset (`verify_reset_user`)
- **Action:** `verify_reset_user`
- **Method:** `GET`
- **Query Params:** `action=verify_reset_user`, `userId`, `email`
- **Response:**
  ```json
  {
    "success": true,
    "message": "Account verified successfully."
  }
  ```

#### 5. Reset Password (`reset_password`)
- **Action:** `reset_password`
- **Method:** `GET`
- **Query Params:** `action=reset_password`, `userId`, `email`, `newPassword`
- **Response:**
  ```json
  {
    "success": true,
    "message": "Password reset successfully. Please login with your new password."
  }
  ```

#### 6. Get Student Profile (`get_student_profile`)
- **Action:** `get_student_profile`
- **Method:** `GET`
- **Query Params:** `action=get_student_profile`, `userId`
- **Response:**
  ```json
  {
    "success": true,
    "profile": {
      "userId": "STU001",
      "name": "Jainil Gajjar",
      "email": "jainil@campus.edu",
      "mobile": "9876543210",
      "github": "https://github.com/JainilGajjar16",
      "linkedin": "https://linkedin.com/in/jainilgajjar",
      "education": "BCA | LJ University | 8.8 CGPA | 2026\nHSC | GSEB | 82% | 2023",
      "skills": "Flutter, Dart, Firebase, Python, SQL, REST APIs",
      "projects": "Smart Campus Placement System, Attendance Tracking System",
      "certifications": "Google Cloud Associate | 92% | 2025"
    }
  }
  ```

#### 7. Save Student Profile (`save_student_profile`)
- **Action:** `save_student_profile`
- **Method:** `GET`
- **Query Params:** `action=save_student_profile`, `userId`, `name`, `email`, `mobile`, `github`, `linkedin`, `education`, `skills`, `projects`, `certifications`
- **Response:**
  ```json
  {
    "success": true,
    "message": "Profile saved successfully."
  }
  ```

#### 8. Chunked Resume Upload (`upload_resume_chunk`)
- **Action:** `upload_resume_chunk`
- **Method:** `GET`
- **Query Params:** `action=upload_resume_chunk`, `userId`, `fileName`, `chunkIndex`, `totalChunks`, `chunkData=[Base64]`
- **Response:**
  ```json
  {
    "success": true,
    "chunkIndex": 0,
    "totalChunks": 25,
    "message": "Chunk 0 received successfully."
  }
  ```

#### 9. Finalize Resume Upload (`finish_resume_upload`)
- **Action:** `finish_resume_upload`
- **Method:** `GET`
- **Query Params:** `action=finish_resume_upload`, `userId`, `fileName`, `totalChunks`
- **Response:**
  ```json
  {
    "success": true,
    "fileUrl": "https://drive.google.com/file/d/1abc...xyz/view",
    "fileId": "1abc...xyz",
    "message": "Resume uploaded successfully to Google Drive."
  }
  ```

#### 10. Get Campus Jobs (`get_jobs`)
- **Action:** `get_jobs`
- **Method:** `GET`
- **Query Params:** `action=get_jobs`, `includeInactive=[true/false]`
- **Response:**
  ```json
  {
    "success": true,
    "jobs": [
      {
        "jobId": "JOB-101",
        "title": "Flutter Mobile Engineer",
        "company": "TechCorp Innovations",
        "location": "Ahmedabad / Hybrid",
        "jobType": "Full-Time",
        "skills": "Flutter, Dart, REST APIs, Git",
        "salary": "6.0 - 8.0 LPA",
        "description": "Develop high-performance cross-platform Flutter applications...",
        "status": "Active",
        "postedDate": "2026-10-01",
        "maxHiring": 5,
        "applicationCount": 3
      }
    ]
  }
  ```

#### 11. Apply for Job (`apply_job`)
- **Action:** `apply_job`
- **Method:** `GET`
- **Query Params:** `action=apply_job`, `jobId`, `userId`, `title`, `company`, `location`, `jobType`, `salary`
- **Enforcement:** Checks if user has already applied (rejects duplicate) and verifies if `applicationCount < maxHiring`.
- **Response:**
  ```json
  {
    "success": true,
    "applicationId": "APP-1728219482",
    "message": "Application submitted successfully."
  }
  ```

#### 12. Get Student Applications (`get_my_applications`)
- **Action:** `get_my_applications`
- **Method:** `GET`
- **Query Params:** `action=get_my_applications`, `userId`
- **Response:**
  ```json
  {
    "success": true,
    "applications": [
      {
        "applicationId": "APP-1728219482",
        "jobId": "JOB-101",
        "userId": "STU001",
        "title": "Flutter Mobile Engineer",
        "company": "TechCorp Innovations",
        "appliedDate": "2026-10-06T14:49:26",
        "status": "Under Review"
      }
    ]
  }
  ```

#### 13. Update Application Status (`update_application_status`)
- **Action:** `update_application_status`
- **Method:** `GET`
- **Query Params:** `action=update_application_status`, `applicationId`, `status=[Under Review|Shortlisted|Selected|Rejected]`
- **Response:**
  ```json
  {
    "success": true,
    "message": "Application status updated to Shortlisted."
  }
  ```

#### 14. Submit Recruiter Feedback (`submit_recruiter_feedback`)
- **Action:** `submit_recruiter_feedback`
- **Method:** `GET`
- **Query Params:** `action=submit_recruiter_feedback`, `feedbackId`, `applicationId`, `jobId`, `studentId`, `companyId`, `rating`, `feedback`
- **Response:**
  ```json
  {
    "success": true,
    "message": "Recruiter feedback and rating submitted successfully."
  }
  ```

#### 15. Admin Placement Statistics (`get_admin_statistics`)
- **Action:** `get_admin_statistics`
- **Method:** `GET`
- **Response:**
  ```json
  {
    "success": true,
    "totalStudents": 142,
    "totalCompanies": 18,
    "activeJobs": 24,
    "totalApplications": 389,
    "placedStudents": 98,
    "placementRate": 69.0
  }
  ```

#### 16. Admin Analytics Charts Endpoints
- `action=get_most_demanded_skills` -> Returns `{ skills: [{ name: "Flutter", count: 18 }, ...] }`
- `action=get_readiness_distribution` -> Returns `{ ready: 45, approaching: 30, needsImprovement: 25 }`
- `action=get_top_recommended_jobs` -> Returns top 5 jobs receiving high applicant recommendation matches.
- `action=get_placement_trends` -> Returns monthly placement numbers for Line Chart plotting.

#### 17. Send Campus System Broadcast (`send_broadcast`)
- **Action:** `send_broadcast`
- **Method:** `GET`
- **Query Params:** `action=send_broadcast`, `title`, `message`, `audience=[all|student|company]`, `createdBy`
- **Response:**
  ```json
  {
    "success": true,
    "broadcastId": "BC-1728220011",
    "message": "Campus broadcast dispatched successfully."
  }
  ```

---

## 4. Quota Enforcement & Application Restriction Logic

The system strictly enforces maximum hiring limits and quota controls to prevent candidate over-subscription:
1. When posting a job, recruiters can specify `maxHiring` (e.g. `maxHiring = 3`).
2. When students apply, `handleApplyJob()` checks:
   - Does an application already exist with this `userId` and `jobId`? If yes, returns error: *"You have already applied for this job."*
   - What is the current `applicationCount`? If `applicationCount >= maxHiring`, the job is marked `status = 'Closed'` and application is blocked with error: *"Maximum hiring limit reached for this job."*
3. On the client side, `Job.isClosed` evaluates `true` whenever `applicationCount >= maxHiring`, rendering an "Applications Closed" warning badge and disabling the Apply button before network submission.
