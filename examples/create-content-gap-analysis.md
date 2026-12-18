## Example: toffu.ai against an agency software blog

We ran this playbook on 18 December 2026. Our own Search Console data is private, so we ran only the public-data steps (1 and 4 to 6). The competitor was the [AgencyAnalytics blog](https://agencyanalytics.com/blog), whose title is "Learn to Grow & Scale Your Digital Agency". Agencies are our audience too. On your own site, start with Search Console as steps 2 and 3 say.

The prompt, shortened: *"Run a content gap analysis between two public sites. Fetch both sitemaps and count the blog URLs. Group the competitor's posts into topic clusters by slug, count toffu.ai's pages per cluster, pick 8 clusters where the competitor has 3+ posts and we have 0-1, get US volume for one head keyword per cluster from Keyword Planner, rank the gaps, say which we should not write, and say where the method is weak."*

We checked the counts against the live sitemaps and every volume against the raw Keyword Planner output of the run.

### What Toffu found

- **toffu.ai:** 366 URLs in the [sitemap](https://toffu.ai/sitemap.xml), 112 of them blog posts.
- **AgencyAnalytics:** 747 URLs in its [blog sitemap](https://agencyanalytics.com/blog/sitemap.xml), found through its robots.txt. 673 are posts; the other 74 are pagination pages.

### The 8 gaps

US monthly searches from Google Ads Keyword Planner, 18 December 2026. Post counts are slugs we matched to the topic and then checked by hand. The fit column is Toffu's.

| Topic | Their posts | Our blog posts | Head keyword | Volume | Fit for an AI agent for agencies |
|---|---|---|---|---|---|
| Local SEO | 10 | 0 | local seo | 8,100 | low to medium |
| Ad metric calculators (ROAS, CPA, CPC, CPM, CTR) | 9 | 0 | roas calculator | 1,000 | high |
| White label and resellers | 6 | 1 | white label seo | 720 | medium |
| Client onboarding and retention | 7 | 0 | client onboarding | 480 | high |
| Proposals and RFPs | 7 | 0 | marketing proposal | 320 | medium |
| Checklists | 11 | 0 | marketing checklist | 110 | medium |
| GA4 and Looker Studio reports | 19 | 1 | ga4 custom reports | 20 | medium to high |
| Agency profitability and utilization | 6 | 0 | agency profitability | 10 | low |

Related volumes from the same run: client onboarding process 140, white label seo agency 390, white label local seo 320, marketing proposal template 260, local seo services 9,900, seo company near me 22,200.

### What Toffu said not to write

- **Local SEO**, despite the biggest number. Toffu's reason: the searchers are small business owners who buy SEO, not agencies that buy an AI agent, and "near me" terms such as "seo company near me" (22,200) come from people looking for a vendor.
- **Agency profitability.** About 10 searches a month, and an operations topic with no tie to the product.
- **Generic checklists and proposal templates**, unless a checklist comes with a workflow an agent runs.

Its two best fits: ad metric calculators, because they sit next to our ROAS and target CPA posts, and client onboarding, because agencies are the buyer and it tied onboarding to reporting work an agent can run.

### What we corrected before acting on it

- **It counted only our blog.** Our GA4 coverage is more than one page: there is also the [GA4 event audit playbook](https://toffu.ai/playbooks/ga4-event-audit) and a [Looker Studio walkthrough](https://toffu.ai/videos/looker-studio). White label also has a [video](https://toffu.ai/videos/white-label-reports). Count every section of your site, not only `/blog/`.
- **Four counts were loose.** Toffu said "about 12" for agency profitability; the sitemap has 6 such posts. It said 17 for GA4; matching "google-analytics", "ga4" or "looker" in the slug gives 19. It said "about 10" checklists; there are 11. It said 12 for local SEO, but two of those slugs are a case study and a Local Services Ads post, so 10 are about local SEO.
- **A calculator is not a post.** The calculator gap is real, but filling it means a free tool, not an article. We do have an [ROI calculator](https://toffu.ai/roi-calculator), but it prices an AI agent, not ad metrics, so the gap stands.

### What the run shows about the method

- **Slugs are not topics.** On the finer pass, about 366 of the 673 competitor posts matched no topic rule. Half the blog never entered the comparison. Read titles, or sample the "other" bucket, before you trust the list.
- **One head keyword hides the long tail.** "ga4 custom reports" has 20 searches, but the 19 GA4 posts each target a different query. Pull several keywords per topic before you drop one.
- **A sitemap shows how many posts a competitor wrote, not what they rank for or how much traffic they get.** Your own Search Console impressions (step 2) show what your audience already searches for on your site.
- **The largest gap was the one to skip.** In this run, local SEO had 8x the volume of the next topic and the wrong searcher. Decide who searches a term before you rank by volume.
