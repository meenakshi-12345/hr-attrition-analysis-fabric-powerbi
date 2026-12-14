# HR Attrition Analysis
### Why are employees leaving? An end-to-end project in Microsoft Fabric and Power BI

**237 of 1,470 employees left the company (16.1% attrition).** This project finds where attrition is highest and what HR can do about it.

| Total Employees | Employees Left | Attrition Rate | Avg. Monthly Income | Avg. Tenure of Leavers |
|:---:|:---:|:---:|:---:|:---:|
| 1,470 | 237 | 16.1% | 6,503 | 5.1 years |

---

## 🗂️ Repository Structure
```
HR_Attrition/
├── BRD/                          Business Requirement Document
├── raw files/                    Source and project files
├── other snapshots/              Dataflow Gen2, Lakehouse and security screenshots
├── report snapshots/             Overview and Deep Dive screenshots
├── report_pdf/                   PDF export of the report
├── Insights & recommendations/   Findings and suggested actions
└── README.md                     Project overview
```

**Suggested reading order:** BRD → How I Built It → Dashboard → Insights and Recommendations

---

## 🖥️ Dashboard

### Overview
KPI cards, attrition by department, job role, and salary band, and a decomposition tree.

> 📸 **SCREENSHOT 1: Overview page.** 

<img width="876" height="558" alt="Overview_Page" src="https://github.com/user-attachments/assets/8eb622d5-1cf9-4031-a9f9-749755e96c3c" />


### Deep Dive
Attrition by age group, gender, education field, marital status, business travel and overtime.

> 📸 **SCREENSHOT 2: Deep Dive page.**

<img width="864" height="490" alt="Deepdive page" src="https://github.com/user-attachments/assets/81fec1fa-570d-4241-b2fb-10ce6dc3986d" />


---

## 🔍 Key Findings
| Factor | What the data shows |
|---|---|
| Job role | Sales Representatives have the highest attrition (**39.8%**) |
| Age | Employees aged 18-25 leave the most (**35.8%**) |
| Overtime | **30.5%** with overtime, against 10.4% without |
| Salary | **28.6%** for employees earning below 3K |
| Marital status | **25.5%** for single employees |
| Business travel | **24.9%** for frequent travellers |

## 💡 Top Recommendations
- Reduce overtime and balance workloads.
- Build mentoring and career paths for young employees.
- Review pay and incentives for low-salary and Sales Representative roles.

---

## ⚙️ How I Built It
`Web Data → Dataflow Gen2 → Lakehouse → Semantic Model → Power BI`

1. **Ingestion and transformation:** loaded the data from a web link into Dataflow Gen2, created **Age Group** and **Salary Band** columns, and set data types.

> 📸 **SCREENSHOT 3: Dataflow Gen2.** 

<img width="1363" height="765" alt="dataflow_gen2" src="https://github.com/user-attachments/assets/996a9df2-3a0b-47ca-b816-6275c99c576b" />


2. **Storage:** loaded the transformed data into a Lakehouse as a Delta table.

> 📸 **SCREENSHOT 4: Lakehouse table.** 

<img width="1365" height="763" alt="Lakehouse" src="https://github.com/user-attachments/assets/49211202-095f-4db7-a0b0-b13130000801" />


3. **Modeling:** created a semantic model. The data is one flat table, so no relationships were needed.
4. **Reporting:** wrote DAX measures and built a 2-page report with slicers and page navigation.

---

## 🔒 Data Security
Salary data is sensitive, so I applied **column-level security** to restrict access to **Monthly Income**.

> 📸 **SCREENSHOT 5: Column-level security.** 

<img width="1365" height="727" alt="column_level_security" src="https://github.com/user-attachments/assets/f9af25f0-b631-4ab8-8d13-c10e744c6e8d" />


---

## 📁 Dataset
IBM HR Analytics Employee Attrition - 1,470 rows. 

---

---

## 👩‍💻 About Me
**Meenakshi Raj Purohit**, B.Tech Computer Science graduate (2026), skilled in SQL, Python, Power BI and Excel. I enjoy turning data into clear insights that help teams make decisions.

📧 [imeenakshii28@gmail.com](mailto:imeenakshii28@gmail.com) | 🔗 [LinkedIn](https://www.linkedin.com/in/meenakshi-rajpurohit/) | [GitHub](https://github.com/meenakshi-12345)
