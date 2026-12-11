## Example: @hootsuite on X, 11 November to 10 December 2026

We ran this playbook on 11 December 2026 on a public account, @hootsuite, with Toffu's X integration. The prompt: *"Using our connected X (Twitter) integration's tweet search, run a Twitter competitor analysis on @hootsuite (public posts only). Rank its posts from the last 30 days by engagement, find the patterns, and give a 2-week content calendar for a competing social media management tool, each post tied to a pattern. Do not create a Google Sheet. Say clearly what the X search could not return."* We skipped the Google Sheet step for this public example. Below is Toffu's answer, trimmed for length.

Toffu searched X with `from:hootsuite` and the date range, then counted the results in a script. **The search returned 5 posts for the 30 days.** We could not confirm that this is every post, so read the patterns as hints, not findings.

### Top posts by engagement (likes + reposts + replies)

| Date (UTC) | First line | Likes | Reposts | Replies | Total |
|---|---|---|---|---|---|
| Fri 20 Nov, 18:00 | "@YouTube Posts, now in Hootsuite 🎉" | 5 | 2 | 2 | 9 |
| Fri 13 Nov, 20:00 | "Move fast without losing control." | 7 | 1 | 1 | 9 |
| Tue 8 Dec, 19:00 | "Is AI making us think less?" (an event clip with a Meta speaker) | 5 | 2 | 0 | 7 |
| Thu 10 Dec, 18:00 | "Hootsuite is now available as a connector in Muse from Meta 🤝" | 3 | 0 | 1 | 4 |
| Wed 9 Dec, 15:00 | "Getting your employees on board 🚤 (pun intended 😉)…" | 4 | 0 | 0 | 4 |

- **Posts found:** 5, all original posts. The search returned none of the account's replies.
- **Median likes:** 5.
- **Views:** about 2,000 to 7,800 per post.

### Patterns (5 posts, low confidence)

- **Topics:** partner and product news (YouTube, Meta) is 2 of 5 posts and has both the highest total (9) and the lowest (4). A one-line positioning post ("Move fast without losing control.") also scored 9. An event clip with a named Meta speaker scored 7.
- **Hooks:** the two top posts open with a named platform (YouTube) or a short promise. The two lowest are a partner announcement (Meta) and a post that opens with a pun, so a named partner alone did not decide it.
- **Days and times (UTC):** every post went out between 15:00 and 20:00. The two Friday posts averaged 9; the 15:00 post scored lowest.
- **Replies:** cannot be judged, because the search did not return them.

### 2-week calendar for a competing tool (each post tests one pattern)

| Day (UTC) | Post | Pattern tested |
|---|---|---|
| Mon 14 Dec, 18:00 | "Run your whole social calendar without opening 6 tabs." | Short positioning promise |
| Wed 16 Dec, 19:00 | A named platform + a new integration, with a 15-second demo | Partner-name hook |
| Fri 18 Dec, 20:00 | Product screenshot with a one-line benefit | Friday evening slot |
| Mon 21 Dec, 18:00 | A speaker's or customer's quote on AI and creativity | Event and expert topic |
| Wed 23 Dec, 15:00 | Poll: "What eats most of your week: approvals, reporting or replies?" | A format the competitor did not use |
| Fri 25 Dec, 18:00 | Light year-in-review post (holiday, low priority) | Friday timing |
| Mon 28 Dec, 19:00 | Thread: 5 social planning mistakes for 2027 | Thread vs single post |
| Wed 30 Dec, 18:00 | Answer a real community question in public | Replies (the search returned none for the competitor) |
| Fri 1 Jan, 20:00 | 60-second video: "Your 2027 content calendar" | Friday evening, video |
| Mon 4 Jan, 18:00 | "Move faster, keep approvals tight." | The competitor's top theme, answered |

### What the X search could not return

- **A full count.** It returned 5 posts for 30 days, with no way to tell whether that is all of them. Run it weekly, as the playbook says, and the log grows into a larger sample.
- **Format.** No media, poll or thread flags came back, so format was not labelled.
- **Replies.** Neither the account's replies nor how it answers people.
- **Clicks.** Views came back; link clicks did not.

The lesson from this run: this account's posts drew a median of 5 likes on thousands of views, so five posts and single-digit counts say little on their own. The value of the playbook is the weekly log, not one run.
