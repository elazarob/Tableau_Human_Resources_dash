# HR Analytics Dashboard | Tableau

## 📌 Project Overview

This project is an end-to-end **HR Analytics Dashboard** built in **Tableau** using two interactive views—**Overview** and **Details**—to help HR teams and stakeholders explore workforce headcount, hiring and terminations, demographics, compensation, performance, and individual employee records.

---

## 🎯 Business Objectives

The dashboard is designed to answer key workforce questions:
* How many active employees are currently in the organization, and how do hiring and termination counts compare?
* How is headcount and termination activity distributed across departments and locations (HQ vs. Branch)?
* What is the workforce breakdown by gender, age group, and education level?
* How do performance ratings and salaries vary across education levels, age, and job roles?
* How can HR filter and inspect individual employee records, salaries, hire/termination years, and length of employment?

---

## 📊 Key Metrics & Dimensions Covered

| Area | Metrics & Dimensions Shown |
| :--- | :--- |
| **Workforce & Turnover** | Active Employees (`7,984`), Hired (`8,950`), Terminated (`966`), Hire & Termination trends |
| **Organization & Location** | Departments (Operations, Sales, Customer Service, IT, Marketing, Finance, HR), Location map, HQ (`70%`) vs. Branch (`30%`) |
| **Demographics & Performance** | Gender (`46%` Female, `54%` Male), Age brackets (`<25` to `55+`), Education levels, Performance ratings (`Excellent`, `Good`, `Satisfactory`, `Needs Improvement`) |
| **Compensation & Tenure** | Salary by Education & Gender, Age vs. Salary scatter plot (with role labels & averages), Salary range (`$51,835`–`$149,377`), Length of Employment (`0`–`11` years) |

---

## 🛠️ Tools & Techniques

* **Tableau** (Interactive Dashboards, Filters, Range Sliders, Cross-Filtering / Click-to-Filter)
* **Data Preparation:** Excel / CSV data cleaning and formatting
* **Visualizations:** KPI cards, sparklines/trend lines, stacked/ranked bar charts, donut charts, dot/range plots, scatter plot, geographic map, and employee detail table

---

## 📑 Dashboard Structure

### 1. Overview (`HR_Summary_Dashboard.png`)
Provides a high-level snapshot of workforce activity and compensation with global filters for **Gender**, **Status**, **Location**, and **Hiredate**:
* **Overview:** Tracks **Active Employees**, **Hired**, and **Terminated** counts with trend lines, department rankings (1–7), and a location view comparing **HQ** and **Branch**.
* **Demographics:** Displays **Gender** distribution, **Education & Age** breakdown, and an **Education & Performance** matrix.
* **Income:** Compares salary ranges by **Education & Gender** alongside an **Age vs. Salary** scatter plot with average reference lines and job role callouts.

### 2. Details (`HR_Details.png`)
Provides granular, filterable employee-level records for deeper investigation:
* **Multi-Dimensional Filters:** Filter by **Employee ID**, **Full Name**, **Gender**, **Education Level**, **Job Title**, **Department**, **Location**, **State**, **City**, **Salary** slider, **Status**, **Year of Hiredate**, **Year of Termdate**, and **Length of Employment** slider.
* **Employee Table:** Lists each employee's ID, name, age, education, job title, department, city/state, salary, hiring status/date, and tenure bar.

---

## 🖼️ Dashboard Preview

### Overview Dashboard
![HR Summary Dashboard](HR_Summary_Dashboard.png)

### Details Dashboard
![Employee Details Dashboard](HR_Details.png)

---

## 💡 Potential Business Insights

* **Department & Location Focus:** Compare hiring vs. termination volume across the 7 departments and between HQ and Branch locations to spot high-turnover areas.
* **Education, Age & Pay Alignment:** Examine how salary progression across age and education levels aligns with performance ratings and specific roles.
* **Targeted Drill-Down:** Use the **Details** view to isolate specific departments, locations, salary bands, or tenure lengths (such as employees nearing milestone years).

---

## 🧠 Skills Demonstrated

* End-to-end HR data exploration and dashboard design in Tableau
* Building executive summary views alongside granular drill-down tables
* Designing intuitive filters, cross-filtering interactions, and scannable visual hierarchies
* Translating workforce metrics into actionable HR questions
