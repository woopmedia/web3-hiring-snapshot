---
license: cc-by-4.0
pretty_name: Web3 Hiring Snapshot (November 2026)
language:
- en
tags:
- web3
- hiring
- jobs
- labour-market
size_categories:
- n<1K
---

# Web3 Hiring Snapshot (November 2026)

Counts of every live crypto and web3 job listing on Jobs3 at the end of November 2026: open roles by employer, job category, skill and topic, location requirement and source feed.

Source and write-up: https://jobs3.io/reports/web3-hiring-report/

Snapshot as of November 2026. The report page for this month was last updated on 30 November 2026.

## Files
- web3-hiring-breakdown-2026-11.csv: one row per dimension and value, with the listing count and the share of all listings.
- web3-hiring-snapshot-2026-11.json: the same figures in one JSON object, with the headline totals.

## Columns

| Column | Meaning |
| --- | --- |
| snapshot_month | Month of the snapshot, 2026-11 |
| dimension | One of company, category, skill_or_topic, region or source |
| value | The employer, category, skill or topic, region or feed named on the page |
| listings | Live listings the page states for that value |
| share_of_all_listings | listings divided by 233, rounded to three decimals |

## How to read it
- The page names only the top ten employers, so the company rows cover ten of the 34 employers and do not add up to 233.
- The page publishes one combined list headed "Most-mentioned skills and topics", so the skill_or_topic rows carry that combined list. They are not split into skills and tags.
- The page names only the ten most mentioned skills and topics and only the twelve most named regions, so a value missing from this file may still appear in the listings at a lower count.
- A listing can carry several skills, topics and regions, so those shares do not sum to 1.
- Region values are as named in the listings, including "No stated restriction" for a listing that named no location.
- Shares are computed from the counts the page states. No value is estimated.

## Method
Counts cover every live listing on Jobs3 when the snapshot was taken (233 roles, 34 employers). Listings come from public job feeds (Jobicy: 189, Greenhouse: 24, Ashby: 18, Remote OK: 2) and are kept only if the employer's own text is about crypto or web3, with duplicates of the same role merged. The page reports 20 percent of listings as remote, 7 percent of remote roles with no stated location restriction, and 45 of 233 listings with a published salary. Skills are detected from each listing's full description, and categories are assigned from the job title. Figures describe this board, not the whole industry.

The December 2026 report is not used in this file. The page states that month is still in progress and that its figures update with each refresh, so a reading taken early in December would not describe a whole month.

## Licence
CC BY 4.0. Free to reuse with attribution to Jobs3 and a link to https://jobs3.io/reports/web3-hiring-report/
