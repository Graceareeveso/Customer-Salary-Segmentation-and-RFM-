# Customer-Salary-Segmentation-and-RFM-
This project identifies student customers transitioning into the workforce by analysing salary inflows and applying an RFM model. Using SQL, salary activity over 12 months is extracted, scored, and segmented to highlight high-value customers for targeted financial products.
# Customer Salary Segmentation and RFM Intelligence for Banking Operations

# Customer Salary Segmentation and RFM Intelligence for Banking Operations

## Table of Contents
- Project Overview
- Problem Statement
- Data Sources
- Tools and Skills
- Data Preparation
- Data Analysis
- Results / Insights
  - Salary Identification & Extraction
  - RFM Scoring & Customer Value Assessment
  - Tier Categorisation
  - Salary Band Grouping
  - Stored Procedure Automation
- Recommendations
- Limitations
- Visuals

---

## Project Overview
This case study examines how SQL-driven segmentation can identify student customers who have started receiving salary credits and group them into value tiers using RFM scoring.  
The dataset includes 10,000 customer records and 283,041 transactions, processed through stored procedures, salary extraction rules, and scoring logic.  
The goal is to detect early-career earners, measure their income behaviour, and segment them for personalised banking products.

## Problem Statement
Large volumes of unstructured transactions make it difficult to identify which student customers are transitioning into full-time employment.  
A structured approach is required to isolate salary inflows, measure their frequency and value, and assign tiers based on customer potential.

Guiding questions:
- Which student customers received salary credits in the past 12 months?
- How frequent and recent are their salary inflows?
- What average salary amounts do these customers receive?
- Which customer segments show the strongest potential for tailored banking products?

## Data Sources
- Customer dataset (10,000 records)  
  - CustomerID  
  - Name  
  - EmploymentStatus  
  - AccountType  
- Transaction dataset (283,041 records)  
  - CustomerID  
  - TransactionDate  
  - Amount  
  - Description  
  - TransactionType (Credit/Debit)

## Tools and Skills
- SQL Server stored procedures  
- Window functions and aggregations  
- RFM scoring logic  
- Data cleansing and segmentation workflows  

Repository references:
- SQL Scripts: /SQL/project_queries.sql  
- Power BI File: /PowerBI/Report.pbix  
- Images: /images/

## Data Preparation
The preparation phase included:
- Importing customer and transaction tables
- Filtering student accounts
- Extracting credit transactions containing the keyword "Salary"
- Restricting records to the most recent 12 months
- Creating fields for Recency, Frequency, and Monetary calculations
- Normalising salary amounts into defined scoring brackets
- Preparing tier-level labels and salary bands

Example salary-filtering query:
SELECT *  
FROM Transactions  
WHERE TransactionType = 'Credit'  
AND Description LIKE '%Salary%';

---

## Data Analysis
The analysis was structured around SQL-driven logic that progressed from salary detection through to segmentation and automated scoring.

### Salary Identification and Transaction Extraction
Student customers with genuine salary activity were isolated using joins between the customer and transaction tables.  
Filters ensured accuracy by:
- Selecting only Credit transactions
- Matching descriptions containing the keyword "Salary"
- Restricting records to a 12-month activity window

This formed the core dataset used for RFM scoring and segmentation.

### RFM Scoring and Value Assessment
RFM metrics were calculated directly in SQL:
• Recency measured months since the most recent salary credit  
• Frequency counted how often salary payments occurred within 12 months  
• Monetary captured the average value of these salary credits  

Only customers with Monetary > 200,000 were included.  
Scores were assigned using fixed brackets and normalised into a percentage score for cross-customer comparison.

### Customer Tier Categorisation
The normalised RFM percentage allowed customers to be grouped into four value tiers:

• **Tier 1 (≥80%)**  
• **Tier 2 (60–80%)**  
• **Tier 3 (50–60%)**  
• **Tier 4 (<50%)**

These tiers represented overall customer stability, income strength, and engagement potential.

### Salary Band Grouping
Customers were also grouped by average salary value using four bands:
• Above 600k  
• 400k–600k  
• 300k–400k  
• 200k–300k  

These ranges support income-aligned product targeting and risk assessment.

### Stored Procedure Automation
All segmentation rules were consolidated into a stored procedure (`GetCustomerSegment`), enabling:
- Dynamic filtering by Employment Status  
- Adjustable reference periods  
- Flexible keyword matching for salary identification  
- Full reusability for future segmentation cycles

---

## Results / Insights

### Salary Identification and Transaction Extraction
- Salary-receiving student customers were accurately identified using credit-only and keyword-driven filtering.  
- The 12-month date window ensured a relevant and current view of income behaviour.

### RFM Scoring and Customer Value Assessment
- Recency, Frequency, and Monetary metrics captured behavioural stability and earning consistency.  
- Monetary values above 200k aligned strongly with higher earning potential.  
- Normalised RFM scores enabled straightforward benchmarking and comparison.

### Customer Tier Categorisation
Tier classification created a structured hierarchy of customer value:
• Tier 1 — Strongest performers with consistent and high-value salary inflows  
• Tier 2 — Reliable early-career earners showing steady income patterns  
• Tier 3 — Broad mid-segment with moderate behaviour stability  
• Tier 4 — Customers with inconsistent salary activity or lower financial resilience  

### Salary Band Grouping
- Salary banding created clear product-fit alignment.  
- Upper bands (400k+) indicate higher eligibility for premium products.  
- Lower bands highlight opportunities for targeted financial support and education.

### Stored Procedure Automation
- The process became fully repeatable without query rewrites.  
- The stored procedure supports new data, different employment categories, and updated logic as needed.

---

## Recommendations

### Tier-Level Recommendations
- **Tier 1:** Prioritise for premium banking products, investment tools, and personalised financial planning.  
- **Tier 2:** Offer early-career products such as salary-advance options, starter credit products, and referral incentives.  
- **Tier 3:** Increase engagement through financial-education content, onboarding support, and targeted awareness campaigns.  
- **Tier 4:** Provide budgeting tools, financial guidance, and affordable loan structures to support stability and reduce churn.

### Operational Recommendations
- Use salary bands to personalise product limits, credit thresholds, and service tiers.  
- Track Recency and Frequency monthly to detect decreases in salary stability.  
- Extend segmentation logic to incorporate debit patterns for a holistic financial profile.  
- Integrate segmentation outputs into CRM workflows to automate campaign targeting and prioritisation.  

---

## Conclusion
This SQL-driven segmentation framework provides a structured, repeatable, and data-centric approach to understanding student customers transitioning into the workforce.  
By combining accurate salary identification with RFM scoring and tiered categorisation, the model highlights high-value customers, supports personalised financial product delivery, and enhances long-term engagement opportunities.  
The stored-procedure-based design ensures scalability, consistency, and ongoing usability across future segmentation cycles.


## Limitations
- Relies on keyword “Salary”, which may miss mislabeled income entries  
- Assumes consistent salary payment patterns across customers  
- Does not include employer-level validation  
- Tier logic depends on salary visibility within the 12-month window  

---

## Visuals
- /images/page1.png  
- /images/page2.png  
- /images/page3.png  





---





