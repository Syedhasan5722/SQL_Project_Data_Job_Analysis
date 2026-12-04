
# Introduction
📊 This project examines the data analyst job market, with a focus on 💰 the highest-paying roles, 🔥 the skills employers request most often, and 📈 the skills linked to stronger salaries.

🔍 SQL queries? Check them out here: [project_sql folder](/project_sql/)

# Background
This project was created to make the data analyst job market easier to understand by identifying well-paid roles and frequently requested skills. The goal is to help job seekers focus their efforts and make more informed career decisions.

### I used SQL queries to explore the following questions:

1. What are the top-paying data analyst jobs?
2. What skills are required for these top-paying jobs?
3. What skills are most in demand for data analysts?
4. Which skills are associated with higher salaries?
5. What are the most optimal skills to learn?

# Tools I Used
I used the following tools to explore the data analyst job market and carry out the analysis:

- **SQL:** Used to query the database, examine the job-posting data, and identify useful patterns.
- **PostgreSQL:** The database management system used to store and work with the job-posting data.
- **Visual Studio Code:** Used as the working environment for managing the database connection and running SQL queries.
- **Git & GitHub:** Used for version control and to share the SQL scripts and analysis while keeping track of project changes.

# The Analysis
Each query focuses on a different part of the data analyst job market. The sections below explain the purpose of each query and summarize the results.

### 1. Top Paying Data Analyst Jobs
To find the highest-paying opportunities, I selected data analyst postings with a reported average yearly salary and a remote location. The results show some of the highest-paying roles included in the dataset.

```sql
SELECT	
	job_id,
	job_title,
	job_location,
	job_schedule_type,
	salary_year_avg,
	job_posted_date,
    name AS company_name
FROM
    job_postings_fact
LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
WHERE
    job_title_short = 'Data Analyst' AND 
    job_location = 'Anywhere' AND 
    salary_year_avg IS NOT NULL
ORDER BY
    salary_year_avg DESC
LIMIT 10;
```

The results for the highest-paying data analyst jobs in 2023 show three main patterns:

- **Wide Salary Range:** The top 10 roles have reported salaries ranging from $184,000 to $650,000, showing the wide salary range represented in the results.
- **Diverse Employers:** SmartAsset, Meta, and AT&T appear among the companies associated with these high-paying positions, showing that such roles can be found across different industries.
- **Different Job Titles:** The results include titles ranging from Data Analyst to Director of Analytics, reflecting the variety of roles and specializations within the field.

![Top Paying Roles](assets/1_top_paying_roles.png)

*Bar chart showing the salaries of the 10 highest-paying data analyst roles. ChatGPT generated the chart using the results of my SQL query.*

### 2. Skills for Top Paying Jobs
To examine the skills requested for high-paying positions, I joined the job-posting table with the skills data. This makes it possible to see which skills appear in these better-paid roles.

```sql
WITH top_paying_jobs AS (
    SELECT	
        job_id,
        job_title,
        salary_year_avg,
        name AS company_name
    FROM
        job_postings_fact
    LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
    WHERE
        job_title_short = 'Data Analyst' AND 
        job_location = 'Anywhere' AND 
        salary_year_avg IS NOT NULL
    ORDER BY
        salary_year_avg DESC
    LIMIT 10
)

SELECT 
    top_paying_jobs.*,
    skills
FROM top_paying_jobs
INNER JOIN skills_job_dim ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
ORDER BY
    salary_year_avg DESC;
```

The skills appearing most often in the top 10 highest-paying data analyst jobs in 2023 were:

- **SQL** appeared most frequently, with a count of 8.
- **Python** came next, appearing 7 times.
- **Tableau** was also common, with 6 appearances.

Other skills in the results included **R**, **Snowflake**, **Pandas**, and **Excel**, each appearing at different frequencies.

![Top Paying Skills](assets/2_top_paying_roles_skills.png)

*Bar chart showing how often each skill appeared in the top 10 highest-paying data analyst jobs. ChatGPT generated the chart using the results of my SQL query.*

### 3. In-Demand Skills for Data Analysts

This query counts how often each skill appears in data analyst job postings, helping identify the skills most frequently requested by employers.

```sql
SELECT 
    skills,
    COUNT(skills_job_dim.job_id) AS demand_count
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' 
    AND job_work_from_home = True 
GROUP BY
    skills
ORDER BY
    demand_count DESC
LIMIT 5;
```

The five most frequently requested skills for data analysts in 2023 were:

- **SQL** and **Excel** are the most frequently requested foundational tools in these results, highlighting the importance of querying data and working with spreadsheets.
- **Programming and visualization tools**, including **Python**, **Tableau**, and **Power BI**, also feature prominently, reflecting the role of technical analysis and visual communication in supporting decisions.

| Skills   | Demand Count |
|----------|--------------|
| SQL      | 7291         |
| Excel    | 4611         |
| Python   | 4330         |
| Tableau  | 3745         |
| Power BI | 2609         |

*Table showing the five skills with the highest demand counts in data analyst job postings.*

### 4. Skills Based on Salary

I compared average salaries across skills to see which ones were associated with the highest-paying data analyst positions.

```sql
SELECT 
    skills,
    ROUND(AVG(salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst'
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = True 
GROUP BY
    skills
ORDER BY
    avg_salary DESC
LIMIT 25;
```

The highest average salaries in the results were associated with the following groups of skills:

- **Big Data and Machine Learning Skills:** High average salaries were associated with big data technologies such as PySpark and Couchbase, machine learning tools such as DataRobot and Jupyter, and Python libraries including Pandas and NumPy. These tools support large-scale data processing and predictive analysis.
- **Software Development and Deployment:** Tools such as GitLab, Kubernetes, and Airflow point to an overlap between data analysis and data engineering. These skills are useful for automation and managing data pipelines.
- **Cloud Computing:** The appearance of Elasticsearch, Databricks, and GCP highlights the role of cloud platforms and data-engineering tools in modern analytics. Familiarity with these environments may be valuable for analysts working with larger data systems.

| Skills        | Average Salary ($) |
|---------------|-------------------:|
| pyspark       |            208,172 |
| bitbucket     |            189,155 |
| couchbase     |            160,515 |
| watson        |            160,515 |
| datarobot     |            155,486 |
| gitlab        |            154,500 |
| swift         |            153,750 |
| jupyter       |            152,777 |
| pandas        |            151,821 |
| elasticsearch |            145,000 |

*Table showing the average salaries associated with the 10 highest-paying skills in the results.*

### 5. Most Optimal Skills to Learn

This query combines skill demand counts with average salary figures. The aim is to identify skills that appear regularly in job postings and are also associated with relatively high salaries.

```sql
SELECT 
    skills_dim.skill_id,
    skills_dim.skills,
    COUNT(skills_job_dim.job_id) AS demand_count,
    ROUND(AVG(job_postings_fact.salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst'
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = True 
GROUP BY
    skills_dim.skill_id
HAVING
    COUNT(skills_job_dim.job_id) > 10
ORDER BY
    avg_salary DESC,
    demand_count DESC
LIMIT 25;
```

| Skill ID | Skills     | Demand Count | Average Salary ($) |
|----------|------------|--------------|-------------------:|
| 8        | go         | 27           |            115,320 |
| 234      | confluence | 11           |            114,210 |
| 97       | hadoop     | 22           |            113,193 |
| 80       | snowflake  | 37           |            112,948 |
| 74       | azure      | 34           |            111,225 |
| 77       | bigquery   | 13           |            109,654 |
| 76       | aws        | 32           |            108,317 |
| 4        | java       | 17           |            106,906 |
| 194      | ssis       | 12           |            106,683 |
| 233      | jira       | 20           |            104,918 |

*Table showing selected skills for data analysts, ordered by average salary.*

The results suggest several useful patterns among data analyst skills in 2023:

- **Programming Languages:** Python and R have relatively high demand counts of 236 and 148. Their average salaries are approximately $101,397 and $100,499 respectively, suggesting that both languages are widely requested and valued by employers.
- **Cloud Platforms and Technologies:** Snowflake, Azure, AWS, and BigQuery combine notable demand with relatively high average salaries. This points to the growing use of cloud platforms and big data technologies in data analysis.
- **Business Intelligence and Visualization:** Tableau and Looker have demand counts of 230 and 49, with average salaries of around $99,288 and $103,795 respectively. These figures illustrate the importance of presenting data clearly and turning it into useful business insights.
- **Database Technologies:** Demand for traditional and NoSQL database skills, including Oracle, SQL Server, and NoSQL, is associated with average salaries ranging from $97,786 to $104,534. This underlines the continued need for people who can store, retrieve, and manage data.

# What I Learned

Working on this project helped me develop and practise several important SQL skills:

- **🧩 Writing More Complex Queries:** Improved my ability to combine data from multiple tables and use `WITH` clauses to create and work with common table expressions.
- **📊 Data Aggregation:** Practised using `GROUP BY` and aggregate functions such as `COUNT()` and `AVG()` to summarize information.
- **💡 Analytical Thinking:** Gained experience translating practical questions into SQL queries and using the results to develop useful insights.

# Conclusions

### Insights

The analysis led to several key observations:

1. **Top-Paying Data Analyst Jobs**: Remote data analyst roles in the results cover a broad salary range, with the highest reported salary reaching $650,000.
2. **Skills for Top-Paying Jobs**: SQL appears frequently among the highest-paying roles, indicating that it is an important skill for data analysts aiming for these positions.
3. **Most In-Demand Skills**: SQL has the highest demand count in the analysis, making it a key skill for people applying for data analyst roles.
4. **Skills with Higher Salaries**: The results associate some specialized skills, including SVN and Solidity, with higher average salaries, suggesting that niche technical knowledge can be valuable.
5. **Skills That Offer Strong Job-Market Value**: SQL stands out for its high demand and strong salary association, making it one of the most useful skills for data analysts to develop.

### Closing Thoughts

This project strengthened my SQL skills and gave me a clearer understanding of the data analyst job market. The findings can help guide decisions about which skills to develop and which opportunities to explore. For aspiring data analysts, focusing on skills that are both frequently requested and associated with competitive salaries can be a useful way to prepare for the job market. The project also reinforced the importance of continuous learning as tools and employer requirements continue to evolve.


## Acknowledgements

Special thanks to [Luke Barousse](https://www.youtube.com/@LukeBarousse) for his SQL course, which helped me build a foundation in beginner SQL concepts and develop my practical skills. I followed his course and used what I learned to work on this project. The course also provided the dataset used for the analysis.

I appreciate his clear teaching and the resources he makes available to help beginners get started with data analytics.