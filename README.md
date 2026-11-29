# 🏢 Morshedy Group – Real Estate Collections Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-Data%20Source-217346?logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-5A5A5A)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-4472C4)
![Project](https://img.shields.io/badge/ROUTE-Graduation%20Project-orange)

**An end-to-end Power BI analytics solution for monitoring real estate sales, installment collections, outstanding balances, and engineering progress across eight Morshedy Group compounds.**

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Business Questions](#-business-questions)
- [Tech Stack](#-tech-stack)
- [Data Sources](#-data-sources)
- [Data Preparation – Power Query](#-data-preparation--power-query)
- [Data Model](#-data-model)
- [Key DAX Measures](#-key-dax-measures)
- [Dashboard Pages](#-dashboard-pages)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [Challenges and Lessons](#-challenges-and-lessons)
- [How to Run](#-how-to-run)
- [Repository Structure](#-repository-structure)
- [Author](#-author)
- [License](#-license)

---

## 📌 Overview

The **Morshedy Group – Real Estate Collections Dashboard** is a graduation project developed as part of the Data Analysis Diploma at **ROUTE**.

The project analyzes unit sales, installment collections, outstanding balances, and payment progress across **eight real estate compounds** belonging to Morshedy Group.

The main objective is to transform raw Excel data into an interactive analytical solution that helps stakeholders monitor commercial performance, evaluate collection efficiency, compare projects, and identify potential gaps between customer payments and engineering completion.

The dashboard combines Power BI data modeling, Power Query transformations, DAX calculations, and custom HTML/CSS components to deliver an interactive and visually structured reporting experience.

### Project Scope

- 8 real estate compounds.
- Unit sales and sales performance.
- Invoiced, collected, and outstanding amounts.
- Bank-financed vs. cash outstanding balances.
- Installment-level collection analysis (P1–P7).
- OLD vs. NEW collection analysis based on a selected date range.
- Engineering completion vs. payment completion.

---

## 🎯 Business Questions

The dashboard was designed to answer the following business questions:

1. How many units have been sold, and what is the sold percentage for each project?
2. How much has been invoiced, collected, and remains outstanding?
3. How is the outstanding balance distributed between bank-financed and cash customers?
4. How does collection performance vary across installments P1 to P7?
5. How much was collected and remains outstanding before and after a selected cutoff date?
6. Is customer payment progress aligned with engineering completion?

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Dashboard development and visualization |
| **Power Query** | Data cleaning, transformation, and ETL |
| **DAX** | Business calculations and analytical measures |
| **Excel** | Original data sources |
| **Data Modeling** | Galaxy schema with shared dimensions |
| **HTML & CSS** | Custom dashboard UI components |
| **GitHub** | Version control and project documentation |

---

## 📂 Data Sources

The project uses two Excel workbooks:

### 1. Project-Level Sales and Installment Data

Contains eight worksheets, one for each compound, with a consistent business structure and Arabic column headers.

The data includes:

- Customer name and ID.
- Unit number and code.
- Unit price.
- Engineering completion percentage.
- Percentage of completion (POC).
- Payment schedule percentages.
- Installment amounts and payment statuses (P1–P7).
- Total due and paid installments.
- Bank information.
- Sales contract date and number.

Each worksheet also contains three control rows:

- Summary Total.
- Paid Installments.
- Remaining Installments.

These rows were separated from the actual customer records and retained for reconciliation and auditing.

### 2. Project Reference Data

A separate Excel workbook containing eight project records, including:

- Project name in Arabic.
- Adopted total units for each compound.
- Project-level reference information.

### Geographic Coverage

The projects are located across three governorates:

- Cairo.
- Giza.
- Alexandria.

---

## 🧹 Data Preparation – Power Query

A structured ETL process was implemented to prepare the source data for reliable analysis.

### Key Transformation Steps

1. **Appending Worksheets:** Combined the eight project worksheets after aligning inconsistent column headers.
2. **Project Identification:** Added a Project column and created Project Keys linked to the Project dimension.
3. **Control Row Separation:** Removed the three control rows from customer-level records to prevent double counting, while retaining them in a separate audit table.
4. **Data Cleaning:** Removed blank and null records.
5. **Bank Standardization:** Standardized duplicated bank names and created a Bank Key to ensure accurate bank-versus-cash classification.
6. **Unit Key Creation:** Created a unique Unit Key using Project and Unit Number, since unit numbers can repeat across different compounds.
7. **Installment Unpivoting:** Converted Installment 1 through Installment 7 from columns into rows.
8. **Amount and Status Parsing:** Separated installment amounts from their payment status.
9. **Payment Status Classification:** Applied consistent rules to classify installment records.
10. **Payment Schedule Parsing:** Extracted installment percentages from the payment schedule text.
11. **Date Standardization:** Applied locale-aware date conversion to resolve day/month and month/day inconsistencies.

### Installment Status Rules

| Source Value | Classification |
|---|---|
| Amount + "تم السداد" | Paid |
| Amount only | Overdue |
| "غير مستحقة" | Not Due |

This preparation process created a consistent analytical dataset while preserving the original control information for validation.

---

## 🧩 Data Model

The solution follows a **Galaxy Schema**, using two fact tables with shared dimensions.

This approach was selected because sales and payments have different levels of detail (grain).

### Fact Tables

**Fact_Sales**

Grain: One row per unit.

Contains unit-level information such as:

- Unit price.
- Total due installments.
- Total paid installments.
- Engineering completion percentage.
- POC.
- Bank Key.
- Project Key.
- Customer ID.
- Unit Key.
- Contract date and number.

**Fact_Payments**

Grain: One row per unit per installment, producing up to seven installment records per unit.

Contains:

- Installment amount.
- Paid amount.
- Payment status.
- Is Paid flag.
- Is Overdue flag.
- Installment percentage.
- Installment number.
- Date and related keys.

### Shared Dimensions

- Project Dim – project names, adopted total units, and governorates.
- Bank Dim – standardized bank information.
- Customer Dim – customer attributes.
- Units Dim – unit-level reference information.
- Date Dim – calendar analysis.
- Installment Dim – installment sequence and related attributes.

### Disconnected Helper Tables

- Start Date Table.
- End Date Table.
- Project Geo – project latitude and longitude for geographic visualization.

### Model Design Rationale

The two fact tables were kept separate because they operate at different grains.

Combining them directly would repeat unit-level sales values across the seven installment records, resulting in duplicated figures and incorrect aggregations.

### Simplified Model Diagram

```mermaid
flowchart TD
    P[Project Dim]
    B[Bank Dim]
    C[Customer Dim]
    U[Units Dim]
    D[Date Dim]
    I[Installment Dim]

    FS[Fact_Sales]
    FP[Fact_Payments]

    P --- FS
    P --- FP

    B --- FS
    B --- FP

    C --- FS
    C --- FP

    U --- FS
    U --- FP

    D --- FP
    I --- FP
```

---

## 📐 Key DAX Measures

DAX was used to create reusable business measures and analytical calculations across the report.

### Sales Performance

| Measure | Description |
|---|---|
| `# Units` | Total adopted units across the selected projects |
| `# Sold` | Distinct units sold to customers |
| `Sold %` | Sold units divided by adopted units |

### Financial Performance

| Measure | Description |
|---|---|
| `Outstanding Balance` | Total outstanding installments |
| `Amount Collected` | Total paid installments |
| `Invoiced Amount` | Collected amount plus outstanding balance |
| `Cash Outstanding` | Outstanding balance associated with cash customers |
| `Bank Outstanding` | Outstanding balance excluding cash customers |
| `Collection Rate` | Collected amount as a percentage of invoiced amount |

### Installment Analysis

- Issued Invoices.
- Collected Invoices.
- Outstanding Invoices.
- Outstanding Percentage by Installment.
- Installment-level payment status analysis.

### OLD vs. NEW Analysis

Dynamic date selections are used to compare collection performance across two periods:

- **OLD:** Before the selected Start Date.
- **NEW:** From the selected Start Date through the selected End Date, inclusive.

The report includes:

- Collected OLD / NEW.
- Outstanding OLD / NEW.
- OLD / NEW Rows.

### Engineering vs. Payment Progress

The `Gap` measure compares payment completion with engineering completion:

**Gap = Payment Completion % − Engineering Completion %**

This helps identify whether customer payments are progressing in line with engineering execution.

### Custom UI Measures

HTML-based DAX measures were also developed to generate custom report interfaces, including:

- Landing page.
- Global summary.
- Project-specific pages.
- Collection by date summary.

---

## 📊 Dashboard Pages

The dashboard is organized into a landing experience, a global management overview, a date-based collection analysis, and detailed project-level views.

### 1. Landing Page

An introductory experience featuring a video background and a gallery of the eight compounds, with key sales and outstanding indicators.

**Landing Intro**

![Landing Intro](Dashboard%20Previews/Landing%20Intro.png)

**Landing Page**

![Landing Page](Dashboard%20Previews/Landing%20Page.png)

### 2. Global Summary

Provides a high-level overview of the entire portfolio through KPI cards and a project comparison matrix.

Key indicators include:

- Adopted Units.
- Sold Units and Sold Percentage.
- Invoiced Amount.
- Collected Amount.
- Outstanding Balance.

![Global Summary](Dashboard%20Previews/Global%20Summary.png)

### 3. Collection by Date Summary

Allows users to select a Start Date and End Date to compare OLD and NEW collection activity.

![Collection by Date Summary](Dashboard%20Previews/collection%20by%20date%20summary.png)

### 4. Project-Level Analysis

Each compound has dedicated analytical views, using reusable DAX logic and page-level filters to provide consistent reporting across projects.

#### Crystal Plaza Maadi

![Crystal Plaza Maadi](Dashboard%20Previews/Crystal%20Plaza%20Maadi%20Compound.png)

#### Degla Landmark

![Degla Landmark](Dashboard%20Previews/Degla%20Landmark.png)

#### Degla Palms – 6 October

![Degla Palms](Dashboard%20Previews/Degla%20Palms%206%20October%20Compound.png)

#### Lake Front 6

![Lake Front 6](Dashboard%20Previews/Lake%20Front%206.png)

#### One Kattameya Compound

**Overall**

![One Kattameya Overall](Dashboard%20Previews/One%20Kattameya%20Compound%20Overall.png)

**Bank**

![One Kattameya Bank](Dashboard%20Previews/One%20Kattameya%20Compound%20Bank.png)

**Cash**

![One Kattameya Cash](Dashboard%20Previews/One%20Kattameya%20Compound%20Cash.png)

**Bank-wise Analysis**

![One Kattameya Bank Wise](Dashboard%20Previews/One%20Kattameya%20Compound%20Bank%20wise.png)

#### Rihana Rayhanna Avenue

![Rihana Rayhanna Avenue](Dashboard%20Previews/Rihana%20Rayhanna%20Avenue.png)

#### Skyline Katamya Compound

![Skyline Katamya](Dashboard%20Previews/Skyline%20Katamya%20Compound.png)

#### Zahra North Coast

![Zahra North Coast](Dashboard%20Previews/Zahra%20North%20Coast.png)

## 💡 Key Insights

The analysis revealed several important findings across the eight compounds.

### Portfolio Overview

| KPI | Result |
|---|---:|
| Number of Projects | 8 |
| Adopted Total Units | 73,943 |
| Sold Units | 3,088 |
| Sold Percentage | 4.18% |
| Invoiced Amount | 13.88B |
| Collected Amount | 13.09B |
| Outstanding Balance | 791.01M |

### Outstanding Balance Breakdown

| Customer Segment | Outstanding |
|---|---:|
| Bank | 521.88M |
| Cash | 269.13M |
| **Total** | **791.01M** |

### Project Sales Performance

**Highest Sold Percentages**

| Project | Sold % |
|---|---:|
| Rihana Rayhanna Avenue | 51.07% |
| Crystal Plaza Maadi | 49.92% |

**Lowest Sold Percentages**

| Project | Sold % |
|---|---:|
| Zahra North Coast | 0.08% |
| Degla Palms – 6 October | 1.17% |

### Highest Outstanding Balances

| Project | Outstanding |
|---|---:|
| Skyline Katamya | 197.95M |
| Degla Landmark | 155.20M |

### OLD vs. NEW Collection Analysis

Using the selected date range from **1 July 2026 to 3 August 2026**:

- OLD Units: 3,022.
- NEW Units: 66.

### Main Business Finding

Collection performance is strong relative to the invoiced amount. However, the main challenge is the low overall sales volume, with only 4.18% of adopted units sold.

It is also important to consider that adopted unit counts may include inventory that has not yet been released for sale.

---

## 🚀 Recommendations

Based on the analysis, the following actions could help improve sales performance:

1. **Staged Inventory Release:** Align adopted inventory with actual project release plans to improve sales performance monitoring and avoid treating unreleased units as immediately available inventory.
2. **Pricing Review:** Review pricing, payment plans, and market positioning for projects with particularly low sold percentages, especially Zahra North Coast and Degla Palms.
3. **Replicate Successful Approaches:** Investigate the sales strategies, pricing structures, and customer segments behind the stronger performance of Rihana and Crystal Plaza, then evaluate which approaches can be applied to other compounds.
4. **Customer Referral Program:** Introduce a structured referral program to encourage existing customers to recommend available units to potential buyers.

---

## ⚙️ Challenges and Lessons

Throughout the development process, several technical and analytical challenges were addressed.

| Challenge | Solution / Lesson |
|---|---|
| Inconsistent headers across project worksheets | Standardized column names before appending the sheets |
| Duplicate bank naming conventions | Created standardized bank names and a Bank Key |
| Date locale inconsistencies | Applied locale-aware date conversion |
| Different fact table grains | Separated sales and payments into two fact tables |
| Control rows mixed with customer records | Separated control rows and retained them for reconciliation |
| HTML Content visual limitations | Used CSS-based interactions and transparent Power BI buttons for navigation |
| No unit-level location data | Used project-level geographic coordinates instead of a unit master-plan map |

This project strengthened my understanding of ETL workflows, dimensional modeling, DAX, data validation, and the importance of choosing the correct data grain before building analytical measures.

---

## ▶️ How to Run

To explore the dashboard locally:

1. Clone or download this repository.
2. Navigate to the `Report` folder.
3. Open the `.pbix` file using **Power BI Desktop**.
4. If the source Excel files are included, update the data source paths if necessary.
5. Refresh the data model.
6. Explore the report pages and interact with the available filters and date selections.

**Note:** The dashboard was developed using educational project data. Source Excel files are included only if permitted for distribution.

---

## 📁 Repository Structure

```text
Morshedy-Group/
│
├── Assets/
│   ├── Logo
│   ├── Intro Video
│   └── Project Images
│
├── Data/
│   └── Source Excel Files
│
├── Report/
│   └── Power BI Report (.pbix)
│
├── DAX/
│   ├── HTML Measures
│   └── Core DAX Measures
│
├── Docs/
│   └── Dashboard Screenshots
│
└── README.md
```

---

## 👤 Author

**[Your Name]**

Data Analyst | Power BI | SQL | Excel | DAX | Data Visualization

- **GitHub:** [Your GitHub Profile]([https://github.com/](https://github.com/mohamedGamal4384))
- **LinkedIn:** [Your LinkedIn Profile]([https://www.linkedin.com/](https://www.linkedin.com/in/mohamed-gamal-95ba65215/))

---

## 📄 License

[Add your chosen license here.]

If this repository contains educational or training data, please ensure that any shared source files and project assets are permitted for public distribution.
