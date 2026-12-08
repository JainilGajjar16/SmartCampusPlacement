# Account-Wise Test Records & Sample Resumes

All records below match the exact validations and Google Sheets schema in this project (`register_screen.dart`, `login_screen.dart`, `student_profile_screen.dart`, `company_dashboard_screen.dart`, and `resume_screen.dart`).

---

## 1. Admin Account (Add directly in Google Sheet → `Users` tab)
> Note: The Register screen only supports `Student` and `HR`, so add the Admin row directly in the `Users` sheet.

| Column | Value |
|---|---|
| `userId` | `ADM001` |
| `name` | `Dr. Rajesh Mehta` |
| `email` | `tpo.admin@campus.edu` |
| `mobile` | `9800011122` |
| `password` | `Admin@123` |
| `role` | `Admin` |
| `status` | `Active` |

---

## 2. Company / HR Accounts (Register via App → Role: `HR`)
> Tip: `PostJobScreen` uses **Full Name** as the **Company Name**, so enter the Company Name in the Full Name field during registration.

| Role | User ID | Full Name (Company Name) | Email | Mobile | Password |
|---|---|---|---|---|---|
| `HR` | `COM001` | `TechNova Solutions` | `hr@technova.com` | `9811122233` | `Company@123` |
| `HR` | `COM002` | `FinEdge Analytics` | `careers@finedge.com` | `9822233344` | `Company@123` |
| `HR` | `COM003` | `CloudCraft Systems` | `talent@cloudcraft.in` | `9833344455` | `Company@123` |

### Sample Jobs to Post (from each Company Dashboard → `Post New Job`)

#### For `COM001` (`TechNova Solutions`)
1. **Job 1**
   - **Job Title:** `Flutter Mobile App Developer`
   - **Location:** `Ahmedabad / Hybrid`
   - **Required Skills:** `Flutter, Dart, Firebase, REST APIs, Git`
   - **Salary:** `6.5 LPA`
   - **Max No. of Hiring:** `3`
   - **Job Description:** `Build cross-platform Android and iOS mobile apps using Flutter & Dart, integrate REST APIs and Firebase services, and collaborate with UI/UX designers.`
2. **Job 2**
   - **Job Title:** `Frontend React Developer`
   - **Location:** `Pune / Remote`
   - **Required Skills:** `React, JavaScript, HTML, CSS, Git`
   - **Salary:** `5.5 LPA`
   - **Max No. of Hiring:** `2`
   - **Job Description:** `Develop responsive web dashboards in React, consume RESTful backend APIs, and maintain reusable component libraries.`

#### For `COM002` (`FinEdge Analytics`)
1. **Job 1**
   - **Job Title:** `Junior Data Analyst`
   - **Location:** `Gandhinagar`
   - **Required Skills:** `Python, SQL, Pandas, Power BI, Excel`
   - **Salary:** `6.0 LPA`
   - **Max No. of Hiring:** `2`
   - **Job Description:** `Analyze financial and placement datasets using Python and SQL, and build automated Power BI executive dashboards.`
2. **Job 2**
   - **Job Title:** `Data Science Intern`
   - **Location:** `Remote`
   - **Required Skills:** `Python, Machine Learning, Pandas, SQL`
   - **Salary:** `₹20,000 / month`
   - **Max No. of Hiring:** `1`
   - **Job Description:** `Assist the analytics team in building predictive models and cleaning structured tabular datasets.` *(Set Max Hiring = 1 to test auto-close!)*

#### For `COM003` (`CloudCraft Systems`)
1. **Job 1**
   - **Job Title:** `Java Backend Engineer`
   - **Location:** `Bengaluru`
   - **Required Skills:** `Java, SQL, REST APIs, Docker, Git`
   - **Salary:** `7.5 LPA`
   - **Max No. of Hiring:** `3`
   - **Job Description:** `Design and maintain scalable backend microservices in Java, optimize SQL queries, and containerize services using Docker.`

---

## 3. Student Accounts (Register via App → Role: `Student`)

| Role | User ID | Full Name | Email | Mobile | Password | Matching Resume PDF |
|---|---|---|---|---|---|---|
| `Student` | `STU001` | `Aarav Patel` | `aarav.patel@campus.edu` | `9876543210` | `Student@123` | `STU001_Aarav_Patel_Resume.pdf` |
| `Student` | `STU002` | `Priya Shah` | `priya.shah@campus.edu` | `9825011223` | `Student@123` | `STU002_Priya_Shah_Resume.pdf` |
| `Student` | `STU003` | `Rohan Mehta` | `rohan.mehta@campus.edu` | `9898123456` | `Student@123` | `STU003_Rohan_Mehta_Resume.pdf` |
| `Student` | `STU004` | `Diya Joshi` | `diya.joshi@campus.edu` | `9724098765` | `Student@123` | `STU004_Diya_Joshi_Resume.pdf` |

---

## 4. Student Profile Details (Fill in `My Profile` after Student Login)

### `STU001` — Aarav Patel *(Strong Match for Flutter Developer)*
- **GitHub:** `https://github.com/aaravpatel-dev`
- **LinkedIn:** `https://linkedin.com/in/aaravpatel-dev`
- **Education Entry 1:** Degree: `B.Tech Computer Engineering` | Uni / Board: `LJ University` | CGPA / Percentage: `8.9` | Year: `2026`
- **Education Entry 2:** Degree: `Higher Secondary (12th Science)` | Uni / Board: `Gujarat Board (GSEB)` | CGPA / Percentage: `88.4%` | Year: `2022`
- **Skills:** `Flutter, Dart, Firebase, REST APIs, Git, SQL, Provider, Material Design`
- **Projects:** `Smart Campus Placement App (Flutter, Dart, REST APIs) - Role-based placement portal with chunked PDF upload and skill-gap analyzer; Expense Tracker Pro (Flutter, SQLite, Provider) - Offline-first finance tracker.`
- **Certification 1:** Course / Certificate: `Google Associate Android & Flutter Track` | Ranking / Percentage: `Top 5%` | Year: `2025`
- **Certification 2:** Course / Certificate: `Firebase App Development Bootcamp` | Ranking / Percentage: `94%` | Year: `2025`

### `STU002` — Priya Shah *(Strong Match for Data Analyst / Data Science Intern)*
- **GitHub:** `https://github.com/priyashah-data`
- **LinkedIn:** `https://linkedin.com/in/priyashah-data`
- **Education Entry 1:** Degree: `Bachelor of Computer Applications (BCA)` | Uni / Board: `Gujarat University` | CGPA / Percentage: `8.4` | Year: `2026`
- **Education Entry 2:** Degree: `Higher Secondary (12th Commerce)` | Uni / Board: `GSEB` | CGPA / Percentage: `85.0%` | Year: `2023`
- **Skills:** `Python, SQL, Pandas, Power BI, Machine Learning, Excel, Git`
- **Projects:** `Placement Trend & Salary Predictor (Python, Pandas, Scikit-Learn) - Forecasted salary bands with 86% accuracy; Sales Insights Dashboard (SQL, Power BI) - Regional KPI dashboard.`
- **Certification 1:** Course / Certificate: `Google Data Analytics Professional Certificate` | Ranking / Percentage: `92%` | Year: `2025`
- **Certification 2:** Course / Certificate: `SQL for Data Science (Coursera)` | Ranking / Percentage: `90%` | Year: `2024`

### `STU003` — Rohan Mehta *(Strong Match for Java Backend & Frontend React)*
- **GitHub:** `https://github.com/rohanmehta-code`
- **LinkedIn:** `https://linkedin.com/in/rohanmehta-code`
- **Education Entry 1:** Degree: `B.E. Computer Science & Engineering` | Uni / Board: `GTU` | CGPA / Percentage: `7.8` | Year: `2026`
- **Education Entry 2:** Degree: `Diploma in Computer Engineering` | Uni / Board: `GTU` | CGPA / Percentage: `8.5` | Year: `2023`
- **Skills:** `Java, React, Node.js, JavaScript, SQL, Docker, REST APIs, Git`
- **Projects:** `Campus Event & Club Portal (React, Node.js, MySQL) - Student registration & QR attendance; Inventory & Billing Microservice (Java, Spring Boot, Docker) - JWT-secured REST APIs.`
- **Certification 1:** Course / Certificate: `Oracle Certified Foundations Associate - Java` | Ranking / Percentage: `87%` | Year: `2025`
- **Certification 2:** Course / Certificate: `Meta Front-End Developer Specialization` | Ranking / Percentage: `89%` | Year: `2024`

### `STU004` — Diya Joshi *(Starter Profile — tests Skill Gap & Needs Improvement Readiness)*
- **GitHub:** `https://github.com/diyajoshi-tech`
- **LinkedIn:** `https://linkedin.com/in/diyajoshi-tech`
- **Education Entry 1:** Degree: `B.Sc. Information Technology` | Uni / Board: `Saurashtra University` | CGPA / Percentage: `7.2` | Year: `2026`
- **Skills:** `C++, HTML, CSS, SQL`
- **Projects:** `College Library Catalog Website (HTML, CSS, SQL) - Responsive book search and issue-status prototype.`
- **Certification 1:** Course / Certificate: `Introduction to Programming in C++` | Ranking / Percentage: `82%` | Year: `2024`
