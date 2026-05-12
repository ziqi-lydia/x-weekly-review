---
name: x-weekly-review
description: Weekly X/Twitter profile audit and activation performance review. Tracks follower growth, post engagement, top-performing content, and generates improvement recommendations for the next week.
---


# X Weekly Review — Profile & Activation Tracker

## Purpose
Run once per week (Sunday evening or Monday morning) to audit X/Twitter profile growth, review all published content from the past week, analyze engagement patterns, and generate actionable recommendations for the next week's activation strategy.

## Prerequisites
- User is logged into X/Twitter in the browser
- Handle: @ZiqiLiu158430
- Works alongside: `x-activation-automation` skill

---

## Step 1: Profile Snapshot

Navigate to the user's profile and capture key metrics:

```
https://x.com/ZiqiLiu158430
```

Record:
- **Followers count** (compare to last week if available)
- **Following count**
- **Total posts count**
- **Bio** (any changes)
- **Pinned post** (if any, note engagement)

Store as `weeklySnapshot` variable with the current date.

---

## Step 2: Collect All Posts from the Past 7 Days

Scroll through the user's profile "Posts" tab and capture every post from the last 7 days. For each post, record:

- **Type**: original, quote tweet, reply, or repost
- **Date/time** posted
- **Content** (full text, first 280 chars if longer)
- **Engagement**: likes, reposts, replies, views, bookmarks
- **Quoted/replied account** (if applicable, note their follower count)
- **Topic tags** (manually classify: AI agents, trust/safety, vibe coding, startup, GTM, product, etc.)

Store as `weeklyPosts` array.

---

## Step 3: Collect Reply Performance

Switch to the "Replies" tab on the profile. Capture replies posted in the last 7 days:

- **Who you replied to** (handle, follower count)
- **Their post topic** and engagement (likes on their original post)
- **Your reply text**
- **Your reply engagement** (likes, replies to your reply)

Store as `weeklyReplies` array.

---

## Step 4: Engagement Analysis

Calculate and report:

### Content Performance
- **Total posts this week**: count by type (original, quote tweet, reply, repost)
- **Total impressions** (sum of views across all posts)
- **Total engagements** (sum of likes + reposts + replies)
- **Engagement rate**: total engagements / total impressions
- **Best performing post**: highest engagement rate
- **Worst performing post**: lowest engagement rate
- **Average likes per post** (by type)
- **Average views per post** (by type)

### Growth Metrics
- **Net follower change** (vs last week snapshot if available)
- **New follows sent** this week
- **Follow-back rate** (estimate based on follower growth vs follows sent)

### Topic Analysis
- Which topics got the most engagement
- Which post types performed best (original > quote tweet > reply?)
- Time-of-day patterns (when did high-engagement posts go out?)

---

## Step 5: Check Network Engagement

Visit 3-5 accounts you recently followed and check:
- Did they follow back?
- Did they engage with any of your posts?
- Are they active (posting regularly)?

Note which follow strategies are working and which aren't.

---

## Step 6: Generate Weekly Report

Compile everything into a structured report:

```markdown
# X Weekly Review — [Date Range]

## Profile Snapshot
- Followers: [count] ([+/- change])
- Following: [count]
- Posts this week: [count]

## Content Scoreboard
| Post | Type | Likes | Reposts | Views | Eng Rate |
|------|------|-------|---------|-------|----------|
| ...  | ...  | ...   | ...     | ...   | ...      |

## Top Performer
[Best post with analysis of why it worked]

## Underperformer
[Worst post with analysis of what to improve]

## Topic Breakdown
- AI Agents: [X posts, avg Y likes]
- Trust/Verification: [X posts, avg Y likes]
- Startup/GTM: [X posts, avg Y likes]
- Vibe Coding: [X posts, avg Y likes]

## Network Growth
- Follows sent: [count]
- Estimated follow-backs: [count]
- Follow-back rate: [%]
- Notable new mutual connections: [list]

## What Worked This Week
1. [Insight]
2. [Insight]
3. [Insight]

## What to Improve Next Week
1. [Actionable recommendation]
2. [Actionable recommendation]
3. [Actionable recommendation]

## Next Week's Playbook
- **Post targets**: [X originals, Y quote tweets, Z replies]
- **Topics to lean into**: [based on what performed]
- **Accounts to engage with**: [based on follow-back patterns]
- **Best posting times**: [based on this week's data]
- **Content experiments to try**: [new angles, formats]
```

---

## Step 7: Save & Deliver

1. Save the report to a file: `artifacts/x-weekly-review-[date].md`
2. Optionally email the report via Gmail to ziqi@simular.ai
3. Store the profile snapshot in a variable for next week's comparison

---

## Tracking History

Each week, compare against the previous week's snapshot. Over time, track:
- Follower growth trajectory
- Engagement rate trends
- Which content pillars are growing vs stagnating
- Network density (how many mutuals vs one-way follows)

## Voice & Tone for Recommendations
- Be direct and specific, not generic ("post more" is useless)
- Reference actual posts and numbers
- Suggest concrete content angles, not vague themes
- Flag diminishing returns (e.g. "you've quote-tweeted @petergyang 3 times this week, diversify")
- Celebrate wins with specifics ("your trust infrastructure post got 2x your average views")

## Scheduling
This skill is designed to run as a weekly scheduled workflow (e.g. every Sunday at 6pm PT or Monday at 8am PT).
