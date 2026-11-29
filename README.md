# FDA Class I Device Recalls Dashboard

Interactive Tableau Public dashboard on FDA Class I medical device recalls, 2012-2026.

![Dashboard](dashboard.png)
**Live dashboard:** https://public.tableau.com/app/profile/piyush.sharma4723/viz/FDAClassIDeviceRecalls/Dashboard1

## Question
What are the most common reasons for Class I recalls, and how do recalls change by year and by firm?

## Data
openFDA device enforcement recalls (public domain). 3,680 Class I records from 998 events.
Prepared in Python (pandas): see my fda-device-recalls-python repo. Same data as my Excel and SQL projects.

## What the dashboard shows
- Class I events per report year
- Top 10 firms by Class I events
- Events by reason category (keyword-based grouping)
- Clicking a bar filters the other charts

## Things to know
- Counts are distinct events, not records. One event can have many records
  (for example, one firm has 412 Class I records but only 2 events).
- 2012 and 2026 are partial years.
- Firm names are cleaned by rule, so some spelling variants may split a firm's count.
- Reason categories come from keyword rules and are approximate. Mechanical failure was only partly checked.
  "Other" is the largest group because many recall texts do not match any keyword.
- The data shows what happened, not why.

## Tools
Python (pandas), Google Colab, Tableau Public
