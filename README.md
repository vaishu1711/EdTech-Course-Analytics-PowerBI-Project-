# EdTech-Course-Analytics-PowerBI-Project-
An end-to-end Business Intelligence project analyzing 3,000 EdTech courses across 11 categories to help an EdTech startup identify high-engagement segments, top instructors, and optimal content strategies for their recorded lecture catalog.
# Business Problem
•	Which course categories and types drive the highest learner engagement?
•	Who are the top-performing instructors to partner with?
•	How does course duration affect viewership?
•	What is the optimal subtitle strategy for accessibility?
•	Which languages should be prioritized for new course development?

# Dataset Description
| Column | Description | Type |
|----------|-------------|------|
| CourseID | Unique course identifier | Text |
| Title | Course title | Text |
| Category | Main course category (11 categories) | Text |
| Sub-Category | Sub-category within main category | Text |
| Course Type | Course / Specialization / Professional Certificate | Text |
| Duration | Original duration field (months/flexible) | Text |
| Duration in Hours | Converted numeric duration | Numeric |
| Rating | Average learner rating (out of 5) | Decimal |
| Number of viewers | Total viewers per course | Numeric |
| Language | Course language | Text |
| Subtitle Language | Available subtitle languages | Text |
| Instructors | Instructor name(s) | Text |
| Instructors Rating | Instructor-level rating | Decimal |

# Tools and Technologies
•	Microsoft Power BI Desktop — Dashboard development and visualization
•	Power Query (M Language) — Data ingestion, cleaning, and transformation
•	DAX (Data Analysis Expressions) — Custom KPI measures and calculated columns
•	Excel / CSV — Source data format

# Data Cleaning Steps
1.	Removed duplicate CourseID entries to ensure unique course-level analysis
2.	Handled null and blank values in Rating, Language, and Subtitle Language fields
3.	Standardized Category and Sub-Category text fields (trimmed whitespace, corrected casing)
4.	Validated Rating column to be within 0-5 range; flagged outliers
5.	Split multi-value Subtitle Language field for count-based analysis

# Data Transformation Steps
•	Created Duration in Hours calculated column using DAX: IF duration contains 'month' → multiply by 60; IF 'flexible' → assign 200 hours
•	Created Instructors Ranking measure using RANKX() partitioned by Category and Sub-Category
•	Created Number of Available Subtitle Languages column by counting delimited language values
•	Created Top 5 Category filter using RANKX on Average Number of Viewers

# 📊 DAX Measures Created

The following DAX measures were created to calculate key performance indicators, rankings, and analytical metrics required for the EdTech business analysis.
| Measure Name | Description |
|--------------|-------------|
| Total Courses | `COUNT(CourseID)` — Calculates the total number of unique courses available on the platform |
| Avg Rating | `AVERAGE(Rating)` — Calculates the overall average rating of courses |
| Total Views | `SUM(Number of viewers)` — Calculates the total number of views generated across all courses |
| Avg Views | `AVERAGE(Number of viewers)` — Calculates the average views received per course |
| Duration in Hours | Converts course duration into hours using logic: If duration contains **month** → Months × 60 hours; If duration contains **flexible** → 200 hours |
| Instructor Rank | Uses `RANKX(ALL(Instructors), Avg Rating, , DESC)` to rank instructors based on average ratings within categories |
| Top 5 Category Flag | Uses `RANKX` on average views to identify and filter the top 5 performing categories |
| Subtitle Language Count | Calculates the number of available subtitle languages by counting delimiters and adding 1 for each course |

# Dashboard Pages Description
•	HomePage — Project title and navigation hub
•	Q1 — KPI Card: Total number of courses (3K)
•	Q2 — KPI Card: Average course rating (4.66)
•	Q3 — KPI Cards: Total views (8M) and Average views (3.17K)
•	Q4 — Bar charts: Course type distribution by total and average viewers; Category matrix slicer
•	Q5 — Matrix table: Avg views by Category > Sub-Category > Language with expand/collapse
•	Q6 — Pie chart: Course count distribution by category (language distribution context)
•	Q7 — Ranked table: Top 5 categories by avg viewers with RANKX-based ordering
•	Q8 — Area chart: Sum of viewers by number of available subtitle languages
•	Q9 — Static table: Top 3 instructors per category/sub-category by avg rating
•	Q10 — Area chart: Viewer count distribution by course duration in hours
•	Conclusion — Business Insights & Recommendations summary page

# Key Insights
•	Data Science: Highest avg viewership at 6,120 per course (Rank #1)
•	Specializations generate 56% higher avg views than standard Courses
•	Business category has the most courses (838, 32%) but lower per-course engagement than tech categories
•	Subtitle availability peaks at ~10 languages for maximum viewer engagement
•	Top instructor rating: 4.90 in Computer Science-related categories
•	Platform avg rating: 4.66/5.0 — indicating high overall content quality
•	Course duration sweet spot: 200-400 hours for maximum engagement

# Business Recommendations
•	Invest heavily in Data Science, Computer Science, and IT course production
•	Develop Specialization tracks as premium, high-engagement offerings
•	Engage instructors rated 4.80+ through an Instructor Excellence Program
•	Target 8-12 subtitle languages per course as the optimal accessibility strategy
•	Design courses in the 60-200 hour duration range for optimal learner commitment
•	Rationalize Business category to remove low-engagement courses

# Future Improvements
•	Integrate live data via API connection to edX, Coursera, or Udemy datasets
•	Add time-series analysis to track rating and viewership trends over time
•	Build learner segmentation model using clustering techniques
•	Add revenue estimation layer correlating views with hypothetical pricing data
•	Create mobile-optimized dashboard layout for executive reporting
•	Implement Row-Level Security (RLS) for instructor-specific self-service reports

 


