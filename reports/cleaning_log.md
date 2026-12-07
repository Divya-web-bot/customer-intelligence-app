# Day 17 — Data Cleaning Log

| Column | Problem | Cleaning decision | Reason |
|---|---|---|---|
| All rows | 25 duplicate rows | Removed duplicates | Avoid double-counting |
| TotalCharges | Text values and 11 blanks | Converted to numeric; filled blanks with 0 | Customers with tenure 0 have not been billed |
| PaymentMethod | Missing values | Filled with "Unknown"; added missing flag | Avoid replacing missing categories with the most common method |
| tenure | Missing values | Filled with median by Contract; added missing flag | Different contract groups can have different tenure patterns |
| MonthlyCharges | Missing values and values above 120 | Set values above 120 to missing; filled by InternetService median; added missing flag | Remove implausible values and use a relevant group median |