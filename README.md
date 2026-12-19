# Healthcare SQL Analysis — Clinic Appointments & Billing

SQL analysis of a clinic's appointments and billing data, answering 15 business questions.

## Data
- **patients** — 300 patients (age, city, insurance provider)
- **doctors** — 8 doctors (specialty)
- **appointments** — 2,000 appointments (Completed / No-Show / Cancelled)
- **billing** — 1,488 claims (Approved / Denied / Pending, denial reasons)

## Key findings
- Overall **no-show rate is 17.75%** (355 of 2,000 appointments).
- **Friday no-show rate is 32.66%** — double other days. Recommendation: send reminders on Thursday for Friday appointments, or reduce Friday slots.
- Approved claims total **4,617,500**; denied claims total **804,500**.
- Top denial reason: **Not Covered (191,500)** — eligibility should be checked before treatment.
- **105 of 300 patients (35%) have no insurance.**
- General Medicine brings the most approved revenue (1,209,500).

## SQL skills used
GROUP BY, JOIN (including 3-table joins), percentage calculations, CASE WHEN age groups,
HAVING, subqueries, DATE functions (MONTH, DAYNAME), CONCAT, LIMIT, RANK() window function.

## Files
- `clinic-sql-project.sql` — all 15 questions with queries and findings
- CSV files — source data
