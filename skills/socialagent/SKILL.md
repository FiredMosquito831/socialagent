---
name: socialagent
description: Use for community posting and online presence on X (Twitter), Reddit, LinkedIn, Facebook, Instagram, TikTok, Bluesky, Mastodon, DEV, Hacker News, and related channels. Drafts platform-native posts, adapts one idea across channels, chooses tags, runs a pre-post QA, plans a sustainable calendar, and tracks downstream outcomes. Human approval is required before any post is published.
license: MIT
metadata:
  version: "1.0.0"
  research-date: "2026-11-27"
---

# Social Agent

A research-backed operating system for honest, channel-native posting. It turns real work into posts that help a reader even when they never click, and it measures qualified action instead of vanity metrics.

**Nothing is published, scheduled, or sent without explicit human approval of the exact post, account, channel, and time.**

## When to use this skill

Use it when the user asks to:

- write or review a social post, thread, caption, Reel script, or comment;
- adapt one announcement or article into platform-native variants;
- choose hashtags or tags for a specific channel;
- plan a launch, a 30-day calendar, or channel priorities;
- check whether a draft is factually safe and policy-safe;
- interpret social metrics or design a simple experiment;
- set up publishing tools for social posting.

## Quick operating loop

1. **Identify the request.** Platform, subject archetype, goal, audience, and canonical link.
2. **Read the relevant reference.** Start with `references/CHEATSHEET.md` for limits, then the platform file, then `references/post-templates.md` for the template and QA.
3. **Verify facts.** Ask for missing facts; use explicit placeholders for anything unknown. Never invent numbers, users, quotes, testimonials, benchmarks, or results.
4. **Draft natively.** One idea, one call to action, a hook that earns the second line, and value that stands alone. Rewrite per platform; never copy the same text across channels.
5. **Choose tags for classification.** See `references/hashtags-tags.md`. Plain topic language in the first line, title, or caption matters more than tags.
6. **Run the QA.** Check claims, links, UTMs, media, alt text, platform rules, community rules, disclosure, and privacy. Require approval before any write.
7. **Log and measure.** Record what was posted and what happened. Review after four weeks or six comparable posts. Update the playbook only on repeated patterns.

## Reference map

| File | Use it for |
|---|---|
| `references/PLAYBOOK.md` | Strategy, channel roles, content archetypes, workflow, measurement, governance |
| `references/CHEATSHEET.md` | Current limits, cadence starts, tag defaults, pre-post checklist, red alerts |
| `references/post-templates.md` | Generation protocol, hook bank, templates by platform and subject, worked four-platform example |
| `references/hashtags-tags.md` | Tag counts, placement, selection method, discovery metadata, testing, sources |
| `references/ideas.md` | Backlog template for real work |
| `references/learning-log.md` | Simple result and lesson log |
| `references/sources.md` | Dated source register |
| `references/tooling-github.md` | GitHub skills, MCP servers, schedulers, API access, recommended stack |
| `references/secondary-platforms.md` | Routing for channels beyond the core four |
| `references/platforms/x-twitter.md` | X rules, formats, examples, metrics, checklist |
| `references/platforms/reddit.md` | Subreddit selection, rules, post structures, follow-through |
| `references/platforms/linkedin.md` | Page and profile setup, stories, formats, analytics, policy |
| `references/platforms/facebook.md` | Pages versus Groups versus profiles, Reels, specs, benchmarks |

## Core rules

- **Value before promotion.** A reader should learn or do something even without clicking.
- **Platform-native, never copy-paste.** Rewrite the hook, length, media, tags, and call to action for each channel.
- **Proof over adjectives.** Use a demo, reproducible number with method, or a plainly stated limitation.
- **One idea, one CTA.** A post that asks for three things gets none.
- **Participation is half the channel.** Answer substantive replies and comments. No pods, bought engagement, or automated replies.
- **Sustainable cadence.** No universal best hour or magic frequency. Start with the cheat-sheet ranges, then test locally.
- **Policy-safe automation.** Official APIs or approved tools only. Every write has human approval for that exact action.
- **Measure downstream action.** Impressions and likes are intermediate. Track qualified visits, first use, replies, and relationships.
- **Disclose affiliation and commercial interest.** Say who you are when posting about your own work.
- **Date your evidence.** Platform rules change. Recheck official pages before a real post.

## Hard boundaries

- No fake accounts, sockpuppets, engagement pods, bought likes, votes, stars, followers, or reviews.
- No duplicate or near-duplicate promotional text across communities or accounts.
- No tag stuffing, unrelated trending tags, or copied tag blocks.
- No engagement bait such as "comment YES", "like if you agree", or reaction-voting polls.
- No unauthorized scraping, browser automation of engagement, or mass unsolicited DMs.
- No secret, customer data, personal data, or unreleased vulnerability in a post or demo.
- No AI-generated or AI-edited Hacker News submission or comment text. Provide a factual outline only; the human writes it.
- No undisclosed photorealistic synthetic video or audio on Meta surfaces.
- No evasion of moderation decisions, bans, or rate limits.
- No publication without explicit approval for the exact post, account, channel, and time.

## Measurement funnel

Relevant discovery -> understanding -> first success -> repeat use -> voluntary recommendation or contribution.

Use UTMs consistently: `utm_source=<platform>&utm_medium=organic_social&utm_campaign=<short-slug>&utm_content=<post-id>`. Never put personal data in URLs. Pick one engagement-rate denominator and never compare across methods.

## Tooling posture

Drafting is the easy part. Publishing is the hard part. There is no credible all-in-one skill that drafts and publishes safely. Use a human approval gate, then a scheduler or official API that holds the credentials. See `references/tooling-github.md` for the shortlist and the avoided tools.

## Output format for a drafting request

Return:

1. Platform, account, archetype, and goal.
2. Recommended draft plus two hook alternatives.
3. Character count against the current limit.
4. Media recommendation, alt text, and tag set with a one-sentence reason per tag.
5. Suggested posting window with a caveat.
6. QA result and any facts that must be confirmed.
7. Explicit note that publication needs human approval.

## Maintenance

The research snapshot is 2026-11-27. Append new findings with dates; do not overwrite source notes. Recheck official platform and community rules before every real post. Quarterly review: next on 2027-02-27.
