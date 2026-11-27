# SQL Analysis and Query Documentation

## Project Overview

This project explores the Data Analyst job market using SQL and PostgreSQL. It focuses on identifying high-paying Data Analyst opportunities, understanding the most demanded technical skills, and examining the relationship between skills and salary levels.
The analysis uses job postings data to answer five key questions about salaries, skill demand, and opportunities in the remote Data Analyst job market.

## Data Sources

The analysis uses the following PostgreSQL tables:

- **job_postings_fact:** Contains job posting information, including job titles, locations, salary details, and posting dates.
- **company_dim:** Contains company information.
- **skills_job_dim:** Connects job postings to the skills required for each job.
- **skills_dim:** Contains skill names and their corresponding IDs.

---

## Analysis 1: Top-Paying Data Analyst Jobs

### Business Question

What are the highest-paying remote Data Analyst job opportunities available, and which companies offer them?

### Analysis Approach

- Filtered job postings to include Data Analyst roles.
- Selected remote opportunities using `job_location = 'Anywhere'`.
- Excluded jobs without an annual salary figure.
- Joined the job postings table with the company table to retrieve company names.
- Sorted jobs by annual salary in descending order.
- Selected the top 10 highest-paying opportunities.

```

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
### SQL Script

[View Analysis 1 SQL Script](1_top_paying_jobs.sql)

### Query Output

![Top-Paying Data Analyst Jobs](project_sql/images/analysis_1_output.png)

---

## Analysis 2: Skills Required for Top-Paying Data Analyst Jobs

### Business Question

What skills are required for the highest-paying remote Data Analyst jobs?

### Analysis Approach

- Identified the top 10 highest-paying remote Data Analyst jobs.
- Used a Common Table Expression (CTE) to organize the top-paying jobs.
- Joined job postings with the skills tables to identify the required skills.
- Sorted the results by annual salary in descending order.

```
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

### SQL Script

[View Analysis 2 SQL Script](2_top_paying_job_skills.sql)

### Query Output

![Skills Required for Top-Paying Data Analyst Jobs](project_sql/images/analysis_2_output.png)


---

## Analysis 3: Most In-Demand Skills for Remote Data Analyst Jobs

### Business Question

What are the five most demanded skills among remote Data Analyst job postings?

### Analysis Approach

- Filtered job postings to include Data Analyst roles.
- Selected remote opportunities using `job_work_from_home = TRUE`.
- Joined job postings with the skills tables.
- Counted how often each skill appeared in the job postings.
- Ranked the skills by demand and selected the top five.

```
SELECT 
    skills,
    COUNT(skills_job_dim.job_id) AS demand_count
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND
    job_work_from_home = TRUE
GROUP BY
    skills
ORDER BY demand_count DESC
LIMIT 5;

```
### SQL Script

[View Analysis 3 SQL Script](3_top_demanded_skills.sql)

### Query Output

![Most In-Demand Data Analyst Skills](project_sql/images/analysis_3_output.png)


---

## Analysis 4: Highest-Paying Skills for Remote Data Analyst Jobs

### Business Question

Which skills are associated with the highest average salaries for remote Data Analyst jobs?

### Analysis Approach

- Filtered job postings to include Data Analyst roles.
- Selected remote opportunities using `job_work_from_home = TRUE`.
- Excluded postings without an annual salary figure.
- Joined job postings with the skills tables.
- Calculated the average annual salary associated with each skill.
- Ranked the skills by average salary and selected the top 25.

```
SELECT 
    skills,
    Round(AVG(salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' 
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = TRUE
GROUP BY
    skills
ORDER BY 
    avg_salary DESC
LIMIT 25;
```

### SQL Script

[View Analysis 4 SQL Script](4_top_paying_skills.sql)

### Query Output

![Highest-Paying Data Analyst Skills](project_sql/images/analysis_4_output.png)

---

## Analysis 5: Optimal Skills for Remote Data Analyst Jobs

### Business Question

Which skills offer a good combination of salary potential and market demand for remote Data Analyst jobs?

### Analysis Approach

- Filtered job postings to include Data Analyst roles.
- Selected remote opportunities using `job_work_from_home = TRUE`.
- Excluded postings without an annual salary figure.
- Joined job postings with the skills tables.
- Calculated the average annual salary and demand count for each skill.
- Included skills appearing in more than 10 job-skill associations.
- Ranked skills primarily by average salary, with demand count as a secondary ranking.

```
SELECT 
    skills_dim.skill_id,
    skills_dim.skills,
    COUNT(skills_job_dim.job_id) AS demand_count,
    Round(AVG(salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' 
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = TRUE
GROUP BY
    skills_dim.skill_id
HAVING
    COUNT(skills_job_dim.job_id) > 10
ORDER BY
    avg_salary DESC,
    demand_count DESC
LIMIT 25;
```
### SQL Script

[View Analysis 5 SQL Script](5_optimal_skills.sql)

### Query Output

![Optimal Skills for Remote Data Analyst Jobs](project_sql/images/analysis_5_output.png)
