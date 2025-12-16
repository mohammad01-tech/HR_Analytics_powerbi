# HR Analytics Dashboard – Attrition & Workforce Insights (Power BI)

## 📌 Project Overview
This project is an end-to-end **HR Analytics case study** built using **Power BI**, 
The objective of the project is to **analyze employee attrition, workforce demographics, performance, satisfaction, and retention drivers**, and translate insights into **actionable HR recommendations**.

The dashboard helps HR leaders answer:
- Why are employees leaving?
- Which groups are at higher risk?
- Is attrition driven by performance, satisfaction, or workload?
- What actions can improve retention?

---

## 🎯 Business Objectives
- Measure overall **attrition rate and employee turnover**
- Identify **high-risk employee segments**
- Analyze **performance vs satisfaction vs attrition**
- Evaluate **demographic and compensation patterns**
- Provide **data-driven retention recommendations**

---

## 📂 Dataset Information
- Dataset: **IBM HR Attrition Dataset**
- Rows: 1,470 employees
- Columns: 35 HR-related attributes

### Key Data Fields
- Employee demographics (Age, Gender, Marital Status, Education)
- Job information (Department, Job Role, Job Level)
- Compensation (Monthly Income, Salary Band)
- Engagement metrics (Job Satisfaction, Work-Life Balance, Environment Satisfaction)
- Performance metrics (Performance Rating)
- Attrition indicators (Attrition, OverTime, Tenure)

---

## 🧹 Data Cleaning & Preparation
Performed using **Power Query**:

- Removed unnecessary columns (EmployeeCount, Over18, StandardHours)
- Ensured correct data types for numeric and categorical fields
- Created **derived columns**:
  - Age Group
  - Salary Band
  - Tenure Group
  - Distance Band
  - Education Level (text mapping from numeric codes)
- Standardized category labels
- Validated missing and inconsistent values

---

## 🧩 Data Modeling
- Implemented a **Star Schema**
- Fact Table: `FactEmployee`
- Dimension Tables:
  - DimDepartment
  - DimJobRole
  - DimGender
  - DimMaritalStatus
  - DimEducationLevel
  - DimEducationField

### Modeling Best Practices
- One-to-many relationships
- Single-direction filtering
- Removed descriptive columns from fact table after creating dimensions
- Used **Sort by Column** for logical ordering of text groups (Age Group, Salary Band, Tenure)

---

## 📐 DAX Measures Created
Key measures include:

- Total Employees
- Attrition Count
- Attrition Rate (%)
- Average Monthly Income
- Average Years at Company
- Avg Tenure of Leavers
- Avg Job Satisfaction
- Avg Work-Life Balance
- Avg Environment Satisfaction
- Avg Performance Rating

Conditional formatting rules were applied using **number-based thresholds** aligned with HR benchmarks.

---

## 📊 Dashboard Pages & Insights

### **Page 1: HR Overview**

![HR Overview](images/090001.png)

**Purpose:** High-level workforce and attrition summary

**Key Insights:**
- Overall attrition rate is **16.12%**, above the recommended threshold (~12%)
- Research & Development and Sales contribute most to attrition
- Overtime is a major driver of employee exits
- Workforce is male-dominated, but attrition patterns exist across genders

---

### **Page 2: Employee Demographics & Salary Analysis**

![Employees demographics and salary analysis](images/90022.png)

**Purpose:** Understand workforce composition and compensation structure

**Key Insights:**
- Majority of employees fall within the **26–45 age group**
- Lower salary bands contain the highest employee concentration
- Gender-based salary difference is minimal
- Bachelor’s and Master’s degree holders dominate the workforce

---

### **Page 3: Employee Performance & Satisfaction**

![Employee Performance & Satisfaction](images/0043.png)

**Purpose:** Compare performance with engagement and satisfaction

**Key Insights:**
- Performance ratings are **stable across job roles**
- Job satisfaction and work-life balance are **below preferred benchmarks**
- Sales shows slightly higher satisfaction, yet higher attrition
- Attrition is **not performance-driven**, but engagement-driven

Conditional formatting highlights departments at engagement risk.

---

### **Page 4: Attrition & Retention Analysis**

![Attrition & Retention Analysis](images\0114.png)

**Purpose:** Identify key attrition drivers

**Key Insights:**
- Highest attrition occurs among employees aged **18–25**
- Employees in their **first two years** show the highest attrition
- Lower salary bands experience significantly higher attrition
- Overtime employees are nearly **3× more likely to leave**
- Longer commute distances increase attrition risk
- Average tenure of leavers is **~5.1 years**

---

## 🧠 Case-Based Business Questions Answered by the Dashboard

This dashboard is designed to answer real-world HR leadership questions.  
Each page addresses specific **case-based business problems**, with insights backed by data.

---

## 📄 Page 1 – HR Overview

### ❓ Business Questions
1. What is the overall attrition situation in the company?
2. Which departments and job roles contribute the most to attrition?
3. Is overtime a significant driver of employee exits?
4. What does the overall workforce composition look like?

### ✅ Answers from the Dashboard
- The overall attrition rate is **16.12%**, which is **above the recommended retention threshold (~12%)**.
- **Research & Development** and **Sales** departments contribute the highest number of attritions.
- Job roles such as **Laboratory Technician** and **Sales Executive** show the highest attrition counts.
- Employees working **overtime are significantly more likely to leave**, confirming overtime as a major attrition driver.
- The workforce is **male-dominated**, but attrition is present across genders.

---

## 📄 Page 2 – Employee Demographics & Salary Analysis

### ❓ Business Questions
1. What is the age distribution of the workforce?
2. How are employees distributed across salary bands?
3. Are there noticeable salary differences by gender?
4. What is the educational composition of employees?

### ✅ Answers from the Dashboard
- Most employees fall within the **26–45 age group**, indicating a mid-career-heavy workforce.
- A large portion of employees are concentrated in **lower to mid salary bands**, especially below 8K.
- The **average salary difference between genders is minimal**, suggesting no major gender pay gap.
- Employees with **Bachelor’s and Master’s degrees** make up the majority of the workforce.

---

## 📄 Page 3 – Employee Performance & Satisfaction

### ❓ Business Questions
1. Is employee attrition driven by poor performance?
2. How do job satisfaction and work-life balance vary across departments?
3. Which departments show early signs of engagement risk?
4. Does training frequency impact performance or satisfaction?

### ✅ Answers from the Dashboard
- **Performance ratings are stable and consistent across job roles**, indicating that attrition is **not performance-driven**.
- **Job satisfaction (2.73)** and **work-life balance (2.76)** are **below preferred benchmarks**, signaling engagement concerns.
- The **Sales department shows relatively higher satisfaction**, yet also experiences high attrition, suggesting workload pressure.
- Training frequency varies, but performance remains stable, implying that **retention issues stem more from engagement than skill gaps**.

---

## 📄 Page 4 – Attrition & Retention Analysis

### ❓ Business Questions
1. Which employee groups are most at risk of attrition?
2. Does tenure influence the likelihood of leaving?
3. How does salary level impact attrition?
4. Do lifestyle factors such as commute distance affect attrition?

### ✅ Answers from the Dashboard
- **Younger employees (18–25)** experience the **highest attrition rate**, making early-career retention critical.
- Attrition is **highest within the first two years**, and decreases as tenure increases.
- Employees in **lower salary bands** experience significantly higher attrition compared to higher-paid employees.
- Employees working **overtime have nearly 3× higher attrition rates** than non-overtime employees.
- **Longer commute distances** are linked to increased attrition, indicating lifestyle-related exit drivers.
- On average, employees leave after **~5.1 years**, representing a loss of trained talent.

---

## 📄 Page 5 – HR Insights & Recommendations

### ❓ Business Questions
1. What are the primary drivers of attrition?
2. Which HR actions should be prioritized to improve retention?
3. What KPIs should HR continuously monitor?

### ✅ Answers from the Dashboard
- Attrition is primarily driven by **early-career exits, overtime workload, lower compensation, and work-life imbalance**.
- Recommended actions include:
  - Early-career retention and onboarding programs
  - Overtime policy review and workload balancing
  - Compensation adjustments for lower salary bands
  - Flexible or hybrid work options for long-commute employees
- Key KPIs to monitor include:
  - Attrition rate
  - Avg tenure of leavers
  - Job satisfaction and work-life balance scores
  - Overtime participation rate

---

## 🎯 Summary
The dashboard answers **strategic HR case questions**, not just descriptive metrics.  
It enables leadership to **identify risks, understand root causes, and take data-driven retention actions**.


---

## 🛠️ Tools & Technologies Used
- **Power BI Desktop**
- Power Query (ETL & data cleaning)
- DAX (measures & calculated columns)
- Star schema data modeling
- Conditional formatting & KPI indicators

---

## 📈 Key Business Value
- Enables HR leaders to **identify attrition risks early**
- Helps align HR policies with data-driven insights
- Supports strategic workforce planning and retention initiatives

---

## 📌 Conclusion
This project demonstrates a **full-cycle HR analytics workflow**—from raw data to insights and recommendations.  
It showcases skills in **data modeling, DAX, visualization, storytelling, and business reasoning**, making it suitable for **portfolio presentation and interviews**.

---

## 📬 Author
**[Your Name]**  
Aspiring Data Analyst | Power BI | HR Analytics  
