# 🏢 Morshedy Group – Real Estate Collections Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-Data%20Source-217346?logo=microsoft-excel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Analytics-4472C4)
![Project](https://img.shields.io/badge/ROUTE-Graduation%20Project-orange)

An interactive Power BI dashboard designed to analyze real estate sales, installment collections, outstanding balances, and project performance across 8 Morshedy Group compounds.

---

## 📌 Project Overview

The **Morshedy Group – Real Estate Collections Dashboard** is a graduation project developed as part of the Data Analysis Diploma at ROUTE.

The project focuses on analyzing sales and installment collection performance across eight real estate compounds, transforming raw Excel data into meaningful business insights.

The dashboard provides a comprehensive view of unit sales, invoiced amounts, collected payments, outstanding balances, and the relationship between customer payment progress and engineering completion.

The main goal is to help stakeholders monitor project performance, compare compounds, and identify areas that require business attention.

---

## 🎯 Business Questions

The dashboard was designed to answer the following questions:

1. How many units have been sold, and what is the sold percentage for each compound?
2. What are the total invoiced, collected, and outstanding amounts?
3. How is the outstanding balance distributed between bank-financed and cash customers?
4. How does collection performance vary across installments P1 to P7?
5. How do collections and outstanding balances compare between OLD and NEW periods?
6. Is customer payment progress aligned with engineering completion?

---

## 📊 KPIs & Metrics

The dashboard tracks the following key performance indicators:

| KPI | Description |
|---|---|
| Total Units | Total adopted units across the projects |
| Sold Units | Number of units sold |
| Sold % | Percentage of adopted units sold |
| Invoiced Amount | Total invoiced value |
| Amount Collected | Total payments collected |
| Outstanding Balance | Remaining unpaid installments |
| Bank Outstanding | Outstanding balance for bank-financed customers |
| Cash Outstanding | Outstanding balance for cash customers |
| Collection Rate | Collected amount as a percentage of invoiced amount |
| Engineering Completion % | Project engineering progress |
| Payment Completion % | Customer payment progress |

### Key Portfolio Results

| Metric | Result |
|---|---:|
| Projects | 8 |
| Adopted Units | 73,943 |
| Sold Units | 3,088 |
| Sold Percentage | 4.18% |
| Invoiced Amount | 13.88B |
| Collected Amount | 13.09B |
| Outstanding Balance | 791.01M |

### Outstanding Balance Breakdown

| Segment | Amount |
|---|---:|
| Bank | 521.88M |
| Cash | 269.13M |

---

## 🧩 Data Model

The project uses a **Galaxy Schema** with two fact tables sharing common dimensions.

### Fact Tables

- **Fact_Sales:** Stores unit-level sales information, including unit price, total due installments, total paid installments, engineering completion, customer, bank, and project keys.
- **Fact_Payments:** Stores installment-level information, including installment amount, paid amount, payment status, installment percentage, and installment number.

### Dimension Tables

- **Project Dim:** Project information and adopted total units.
- **Customer Dim:** Customer identification and names.
- **Bank Dim:** Standardized bank information.
- **Units Dim:** Unit numbers, codes, and unique unit keys.
- **Date Dim:** Date-based analysis.
- **Installment Dim:** Installment sequence.

### Helper Tables

Additional disconnected tables support date comparisons and custom DAX calculations.

### Model Structure

```mermaid
flowchart TD
    P[Project Dim]
    C[Customer Dim]
    B[Bank Dim]
    U[Units Dim]
    D[Date Dim]
    I[Installment Dim]

    FS[Fact_Sales]
    FP[Fact_Payments]

    P --> FS
    P --> FP
    C --> FS
    C --> FP
    B --> FS
    B --> FP
    U --> FS
    U --> FP
    D --> FP
    I --> FP
```

The two fact tables were kept separate because they have different levels of granularity. This prevents unit-level sales values from being duplicated across installment records.

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| **Power BI** | Dashboard development and visualization |
| **Power Query** | Data cleaning and transformation |
| **DAX** | Measures and business calculations |
| **Microsoft Excel** | Source data |
| **HTML & CSS** | Custom dashboard interfaces |
| **Synoptic Panel** | Custom interactive visual representation |
| **GitHub** | Project documentation and asset management |

---

## 🖼️ Dashboard Screenshots

### 1. Landing Page

An introductory experience designed to present the project and its eight real estate compounds.

![Landing Intro](Dashboard%20Previews/Landing%20Intro.png)

![Landing Page](Dashboard%20Previews/Landing%20Page.png)

### 2. Global Summary

A management-level overview presenting the main portfolio KPIs and comparing sales and collection performance across projects.

![Global Summary](Dashboard%20Previews/Global%20Summary.png)

### 3. Collection by Date Summary

A date-based analysis comparing OLD and NEW collection activity using selected Start Date and End Date values.

![Collection by Date Summary](Dashboard%20Previews/collection%20by%20date%20summary.png)

### 4. Project-Level Analysis

Detailed views provide insights into the performance of individual compounds.

**Crystal Plaza Maadi**

![Crystal Plaza Maadi](Dashboard%20Previews/Crystal%20Plaza%20Maadi%20Compound.png)

**Degla Landmark**

![Degla Landmark](Dashboard%20Previews/Degla%20Landmark.png)

**Degla Palms – 6 October**

![Degla Palms](Dashboard%20Previews/Degla%20Palms%206%20October%20Compound.png)

**Lake Front 6**

![Lake Front 6](Dashboard%20Previews/Lake%20Front%206.png)

**One Kattameya Compound – Overall**

![One Kattameya Overall](Dashboard%20Previews/One%20Kattameya%20Compound%20Overall.png)

**One Kattameya Compound – Bank**

![One Kattameya Bank](Dashboard%20Previews/One%20Kattameya%20Compound%20Bank.png)

**One Kattameya Compound – Cash**

![One Kattameya Cash](Dashboard%20Previews/One%20Kattameya%20Compound%20Cash.png)

**One Kattameya Compound – Bank Wise**

![One Kattameya Bank Wise](Dashboard%20Previews/One%20Kattameya%20Compound%20Bank%20wise.png)

**Rihana Rayhanna Avenue**

![Rihana Rayhanna Avenue](Dashboard%20Previews/Rihana%20Rayhanna%20Avenue.png)

**Skyline Katamya Compound**

![Skyline Katamya](Dashboard%20Previews/Skyline%20Katamya%20Compound.png)

**Zahra North Coast**

![Zahra North Coast](Dashboard%20Previews/Zahra%20North%20Coast.png)

---

## 💡 Key Insights

- The portfolio contains **73,943 adopted units**, with **3,088 sold units**, representing a sold percentage of **4.18%**.
- Total invoiced amount reached **13.88B**, while collections reached **13.09B**.
- The outstanding balance stands at **791.01M**, split between bank-financed and cash customers.
- Rihana Rayhanna Avenue recorded the highest sold percentage at **51.07%**, followed by Crystal Plaza Maadi at **49.92%**.
- Zahra North Coast and Degla Palms recorded the lowest sold percentages.
- Skyline Katamya and Degla Landmark recorded the highest outstanding balances.
- Overall collection performance is strong, while increasing sales volume remains a key business challenge.

---

## 👤 Author

**Mohamed Gamal**

Data Analyst | Power BI | SQL | Excel | DAX | Data Visualization

- **GitHub:** [mohamedGamal4384](https://github.com/mohamedGamal4384)
- **LinkedIn:** [Mohamed Gamal](https://www.linkedin.com/in/mohamed-gamal-95ba65215/)
