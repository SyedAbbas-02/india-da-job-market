# Data Analyst Job Market in India

What should a fresher learn, and where should they apply? I collected 300 job postings by hand to find out what they ask for.

![Fresher guide](dashboard/page2_fresher_guide.png)
![Market overview](dashboard/page1_market_overview.png)

## Data and method

- 300 postings collected from 3 to 11 November 2026: Naukri 99, LinkedIn 80, Indeed 62, Foundit 59
- No scraping
- Cleaned in Python (Pandas), loaded into MySQL, analysed in SQL, visualised in Power BI

## Cleaning summary

- Reposts and cross-portal duplicates: 24 rows flagged
- Off-target postings: 32 flagged
- Analysis set: 246 postings (flags can overlap, and nothing was deleted from the full table)
- Experience and skills were extracted from the description text

Full details: [cleaning log](docs/cleaning_log.md)

## Findings

1. Only 19 of 102 Data Analyst postings asked for 0–1 years. 46 asked for 2+ and 37 stated no number.
2. Of those 19, SQL was stated in 15, Excel in 14, Power BI in 13 and Python in 7.
3. Fresher-band postings by portal: Naukri 8 of 30, LinkedIn 5 of 25, Indeed 6 of 23, Foundit 0 of 24.
4. Of 51 entry-level titled postings, 28 stated a minimum experience and 14 of those asked for 1+ years.
5. 191 of 246 postings showed no salary.

## Recommendation

Learn SQL, then Excel, then Power BI. Add Python after these. Start applying on Naukri, Indeed and LinkedIn, and read the experience line instead of trusting the title.

Full page: [recommendation](docs/recommendation.md)

## Limitations

Small manual sample with fixed city quotas. It shows what postings ask for, not which applications get interviews. Portals differ, some postings are old, and very few show salary.

## Reproducing this

The raw file and description text are not published, so the cleaning cannot be rerun from this repo. The cleaning code is in `notebooks/`, the queries in `sql/` and the dashboard in `dashboard/`.

## Contact

Syed Abbas Mujthahed, [LinkedIn](https://www.linkedin.com/in/syed-abbas-mujthahed-sam/)
