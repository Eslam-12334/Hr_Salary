# 📊 HR Dashboard — Full Insight (Power BI)

> **An interactive 3-page Power BI dashboard that provides full HR insights for 1,470 employees — covering promotion readiness, retrenchment risk, job satisfaction, service years, and performance ratings.**

---

## 🧾 Project Overview

This project was built to answer critical HR business questions:

> **"Who needs to be promoted? Who is at risk of being retrenched? And how satisfied are our employees?"**

Using a dataset of **1,470 employees** across multiple departments and job roles, the dashboard gives HR managers a complete, interactive view of workforce health — from high-level KPIs to individual employee action lists.

---

## 📁 Project Structure

```
HR-Dashboard-PowerBI/
│
├── Salary_HR.pbix        ← Main Power BI file (Data Model + DAX + 3 Dashboard Pages)
└── README.md             ← Project documentation (this file)
```

---

## 📌 Dataset Description

The project uses **2 source tables** merged in Power Query:

| Table | Description |
|-------|-------------|
| `HR Analytics Data` | Main HR dataset — 41 columns, 1,470+ rows containing Age, Attrition, BusinessTravel, DailyRate, Department, JobRole, Satisfaction scores, Performance ratings, etc. |
| `HR employee data` | Employee name lookup table — 1,000 distinct employees with EmployeeNumber as key |
| `Merge1` | Combined table joining both sources on EmployeeNumber |
| `All Measure` | Dedicated DAX measures table (no rows — calculations only) |

---

## 🔧 Data Preparation (Power Query)

All data cleaning was done inside **Power Query Editor** with the following applied steps:

| Step | What was done |
|------|---------------|
| Trimmed Text | Removed leading/trailing spaces from text columns |
| Cleaned Text | Removed non-printable characters |
| Changed Types | Set correct data types for each column |
| Reordered Columns | Organized columns for readability |
| Added Conditional Columns | Created custom logic columns (e.g. Promotion status, Retrenchment flag, Performance Rating category) |
| Removed Columns | Dropped unnecessary columns |
| Inserted Merged Columns | Combined first/last name fields |
| Renamed Columns | Applied clear, consistent column names |

---

## 📐 DAX Measures (All Measure Table)

All calculations are stored in a dedicated **All Measure** table for clean model organization:

| Measure | Description |
|---------|-------------|
| `Total Emp` | Total number of employees |
| `Male` | Count of male employees |
| `Female` | Count of female employees |
| `%male` | Percentage of male employees |
| `% female` | Percentage of female employees |
| `Due for Promotion` | Count of employees flagged for promotion |
| `% Due for Promotion` | Promotion eligibility rate |
| `Not due` | Count of employees not yet due for promotion |
| `% Not Due` | Percentage not due for promotion |
| `On services` | Currently active employees |
| `% On services` | Active employee rate |
| `will be Reteanchmented` | Employees flagged for retrenchment |
| `% will be Reteanchmented` | Retrenchment rate |
| `High emp rating` | Count/% of high-performing employees |
| `Low emp rating` | Count/% of low-performing employees |
| `% High emp rating` | High rating percentage |
| `% Low emp rating` | Low rating percentage |

---

## 📊 Dashboard Pages

### 🏠 Page 1 — Home (Overview)

The main summary page with all high-level KPIs:

| KPI Card | Value |
|----------|-------|
| Total Employees | **1,470** |
| Male | **882 (60%)** |
| Female | **588 (40%)** |
| Not Due for Promotion | **1,398 (95.1%)** |
| Due for Promotion | **72 (4.9%)** |
| On Services | **1,353 (92%)** |
| Retrenched | **117 (8%)** |

**Visuals on Home page:**
- **Service Year chart** — Distribution of employees by years of service (5 years = 196 employees is highest)
- **Job Levels chart** — Level 1 (543) and Level 2 (534) are the most common
- **Distance Status donut** — 63.95% live "Very Close" to office, 20.48% "Close", 15.58% "Very Far"

---

### 🔍 Page 2 — Detail

Drill-down view by department and job role:

**Visuals:**
- **Department bar chart** — Promotion vs Retrenchment count by department (Research & Development leads)
- **Job Satisfaction chart** — High / Low / Medium satisfaction distribution (most employees report High satisfaction)
- **Overtime donut** — Small percentage of employees work overtime (pink slice = Yes)
- **High rating: 84.63% / Low rating: 15.37%**

**Table — Job Role breakdown:**

| Job Role | Total Emp | Due for Promotion | Will be Retrenched |
|----------|-----------|-------------------|-------------------|
| Manager | 102 | 22 | — |
| Research Director | 80 | 8 | — |
| Sales Executive | 326 | 16 | — |
| Healthcare Representative | 131 | 16 | — |
| Manufacturing Director | 145 | 4 | — |
| **Total** | **1,470** | **72** | — |

---

### ⚡ Page 3 — Action

Individual employee-level action list:

- **Left table** — Employees **Due for Promotion** (72 employees listed by name)
- **Right table** — Employees **to be Retrenched** (117 employees listed by name)
- **Purple callout box** — *"Those are the set of employees that would either need to be promoted or retired"*

This page gives HR managers a direct, actionable list — no further filtering needed.

---

## 🔍 Key Findings

### 1. 👥 Workforce Composition
- Workforce is **60% male / 40% female** — a slight gender imbalance worth monitoring
- Most employees are at **Job Level 1 and 2**, suggesting a bottom-heavy organizational structure

### 2. 🏆 Promotion Readiness
- Only **4.9% (72 employees)** are due for promotion
- The remaining **95.1% (1,398)** are not yet eligible
- **Managers** have the highest promotion count (22 out of 102)

### 3. ⚠️ Retrenchment Risk
- **8% (117 employees)** are flagged for retrenchment
- **92% (1,353)** remain on active service
- Research & Development and Sales departments have the highest retrenchment counts

### 4. 😊 Employee Satisfaction & Performance
- **84.63%** of employees have high performance ratings — a strong indicator
- **15.37%** have low ratings — these may overlap with retrenchment candidates
- Majority report **High job satisfaction**, but a notable group reports Low satisfaction

### 5. 📍 Commute & Retention
- **63.95%** of employees live very close to the office — low commute risk
- **15.58%** live very far — potential flight risk for retention

### 6. 📅 Service Years
- Employees with **5 years of service (196)** form the largest group
- Followed by **1-year employees (171)** — high early-tenure population

---

## 💡 Recommendations

### ✅ Recommendation 1 — Accelerate Promotion Pipeline
With only 4.9% eligible for promotion, there may be a bottleneck in career progression. HR should review promotion criteria and consider fast-tracking high-performing Level 1 and Level 2 employees.

### ✅ Recommendation 2 — Address Low Satisfaction Group
Although most employees report high satisfaction, the low-satisfaction segment needs targeted interventions — flexible work, better compensation, or role rotation programs.

### ✅ Recommendation 3 — Retrenchment Support Plan
For the 117 flagged employees, a structured off-boarding and support plan should be prepared — including severance clarity, transition support, and knowledge transfer.

### ✅ Recommendation 4 — Gender Balance Initiative
The 60/40 male-to-female ratio, especially at senior levels, suggests a need for targeted diversity hiring and mentorship programs for female employees.

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Primary tool for data modeling, DAX, and visualization |
| **Power Query** | Data cleaning, transformation, and merging |
| **DAX** | All calculated measures and KPIs |
| **Data Modeling** | Relationships between HR Analytics Data, Employee Data, and Merge tables |
| **Bookmarks & Navigation** | 3-page navigation (Home → Detail → Action) |

---

## 🚀 How to Use

1. Download `Salary_HR.pbix`
2. Open with **Power BI Desktop** (free download from Microsoft)
3. Use the **Navigation panel** on the left to switch between pages:
   - **Home** — KPI overview
   - **Detail** — Department & job role breakdown
   - **Action** — Individual employee promotion/retrenchment lists
4. Click on any chart element to cross-filter all visuals on the page

---

## 👤 Author

**Eslam Abdelhady Ahmed Ali**
Data Science & AI Student — Modern University for Science and Technology

📧 Connect on [LinkedIn](https://www.linkedin.com/in/your-profile)
💻 More projects on [GitHub](https://github.com/Eslam-12334)

---

## 📄 License

This project is for educational and portfolio purposes.
