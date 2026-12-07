# When the Migration Doubled, I Changed the Metric

At HIKE2, I led a PostgreSQL-to-Databricks cutover that moved **300 million rows**. Our original estimate was **150 million**. As the volume grew beyond that estimate, a familiar question at every check-in became surprisingly hard to answer. How far along were we?

## Why I changed the progress report

A percentage is only as reliable as the total behind it. At 75 million rows, for example, the load would appear 50% complete against the original estimate. Against the eventual total, that same work would represent 25%. The example is illustrative, but it shows the problem we faced. A percentage could change even if the team’s work stayed exactly the same.

## How I led the cutover

I switched the progress report to **rows loaded, updated every two hours**. Each update gave the team a count it could compare with the previous one, even while the estimate for the remaining work was uncertain.

I held **two team check-ins a day**. The two-hour updates answered a narrow operational question about how much data had moved since the last update. The check-ins gave us a place to discuss what that movement meant. That distinction mattered in a migration that included 30 tables with 200 columns each. A row count made progress visible, but it could only tell us so much about the work still ahead.

## What I took forward

By the end of the cutover, we had moved twice the volume we originally expected. The most useful decision I made as project lead was choosing a measure that stayed meaningful as our understanding of scope changed.

For a similar cutover, I’d put three items side by side in the status update — **rows loaded to date, change since the last update, and the current estimate of total volume**. That gives leadership a clear view of what the team has accomplished and makes it easy to see which part of the outlook still depends on an assumption.

[Back to my GitHub profile](https://github.com/adrianne-commits)
