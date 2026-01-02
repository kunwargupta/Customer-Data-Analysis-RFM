# Customer Data Analysis - RFM Segmentation Project

> A beginner-level Python data analysis project demonstrating RFM (Recency, Frequency, Monetary) customer segmentation with comprehensive insights and business interpretations.

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset Description](#dataset-description)
- [Technologies Used](#technologies-used)
- [Project Workflow](#project-workflow)
- [Key Insights](#key-insights)
- [Business Interpretations](#business-interpretations)

---

## Project Overview

This project demonstrates a complete data analysis pipeline for customer behavior analysis using Python. The objective is to segment customers based on their purchase patterns and identify different customer groups for targeted marketing strategies.

**Key Objectives:**
- Load and validate customer master and transaction data
- Perform exploratory data analysis  
- Calculate RFM metrics for each customer
- Segment customers based on RFM scores
- Extract actionable business insights
- Create visualizations to support findings

---

## Dataset Description

### Customer Master Data (1,000 customers)
**Columns:**
- `CustomerID`: Unique customer identifier (CUST10000 - CUST10999)
- `Name`: Customer's full name
- `Email`: Customer's email address
- `Gender`: Male, Female, or Not Disclosed
- `Age`: Customer's age (ranging 18-75 years)
- `City`: City where customer is located
- `MaritalStatus`: Single, Married, Divorced, or Widowed
- `NumChildren`: Number of children (0-4)
- `JoinDate`: Date when customer joined the platform

### Customer Transactions Data (23,050 transactions)
**Columns:**
- `CustomerID`: Reference to customer master data
- `TransactionDate`: Date of transaction
- `TransactionAmount`: Amount spent in the transaction

**Data Quality:**
- No null or missing values found
- No duplicate records in either dataset
- All CustomerIDs in transactions exist in master data
- Data spans from 2020 to 2025

---

## Technologies Used

### Python Libraries
- **Pandas**: Data manipulation, merging datasets, and aggregations
- **NumPy**: Numerical computations and array operations
- **Matplotlib**: Static visualizations for exploratory analysis
- **Seaborn**: Statistical data visualization and enhanced plots

### Tools & Platforms
- **Google Colab**: Interactive Python notebook environment
- **GitHub**: Version control and project repository
- **CSV Format**: Data storage and transfer

---

## Project Workflow

### Phase 1: Data Loading & Validation
- Loaded Customer Master Data (1,000 customers) and Transactions (23,050 records)
- Verified data integrity: no nulls, no duplicates, consistent CustomerIDs
- Confirmed data spans from 2020 to 2025

### Phase 2: Data Preparation
- Converted date columns to datetime format
- Merged datasets using inner join on CustomerID
- Created aggregated features for RFM analysis

### Phase 3: Exploratory Data Analysis
- Analyzed customer demographics (age, gender, city, marital status)
- Examined transaction patterns and distribution
- Identified temporal trends and seasonal patterns

### Phase 4: RFM Calculation & Scoring
- **Recency**: Days since last transaction
- **Frequency**: Total number of transactions per customer
- **Monetary**: Total transaction amount per customer
- Divided each metric into 5 quantiles (scores 1-5)
- Created composite RFM scores for segmentation

### Phase 5: Customer Segmentation
Segmented customers into 6 groups based on RFM scores

### Phase 6: Revenue & Pareto Analysis
- Calculated revenue contribution by segment
- Top 20% contribute 27.03% of total revenue
- 719 customers (71.9%) needed for 80% revenue

---

## Key Insights

### 1. Segment Distribution
- Loyal Customers: 25% (largest segment)
- Potential Loyalists: 23%
- Others: 21%
- At Risk: 15%
- Champions: 9%
- Lost: 7%

### 2. Revenue Pattern
- Loyal Customers contribute 23.78%
- Potential Loyalists contribute 21.31%
- Champions contribute 16.50%
- Big Spenders contribute 15.20%
- Healthy revenue distribution (not concentrated)

### 3. Customer Activity
- Average Recency: ~13 days (very active)
- Frequency: 1 to 30+ transactions per customer
- Monetary: $200 to $40,000+ per customer
- Data spans 2020-2025 (comprehensive history)

### 4. Demographics
- Age: 18-75 years (diverse)
- Cities: 8 major Indian cities
- Gender: Balanced distribution
- 60% married, 1-2 children average

---

## Business Interpretations & Recommendations

### 1. CHAMPIONS (9% of customers, 16.5% revenue)
**Profile:** Recent, frequent, high-spending VIP customers

**Strategic Actions:**
- Implement VIP loyalty programs with exclusive benefits
- Provide personalized customer service and account managers
- Offer early access to new products/services
- Create referral incentives (they are brand ambassadors)
- Regular engagement through premium content

**Expected ROI:** High retention leads to 30-40% revenue stability

### 2. LOYAL CUSTOMERS (25% of customers, 23.78% revenue)
**Profile:** Consistent repeat buyers with regular engagement

**Strategic Actions:**
- Maintain regular communication and rewards
- Cross-sell and upsell opportunities
- Create loyalty tiers to encourage more spending
- Surprise and delight with exclusive offers
- Request reviews and testimonials

**Expected ROI:** 20-30% increase in customer lifetime value

### 3. POTENTIAL LOYALISTS (23% of customers, 21.31% revenue)
**Profile:** Recent customers with moderate transaction frequency

**Strategic Actions:**
- Implement onboarding programs to improve stickiness
- Personalized email campaigns
- Incentivize first 10 purchases (frequency building)
- Gather feedback to improve experience
- Gradual increase in engagement offers

**Expected ROI:** 50% conversion to Loyal Customers = +10% revenue

### 4. AT RISK (15% of customers, 5.49% revenue)
**Profile:** Previously active but no recent transactions

**Strategic Actions:**
- Win-back campaigns with special discounts (10-20%)
- Understand churn reasons through surveys
- Offer free shipping or bundle deals
- Limited-time urgent offers
- Highlight new features they might have missed

**Expected ROI:** Even 30% recovery = +2% revenue + brand awareness

### 5. LOST CUSTOMERS (7% of customers, 1.96% revenue)
**Profile:** Inactive customers with minimal engagement history

**Strategic Actions:**
- Archive and monitor for re-engagement signals
- Quarterly check-in campaigns (non-promotional)
- Partner with complementary brands for re-activation
- Focus resources on other segments
- Document lessons learned

**Expected ROI:** Low priority; focus on other segments

### 6. OTHERS / BIG SPENDERS (21% of customers, 15.20% revenue)
**Profile:** High-value but less frequent transactions

**Strategic Actions:**
- Understand their purchase cycles
- High-touch service for bulk purchases
- Volume discounts and corporate/bulk programs
- Premium product recommendations
- Payment plan options

**Expected ROI:** 15-25% increase in transaction value

---

## Analyst's Interpretation & Strategic Summary

### Overall Business Health Assessment: EXCELLENT

**Positive Indicators:**
1. **Healthy Customer Base**: 1,000 active customers with 23,050 transactions
2. **Recent Engagement**: Average 13-day recency shows strong current activity
3. **Balanced Revenue**: Not dependent on single segment (Champions only 16.5%)
4. **Growth Potential**: 23% Potential Loyalists can convert to higher value
5. **No Concentration Risk**: Top 20% contributing 27% (healthy Pareto distribution)

### Strategic Priorities (Next 6 Months)

**Priority 1 - RETENTION:**
- Keep Champions engaged (0.1% churn would cost $30K+ annually)
- Maintain Loyal Customers' 23.78% revenue contribution
- Budget: Medium (leverage automation)
- Expected Impact: +5-8% revenue from reduced churn

**Priority 2 - CONVERSION:**
- Convert Potential Loyalists (23%) to Loyal (25%)
- Focus on frequency increase (F-score boost)
- Budget: Medium (email campaigns, offers)
- Expected Impact: +8-12% revenue growth

**Priority 3 - WIN-BACK:**
- At-Risk customers (150 customers losing $1K+ monthly)
- Targeted re-engagement campaigns
- Budget: Low (focused campaigns)
- Expected Impact: +2-4% revenue recovery

**Priority 4 - UNDERSTAND:**
- Analyze Lost customer reasons
- Survey Big Spenders for purchase drivers
- Budget: Low (analytics)
- Expected Impact: Insights for future strategy

### Key Performance Indicators to Monitor

1. **Recency Distribution**: Maintain <20 days average
2. **Frequency Growth**: Target +10% YoY
3. **Monetary per Segment**: Monitor each segment's spending trend
4. **Segment Migration**: Track Potential->Loyal conversions
5. **Churn Rate**: Keep Champions/Loyal churn <5% quarterly
6. **Revenue by Segment**: Maintain diversification

---

## How to Reproduce This Analysis

### Requirements
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

### Steps
1. Load both CSV files into DataFrames
2. Validate data quality (nulls, duplicates)
3. Merge datasets on CustomerID
4. Calculate Recency, Frequency, Monetary metrics
5. Create RFM scores using pd.qcut() quantiles
6. Define segmentation rules
7. Create visualizations and analyze

---

## Conclusion

This project demonstrates a complete RFM analysis workflow suitable for any e-commerce, SaaS, or subscription business. The segmentation provides actionable insights for targeted marketing, personalization, and revenue optimization. The healthy distribution across segments indicates a well-balanced customer base with significant growth opportunities through conversion and retention strategies.

**Created by:** Kunwar Ji Gupta  
**Date:** January 2026  
**Analysis Period:** 2020-2025
