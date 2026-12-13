## Example: a simulated Google Ads and Meta Ads account, 12 December 2026

We ran this playbook on 13 December 2026 on Toffu's sample account, "Stride Running Co.". **It is a simulated account with simulated data**: no real brand and no real spend. It has 3 Google Ads campaigns and 3 Meta Ads campaigns. The prompt: *"Run my Daily Ad Performance Report for yesterday from the connected Google Ads and Meta Ads accounts. Include total spend split between Google Ads and Meta Ads, total conversions, blended CPA, ROAS per platform with how you calculated it, the campaigns that need action today and this week, and 3 concrete recommendations. Compare each campaign with its last 7-day average. Do not send any email, do not create a sheet, and do not change anything in the accounts. Say clearly which numbers you could not get."* We skipped the email step for this public example. Below is Toffu's report, trimmed. We checked every number against the daily rows Toffu pulled, and we corrected two lines (see the end).

Toffu pulled campaign-by-day rows for 5 to 12 December from both platforms, then computed the report in a script. Dates are New York time, money is USD, and "7-day average" means 5 to 11 December.

### Yesterday at a glance

| | Spend | Conversions | CPA | ROAS |
|---|---|---|---|---|
| Google Ads | $450.20 (41%) | 18 | $25.01 | 4.33 |
| Meta Ads | $661.13 (59%) | 26 | $25.43 | 4.22 |
| **Total** | **$1,111.33** | **44** | **$25.26** | **4.26** |

- **Against the 7-day average:** spend fell 19% (from $1,364.79 a day) and conversions fell 19% (from 54.3 a day).
- **Efficiency held:** CPA $25.26 against $25.14, ROAS 4.26 against 4.15. The account bought less, not worse.
- **How ROAS is calculated:** conversion value reported by each platform, divided by spend. Google: $1,948.18 / $450.20. Meta: $2,789.30 / $661.13. The two platforms attribute conversions differently, so their ROAS figures are not directly comparable.

### Google Ads, yesterday against the 7-day average

| Campaign | Spend | Conv. | CPA | ROAS | 7-day avg spend | 7-day CPA | 7-day ROAS |
|---|---|---|---|---|---|---|---|
| PMax, Shopping | $277.74 | 12 | $23.14 | 4.91 | $363.59 | $24.71 | 4.24 |
| Search, Brand | $42.41 | 4 | $10.60 | 9.88 | $51.48 | $9.24 | 11.65 |
| Search, Running Shoes | $130.05 | 2 | $65.03 | 1.28 | $148.28 | $45.13 | 2.17 |

### Meta Ads, yesterday against the 7-day average

| Campaign | Spend | Conv. | CPA | ROAS | 7-day avg spend | 7-day CPA | 7-day ROAS |
|---|---|---|---|---|---|---|---|
| Prospecting, Advantage+ Shopping | $436.25 | 17 | $25.66 | 4.26 | $520.64 | $27.00 | 3.99 |
| Retargeting, DPA | $106.08 | 6 | $17.68 | 6.16 | $135.84 | $16.12 | 6.41 |
| End of Season Sale | $118.80 | 3 | $39.60 | 2.32 | $144.96 | $48.32 | 1.77 |

### What needs action

**Today**
- **Search, Running Shoes:** $130 bought 2 conversions. CPA $65 against $45 on its 7-day average, ROAS 1.28. It is the weakest campaign in the account, at 2.6 times the blended CPA. Review its search terms and negatives first.

**This week**
- **End of Season Sale:** the weakest Meta campaign all week, with daily ROAS between 1.36 and 2.32. Yesterday was one of its better days. Refresh the offer or cut the budget.
- **PMax and Advantage+:** the two volume campaigns are spending less while their CPA and ROAS hold. PMax fell from $447 on 6 December to $278 yesterday (down 38%). Advantage+ fell from $584 on 8 December to $436 (down 25%). Check for a budget, bid or delivery limit before you change anything.
- **Search, Brand:** ROAS 9.88 against 11.65, on $42 of spend. This looks like lower brand search demand, not a fault to fix.

### Three recommendations

1. **Fix or shrink Search, Running Shoes.** Look at the search terms first. If its CPA does not come down toward $45, move about $50 a day of its budget to PMax, which converts at a $23 CPA, if PMax has room to spend it.
2. **Give End of Season Sale one week.** Test a new creative or offer. If its ROAS stays under 2.5, move its budget to Retargeting and Advantage+.
3. **Find out why the two biggest campaigns are spending less.** If a budget cap is the reason, raising it is the cheapest way to get volume back at the current CPA. Retargeting has the best ROAS (6.16) but a small audience, so scale it slowly.

### What the report could not tell

- **Which Google conversions are purchases.** All conversions for the 8 days came back with an unknown conversion action, so the CPA and ROAS use every conversion Google counts.
- **Meta purchases versus leads.** Meta's conversions are purchases plus leads. If a campaign has leads, its CPA and ROAS look better than its sales do.
- **Why spend fell.** Toffu did not pull the change history, search terms, countries, placements or landing pages, so the diagnosis rests on campaign-level numbers.
- **Real revenue.** No store or CRM data was connected, so ROAS is what the platforms report, not what the shop banked.

### Two lines we corrected

Toffu's first draft said End of Season Sale's ROAS stayed "between 1.77 and 2.32" all week. 1.77 was its 7-day average; on single days it went down to 1.36 (11 December) and 1.59 (5 December). The draft also said both volume campaigns were "down 20 to 25%" from their peaks; PMax was down 38%. Both lines above use the numbers from the daily rows.

The lesson from this run: a daily report is only as good as its comparison. Yesterday's totals looked like a bad day (spend and conversions both down 19%). Against the 7-day average they show a steady CPA, one campaign to fix today, and two campaigns to check for a budget limit before anyone cuts spend.
