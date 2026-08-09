

### 1\. Project Overview & Business Challenge

  * **Context**: In the highly competitive Over-The-Top (OTT) streaming landscape (e.g., Netflix, Hotstar, Prime), retaining subscribers is vital for survival.
  * **Objective**: Act as a Data Analyst to identify high-risk subscribers using multi-dimensional datasets covering demographics, subscription tiers, and support escalations.
  * **Value**: This project delivers a business solution rather than a simple coding exercise, making it portfolio-ready for E-commerce, SaaS, Fintech, and Adtech industries.

### 2\. Core Tech Stack

  * **Languages & Integration**: Python integrated with SQL (using `sqlite3`).
  * **Libraries**: `numpy`, `pandas` for data engineering, and `matplotlib`, `seaborn` for data visualization.
  * **Core Skills**: Performance engineering (data cleaning, feature engineering, analytics), behavioral visualization, and writing actionable business insights.

### 3\. Project Roadmap & Milestones

  * **Relational Data Extraction**: Connecting Python to SQL databases (`sqlite3` and `pandas`) to pull multi-table datasets via SQL queries.
  * **Data Cleaning**: Using `numpy` and `pandas` to manage data types, rename and select specific columns, perform quality checks (QCs), and handle missing or null values.
  * **Feature Engineering**: Creating new calculated columns, performing data transformations, applying filters, and calculating metrics like tenure, churn rates, and customer aging.
  * **Data Analysis & EDA**: Leveraging `numpy` and `pandas` for aggregations, group-by operations, and pivot tables.
  * **Visualization & Reporting**: Creating behavioral visualizations with `matplotlib` and `seaborn`, and translating technical findings into executive PowerPoint presentations containing key insights, next steps, and resume-impact points.

### 4\. Churn Definition by Business

  * **Core Concept**: Churn analysis investigates why customers stop doing business with a company by evaluating three core pillars: **Who** left/will leave, **Why** they behaved that way, and **When** they hit the "danger zone" to leave.
  * **Industry Variations**:
      * *SaaS*: Subscription canceled.
      * *E-commerce*: No purchase within 90 days.
      * *Adtech*: Using the service/app within a 90-120 day window.
      * *Streaming*: Membership status becomes inactive.
      * *Telecom*: Account terminated.
      * *Banking*: No transactions for a designated number of months ($X$ months).

### 5\. Relational Database Schema

The `customer_churn` database consists of three relational tables:

  * **`db_customer`**: Contains demographic details: `customerid`, `name`, `country`, `State`, `gender`, `dob` (date of birth), `interests`, and `pincode`.
  * **`db_subscription`**: Tracks transactional variables: `customerid`, `renewal_date`, `subscription_start_date`, `subscription_type`, `plan_type`, `contract_type`, `cancellation_date`, `cancellation_reason`, `monthly_charges`, `cltv` (Customer Lifetime Value), and `churn_score`.
  * **`db_support`**: Logs customer service interactions: `customerid`, `complaint_date`, `Escalations`, and `csat score`.

### 6\. Core KPIs and Calculated Metrics

The project tracks over 20 key performance indicators (KPIs), using specific mathematical formulations:

Here are the concise and precise definitions for the Core KPIs and Calculated Metrics, optimized for a Markdown file:

  * **Churn Rate**: Percentage of total customers lost.
  * **Churn by Plan Type**: Churn rate tracked across specific plan tiers (Basic, Standard, Premium).
  * **Churn by State**: Churn rate analyzed by geographic location (country and state).
  * **Retention Rate**: Percentage of customers successfully retained.
  * **ARPU**: Average monthly revenue generated per active subscriber.
  * **Average Customer Tenure**: Average lifespan of a customer subscription from start date to cancellation or present day.
  * **Revenue at Risk**: Total monthly revenue from active accounts with a high risk of leaving (churn score \> 70).
  * **Escalation Rate**: Percentage of customer support complaints that are escalated.
  * **Avg Complaints per Customer**: Average number of service complaints logged per unique user.
  * **Correlation (Escalations → Churn)**: A comparison showing how customer churn rates differ between accounts with escalated complaints versus those without.


### 7\. Key Analytics Insights

  * **High-Level Rates**: The overall dataset shows a **28.6% Churn Rate** and a **71.4% Retention Rate**.
  * **Contract Disparity**: Monthly contract subscribers churn at a massive **55.6%**, which is roughly 6.7 times higher than the **8.3%** churn rate seen in annual contracts.
  * **Revenue Impact**: Total revenue stands at Rs 395, with an ARPU of Rs 18.8. Churn accounts for an **18% total revenue loss** (Rs 74 revenue loss; Rs 2,047 in lost CLTV).
  * **Subscription & Geo Insights**: Most churn occurs within the **Basic plan** tier (limiting severe revenue impacts). The highest volume of churn clustered in **September 2024**, with **Karnataka** emerging as the most heavily impacted state.
  * **Tenure**: The average customer lifespan is **1,451 days**.

### 8\. Strategic Action Items

  * **Investigate Regional Anomalies**: Research local anomalies in Karnataka during September 2024 to see if there were price increases, tech bugs, or spikes in user complaints.
  * **Competitive Intelligence**: Analyze market competitors since data shows users are jumping to competing platforms.
  * **Proactive Retention**: Build a priority queue targeting "High" and "Medium" risk tiers based on their remaining Lifetime Value (LTV). Proactively resolve their complaint requests through email, SMS, and direct calls.

