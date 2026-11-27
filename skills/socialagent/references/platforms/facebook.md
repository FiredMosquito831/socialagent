# Facebook: posting playbook

**Research checked:** 2026-11-27
**Scope:** Organic Facebook presence for the user's projects/company: Pages, Groups, personal profiles, Reels, events, and the minimum needed for Instagram crossposting.
**Evidence labels:** [D] documented by Meta; [P] practitioner/observational study with a stated method; [I] inference from documented mechanics. Recheck Meta's live help pages before posting; policies and interfaces change.

## 1. Snapshot: what Facebook rewards in 2026

- **Three surfaces, three jobs.** A **Page** is the public, indexable, ad-eligible identity: announcements, official record, reviews, shop, events, analytics. A **Group** is the conversation surface: member-generated threads, higher interaction per member, granular moderation. A **personal profile** is a person, not a brand; posting company content to a profile and mass-friending is the classic inauthentic-behavior pattern. [D]
- **Follow-only Pages.** Since August 2025 people can no longer "like" a Page, only follow it. Treat follower count as a soft, decaying asset, not a distribution guarantee. [D]
- **Feed composition.** Meta's Q2 2026 US Widely Viewed Content Report view shares: recommended/unconnected 36.6%, friends 20.2%, Pages-as-follower 14.8%, Groups joined 14.6%, other 13.8%. This describes the mix of Feed views, not a reach rate. Meta publishes no average organic reach figure. [D via secondary]
- **Reels is the discovery engine.** All uploads except Stories and Live are treated as Reels. Meta says original Reels views/watch time on Facebook roughly doubled in H2 2025 year over year, and original content receives the greatest distribution. Reels reach non-followers; plain announcements and link posts mostly reach existing followers. [D/I]
- **Links are structurally disadvantaged.** Link posts are about 1.9% of US Feed views, down about 8% over three years; an earlier Meta figure put 97.3% of US post views on posts without external links. Meta's Professional Dashboard has advised admins to put the link in the first comment rather than the caption (June 2025). [D]
- **Your Algorithm (rollout 13 October 2026).** Plain-language, LLM-parsed feed controls; user-added topics get temporary extra weight before settling; broad demotion rules push down whole content classes, with AI-generated content named as one. Topic clarity beats hashtag stuffing: the classifier needs to know what the post is about. [D/I]
- **Originality enforcement.** Meta clarified "original" on 13 March 2026: duplicate or reposted video is downranked in favor of the original, and repeat reuse can cost monetization and distribution. Third-party watermarks (TikTok, CapCut) are a documented negative. [D]
- **AI labeling.** "AI info" labels are live; high-risk AI video draws a prominent label per a 10 March 2026 Oversight Board ruling. Self-disclosure is required for photorealistic synthetic video and realistic-sounding audio. [D]
- **Group data access narrowed.** The `publish_to_groups` API was removed in April 2024 and CrowdTangle shut down in August 2024; there is no credible public Group reach benchmark. [D/P]
- **Realistic reach.** Page organic reach estimates cluster around 1.25% of followers per post, higher for small Pages; treat as directional vendor data. Plan for discovery through Reels and recommendations, not the follower list. [P/I]

**When a Group is the right home:** recurring peer-to-peer discussion, member questions, a support or insider layer. Not broadcast. Groups have membership questions, post approval, keyword filters, and Admin Assist. A Page can administer up to 200 Groups; link the Group to the Page so roles and moderation stay clean. [D]

## 2. Role and audience fit

- Use the **Page** as the durable public home: profile completeness, announcements, events, reviews, and the record people find when they search.
- Use a **Group** only when there is a real community to serve and someone can moderate it. A dead Group is worse than no Group.
- Use the **personal profile** for genuine personal presence, not company broadcasting.
- Treat **Instagram** as the visual sibling: crosspost only when the content is genuinely visual, and tailor captions. Crossposting the same caption everywhere reads as broadcasting. [I]

## 3. Setup

### Page checklist

- Real Page name, logo, and a cover image that shows the product or use case, not a wall of text.
- Overview: problem, target user, key capabilities, license/hosting scope, website, maintenance status.
- Correct category, location, and contact details.
- One clear CTA button to the real next step (docs, demo, contact).
- Links to the canonical site, docs, and support route.
- A pinned post explaining what the Page is, what to do first, and current limitations.
- Trusted admins only; decide who answers questions and handles security or conduct reports.
- Complete **Page Publishing Authorization** and **Page 2FA** if you will publish via API; otherwise publishing can fail in ways that look like token bugs. [D]

### Group checklist

- Write the rules before inviting anyone: purpose, allowed promotion, support expectations, conduct, enforcement.
- Turn on membership questions and post approval while the Group is small; relax later if appropriate.
- Appoint a second admin; define response expectations and moderator coverage.
- Link the Group to the Page.
- Keep durable information (bugs, decisions, docs) on the public site or repository, not only in chat. [D/I]

### Personal profile

Use a real identity and real photo. Post as a person, not as a brand account in disguise. Do not mass-friend or mass-invite. [D]

## 4. Formats and specs

| Item | Current guidance |
|---|---|
| Post types | Text/status, photo, album/carousel, link, video, Reel, Live, Story, Event, poll (Groups and some Pages), document/PDF |
| Text length | No current hard cap published; the widely quoted 63,206 dates to 2011 and is unconfirmed. Assume about 125-150 characters are visible before "See more"; front-load the hook. [P/I] |
| Reel caption | About 2,200 characters [P] |
| Feed image | 1080x1350 (4:5); square 1080x1080; link preview 1200x630 (1.91:1) [P] |
| Reels/Stories | 1080x1920 (9:16); Reels API accepts 9:16 to 16:9, minimum 540x960, 24-60 fps, MP4 H.264/H.265, AAC 48 kHz at least 128 kbps, 3-90 seconds [D] |
| Event cover | 1920x1005 [P] |
| Image uploads | Keep under about 8-10 MB; JPG or PNG [P] |
| Hashtags | Meta creator guidance: five or fewer, relevant, minimal capitalization, no link-stuffed captions. Practical default is 1-3; observational data shows engagement falling as tag count rises, though it is confounded by post type. Use CamelCase for multi-word tags so they read clearly. Search each tag before use. [D/P] |
| Links | Default to link in the first comment, pinned, with the substance in the post. Verify that your scheduler supports scheduling the first comment; some do not. [D/P] |
| Tagging | Mention Pages/people only when genuinely part of the post; relevance, not a count. [I] |
| Events | Create from the Page (Admin or Editor), not from the Business Suite calendar. In-person vs online is chosen at creation; online requires a link; hybrid means a livestream link in the description. [P] |
| Scheduling | Meta Business Suite: 20 minutes to 29 days ahead. Graph API `scheduled_publish_time`: 10 minutes to 30 days (third-party docs sometimes claim 75 days; conflicting). Reels API scheduled: more than 10 minutes and within 29 days. [D/P] |

**Instagram crossposting (minimum).** You need an Instagram professional account (Business or Creator) linked to the Facebook Page in the same business portfolio. Two routes: the Instagram app's Crossposting/Sharing across profiles setting for Posts, Stories, and Reels; or Meta Business Suite, selecting both the Page and the Instagram profile so captions can be tailored. Instagram Reels crosspost to Facebook Reels; a personal Instagram account cannot crosspost to a Page. Reels published via the Facebook Reels API are Page-only and cannot be published to Instagram. [D]

## 5. Subject-by-subject playbook

Every post: one idea; the first line earns the second; one CTA. Timing is secondary to audience time zone and your availability to reply.

| Subject | Structure | Hook patterns | Media / length | CTA | Pitfall |
|---|---|---|---|---|---|
| Announcement | What changed -> who it affects -> what to do next -> link in first comment | "We shipped X. Here's the one thing it changes for you." / "After 6 months of Y, we're changing Z." | 4:5 image or 30-60s Reel; 60-120 words | "Details in the first comment" | Burying the change; announcing only to followers with no Reel cut |
| Educational / how-to | Promise -> 3-5 numbered steps -> one gotcha -> soft CTA | "The 10-minute version of [task], in 4 steps." / "Most people do [task] backwards. Here's the order that works." | Carousel or 45-90s screen-record Reel; 120-250 words | "Save this" / "Which step trips you up?" | Writing a blog post into the caption; no visual for a visual task |
| Case study / results | Client context -> constraint -> intervention -> number -> caveat -> lesson | "X went from A to B in N weeks. The lever wasn't what we expected." / "We tried [approach] on 3 projects. One worked." | Before/after image pair or 60-90s Reel with the number on screen in the first 3 seconds; 150-250 words | "Full breakdown in comments" | Unverifiable numbers, no baseline, no timeframe |
| Opinion / POV | Claim -> why the consensus is wrong -> evidence/experience -> concession -> restate | "Unpopular: [common practice] is costing you more than it saves." / "I stopped doing X. Nothing broke." | Text-forward on a color background or talking-head Reel; 100-200 words | "Agree or am I missing something?" | Hedging into mush; contrarianism with no receipts |
| Question / discussion | Narrow question -> context -> your own answer first -> invite dissent | "What's the one tool you'd keep if you had to drop the rest?" / "We're choosing between A and B. Here's our reasoning - poke holes." | Text or single image; 40-100 words | The question itself | Engagement bait: "Comment YES", "tag a friend", reaction voting. Explicitly demoted. [D] |
| Behind-the-scenes / personal | Moment -> friction -> what you did -> what it cost or taught | "This is the part nobody posts about." / "Three years ago I [before]. Today [after] - the middle was mostly admin." | Candid photo or 30-60s Reel; 80-180 words | "Ask me anything about X" | Manufactured vulnerability; oversharing client detail |
| Reels / video | Frame 1 states the payoff -> 3 beats -> loop or end card | Text on screen: "Do this before you [task]." / "POV: your [thing] finally works." | 9:16, 1080x1920, 15-40s (API ceiling 90s) [D] | One spoken or written CTA on screen | Slow first 2 seconds; watermark; recycled TikTok export [D] |
| Events / hiring / local | What/when/where -> who it's for -> what to expect -> how to act | "We're opening the doors on [date]. 30 seats." / "We're hiring one person for [role]. Here's the honest version of the job." | Event cover 1920x1005 or 4:5 graphic; Reel for reach; 80-150 words | "Event link in first comment" / "Apply in comments" | Event created in the Business Suite calendar (it cannot); no date/time in the image |

**Page vs Group variants.** On the Page, these run as broadcast, with the Reel cut as the reach play. In a Group, announcements become "here's what changed, questions below"; how-to becomes a member-contributed thread you seed and then leave; case studies need explicit permission before naming a member; opinion posts work best as a poll plus your reasoning. Never cross-post the identical caption: Group members see the Page too, and duplicate posting reads as broadcasting into a community. [I]

## 6. Cadence and timing

- **Frequency:** No Meta-published cadence. Rival IQ's median brand cadence is about 3-4.7 posts/week. For a solo operator publishing project content, 3-5 Page posts/week plus 2-3 Reels/week is a sustainable band; consistency of topic beats volume. [P/HYPOTHESIS]
- **Best times:** Vendor data disagrees, which is itself the finding. Sprout Social's 2026 analysis (about 2B engagements, 307k profiles) finds Tuesday-Wednesday 12:00-20:00 local strongest, Monday 12:00-13:00, Thursday 12:00-14:00 and 20:00, with weekends weakest. Buffer skews 19:00-22:00; Hootsuite around 17:00. Treat all of it as a starting prior and let your own Insights override it within 4-6 weeks. Prefer Business Suite's "Active times," which uses your followers' actual activity. [P]
- **First hour:** The strict "golden hour" rule is not documented by Meta and lacks primary evidence. What is supported: replying to comments is associated with about +9.5% reactions on Facebook, holding within-account baselines fixed (Buffer, over 1M posts, correlational). Operating rule: be present for 30-60 minutes after posting and reply to every substantive comment with a real sentence. [P/I]
- **Group etiquette:** Seed, don't broadcast. Answer more than you post. Post as yourself or the Page where the Group allows it. Respect each Group's rules and admin decisions. Never mass-join or duplicate the same post across Groups; that is the high-frequency/inauthentic pattern. [D]
- **Reels and Live:** Reels 2-3/week, batch-recorded. Live monthly at most unless it is the product; in-stream ad revenue on Facebook Live ended 15 June 2026, so Live must earn its keep as community, not revenue. [D]

## 7. Engagement routine

- Be present for the first 30-60 minutes after a post; reply to every substantive comment.
- In Groups, answer questions in your own voice; do not paste a Page caption.
- Ask for permission before quoting or featuring a member's feedback.
- When criticism is legitimate, fix the issue and say what changed; when it is a misunderstanding, correct it once.
- Do not argue with every reply; do not delete legitimate criticism.

## 8. Policy and red lines

- **Engagement bait is explicitly demoted.** Meta's spam policy prohibits high-frequency posting/sharing, selling or exchanging admin privileges, and offering value in exchange for likes/shares/follows. It also bans like/share-gating, cloaking, deceptive redirects, and deceptive landing pages. Content Distribution Guidelines add demotion for clickbait, engagement bait, poor link destinations, and content "principally repurposed from other sources." Where the changelog and the reduced-distribution page conflict, assume the stricter reading. [D/P]
- **Inauthentic behavior** covers fake asset networks, misrepresented identity or origin, and enforcement evasion. Removed, not merely downranked. Buying likes, views, or followers typically makes the purchased interactions vanish and costs distribution. [D]
- **Automation.** Publishing to a Page via API needs a Page access token with `CREATE_CONTENT`, plus `pages_show_list`, `pages_read_engagement`, and `pages_manage_posts`. Page BUC limits are roughly 4,800 x engaged users per 24 hours; Reels are capped at 30 API-published posts per 24 hours and 10 collaborator invites per Page per 24 hours. Stop on limit errors; retries extend recovery. Safe boundary: AI drafts, human approves, then manual or scheduled publishing at human cadence. Never let an agent post unreviewed, auto-reply at scale, or auto-DM. [D/I]
- **AI disclosure.** Meta labels content "AI info" when it detects industry signals or when the poster self-discloses. Self-disclosure is required for photorealistic video and realistic-sounding audio that was digitally created or altered; failure can draw penalties. Rule: if a reasonable viewer could mistake it for real, disclose it at upload. [D]
- **Copyright and music.** Use Meta's licensed audio library for Reels; commercial music in brand content needs a license. Third-party watermarks are an originality negative. [D]
- **Group rules and admin relationships.** You are a guest in someone else's Group: read the rules, ask before promoting, never scrape member lists. As an admin, publish rules, use Admin Assist for spam and keyword filters, and keep a named second admin. [D]

## 9. Metrics

| Metric | Definition | 2026 reference point |
|---|---|---|
| Reach | Unique people who saw the post; organic means unpaid impressions on screen; estimated and overlapping with paid and viral | No Meta-published average. Page organic reach around 1.25% of followers per post is a low-confidence vendor estimate. [P] |
| Engagement rate (by followers) | (reactions + comments + shares) / followers | 0.15% average (SocialInsider, 25M posts, 130k Pages, Jan 2025-Sep 2026); 0.04-0.06% median (Rival IQ/Quid). [P] |
| Engagement rate (by reach) | engagements / reach | About 3.8% median (Buffer, 52M posts, 213k accounts, Oct 2025). [P] |
| Format ranking | - | Reels highest; album/status about 0.10%; image about 0.08%; link about 0.05% (SocialInsider Q3 2026). [P] |
| Follows | Net new follows; "Like" no longer exists | Buffer: about 0.5% per month median growth. [P] |
| Referral traffic | Link clicks and outbound sessions | Link posts about 1.9% of US Feed views. [D] |

**Denominator warning:** these benchmarks differ by up to about 60x purely because of the denominator (followers vs reach vs impressions). Pick one formula, write it in the tracker, and never compare across methods. [P]

## 10. Pre-post checklist

1. One idea: can you state the single takeaway in one sentence?
2. Hook in the first 125 characters: payoff or tension before "See more."
3. Original asset: made by you; no third-party watermark; enhancement is meaningful, not a stitch. [D]
4. Format matched to goal: Reel for strangers, image/text for followers, comment-link for traffic.
5. 4:5 or 9:16 at 1080px or more; text legible at phone size; key content inside the middle safe area.
6. Link in the first comment, pinned; confirm the scheduler supports it.
7. CTA is a question or a specific next step, never a like/share/tag-for-value ask. Tags are 1-3, relevant, and in the caption. [D]
8. AI disclosure if photorealistic synthetic video or audio. [D]
9. Claims check: every number has a baseline, timeframe, and permission to publish.
10. You are free for 45 minutes after posting; the post is scheduled in audience-local time, within 29 days.

## 11. Red lines

- Never run "comment YES", "tag 3 friends", or "like if..." mechanics. [D]
- Never buy or trade engagement, followers, or Page/Group admin rights. [D]
- Never repost others' content with only a watermark or stitch and call it yours. [D]
- Never post the same link or caption at high frequency across Pages or Groups. [D]
- Never let automation publish or reply without human review. [I]
- Never publish client results without written permission or numbers you cannot source.
- Never use unlicensed commercial music in brand Reels.
- Never present AI-generated photorealistic media as real footage. [D]
- Never treat a Page as a Group or a Group as a Page.
- Never compare engagement rates computed on different denominators.

## Sources

Meta Transparency: Feed ranking, Spam, Inauthentic Behavior, CDG corrections; Meta for Developers: Reels Publishing API, Pages API posts, Graph API rate limits; Meta newsroom and creator guidance on original content (2026-03-13), AI labeling, and the Your Algorithm rollout (2026-10-13); Social Media Today on links in comments (2025-06-15) and link-share limits (2025-12-18); Sprout Social best times (2026-03-31); Buffer Facebook benchmarks (2025-10-27) and reply-to-comments study (2026-04-08); SocialInsider 2026 Facebook benchmarks (2026-03-23); Rival IQ/Quid benchmarks; TechCrunch on Your Algorithm (2026-10-13) and Creator Fast Track (2026-03-18); Metricool on Groups (2026-08-06). Full URLs are retained in the research brief in `sources.md`. Hashtag rules and tag-testing protocol are in `hashtags-tags.md`.
