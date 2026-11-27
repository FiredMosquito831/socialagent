# Tooling: what exists, what to use

**Research checked:** 2026-11-27. GitHub star counts and last-commit dates are observed snapshots from that day and will drift. Platform API prices and terms below were checked against official X, Reddit, LinkedIn, and Meta pages on 2026-11-27 where noted; a few values remain secondary and are labeled. Recheck before spending money or building a dependency.

## 1. Bottom line

Claude Code drafts well; the bottleneck is everything after drafting. No credible Claude Code skill both writes and publishes to your accounts safely. The realistic stack is:

> **Claude Code (draft) -> human approval gate -> a publisher that holds OAuth tokens -> official APIs.**

Self-hosted schedulers do not ship with platform credentials. Postiz states plainly that you create your own developer apps on each platform and go through their approval; Meta, YouTube, and TikTok can take weeks. A scheduler saves the queue UI and token refresh, not app registration.

**Human-in-the-loop is non-negotiable.** Community accounts are the asset; an unreviewed auto-post can damage reputation and violate platform rules. Design the approval gate first, then choose tools.

## 2. What already exists on this machine

| Tool | What it is | Status | Best fit |
|---|---|---|---|
| `the xctl project` (`xctl`) | CLI, typed SDK, MCP server, and Claude Code plugin for your own X account. 49 official API operations plus 11 clearly labeled unofficial ones. Posts, threads, polls, edit/delete, media upload with alt text, timelines, search, metrics, DMs, lists, reposts, Articles. Local scheduling queue. Spend cap. | Published on npm/PyPI; CI and offline tests pass. Official API route is the mature one. Unofficial transport is opt-in and carries risk. | Primary X drafting-to-publishing path. Use official operations; respect the spend cap. |
| `the Reddit API MCP project` | CLI, MCP server, Docker image, and Claude Desktop extension. 32 tools (21 read, 11 write): feeds, search, threads, user info, post/reply/edit/delete, vote, join/leave, save. Guarded writes with dry-run, spacing, hourly caps, and a 24-hour duplicate-text block. Optional bot disclosure footer. | Full offline test suite passes; no live Reddit call has been made. Official API preferred; experimental browser backends are not live-verified. Reddit's API policy is changing. | Reading and community research now; guarded posting only after confirming current API access. |
| `the LinkedIn API MCP project` | CLI, operations library, MCP server, and Claude Code plugin. Named operations for profiles, posts (text plus PNG/JPEG), comments, reactions, inbox, connections, search, companies, jobs, analytics. Prepare/approve/execute workflow with expiring approvals bound to exact input. | v0.2.0; npm package not published. Browser adapters are tested against fixtures, not live LinkedIn. All live compatibility unverified. | Personal-profile posting with a strong approval gate after live verification; reading and drafting support now. |
| `the Instagram API service` | Owner-only automation service for one Instagram account. Profile, posts, comments, DMs, insights; publishing images, Reels, carousels, stories from owner-hosted media. Caps, confirmations, audit log, stop state. MCP and local HTTP API. | Built and offline-tested; nothing run against live Instagram. Requires a Meta app, professional Instagram account, and public HTTPS media host. | Official Graph API publishing and read operations once the live phase is done. |
| `the TikTok CLI project` | CLI, library, and MCP control of your own TikTok account. Official Login Kit, Content Posting, Display; Business/Marketing API reads and gated changes; unofficial browser actions behind caps and confirmations. 87 tools. | Offline tests pass; nothing run against a live TikTok account. Browser selectors are placeholders. TikTok terms prohibit scripted engagement. | Only if TikTok becomes an active channel; official Content Posting route first. |

**Recommendation:** use `xctl` for X; use the LinkedIn tool's approval flow only after live verification (or the official Share on LinkedIn API); use the Reddit tool for reading and only guarded posting if API access is confirmed; use the Instagram service for Meta publishing; leave TikTok dormant unless the channel is justified.

## 3. GitHub ecosystem: skills and plugins

| Repo | Observed stars | Last commit | License | What it does | Verdict |
|---|---|---|---|---|---|
| `anthropics/skills` | 201,313 | 2026-11-16 | none declared | Official skills: docx/xlsx/pptx/pdf, `mcp-builder`, `skill-creator`, `brand-guidelines`, `internal-comms`. No social-media skill. | Use `skill-creator` and `brand-guidelines` to build our own drafting skill. |
| `gitroomhq/postiz-agent` | 594 | 2026-11-18 | custom (NOASSERTION) | Postiz CLI plus Claude Code skill and plugin: `posts:create/list/delete`, `upload`, `analytics:platform/post`, `integrations:list`. OAuth2 or API key; draft mode. | The practical Claude Code publishing link if we adopt Postiz. |
| `stevenflanagan1/social-ai-team` | 288 | 2026-11-09 | none, all rights reserved | 10 skills: social media manager, brand onboarding, content calendar, caption writer, creative designer, LinkedIn/Threads/X writers, publisher, performance review. Windows installer. Publishing via Blotato. | Good workflow design to copy; do not deploy the files without a license. |
| `gitroomhq/postiz-content-skills` | 78 | 2026-11-24 | MIT | URL -> SEO article and 30-second vertical video, scheduled into Postiz. | Watch item; days old, unproven. |
| `ScrapeCreators/social-media-research-skills` | 8,126 | 2026-08-26 | MIT | Listening and research across TikTok/IG/YouTube/Reddit/X/LinkedIn. Requires paid API key. No publishing. | Useful if we need structured competitive listening. |
| `davila7/claude-code-templates` | 34,239 | 2026-11-27 | MIT | Registry and CLI for agents, commands, skills, hooks, MCPs. | Discovery/install path; verify each component's origin. |
| `ComposioHQ/awesome-claude-skills`, `hesreallyhim/awesome-claude-code`, `VoltAgent/awesome-agent-skills` | large | current | mixed | Curated lists. | Discovery only; quality varies. |

Honest read: about 170 repos match "Claude Code skill social media" and almost all are prompt packs that stop at "here is your caption." Only a few actually push bytes to a platform. Plan the publishing half separately.

## 4. GitHub ecosystem: MCP servers

| Repo | Observed stars | Auth model | Read/write | Platforms | Verdict |
|---|---|---|---|---|---|
| `Infatoshi/x-mcp` | 64 | Official X API v2 | R+W | X | The polite, pay-per-call option. Small but current. |
| `jordanburke/reddit-mcp-server` | 351 | Keyless (RSS/Arctic Shift) or OAuth | R+W | Reddit | Best-maintained Reddit MCP, MIT. Keyless mode is suspect as Reddit closes public access; OAuth path is the only defensible one. |
| `karanb192/reddit-mcp-buddy` | 913 | keyless | Read-only | Reddit | Good for research; cannot post. |
| `felipfr/linkedin-mcpserver` | 104 | Official LinkedIn OAuth | R+W | LinkedIn | Correct approach; small but current. |
| `nirholas/XActions` | 670 | x.com cookies / internal GraphQL | R+W | X | 165 tools, but cookie auth is a ToS and account risk. Read-only research at most; do not automate writes. |
| `stickerdaniel/linkedin-mcp-server` | 4,322 | LinkedIn cookie/session scraping | Read-heavy | LinkedIn | Scraping violates LinkedIn's terms; do not use for posting. |
| `publora/skills` | 72 | Hosted remote MCP, OAuth or API key | R+W | 10 platforms | Hosted and paid; X needs a paid tier; docs admit no mandatory preview or approval step. Add your own gate. |
| `postbasehq/mcp` | 10 | API key | Write | X, LinkedIn, Bluesky, Mastodon, TikTok, YouTube | Tiny; MCP for the Postbase scheduler. |
| `pipeboard-co/meta-ads-mcp` | 1,390 | Meta OAuth | Ads only | FB/IG ads | Not an organic publishing tool. |

**Gaps:** there is no first-party MCP from X, LinkedIn, Meta, Typefully, Buffer, or n8n in the results, and no credible Facebook-Page organic publisher. The well-maintained MCP servers are the ones that ship inside a scheduler (Postiz, Trypost, Brightbean).

**Security posture:** official API + OAuth is far better than an API key to a scheduler, which is far better than cookie/session scraping. Cookie-based write paths hand a third-party process your full account session, break silently when the platform changes, and put the account at risk. For a community account, that is the whole asset.

## 5. GitHub ecosystem: schedulers

| Project | Observed stars | Last commit | License | Platforms | Approval workflow | Analytics | Infra | Verdict |
|---|---|---|---|---|---|---|---|---|
| `gitroomhq/postiz-app` | 42,526 | 2026-11-27 | AGPL-3.0 | 14, including X, LinkedIn, Reddit, Facebook, Instagram, Threads, TikTok, YouTube, Bluesky, Mastodon | None built in (comments only) | Yes | Docker + Postgres + Redis + storage | Default self-hosted scheduler; pair with an external approval gate and `postiz-agent`. |
| `trypostit/trypost` | 1,566 | 2026-11-26 | AGPL-3.0 | 13 | Yes: send for approval, one-click approve/reject | Yes | Docker Compose + Caddy, Laravel/PHP | Most agent-native: ships `.mcp.json`, `.claude/`, `AGENTS.md`, MCP server with 80+ tools. |
| `brightbeanxyz/brightbean-studio` | 2,680 | 2026-11-17 | AGPL-3.0 | 10+ | Best in class: stages none/optional/internal/internal+client, threaded comments, audit trail | Yes | Docker, Postgres 16 only, no Redis | Simplest infrastructure with the strongest review workflow; youngest codebase. |
| `inovector/mixpost` | 3,969 | 2026-03-16 | MIT | 10 | No | Yes | Laravel, MySQL/Postgres, Redis | Avoid: eight months stale; last work was patching around X's API change. |
| "Socialhub" | - | - | - | - | - | - | - | Does not exist as a credible project; drop it from evaluations. |
| `postmill-ai/postmill-app` | 354 | 2026-11-27 | unverified | claims 45+ | unverified | ? | Docker | Too new and unreviewed. |

AGPL is fine for internal use; it matters if you expose a modified version to others.

## 6. Content repurposing frameworks

This category is the weakest. The defensible picks:

- `gitroomhq/postiz-content-skills` (78 stars, created 2026-11-24, MIT): URL -> SEO article and 30-second video, scheduled into Postiz. Promising but three days old.
- `stevenflanagan1/social-ai-team` (288 stars, unlicensed): the best-designed per-platform writer structure. Copy the structure, not the files.
- `iamasters-academy/content-engine` (18 stars, 2026-09-14): channel-adapted pieces plus auto-publish via Upload-Post. Small and vendor-coupled.
- `MendleM/Pipepost` (5 stars, 2026-08-05): one source to multiple blog and social destinations via MCP. Interesting design, stale.
- `gokulsvision/Crewm8-Social-Media-Manager-Skill-Graph` (28 stars, 2026-11-22): 37 markdown skills, pure prompt graph, no execution layer.

**Recommendation:** build our own small skill instead of adopting any of these: a `brand-voice.md`, a `platform-rules.yaml` (limits, link policy, hashtag policy, hook patterns per platform), and a `/repurpose <url-or-path>` command that emits one file per platform into a git-tracked `queue/`. Anthropic's `skill-creator` gives the scaffold; `brand-guidelines` gives the voice structure.

## 7. Official API reality (2026)

| Platform | What is possible | Friction and cost | Implication |
|---|---|---|---|
| X | Posting, media, threads, and analytics via the official API. Pay-per-use, credit-based. | Official pricing page: $0.015 per post created; $0.200 for a post containing a URL; $0.010 for a summoned post; reads billed separately. Self-serve read cap 3M posts/month. | Posting is cheap; URL posts are about 13x. Replies are constrained to a summons model (likely, not officially confirmed); do not plan automated reply campaigns. AI reply bots need written approval. |
| Reddit | OAuth Data API, but closing. | Responsible Builder Policy: approval required; commercial use needs written approval. Changelog 2026-10-08: new public API requests stopped 2026-10-31; access removal begins 2027-01-12 for unregistered apps; remaining public API ends March 2027; RSS ended 2026-11-13. Devvit is the sanctioned automation path. | Plan for human posting or Devvit; do not build on keyless/RSS paths. Reddit also throttles substantially similar content across communities for 12 hours. |
| LinkedIn | Personal posting via Share on LinkedIn (`w_member_social`) is self-serve, free, OAuth. Company Page posting via Community Management API (`w_organization_social`) needs review. | About 150 requests/member/day; 100k/app/day. `r_member_social` closed to new requests. Organic carousel not supported via API; `PUBLISHED` is the only creation state. | Personal posting is easy; Page posting is a real application. Automation of likes/comments/messages is prohibited; 2026 enforcement targets automated comments and pods, with reach reduction to the account. |
| Meta | Graph API publishing for Pages and Instagram. | Standard Access covers assets you own; Advanced Access needs App Review and Business Verification. Instagram requires a professional account. Page Publishing Authorization and Page 2FA must be complete. Publishing is two-step: create container, poll status, publish. | Facebook/Instagram automation is feasible but gated; budget setup time and expect token-like failures if PPA/2FA are incomplete. |

## 8. Recommended stack

### Option A: local-first (recommended to start)

1. **Draft** with Claude Code and a custom skill built from `skill-creator` plus `brand-guidelines`: brand voice, per-platform rules, templates, and a `/repurpose` command.
2. **Approve** in a git-tracked `queue/`: each post file has frontmatter `status: draft|approved`. The approval is the frontmatter flip plus the human's explicit confirmation. Cheap, auditable, reversible.
3. **Publish** with the local tools: `xctl` for X official operations and its spend cap; the LinkedIn tool's prepare/approve/execute flow after live verification; the Instagram service for Meta surfaces; Reddit manually or through the guarded Reddit tool once API access is confirmed.
4. **Measure** weekly: export platform analytics and link them to UTM-tagged downstream actions.

### Option B: Postiz

Self-host Postiz on Coolify (Postgres, Redis, storage), install `postiz-agent` in Claude Code, and schedule via `posts:create` with an ISO date in draft mode first. Use the git queue as the approval gate because Postiz has none built in. Choose this when a calendar view, cross-platform metrics, and one queue justify the extra infrastructure.

### Option C: Trypost or Brightbean

Choose Trypost if the approval gate should live inside the scheduler and you want an MCP-native workflow (80+ tools, `.mcp.json`, approval). Choose Brightbean if you want the simplest infrastructure (Postgres only) and the strongest review stages. Both are younger than Postiz; check activity before committing.

**Decision rule:** start with Option A for X, LinkedIn, Reddit, Facebook, and Instagram. Add Postiz when scheduling volume or cross-platform analytics justify it. Never auto-publish; every path keeps a human approval bound to the exact post and account.

## 9. Implementation checklist

1. Decide which accounts are in scope and who approves each.
2. Verify X API pricing and scopes in the developer console; set `XCTL_SPEND_CAP`.
3. Verify current Reddit Data API access; if unclear, plan manual posting.
4. Create or verify the Meta app; complete Page Publishing Authorization, Page 2FA, and the Instagram professional account link.
5. Create `queue/` with one file per post and frontmatter: `platform`, `account`, `status`, `scheduled_for`, `utm`, `media`, `approval_by`.
6. Install `xctl` and its Claude Code plugin; run a dry-run post and a media upload.
7. Live-test one approved post per platform, starting with a low-stakes account or a private test.
8. Add a weekly analytics export and a learning-log entry.
9. Review tool activity monthly; remove any tool that has not been used or has gone stale.

## 10. Security notes

- Prefer official OAuth APIs. Avoid cookie/session-based write tools; they are a ban and credential-handling risk.
- Store tokens in the OS keychain or an environment/secret manager, never in shell history or committed files.
- Use least privilege: request only the scopes the operation needs; log out or revoke unused apps.
- Keep MCP servers local (stdio or loopback with bearer auth); do not expose them to the network.
- Bind approvals to the exact account, operation, input, and media hash where the tool supports it (the LinkedIn tool does).
- Do not install unreviewed forks that ask for OAuth tokens.

## Sources

GitHub metadata observed 2026-11-27: `gitroomhq/postiz-app`, `gitroomhq/postiz-agent`, `gitroomhq/postiz-content-skills`, `trypostit/trypost`, `brightbeanxyz/brightbean-studio`, `inovector/mixpost`, `anthropics/skills`, `davila7/claude-code-templates`, `stevenflanagan1/social-ai-team`, `ScrapeCreators/social-media-research-skills`, `Infatoshi/x-mcp`, `jordanburke/reddit-mcp-server`, `felipfr/linkedin-mcpserver`, `nirholas/XActions`, `stickerdaniel/linkedin-mcp-server`, `publora/skills`. Platform API sources checked 2026-11-27: X pricing (`https://docs.x.com/x-api/getting-started/pricing`), post creation (`https://docs.x.com/x-api/posts/create-post`), media upload (`https://docs.x.com/x-api/media/upload-media`), developer policy (`https://docs.x.com/developer-terms/policy`); Reddit Spam policy (`https://support.reddithelp.com/hc/en-us/articles/360043504051-Spam`), Responsible Builder Policy (`https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy`), changelog 2026-10-08 (`https://support.reddithelp.com/hc/en-us/articles/54353370049684-Changelog-October-8-2026`); LinkedIn Share on LinkedIn (`https://learn.microsoft.com/en-us/linkedin/consumer/integrations/self-serve/share-on-linkedin`), Community Management API access (`https://learn.microsoft.com/en-us/linkedin/shared/authentication/getting-access`), Posts API (`https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api`); Meta Graph API and Instagram Platform docs. Local tool statuses: the README files in `the xctl project`, `RedditApi`, `LinkedInApi`, `InstagramApi`, `TiktokApi` as of 2026-11-27.
