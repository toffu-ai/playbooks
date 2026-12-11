## Example: striking distance keywords for toffu.ai

We ran this playbook on our own site, toffu.ai, on 11 December 2026. One change from the steps above: a site's Search Console data is private, so for a public example we asked Toffu to use live Google results instead. The prompt: *"Check toffu.ai's live Google ranking (United States, English) for these 24 keywords. List every keyword in positions 11 to 30 with its ranking URL. For each one, open the top 3 results, say the search intent and what they have that our page lacks, and give one content change and one internal-link change."*

Toffu ran one Google search per keyword (about 30 results each), found toffu.ai's position, opened the top 3 results for the keywords in range, and opened our own pages to compare. Below is its answer, trimmed for length. One claim in it was wrong; we checked it against the page sources and corrected it (see the last section).

### Where toffu.ai ranks (Google US, 11 December 2026)

| Keyword | Position | Our page |
|---|---|---|
| n8n vs zapier | 2 | /blog/zapier-vs-n8n |
| subreddits for self promotion | 10 | /blog/top-10-subreddits-self-promotion-2025 |
| **social listening ai** | **12** | /blog/how-to-use-ai-automation-for-social-listening |
| **twitter automation** | **15** | /blog/twitter-automation-ai |

The other 20 keywords were not in the top 30. Two are in striking distance (positions 11 to 30). "subreddits for self promotion" is at 10, one place from page 2, so it goes on the watch list.

### social listening ai (position 12)

- **Intent:** informational, with some commercial searchers comparing tools.
- **What the top 3 have that our page lacks:** a vendor page that frames listening as "proactive, not reactive", and a build guide of about 3,600 words with the architecture and a cost breakdown. The third result now redirects to its site's homepage, so it is a weak competitor.
- **Content change:** add a short "how it works under the hood" section and a build-vs-buy cost table. Name the author.
- **Internal-link change:** the post already links out to the subreddits and Twitter automation posts, but no other post links to it. Add links to it from both, with "social listening" in the anchor.

### twitter automation (position 15)

- **Intent:** mixed: people who want to know what X allows, and people who want a tool.
- **What the top 3 have that our page lacks:** X's own automation rules page ranks first. A Reddit thread has practitioners' warnings about reach drops and keeping a person in the loop. A tool vendor has a step-by-step template with screenshots.
- **Content change:** add a step-by-step "schedule posts through the X API" workflow and a short "what gets accounts flagged" block.
- **Internal-link change:** link the X rules section to the social listening post, and link to this post from the n8n vs Zapier post with the anchor "automate X with n8n".

### What the run found that we did not expect

- **The agent got the internal links wrong, and the real gap was the other direction.** Toffu said neither page had a contextual internal link. The sources show the social listening post links to 4 Toffu pages and the Twitter post to 3. What is missing is links *to* them: no other post on the blog links to the social listening post, and only one links to the Twitter post. Links in are the cheapest change on the list: no new content, minutes of work. Check an agent's claim about your own pages before you act on it.
- **Both pages were rewritten in the last 10 days.** Their positions may still move on their own. The run recommended a re-check in 2 to 3 weeks before a second rewrite.
- **A live check is one sample.** Google personalizes results and moves them during the day, so read a live position as ±1 to 2. Search Console's average position mixes every country, device and day, so the two can disagree by more than that. Use Search Console to build the list, as the playbook does, and a live check to confirm before you change a page.
