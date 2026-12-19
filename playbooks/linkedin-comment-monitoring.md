---
id: linkedin-comment-monitoring
title: LinkedIn Comment Monitor
description: "Find the company page posts that got new comments, sort each comment into question, objection, praise or spam, and get a short reply drafted for the ones that need an answer."
tags:
  - linkedin
  - social media
  - community management
author:
  name: Toffu
  pic_url: /toffu-logo.png
  profile_url: https://toffu.ai
tools:
  - LinkedIn
  - Google Sheets
  - Slack
---

1. List the company page's posts from the last 30 days, with the date, comment count and like count of each post
2. Add the counts to a Google Sheet with today's date, one row per post. Compare each post's comment count with its last row and list only the posts whose count went up. Those are the posts to open; skip the rest
3. Open each of those posts on LinkedIn and paste its new comments into the chat. Toffu's LinkedIn connection reads the comment counts of your posts, not the comment text: LinkedIn returns comment text only to apps it has approved for that access, and Toffu's connection does not have it
4. Ask Toffu to sort each pasted comment into one group: question, objection, positive feedback, or spam and self-promotion. Quote the words that put it in that group
5. For each question and objection, draft a reply of at most 3 sentences: answer the point first, add no pitch, and mark any fact the reply needs that you did not give (a price, a date, a feature) instead of guessing it
6. Post the replies yourself, as the page, from the post on LinkedIn. Like the positive comments and leave spam unanswered
7. Ask Toffu to run the count check (steps 1 and 2) every weekday morning and send you the list of posts with new comments in Slack. Pasting the comments and posting the replies stay with you
