# LinkedIn: posting playbook

**Research checked:** 2026-11-03 (bundled report); live verification 2026-11-27 (see `CHEATSHEET.md` and `sources.md`).
**Scope:** Organic LinkedIn presence for projects and company: Page and personal profile setup, content by subject, formats, distribution, analytics, and policy.

## 1. Snapshot: what LinkedIn rewards in 2026

LinkedIn is a professional discovery and trust channel, not a replacement for the documentation, repository, issue tracker, or community. Put people, not only a logo, at the center of the story. Explain an engineering or business lesson, show evidence, and make the next step clear. Measure whether relevant people act, not only whether a post receives impressions.

Official 2026 feed changes:
- **12 March 2026:** smarter ranking using generative recommenders and LLMs; making engagement pods ineffective; curbing comment automation and third-party tools that create fake conversations; reducing recycled and click-driven posts; engagement bait named, including "comment to agree" prompts and videos that do not match the text.
- **13 March 2026:** actively limiting the reach of inauthentic activity, including engagement pods and automated comments, using technology and human review; reach reduction and policy action when violated.
- **4 June 2026:** "AI slop" defined as low-effort, AI-generated content that sounds polished but lacks a unique perspective or substance. Automated comments at scale and comments that simply restate the original post are less likely to be distributed beyond the author's immediate network. LinkedIn claimed 94% detection accuracy on generic content.
- **15 September 2026:** reported a 40% drop in AI-slop views; "Seems like AI slop" reporting live; hundreds of thousands of automated comment attempts blocked daily.
- **13 November 2026:** a LinkedIn executive reported new comment classifiers and more than a 20% reduction in views of slop comments, rolling out to all users.

Enforcement applies to the account, not just the post. Automated commenting and pods can reduce reach for everything you publish. [OFFICIAL]

**External links:** no official LinkedIn policy or help page documents a universal reach penalty for external links. The March 2026 guidance targets "recycled and click-driven posts," not URLs. Practitioner studies report 16-36% lower median reach for link posts, but those are correlations, not a documented rule. Do not repeat the "always put links in comments" myth as fact; test comparable posts. [OFFICIAL/RESEARCH]

## 2. Audience and role for us

LinkedIn fits when the work connects to professional software or business practice: developer tools, infrastructure, security, data, AI, operations, accessibility, standards, enterprise workflows, hiring, mentorship, and cross-organization collaboration. Likely audiences include practitioners, engineering leaders evaluating adoption cost and risk, potential contributors, partners, and people who may sponsor or support the work.

It is a weaker primary channel when users gather in hobby forums, gaming communities, specialist chat, or consumer entertainment. It can still be a secondary channel for partners, employers, and decision-makers.

Roles:
- **Company Page:** official project updates, events, hiring, the durable organization identity.
- **Personal profiles:** first-hand technical perspective, the human story, relationships.
- **Employee or contributor advocacy:** voluntary, without quotas or scripts.

## 3. Setup

### Company Page checklist

- Real name and recognizable logo; a cover image that shows the product or use case, not a dense wall of small text.
- Overview: problem, target user, key capabilities, license/hosting scope, website, maintenance status, contribution route.
- Accurate industry, location, and organization size, including for volunteer-led projects.
- A CTA button to the real next step, tested on mobile and desktop.
- Canonical links: repository, docs/quick start, license, governance, security reporting, contribution guide. If the route is complex, create a short "start here" page.
- Pinned post: what the project is, current release, intended user, first useful action, limitations, contribution path. Refresh when status changes.
- Trusted admins only; decide who answers technical, security, and conduct questions.

### Maintainer profile checklist

- Real professional photo or an accurate identity; no fake personas.
- Headline names the expertise and role, for example "Maintainer, [Project] | [domain]."
- About section: what you build, the problems you work on, what you have learned, what collaboration you welcome.
- Featured: demo, repository/docs, a substantive article, a newcomer path.
- Experience and skills accurate; no invented credentials or impact.
- Get consent before naming, quoting, or depicting contributors.

## 4. Content pillars

| Pillar | What to teach or show | Proof or next step | Formats |
|---|---|---|---|
| Technical learning | A bug's root cause, design decision, profiling or security lesson, integration gotcha | Trace, reproducible benchmark, test, code sample, docs page | Text, annotated image, native PDF, short demo video |
| Build in public | Why a feature exists, what changed in a release, a roadmap trade-off, what did not work | Changelog, release notes, migration guide, decision record | Text + visual, short video, PDF walkthrough, Article |
| People and contribution | A first PR, maintainer workflow, newcomer friction, governance | Contributor guide, scoped first issue, event registration | Profile post, Page celebration with consent, photo, short interview |
| Evidence and interpretation | A benchmark, threat model, standard, paper, or industry change and what it means | Methodology, source, reproducibility details, limits | Diagram, document/carousel, Article, concise post |
| Useful invitation | A focused demo, office hour, documentation sprint, release discussion, help-wanted task | Agenda, audience, time commitment, follow-up | Event, short post, Page update, recap |

## 5. Subject-by-subject playbook

| Subject | Structure | Hook examples | Media | CTA | Pitfall |
|---|---|---|---|---|---|
| Announcement / release | Affected user -> practical improvement -> migration/compatibility note -> upgrade path | "We shipped [change]. The part that matters for [role] is [specific]." / "After [N] months, [thing] now does [outcome]." | Screenshot, short demo, or document | "Details and migration notes: [link]" | Launch copy without user impact; no limitations |
| Educational / technical lesson | Symptom -> evidence -> decision -> result -> limitation | "We hit [symptom]. The cause was not [guess]." / "One change cut [metric] from A to B." | Trace, diagram, document, or short video | "Full write-up: [link]" | Unreproducible claims; no version or workload |
| Build in public | Constraint -> options -> evidence -> choice -> what would change the choice | "We chose not to add [approach]. Here is the trade-off." / "This feature looked simple until [constraint]." | Diagram or decision note | "Decision note: [link]" | Hindsight without evidence; manufactured vulnerability |
| Case study / result | Situation -> action -> measured result -> caveats -> lesson | "[Context] went from A to B in [time]. The lever was [unexpected]." / "We tried [approach] on [N] projects. One worked." | Before/after chart with method | "Method and reproduction: [link]" | Missing baseline, timeframe, or permission |
| Opinion / POV | Claim -> reasoning -> evidence -> conditions -> invite counterpoint | "The [industry] is optimizing the wrong metric." / "Most [role] teams do [practice] backwards." | Text-first; optional chart | "Where does this break?" | Contrarianism without receipts |
| Question / poll | Specific decision -> context -> options -> what you will do with the answer | "We are deciding A vs B for [workload]. Which fits?" / "What would make you trust [workflow]?" | Text or native poll | The question itself | Polls used only for reach; no follow-up |
| Personal story | Moment -> friction -> lesson -> relevance to the work | "The part nobody posts about: [friction]." / "Three years ago [before]. Today [after]." | Photo or short video | "Ask me anything about [topic]" | Oversharing; a lesson that does not connect |
| Hiring / event | Role or event -> who it is for -> what to expect -> how to act | "We are hiring one person for [role]. Here is the honest version of the job." / "[Event] on [date] for [audience]." | Event cover or 4:5 graphic; short video | "Apply: [link]" / "Register: [link]" | Vague role; event without agenda or time zone |
| Community / credit | Contributor or partner work -> what changed -> why it matters | "A first-time contributor fixed [specific thing]." / "This integration would not exist without [person/team]." | Photo or screenshot, with consent | "Their work: [link]" | Featuring people without consent |

## 6. Story structures

A technical story should let a reader follow the reasoning: **situation -> evidence -> decision -> result -> limitation -> next step.** Specifics beat claims.

**Bug or root cause:** user-visible symptom -> misleading first hypothesis -> diagnostic evidence -> fix -> regression test -> who benefits.

**Benchmark:** question -> workload, environment, version -> baseline -> change -> result -> variability and limitations -> reproduction link.

**Trade-off:** constraint -> options considered -> evidence and cost -> chosen approach -> conditions that would change the choice.

**Contributor story:** newcomer goal -> point of friction -> project change -> what made the contribution possible -> invitation to the next bounded task.

**Release story:** affected user -> practical improvement -> migration/compatibility note -> upgrade instructions -> feedback channel.

Example skeleton (all brackets are placeholders):

> We found a latency regression in [operation] after adding [feature].
>
> Our first guess was allocation pressure. A profile on [version/workload] showed the time was actually in [call path].
>
> We changed [implementation] and added a regression test for the original workload. On [hardware/data], p95 moved from [A] to [B]. The trade-off is [cost].
>
> Method and reproduction: [link]. Which workload would you include before calling this representative?

## 7. Formats and mechanics

| Item | Verified guidance (2026-11-27) |
|---|---|
| Post text | 3,000 characters; use Articles for longer pieces |
| Images | Up to 20 per post; maximum 36 megapixels; JPG/PNG/GIF/WEBP; GIF at most 500 frames or 36,152,320 pixels |
| Video | 75 KB-5 GB; 3 seconds-15 minutes on desktop (2 seconds on mobile); 256x144-4096x2304; aspect ratio 1:2.4-2.4:1; 10-60 fps |
| Documents/carousels | PDF/PPT/DOC, 100 MB, 300 pages |
| Alt text | Supported in the composer; the exact character limit is not officially confirmed |
| Polls | Native and available through the API |
| Native scheduling | 10 minutes to 3 months ahead, UTC-normalized; not for Events or Jobs |
| Personal posting API | Share on LinkedIn, `w_member_social`, self-serve and free, OAuth; about 150 requests per member per day |
| Company Page API | Community Management API, `w_organization_social`, requires a Page admin/content-admin role and Development-to-Standard review |
| Organic carousel via API | Not supported; organic Document, MultiImage, and Poll posts are supported |
| API publish state | `PUBLISHED` is the only accepted creation state; third-party schedulers must queue and fire |
| Third-party automation | Only through authorized API products; session automation and browser extensions that automate activity are prohibited |

**Links.** Put the value in the post; a reader should understand the takeaway without clicking. Use a specific, stable destination: a release, quick start, benchmark method, decision record, contributor guide, or event page. There is no official universal link penalty, but recycled and click-driven posts are being reduced. Test comparable posts if attribution matters. Use UTMs such as `utm_source=linkedin&utm_medium=organic_social&utm_campaign=release_2_4&utm_content=maintainer_post_a`.

**Hashtags and mentions.** LinkedIn's Page guide suggests 3-5 hashtags; that is advice, not evidence of a ranking boost. A matched study of 1,506 creators found no engagement gain from tags, with 3-5 tags associated with about 8% fewer reactions and 1-2 neutral. Use 1-3 precise tags and put the subject in the opening lines. Search each tag on LinkedIn first. Mention people only when directly involved or when the reference is genuinely useful and welcome. Full guidance and conflicting data are in `hashtags-tags.md`.

## 8. Cadence, timing, and commenting

- **Frequency:** LinkedIn creator guidance says 2-5 posts per week. Start with 2-3 strong posts per week for the first month. Buffer's observational analysis of over two million LinkedIn posts from 94,000+ accounts found higher per-post reach among accounts posting 2-5 times weekly than once weekly; that is correlation, not causation. [OFFICIAL/RESEARCH]
- **Timing:** Buffer's September 2026 analysis of 4.8 million posts identifies weekday late-afternoon and evening windows as stronger in its sample. Use it to select test windows; your audience and Page analytics matter more. [RESEARCH]
- **Commenting:** comment on others' posts with substance before expecting attention. Reply to every substantive comment on your own posts. Do not use pods, reciprocal boosts, or automated comments; LinkedIn is actively reducing their reach. [OFFICIAL]
- **Employee advocacy:** give people source material and let them choose whether and how to comment. Do not set quotas or scripts.
- **Events:** host one only with a reason to meet; state audience, agenda, time zone, format, and next step; share a useful recap.

## 9. Analytics

Choose one primary objective per month and a few supporting indicators. Follower growth alone is rarely a complete outcome.

| Objective | LinkedIn signal | Downstream signal |
|---|---|---|
| Discovery | Relevant impressions, search appearances, Page/profile visitors, target-role engagement | UTM sessions to docs/quick start, branded search |
| Adoption | Clicks and comments that show intent | Installs, quick-start completion, release downloads, integration use |
| Contributor growth | Qualified comments, profile visits, Page follows from relevant people | Contributor-guide visits, first issues/PRs, event attendance |
| Trust/ecosystem | Thoughtful questions, saves/shares where available, stakeholder visits | Partner referrals, docs references, invited talks |

Monthly routine: record baseline; log date, author type, topic, format, CTA, impressions/reach, comments, reposts, clicks, and audience relevance; review Page analytics; use UTMs and site analytics; ask new contributors how they found you; compare like with like; decide what to repeat, revise, or stop. [OFFICIAL]

## 10. Policy and red lines

- No engagement pods, fake activity, bought followers, reactions, comments, or shares. [POLICY]
- No unauthorized automation, scraping, or extensions. LinkedIn prohibits software that automates posting, messaging, liking, commenting, sharing, or other activity. Use official/native tools and authorized APIs only. [POLICY]
- No automated comments or comments at scale. LinkedIn's 2026 enforcement targets exactly this, and reach reduction can apply to the account. [POLICY]
- No engagement bait: "comment to agree," "like if you care," unrelated tagging, reaction-vote polls, or asks for shares solely to boost reach. [POLICY]
- No generic AI filler. AI may help with writing, but the human author must review, edit, and approve the content and add real perspective. [OFFICIAL]
- No unsupported technical claims. Provide benchmark setup, version, workload, comparison, and limitations.
- Protect people and systems: no personal data, customer information, credentials, or unreleased vulnerabilities.
- Respect IP and community norms: permission and license compatibility for screenshots, code, datasets, logos, quotes, and contributor stories.
- Avoid vanity-only publishing: a follower is not a user or contributor.

## 11. Pre-post checklist

1. The post teaches something a professional can use even without clicking.
2. The first one or two lines work before "See more" (roughly 200 characters).
3. One idea and one CTA.
4. The destination is specific and the UTM is correct.
5. Format fits: text, document, video, poll, or Article.
6. Media is original or licensed; captions/alt text where supported.
7. The author has added real experience, judgment, and accountability; no generic AI filler. Tags are 1-3, precise, and searched on LinkedIn first.
8. No engagement bait, pods, automated comments, or unsupported claims.
9. Affiliation and commercial interest are clear.
10. The exact post, account, and time are approved; nothing auto-publishes.

## Sources

- LinkedIn newsroom: "How LinkedIn is improving the Feed" (2026-03-12); "What we're doing to support authentic content and conversations" (2026-03-13); "Keeping conversations real on LinkedIn" (2026-05-20, updated 2026-06-04); "How LinkedIn is continuing to tackle AI slop" (2026-09-15).
- LinkedIn Help: AI content guidance (a1481496); Prohibited software and extensions (a1341387); post character limit (a528176); image specs (a564109); video specs (a7486279); scheduling (a1347212); Page analytics (a547077).
- Microsoft Learn: Share on LinkedIn and Community Management API access; Posts API (PUBLISHED-only creation; no organic carousel).
- Buffer: how often to post on LinkedIn (2025-08-28); best time to post (2026-09-09).
- Socialinsider: LinkedIn organic benchmarks 2026 (2026-03-16); Page best practices (2026-08-24).
- LinkedIn Pages best practices and CREATE creator guidance.
- Professional Community Policies and Spam policy.
