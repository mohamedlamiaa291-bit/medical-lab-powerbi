# Data Dictionary

Simulated training data: 3,000 lab orders, 4 branches, 1 Jan 2026 to 30 Nov 2026.
`orders_sample.csv` holds the first 50 orders (by Order_ID). The full dataset is embedded in the `.pbix`.

| Column | Type | Description |
|---|---|---|
| Order_ID | text | Unique order identifier (e.g. ORD-00092) |
| Order_Date | date | Date the order was placed |
| Patient_ID | text | Patient identifier (e.g. PT-0546); patients can visit more than one branch |
| Branch | text | Ismailia - El Sheikh Zayed, Ismailia - Main, Port Said, Suez |
| Service_Type | text | Walk-in or Home Visit |
| Test_Category | text | 6 categories (Comprehensive Checkup, Biochemistry & Liver/Kidney, Hormones & Thyroid, Vitamins & Minerals, CBC & Hematology, Diabetes Panel (HbA1c)) |
| Gross_Amount_EGP | whole number | Order value before discount |
| Discount_Pct | whole number | Discount percentage (0, 10, 15, 20, 25) |
| Discount_Amount_EGP | decimal | Discount value in EGP |
| Net_Revenue_EGP | decimal | Gross minus discount |
| Expected_TAT_Hours | whole number | Promised turnaround time |
| Actual_TAT_Hours | whole number | Actual turnaround time |
| Is_Delayed | 0/1 | 1 when the order was delayed |
| Delay_Status | text | "Delayed" or "On Time" |
| Patient_Rating | decimal | Patient rating (1-5) |
