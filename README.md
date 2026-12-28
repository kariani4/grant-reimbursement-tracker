# Training Grant Reimbursement Tracker

A SQL and Power BI project that finds grant money that is eligible to be billed but hasn't been invoiced.

## Key finding
22 retained employees had not been invoiced, leaving $60,528 unclaimed
(simulated data).

![Dashboard](dashboard.png)
RNs account for more than half of the unbilled amount.

## Rules
- All names and figures are fictional.
- The grant maximum is $500,000.
- Each training hour earns $26 (a made-up rate).
- No trainee can claim more than 200 hours.
- Hours are claimable only if the employee stays at least 90 days
  after completing training.
- Data is as of December 27, 2026.

## Files
- `setup.sql` creates the database and loads the data.
- `unbilled_employees.sql` finds eligible employees with no invoice.
- `grant_tracker.pbix` is the Power BI dashboard

## Tools
MySQL, Power BI
