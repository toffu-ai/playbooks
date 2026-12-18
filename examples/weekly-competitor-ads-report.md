## Example: one week of an agency reporting tool's Google ads

We ran this playbook on 18 December 2026 for one competitor, [Whatagraph](https://whatagraph.com), a reporting platform that sells to agencies, as Toffu does. We ran it read-only, so steps 3, 7 and 8 (the sheet, the email and the schedule) were left out. All the data below is public: anyone can open it in the [Google Ads Transparency Center](https://adstransparency.google.com/?domain=whatagraph.com).

The first prompt, shortened: *"Build this week's competitor ad report for Whatagraph (whatagraph.com) from the Google Ads Transparency Center: total ads, format split, first and last shown dates, distinct headlines, hooks, CTAs, landing pages and regions. Count, do not guess."*

### What the Transparency Center gives you

5 ads, all from the advertiser "Whatagraph B.V.", all last shown on 17 December 2026:

| Ad | Format | First shown | Days shown |
|---|---|---|---|
| 1 | Text | 13 Aug 2026 | 127 |
| 2 | Text | 14 Aug 2026 | 126 |
| 3 | Text | 5 Jun 2026 | 196 |
| 4 | Text | 3 Nov 2025 | 409 |
| 5 | Video | 27 Nov 2026 | 20 |

That is all the structured data has. There is no headline, no description, no final URL and no region field. On the first pass Toffu said so and did not invent the copy. It reported headlines as not returned and hooks as not countable.

### Step 2: read the ads from their preview images

The second prompt: *"Read the preview image of each of the 5 ads and transcribe exactly what each ad says. Mark anything you cannot read as unreadable."* Toffu read ads 1 to 4. We opened the same four images and checked every word.

| Ad | Headline | Description | Display URL |
|---|---|---|---|
| 1 | Whatagraph - Marketing Intelligence Tool | Reports for clients. Dashboards for team. AI for questions. One marketing data layer. | whatagraph.com/marketing/data-platform |
| 2 | 60+ Native Stable Integrations - Whatagraph | Replace the reporting stack your team is stitching by hand. One platform. Always in sync. Outgrown Looker Studio and other simple tools? Whatagraph is what... | whatagraph.com/marketing/data-platform |
| 3 | Whatagraph - Built for Scale - Mktg Intelligence Platform | Stop stitching connectors with Looker. One governed platform, numbers that always match. | whatagraph.com/ |
| 4 | Trusted By 1000+ Brands - Governed Data. Trusted Reports | 1,000+ brands trust Whatagraph. Save 100+ hours a month without adding headcount. Stop stitching connectors with Looker. One governed platform, numbers that always match. 40+ Templates. Free-Forever Plan. Ready in Minutes. Easy to Use. | whatagraph.com/marketing/data-platform |

Ad 5, the video, could not be read: its preview link returns the ad renderer's code, not a video file. It is also the only ad that started in the last 30 days, so the newest message is the one this method misses.

### The counts

Angles, as Toffu tagged them from the text above. An ad can carry more than one.

| Angle | Ads | Words that put it there |
|---|---|---|
| Against Looker Studio and hand-stitched reporting | 3 (2, 3, 4) | "Outgrown Looker Studio", "Stop stitching connectors with Looker" |
| One governed source of truth | 3 (1, 3, 4) | "One marketing data layer", "numbers that always match" |
| Social proof and time saved | 2 (1, 4) | "1,000+ brands trust Whatagraph. Save 100+ hours a month" (ad 1 has it in a sitelink) |
| Number of integrations | 2 (2, 4) | "60+ Native Stable Integrations" (ad 4 has it in a sitelink) |
| AI and MCP | 2 (1, 2) | "AI for questions", the sitelink "Whatagraph MCP: Your trusted marketing data in your favorite AI tools." |
| Free plan and fast setup | 1 (4) | "Free-Forever Plan. Ready in Minutes." |

Other counts: 3 of the 4 ads point to `/marketing/data-platform` and 1 to the home page. None shows a CTA button; the sitelinks do that job, and "Explore All Features" is on 3 of them.

### Toffu's 3 actions for a competing tool

1. Answer the Looker Studio message head on, because 3 of the 4 readable ads use it: a comparison ad and page, with a way to move existing reports across.
2. Put your own proof numbers in a headline. We corrected this one: Toffu said Whatagraph keeps its proof out of headlines, but ad 4's headline is "Trusted By 1000+ Brands". "100+ hours" is only in a description and a sitelink, so a time-saved headline is still open.
3. Test the angles they use once: the free plan and fast setup (one ad) and AI access to your data (two ads, one only as a sitelink).

### What the run shows about the method

- **The copy is in the images.** Without step 2 the report is a list of IDs and dates. Toffu needed a second prompt to read them, which is why step 2 is now its own step.
- **Long-running ads are the message they trust.** Four ads ran 4 to 13 months. The one ad that started in the last 30 days is a video, and video is the format this method cannot read. Open it by hand in the Transparency Center.
- **Display URLs are not landing pages.** The images show the display path only, so a landing page count is a count of display paths.
- **Cut-off sitelinks.** Ads 3 and 4 show more sitelinks than fit in the preview, so sitelink counts are a floor.
- **One week is a snapshot.** The value comes from step 4: the rows you add each Monday show which ads stop, which start, and which messages survive.
