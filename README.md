# IBM Data Analyst Capstone Project: Global Developer Technology Trends

## Project Overview
This project analyses global developer survey data (`survey_data_updated.csv`) to uncover insights into current technology adoption, future industry demand, and workforce demographics. Using **Microsoft Excel** for data wrangling and **IBM Cognos Analytics** for interactive visualization, this project translates raw multi-value survey responses into actionable insights for developers, organizations, and educators.

**Author:** Aphelele  
**Date:** January 2026  

---

## Repository Contents
* [`_ Capstone dashboards.pdf`](https://github.com) — Exported 3-page IBM Cognos Analytics dashboard report covering Current Usage, Future Trends, and Demographics.
* `README.md` — Project documentation, methodology, dashboard breakdown, and key findings.

---

## Methodology & Data Pipeline
1. **Data Collection:** Analysis is based on `survey_data_updated.csv`, derived from an online global developer survey covering programming languages, databases, cloud platforms, web frameworks, and demographic attributes.
2. **Data Cleaning & Wrangling (Excel):** Raw survey responses contained semicolon-delimited multi-value fields. These fields were split and normalized so each technology appeared cleanly for accurate aggregation and ranking.
3. **Visualization & Analysis (IBM Cognos Analytics):** Applied `Count`, `Count Distinct`, and `Top 10` filters across bar, column, word cloud, treemap, hierarchy bubble, map, pie, and line charts.

---

## Dashboard Breakdown & Key Insights

### 1. Current Technology Usage Dashboard
* **Programming Languages (`Bar Chart`):** JavaScript, HTML/CSS, SQL, Python, and C# are the most widely used languages across respondents, with multi-language web stacks (`HTML/CSS;JavaScript;SQL;TypeScript`) leading individual combinations.
* **Databases (`Column Chart`):** PostgreSQL leads current adoption (over 1,000 responses), followed by Microsoft SQL Server, MySQL, PostgreSQL;SQLite, and MongoDB.
* **Cloud Platforms (`Word Cloud`):** Amazon Web Services (AWS) dominates current platform usage, followed by Microsoft Azure and Google Cloud.
* **Web Frameworks (`Hierarchy Bubble Chart`):** Spring Boot, React, ASP.NET Core, and Node.js account for the largest share of active web framework usage.

### 2. Future Technology Trends Dashboard
* **Programming Languages (`Bar Chart`):** Stacks combining HTML/CSS, JavaScript, TypeScript, SQL, and Python show the highest future demand, alongside strong standalone interest in C# and Python.
* **Databases (`Column Chart`):** PostgreSQL remains the top database developers want to work with next year, followed by Microsoft SQL Server, PostgreSQL;SQLite, PostgreSQL;Redis, and MySQL.
* **Cloud Platforms (`Treemap`):** AWS and Microsoft Azure lead desired platforms by a wide margin, followed by Google Cloud, Digital Ocean, and Hetzner.
* **Web Frameworks (`Hierarchy Bubble Chart`):** Spring Boot, React, ASP.NET Core, FastAPI, and Node.js lead developer interest for future projects.

### 3. Demographics Dashboard
* **Age Distribution (`Pie Chart`):** The developer workforce is predominantly young:
  * **25–34 years old:** 41.3%
  * **35–44 years old:** 27.3%
  * **18–24 years old:** 15.9%
  * **45–54 years old:** 10.9%
* **Formal Education Level (`Line Chart`):** Most respondents hold higher education degrees:
  * **Bachelor's degree:** 8,629 respondents
  * **Master's degree:** 5,000 respondents
  * **Some college/university (no degree):** 2,456 respondents
  * **Secondary school:** 1,143 respondents
  * **Professional degree (JD, MD, Ph.D.):** 661 respondents
  * **Associate degree:** 634 respondents
* **Geographic & Age-Education Distribution (`Map & Stacked Bar Charts`):** Respondents are globally distributed across North America, Europe, Asia, South America, Africa, and Oceania, with Bachelor's and Master's degree holders concentrated heavily in the 25–44 age brackets.

---

## Additional Market Findings (Presentation Highlights)
* **Job Postings:** C, Java, JavaScript, and Python represent the highest volume of job postings in the supporting market dataset.
* **Compensation:** Swift, Python, C++, and JavaScript rank among the highest-paying popular programming languages by average annual salary.

---

## Strategic Takeaways
* **For Developers:** Building proficiency in **JavaScript/TypeScript, Python, SQL, PostgreSQL, and cloud platforms (AWS/Azure)** aligns directly with both current industry standards and future demand.
* **For Organizations:** Talent acquisition and engineering roadmaps should prioritize cloud-native architectures, hybrid relational/NoSQL databases, and modern full-stack frameworks.
* **For Educators:** Curricula should emphasize practical cloud deployment, SQL/PostgreSQL fundamentals, and Python-based data/backend workflows.

