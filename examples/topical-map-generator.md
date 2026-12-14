## Example: a topical map of toffu.ai

We ran this playbook on our own site on 14 December 2026. One change: our Search Console numbers are private, so we asked for US search volumes from Google Ads Keyword Planner instead of impressions. On your own site, use Search Console as step 4 says.

The prompt: *"Build a topical authority map for the public site toffu.ai. Fetch the sitemap, assign every URL to exactly one topic cluster, print the exact page count per cluster, get US volume for one head keyword per cluster from Keyword Planner, score gap = volume / page count, list the 5 best gaps, and say where the method is weak."*

Toffu read the sitemap (325 URLs), put each URL in one cluster, and saved the list as a CSV. We checked the CSV against the live sitemap: 325 rows, none missing, none extra. We also checked every volume below against the raw Keyword Planner output of the run.

**One limit of this run:** it classified pages by URL path only. It did not read page titles. A few pages landed in the wrong cluster because of that (see the corrections below).

### Pages per cluster

| Cluster | Pages | SEO cluster? |
|---|---|---|
| Product docs (academy, playbooks, skills, tool pages) | 145 | no |
| AI agents and marketing automation | 36 | yes |
| Google Ads automation and optimization | 24 | yes |
| Company pages, free tools, navigation | 21 | no |
| Competitor comparisons and alternatives | 15 | yes |
| SEO, AEO and content | 15 | yes |
| Social, Meta and LinkedIn ads automation | 15 | yes |
| MCP and AI assistant connectors | 14 | yes |
| Case studies | 11 | no |
| Reporting, analytics and measurement | 11 | yes |
| Competitor and ad-library research | 6 | yes |
| Best-of tool roundups | 6 | yes |
| Legal | 6 | no |
| **Total** | **325** | |

### The map

US monthly searches, Google Ads Keyword Planner, 14 December 2026. Coverage: thin = 1-2 pages, medium = 3-4, strong = 5+.

| Cluster | Head keyword | Volume | Pages | Coverage | Gap score |
|---|---|---|---|---|---|
| MCP and AI assistant connectors | mcp server | 60,500 | 14 | strong | 4,321 |
| Competitor and ad-library research | competitor analysis | 6,600 | 6 | strong | 1,100 |
| SEO, AEO and content | answer engine optimization | 2,900 | 15 | strong | 193 |
| Reporting, analytics and measurement | marketing dashboards | 720 | 11 | strong | 65 |
| Best-of tool roundups | google ads audit | 210 | 6 | strong | 35 |
| Social, Meta and LinkedIn ads automation | social media automation | 480 | 15 | strong | 32 |
| AI agents and marketing automation | ai marketing automation | 480 | 36 | strong | 13 |
| Competitor comparisons and alternatives | supermetrics alternative | 110 | 15 | strong | 7 |
| Google Ads automation and optimization | google ads automation | 50 | 24 | strong | 2 |

Related keywords from the same run: competitor analysis tools 1,300, competitor analysis example 720, competitor website analysis 720, meta ad library 90,500, ai marketing agency 2,400, aeo tool 480, social media automation tools 390, marketing reporting tools 140, ppc automation 50.

### The 5 gaps Toffu proposed

1. **MCP:** a step-by-step "connect Google Ads to Claude or ChatGPT with MCP" guide.
2. **Competitor research:** "Meta Ad Library: how to search it and what it can't show", with a Toffu workflow on top.
3. **SEO and AEO:** "Answer engine optimization: a practical guide for agencies", for the 2,900 searches on the head term.
4. **Reporting:** "Marketing dashboards for agencies: examples and templates" (720 searches).
5. **Best-of roundups:** "Google Ads audit: checklist and best tools" (210 searches, top-of-page bids up to $63).

### What we corrected before acting on it

- **Gap 1 is not a gap.** Toffu said our MCP pages are "product and connector pages". The step-by-step guide it proposes already exists: [Connect Google, Meta, Microsoft, LinkedIn, TikTok, Pinterest and Amazon Ads to Claude and ChatGPT with MCP](https://toffu.ai/blog/connect-ad-accounts-to-claude-chatgpt-mcp). Its top gap score also comes from "mcp server" (60,500), which developers search, not marketers. Toffu flagged that itself.
- **"Best-of tool roundups" is a format, not a topic.** The six /best pages cover ad-spend alerts, client reporting, cross-channel analysis, Google Ads audits, Meta Ads audits and wasted spend. One head keyword ("google ads audit") speaks for one page of the six, so its gap score means nothing.
- **Gap 4 is half right.** Toffu said our posts "argue against dashboards". One does ([You don't need a dashboard, you need an answer](https://toffu.ai/blog/you-dont-need-a-dashboard-you-need-an-answer)); another compares 10 tools for [password-protected client dashboards](https://toffu.ai/blog/password-protected-client-dashboards). Neither targets "marketing dashboards".
- **Misfiled pages.** Path-only rules put the ChatGPT Ads API post and the Google Business Profile post under "social", and the homepage under "AI agents".

### What the run shows about the method

- **Volume divided by page count rewards big head terms.** The top two scores belong to "mcp server" and "competitor analysis", both broad terms where most searchers are not buyers. In this run, Toffu flagged "mcp server" as mostly developers and "meta ad library" as people looking for Meta's own tool. Check who searches a head term before you trust its score.
- **No cluster came out thin.** Under this split every SEO cluster has 6+ pages. Thin spots show up one level down: "competitor analysis example" (720) and "competitor website analysis" (720) have no page whose title targets them. Split big clusters into sub-topics before you score.
- **Use Search Console on your own site.** Impressions per cluster show where your pages already appear. Keyword Planner shows only what people search, and in this run it returned no volume for "google ads mcp" or "aeo tracker".
