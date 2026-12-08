# HR Analytics Dashboard — Project Documentation

## 1. Dataset Overview
- **Project Location:** `D:\Data Project\HR Analytics Dashboard`
- **Power BI Project File:** `HR Dashboard .pbip` (PBIR Report + TMDL Semantic Model)
- **Source Workbook:** `HR_Analytics_Dataset.xlsx` (preserved unmodified)
- **Reporting Period:** January 1, 2026 – June 30, 2026 (129 scheduled weekdays, Mon–Fri)

| Table Name | Type | Row Count | Columns | Description |
| :--- | :--- | ---: | ---: | :--- |
| `Employees` | Dimension | 250 | 11 (9 source + 2 engineered) | Master employee directory with department, job role, city location, gender, joining date, employment type, manager ID, and tenure bands. |
| `Attendance` | Fact | 32,250 | 16 (9 source + 7 engineered) | Daily employee attendance logs (`Present`, `Absent`, `Leave`, `Holiday`), login/logout timestamps, work hours, shift, and work mode. |
| `Leave_Records` | Fact | 450 | 7 | Leave applications across `Unpaid Leave`, `Sick Leave`, `Earned Leave`, and `Casual Leave` with approval status and duration. |
| `Calendar` | Dimension (Date) | 181 | 10 | Power Query–generated continuous Date table (`2026-01-01` to `2026-06-30`) marked as Date Table with chronological sort keys. |
| `_Measures` | Measures Table | — | 60 measures | Dedicated KPI, time-intelligence, punctuality, data-quality, and dynamic insight DAX measures organized in 7 display folders. |
| `Data_Dictionary` | Metadata (Hidden) | 6 | 2 | Source field definitions from the workbook (`isHidden`). |

---

## 2. Data Cleaning & Power Query Transformations
All transformations are implemented in the Power Query M partitions inside `HR Dashboard .SemanticModel/definition/tables/*.tmdl` without altering `HR_Analytics_Dataset.xlsx`:

1. **Date Type Correction (`Int64` → `date`):**
   - `Employees[Date_of_Joining]`, `Attendance[Attendance_Date]`, `Leave_Records[Start_Date]`, and `Leave_Records[End_Date]` were previously imported as Excel serial integers (`Int64.Type`). Converted all four columns to `type date` (`dd-mmm-yyyy`) with `UnderlyingDateTimeDataType = Date`.
2. **Text Standardization & Whitespace Cleanup:**
   - Applied `Text.Trim` and `Text.Clean` across all text columns (`Department`, `Job_Role`, `Location`, `Gender`, `Employment_Type`, `Status`, `Shift`, `Work_Mode`, `Leave_Type`, `Approval_Status`), and normalized ID keys (`Employee_ID`, `Manager_ID`, `Attendance_ID`, `Leave_ID`) via `Text.Upper`.
3. **Deduplication & Integrity Filtering:**
   - Enforced `Table.Distinct` on primary keys (`Employee_ID`, `Attendance_ID`, `Leave_ID`).
   - Filtered out null/empty `Employee_ID` rows in `Employees`.
   - Validated `Leave_Records` (`End_Date >= Start_Date` and `Leave_Days > 0`).
4. **Metadata Cleanup:**
   - Promoted headers in `Data_Dictionary` (`Field`, `Description`) and hid the table from the report view.
5. **Engineered Analytical Columns:**
   - `Employees[Tenure_Years]` & `Employees[Tenure_Band]` (`< 1 Year`, `1-2 Years`, `3-4 Years`, `5+ Years` relative to `2026-06-30`).
   - `Attendance[Is_Working_Day]` (`1` where `Status <> "Holiday"`), `Attendance[Has_Missing_Timestamp]` (`1` where `Status = "Present"` and either `Login_Time` or `Logout_Time` is null), `Attendance[Is_On_Time]` (`1` where `Status = "Present"` and `Login_Time <= 09:45 AM`), `Attendance[Login_Hour_Decimal]`, `Attendance[Logout_Hour_Decimal]`, `Attendance[Punctuality_Status]`, and `Attendance[Missing_Record_Type]`.
6. **Geographic & Chronological Metadata:**
   - Set `dataCategory: City` on `Employees[Location]`.
   - Configured `sortByColumn` for `Calendar[Month]` (`Month_Number`), `Calendar[Month_Year]` (`Month_Sort`), and `Calendar[Weekday]` (`Weekday_Number`).

---

## 3. Data Model Architecture (Star Schema)

- **Model Design:** Star Schema with two fact tables (`Attendance`, `Leave_Records`) and two shared conformed dimensions (`Employees`, `Calendar`).
- **Relationships (all Many-to-One, single-direction filter propagation):**
  - `Attendance[Employee_ID]` → `Employees[Employee_ID]`
  - `Attendance[Attendance_Date]` → `Calendar[Date]`
  - `Leave_Records[Employee_ID]` → `Employees[Employee_ID]`
  - `Leave_Records[Start_Date]` → `Calendar[Date]`
- **Model Hygiene:**
  - Technical keys (`Attendance_ID`, `Leave_ID`, foreign-key `Employee_ID` on facts, and binary flags `Is_Working_Day`, `Has_Missing_Timestamp`, `Is_On_Time`, sort keys `Month_Number`, `Month_Sort`, `Weekday_Number`) are hidden (`isHidden`).
  - Auto date/time (`__PBI_TimeIntelligenceEnabled`) set to `0` to eliminate redundant hidden local date tables.

---

## 4. DAX Measures Summary (`_Measures`)

| Display Folder | Key Measures |
| :--- | :--- |
| `01. Workforce KPIs` | `Total Employees` (`DISTINCTCOUNT(Employees[Employee_ID])`), `Active Employees Logged`, `Full-Time Employees`, `Full-Time Share`, `Avg Tenure Years` |
| `02. Attendance & Punctuality` | `Total Scheduled Workdays`, `Present Days`, `Absent Days`, `Holiday Days`, `Attendance Rate` (`DIVIDE([Present Days], [Total Scheduled Workdays], 0)`), `Attendance Target` (`0.95`), `Attendance vs Target`, `Absenteeism Rate`, `On-Time Login Count`, `Late Login Count`, `On-Time Login Rate` (`<= 09:45 AM`), `Late Login Rate`, `Attendance Status Color` |
| `03. Work Hours & Shifts` | `Avg Work Hours`, `Total Work Hours`, `Avg Login Hour`, `Avg Logout Hour`, `Avg Login Time Label`, `Avg Logout Time Label`, `Remote Work Share`, `Hybrid Work Share`, `Office Work Share` |
| `04. Leave & Absenteeism` | `Leave Days (Attendance)`, `Leave Rate`, `Total Leave Requests`, `Approved Leave Requests`, `Pending Leave Requests`, `Rejected Leave Requests`, `Total Approved Leave Days`, `Total Requested Leave Days`, `Leave Approval Rate`, `Avg Leave Duration` |
| `05. Data Quality & Alerts` | `Missing Attendance Records`, `Missing Login Records`, `Missing Logout Records`, `Missing Record Rate`, `Data Completeness Rate` |
| `06. Time Intelligence` | `Prev Month Attendance Rate`, `MoM Attendance Change`, `Prev Month Avg Work Hours`, `MoM Work Hours Change`, `Prev Month Leave Rate`, `MoM Leave Rate Change`, `Prev Month On-Time Rate`, `MoM On-Time Change`, `YTD Present Days`, `YTD Attendance Rate` |
| `07. Rankings & Dynamic Insights` | `Employee Attendance Rank`, `Workforce Sublabel`, `Attendance Sublabel`, `Work Hours Sublabel`, `Leave Rate Sublabel`, `On-Time Sublabel`, `Missing Records Sublabel`, `Key Insights Text` |

---

## 5. Dashboard Design & Pages (`HR Dashboard .Report`)
Styled with a custom enterprise theme (`HRAnalyticsTheme.json`) featuring a deep-navy (`#0E2447`) left navigation sidebar, vivid blue (`#1677FF`) active pill, soft cool canvas (`#F3F6FB`), and crisp rounded white cards:

1. **Page 1 — `Overview`:**
   - **Header & Slicers:** `Department`, `Location`, `Month`, and `Date Range` (`Between`).
   - **KPI Strip (5 Cards):** `Total Employees`, `Attendance Rate`, `Avg Work Hours`, `Leave Rate`, `On-Time Login Rate`.
   - **Row 2:** `Attendance Trend` (Monthly Area Chart vs. 95.0% Target) + `Department Performance` (Colored Column Chart sorted descending).
   - **Row 3:** `Employee Login & Logout` (Mon–Fri Avg Login & Logout Hour), `Leave Analysis` (Donut Chart by Leave Type), `Attendance by Location` (City Map).
   - **Row 4:** `Top Employees by Attendance` table, `Missing Attendance Records` KPI + monthly column breakdown, and dynamic `Key Insights` card.
2. **Page 2 — `Attendance & Shifts`:**
   - **Slicers:** `Department`, `Location`, `Month`, `Work Mode`.
   - **KPIs:** `Present Days`, `Absent Days`, `Absenteeism Rate`, `Data Completeness Rate`.
   - **Visuals:** Work Mode comparison (`Office` / `Hybrid` / `Remote`), Shift punctuality (`General` / `Morning` / `Evening`), Monthly `Missing Login` vs. `Missing Logout` trend, and `Department & Location Attendance Breakdown` table.
3. **Page 3 — `Leave & Workforce`:**
   - **Slicers:** `Department`, `Location`, `Leave Type`, `Approval Status`.
   - **KPIs:** `Total Leave Requests`, `Total Approved Leave Days`, `Leave Approval Rate`, `Avg Leave Duration`.
   - **Visuals:** `Leave Requests by Type & Approval Status`, `Approved Leave Days by Department`, `Workforce by Employment Type & Gender`, and `Employee Attendance & Leave Directory` table.

---

## 6. Verified Business Insights (Jan–Jun 2026)

- **Overall Attendance vs. Target:** Across **31,942 scheduled workdays** (excluding 308 holidays) for **250 employees**, total Present days are **29,550** (**92.51% Attendance Rate**), trailing the 95.0% benchmark by **-2.49 percentage points**. April had the highest monthly attendance (**92.85%**) and February the lowest (**91.94%**).
- **Absenteeism vs. Planned Leave:** Unplanned absences total **1,742 days** (**5.45% Absenteeism Rate**), more than double the planned leave rate (**650 days / 2.03%**). Reducing unplanned absenteeism is the primary lever to reach 95% attendance.
- **Department & Location Leaders:** **Customer Support** leads attendance at **93.15%**, followed by **HR (92.61%)** and **IT (92.59%)**, while **Finance (92.01%)** and **Marketing (92.08%)** trail. Across cities, **Hyderabad (92.81%)** and **Delhi (92.68%)** outperform **Bengaluru (92.20%)**.
- **Work Mode & Shift Patterns:** **Remote (92.86%)** and **Hybrid (92.79%)** attendance rates exceed **Office (92.27%)**, while **Avg Work Hours** stay consistent at **8.20 hrs/day** across all modes. **Evening shift** leads attendance at **93.18%**.
- **Punctuality & Weekday Rhythm:** Average clock-in is consistent across Mon–Fri around **09:09–09:10 AM** and clock-out around **05:21–05:24 PM**. **92.36%** of recorded Present logins arrive at or before **09:45 AM** (80.02% by 09:30 AM).
- **Timestamp Data Quality Gap:** **737 Present records (2.49%)** have incomplete timestamps (**356 missing Login**, **381 missing Logout**), peaking at **130 in Jan**, **129 in Mar/Apr**, and easing to **115 in Jun**.
- **Leave Operations:** Out of **450 leave requests**, **360 (80.00%)** are Approved totaling **721 approved leave days**, while **55 (12.2%)** remain Pending. **Unpaid Leave** is the largest category (**129 requests**), and **Operations (138 days)** and **HR (122 days)** record the highest approved leave volume.

---

## 7. Actionable Recommendations
1. **Target Unplanned Absenteeism in Finance & Marketing:** Focus attendance coaching and check-ins on `Finance` (92.01%) and `Marketing` (92.08%), where reducing absenteeism by ~2.5 percentage points closes the gap to the 95% target.
2. **Audit Biometric / Log Capture:** Implement automated daily alerts for missing login/logout punches to eliminate the **737 incomplete Present records** (~123/month) and achieve >99.5% timestamp completeness.
3. **Clear Pending Leave Queue & Review Unpaid Leave Drivers:** Fast-track the **55 pending leave requests** and investigate why **Unpaid Leave** accounts for the largest share of requests (28.7%), particularly in `Operations` and `HR`.
4. **Expand Hybrid/Remote Flexibility:** Given slightly higher attendance (**92.8% vs. 92.3%**) and equivalent **8.2 hrs** productivity in Hybrid/Remote modes, leverage flexible scheduling as a retention and attendance stabilizer in `Bengaluru` and `Pune`.
