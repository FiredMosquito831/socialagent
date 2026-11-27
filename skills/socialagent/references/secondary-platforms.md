# Secondary platforms: orientation guide

**Version:** 1.0 (2026-11-27)
**Scope:** Channels beyond the four core platforms. This is a routing guide, not a replacement for the full research.

Full detailed reports live in the skill library at `the bundled oss-community-growth skill reference library` (mirror: `the original research library`), checked 2026-11-03. Re-read the relevant report and the live platform rules before acting.

## When to activate a secondary channel

Only when all four are true:

1. The audience we need is demonstrably there.
2. The project can show proof in that channel's native format.
3. We can sustain the cadence and answer responses.
4. We can measure a downstream action, not just views.

Otherwise skip it. An unmaintained profile is worse than no profile.

## Routing table

| Channel | Role | Fits when | Key boundary | Starting cadence | Full report |
|---|---|---|---|---|---|
| Bluesky | Microblog on the AT Protocol; custom feeds, starter packs, lists, domain handles | Technical conversation and timely updates where the audience is active | No spam, bulk automation, or follow-for-follow; separate norms from Mastodon; 1-3 tags on the first post of a thread | Test 3-5 posts/week only after a small trial | `bluesky-mastodon.md`, `hashtags-tags.md` |
| Mastodon / Fediverse | Federated microblog; each server has its own rules and local timeline | A relevant topic server or community exists | Local server norms; no global timeline; 2-4 CamelCase tags for discovery, not spam | Modest trial; participation before posting | `bluesky-mastodon.md`, `hashtags-tags.md` |
| GitHub | Canonical home and durable discovery surface | Every project, always | No star solicitation; accurate metadata and README; community files | Ongoing maintenance; release notes | `github.md` |
| DEV Community | Tutorials and technical articles | Task walkthroughs, postmortems, design decisions | Value in the article itself; canonical reposting rules; no link-first promo; 4 tags maximum with `canonical_url` on reposts | 1 strong article every 2-4 weeks | `dev.md`, `hashtags-tags.md` |
| Hacker News | Technical community; Show HN and link submissions | A runnable, non-trivial artifact is ready and the maker is present | **Never generate or AI-edit HN text.** No tags; use a factual title. No vote/comment solicitation. Show HN is temporarily restricted; check the live notice. The human writes in their own voice. | One launch when ready | `hacker-news.md`, `hashtags-tags.md` |
| Product Hunt | Product discovery and feedback | A usable product with a working demo and a real maker | No vote campaigns; real personal maker account; new accounts may need to wait before posting | One launch per meaningful release | `producthunt.md` |
| YouTube | Searchable walkthroughs, troubleshooting, demos | Seeing the work helps; there is a recurring task | Video plus durable text; Shorts external links are non-clickable; 1-3 hashtags in description, 60 or more ignored; measure retention and downstream | One tested walkthrough, then issue-driven follow-ups | `youtube.md`, `hashtags-tags.md` |
| TikTok | Short vertical video | The workflow is visually legible and an audience plausibly exists | Official Content Posting API; terms prohibit scripted engagement; 2-5 precise tags, no official count; link eligibility varies | Small gated test only | `tiktok.html`, `hashtags-tags.md` |
| Instagram | Visual proof and Reels | The product has a visual demo or story; a professional account exists | Meta Graph API publishing; no pods or bulk engagement; hard cap of 5 tags in the caption; Page Publishing Authorization and 2FA must be complete | 2-3 posts/week as a test | Meta docs; local `InstagramApi` service; `hashtags-tags.md` |
| Threads | Text social on the Meta ecosystem | An audience already exists there and content is lightweight | Same Meta policies; do not duplicate X verbatim without adaptation | Optional companion | Meta docs |
| Discord | Real-time community and support | Recurring demand plus named moderators | Join existing spaces first; keep durable records elsewhere; no unsolicited DMs | Participation first; create only with demand | `discord-slack.md` |
| Slack | Workspace-based professional community | A relevant ecosystem workspace exists | A public channel is not public on the web; join on the community's terms | Participation first | `discord-slack.md` |
| Own blog / SEO | Durable answers to recurring questions | Real user questions with reproducible answers | People-first content; no keyword farms; use Search Console | 1-2 tested articles per month | `seo-blog.md` |
| Talks, meetups, podcasts | Trust and community relationships | A transferable lesson fits the audience | Read the CFP; no mass pitches; no sales pitch | 1 targeted pitch per quarter | `events-podcasts.md` |
| Registries, directories, newsletters | Point-of-intent discovery | Native registry metadata is current; a curated list fits | Accurate metadata; no paid fake reviews; selective submissions | When a release is ready | `directories-registries.md` |
| Paid promotion | Controlled amplification | The organic path already converts | Capped test; disclosure; no bought engagement | One capped test, only after organic proof | `paid-promotion.md` |

## Hard rules

- **Hacker News:** do not generate or AI-edit submissions or comments. Prepare a factual outline and let the human write the final text in their own words. This is current moderator guidance. [POLICY]
- No engagement pods, vote rings, fake accounts, or bought metrics anywhere.
- Do not post identical text across channels. Adapt every post.
- Every community has local rules; read them immediately before posting.
- Never copy a tag block between platforms. Tags are classified differently on each channel and a repeated block looks automated.
- Date the research. Platform features and policies change; recheck the official pages.

## Channel notes

### Bluesky and Mastodon

Two different systems. Bluesky has custom feeds, starter packs, lists, and domain handles; profile links arrived in October 2026. Mastodon is a federation of servers; choose the server deliberately, learn its local timeline and norms, and use hashtags and content warnings appropriately. Cross-post only after adapting the text and checking visibility. Neither platform publishes a universal posting formula.

### Hacker News

Show HN is only for something people can actually run or use, made by the person posting. The current official notice says Show HN is temporarily restricted due to a large influx; the notice gives no numeric threshold. Do not try to reverse-engineer or evade it. The maker's first comment should explain what it is, why it exists, how it works, what is different, how to try it, and its limits, in the maker's own words.

### Product Hunt

Launch when a stranger can try the product and the maker is available all day. Use a real personal maker account. Do not ask for votes. Prepare a genuine maker comment and expect follow-up days after launch.

### YouTube and TikTok

YouTube is strongest for task-focused walkthroughs and troubleshooting that benefit from seeing the work. Pair video with written steps. TikTok requires a visually legible workflow and a plausible audience; use the official Content Posting API for scheduled posts, and treat browser automation as unofficial and risky. Shorts external links are non-clickable, so use the channel profile and related-video paths.

### Instagram and Threads

Not covered by the bundled OSS research. Treat them as Meta surfaces: use the official Graph API through the local owner-only Instagram service, respect Meta's spam and engagement rules, and verify current Reels specs before publishing. Instagram publishing requires a professional (Business or Creator) account linked to the Facebook Page in the same business portfolio; publishing is a two-step container-then-publish flow. Threads is optional; only test it if the audience is already there.

### Discord and Slack

Join an existing community before creating one. Create an owned space only when there is recurring demand, at least two named stewards, and a durable public record elsewhere for bugs, decisions, and docs. Chat is not a substitute for documentation.

### Blog, SEO, events, directories, paid

- Blog/SEO: answer real recurring questions with first-hand, tested detail; use Search Console; no keyword farms.
- Events and podcasts: teach a transferable lesson; read the CFP or show format; no mass generic pitches.
- Registries and newsletters: fix native package metadata first; pitch a reader-serving story, not a link request.
- Paid promotion: run one capped, disclosed test only after the organic path converts; measure a downstream action.

## Adding a channel

1. Read the full report in the skill library.
2. Verify the live rules and specs from official sources; record dates.
3. Write a `platforms/<channel>.md` file using the same structure as the core platform files.
4. Update the quick reference in `PLAYBOOK.md`.
5. Start in maintenance or test mode; promote to active only if it produces useful conversation or actions.
