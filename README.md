# Real Estate CRM & Channel Partner Performance Analysis

An end-to-end business analytics project using Microsoft Excel and Power BI to evaluate a simulated real estate brokerage's sales funnel, channel partner (CP) performance, booking conversion, and CRM data quality.

## Project objectives

- Identify high-potential, dormant, fast-closing, and high-volume/low-conversion channel partners.
- Analyze visit activity, offers, bookings, registrations, and forfeitures.
- Evaluate locality-wise and Relationship Manager (RM) performance.
- Identify CRM data gaps and recommend measurable business improvements.

## Tools and technologies

- **Microsoft Excel:** data cleaning, PivotTables, CP profiling, and segmentation formulas.
- **Power BI:** interactive reporting, KPI cards, funnel and performance visuals.
- **DAX:** measures for visits, bookings, conversion, and forfeiture rates.

## Dataset overview

The project uses a fictional CRM sample dataset, not actual customer or company records.

| Dataset | Description |
| --- | --- |
| Visits | 2,710 valid visit records, visit outcomes, feedback, offers and booking information |
| CP_Master | 240 channel partner profiles |
| Properties | Property details, locality and listed prices |

## Key performance indicators

| Metric | Result |
| --- | ---: |
| Total scheduled visit records | 2,710 |
| Completed visits | 1,759 |
| No-show visits | 726 |
| Records with a revisit | 535 |
| Offers | 141 |
| Total bookings | 133 |
| Registered bookings | 71 |
| Agreement pending | 29 |
| Forfeited bookings | 33 |
| Booking conversion rate | 4.91% |
| Forfeiture rate | 24.81% |
| No-show rate | 26.79% |

Booking conversion = total bookings / total visit records. Forfeiture rate = forfeited bookings / total bookings. Closing time is measured from booking to registration for records with valid dates. Revisit is optional, so funnel stage differences should not be interpreted as exact sequential buyer drop-offs. Counts are visit-level rather than unique-buyer counts.

## Dashboard

The Power BI report focuses on KPI cards, CRM funnel, CP segmentation, and the top channel partners by bookings. Locality and RM performance are additional analysis views.

<!-- After uploading an approved, redacted dashboard screenshot as dashboard.png, uncomment the next line. -->
<!-- ![Power BI CRM Dashboard](dashboard.png) -->

## Channel partner segmentation

| Segment | CPs | Recommended action |
| --- | ---: | --- |
| Dormant | 121 | Run targeted reactivation campaigns |
| Other Active | 82 | Monitor performance and provide coaching |
| High Volume / Low Conversion | 23 | Review lead quality and improve buyer qualification |
| High Potential | 9 | Allocate qualified leads and priority RM support |
| Fast Closer | 5 | Prioritize ready-to-close buyers |
| **Total** | **240** | |

Segmentation uses analyst-defined, mutually exclusive categories. Dormancy is based on zero visits or 30 days of inactivity relative to the latest scheduled visit date (23 November 2026). High-potential CPs have 3–19 visits, at least two bookings, at least 10% booking conversion, and no more than 25% forfeiture. High-volume/low-conversion CPs have at least 20 visits and less than 5% booking conversion. Fast closers average 30 days or less from booking to registration. Category priority can affect segment counts.

## Key findings

- Approximately one-quarter of booked records were forfeited, indicating an opportunity to improve booking retention.
- 121 of 240 CPs were classified as dormant (50.42%).
- 23 CPs generated high visit volume but had low booking conversion.
- 108 visit records had missing RM information; 461 completed visits had missing feedback (26.21%).
- Missing booking or registry dates are not automatically errors when the corresponding stage has not been reached.

## Business recommendations

| Action | Proposed target | Owner |
| --- | --- | --- |
| Prioritize high-potential CPs | Booking conversion: 4.91% to 6% | CP Manager |
| Automate visit reminders and confirmations | No-show rate: 26.79% to 20% | RM |
| Improve buyer qualification and booking readiness | Forfeiture rate: 24.81% to 18% | Sales Manager |
| Reactivate inactive CPs | Reactivate 20% of dormant CPs | CP Manager |
| Require feedback and RM assignment in CRM | Missing completed-visit feedback: below 5% | CRM Operations |

These are proposed improvement targets, not measured business outcomes.

## Project files

Suggested repository structure (add files you are authorized to share):

```text
Real-Estate-CRM-Analytics/
├── README.md
├── dashboard.png
├── CRM_Analysis.xlsx
├── CRM_Dashboard.pbix
└── Analysis_Report.pdf
```

## How to use

If the corresponding files are included, open the Excel workbook to explore profiling and segmentation, or open the `.pbix` report using Power BI Desktop. Update the source path if needed and refresh the model.

## Data and sharing note

This is a portfolio analysis of simulated CRM data. Share only materials you have permission to publish; exclude original recruitment instructions, recruiter contact information, and restricted datasets. This project is not a claim of employment or a deployed business solution.

## Author

**Ayush Bisen** — Aspiring Data Analyst | Excel | SQL | Python | Power BI
