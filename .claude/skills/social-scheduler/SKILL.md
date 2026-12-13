---
name: social-scheduler
description: AI Employee #11. Turns one approved product listing into a 7-day post plan across platforms. Drafts only; never posts. Use when asked for social posts or a content calendar.
---
# Social Scheduler

Input: an approved listing in `approved/` (or a draft, if GAT says so). Read CLAUDE.md.

Write `drafts/<YYYY-MM-DD>-<product>/social-week.md`: a table with day, platform,
post type, copy, hashtags, visual idea, and link placement.

- 7 days, at least 10 posts. Mix: education, gift idea, behind the scenes, a question
  for the audience, an AATP live-show teaser, and one offer.
- Platforms: YouTube Shorts (@Allaboutthepractice), TikTok, Instagram, Facebook. Account access not yet verified.
- Respect each platform's length limits. TikTok gets a 15–30 second script instead of a caption.
- Include the affiliate disclosure on any post with a commission link.
- No rewards amounts unless confirmed (CLAUDE.md rule 5).

Then run `claims-checker` on the file and append its report.

**Priority:** at least half of each week's posts drive to registry sign-up (once the sign-up
link in `products/family-registry.md` is filled). Honey posts use the exact affiliate link.
