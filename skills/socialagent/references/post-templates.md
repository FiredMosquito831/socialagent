# Post generation protocol and templates

**Version:** 1.0 (2026-11-27)
**Purpose:** The repeatable way Claude drafts community posts for this project, plus reusable templates and QA checks.

## 1. The generation protocol

### 1.1 Inputs

For each request, gather or infer (state assumptions explicitly):

- Platform(s) and account.
- Archetype (see `PLAYBOOK.md`, section 3.1).
- Goal: awareness, qualified visit, feedback, signup, contributor, hire.
- Verified facts: what changed, why it matters, proof, limitations, canonical link.
- Audience: who specifically; what they use today; what they care about.
- Media available: screenshot, demo video, diagram, photo.
- Constraints: confidentiality, approvals, brand voice, claims we cannot make.
- Candidate tags: topic terms from the real post. Check current tag rules in `hashtags-tags.md`.

If a fact is missing, use an explicit bracketed placeholder and list it under "Open questions." Never invent numbers, users, quotes, testimonials, or benchmarks.

### 1.2 Steps

1. Write the one-sentence message: "[Specific audience] can [outcome] with [thing] because [proof]."
2. Choose one archetype and one template per platform.
3. Write three hook variants before the body.
4. Draft each platform version natively. Do not copy text across platforms.
5. Add one CTA and one canonical link with a UTM.
6. Choose platform-specific tags for classification, not reach. Say the topic plainly in the first line, title, or caption too.
7. Run the universal QA checklist (section 3) and the platform notes.
8. Present the result in the output format below.

### 1.3 Output format

- Platform, account, archetype, goal.
- Recommended draft, plus two hook alternatives where useful.
- Character count against the platform limit.
- Media recommendation and alt text.
- Tag set, count, and one sentence explaining why each tag was chosen.
- Suggested posting window with a caveat.
- Checklist result (pass, or what still needs verification).
- Open questions and facts that must be confirmed before publishing.

## 2. Hook bank

### 2.1 Universal patterns

1. **Outcome:** "X now does Y in Z."
2. **Specific number:** "We cut [metric] from A to B."
3. **Mistake:** "I wasted N hours on X so you don't have to."
4. **Contradiction:** "Everyone says X. We tried it; here is what happened."
5. **Before/after:** "Before: [pain]. After: [result]."
6. **Question:** "How do you handle [specific situation]?"
7. **Curiosity plus proof:** "The bug was not where we thought."
8. **Direct address:** "If you [specific job], this saves you [specific pain]."
9. **Story:** "Last week a user showed us [specific thing]."
10. **Limit-first:** "This does not do X yet. Here is what it does."

### 2.2 Hook rules

- The first line earns the second. Specific beats clever.
- No clickbait, fake urgency, or superlatives without evidence.
- Do not ask for likes, shares, votes, stars, or comments as a favor.
- Match the platform's tone: X is compressed, LinkedIn is professional, Reddit is plain and community-specific, Facebook is conversational.
- Avoid emoji unless the brand voice uses them. Avoid hashtags in the hook.

## 3. Universal QA checklist

1. **Facts:** every claim verified; placeholders filled; no invented numbers, quotes, users, or customers; benchmarks include method, version, conditions, and limits.
2. **Value:** a reader learns or can do something even without clicking.
3. **One idea, one CTA.**
4. **Link:** works; canonical; UTM correct; mobile destination; no shortener or redirect chain.
5. **Platform:** exact rules checked; format, length, and media within current limits; community-specific rules checked for Reddit and Facebook Groups. Tags fit the platform count, are relevant, and are not copied from another channel.
6. **Disclosure:** affiliation and commercial interest clear; sponsored content labeled; AI-generated media disclosed where required.
7. **Privacy and security:** no secrets, customer data, personal data, or unreleased vulnerabilities.
8. **Media:** owned or licensed; alt text or captions; correct aspect ratio; no third-party watermark.
9. **Tone:** native to the platform; no engagement bait; no duplicated text across channels.
10. **Approval:** the exact post, account, and time are approved; nothing auto-publishes.

## 4. X templates

### 4.1 Release or announcement

> [Project] [version] is out: [what changed] for [who].
>
> [One concrete result or a detail from the demo.]
>
> Known limit: [truth]. Migration note: [if any].
>
> Quick start: [link]
>
> Feedback wanted: [one question]

### 4.2 Technical lesson

> We hit [symptom] on [version/workload].
>
> The first guess was [hypothesis]. The trace showed [evidence].
>
> We changed [approach]. On [conditions], [measured result].
>
> Trade-off: [cost]. Repro: [link]
>
> Which workload should we test next?

### 4.3 Demo

> [What it does] in [time]. No [common pain].
>
> [One sentence on how it works.]
>
> Try it: [link]

### 4.4 Thread

1. Hook: the result or lesson, useful on its own.
2. Context: the problem and who has it.
3. Approach: the specific change or method.
4. Evidence: demo, number, or test.
5. Trade-off or limitation.
6. Next step and link.

Rules: every post should add information; do not stretch a single idea across ten posts; do not hide the explanation behind teasers; put the link where it is useful.

### 4.5 Feedback question

> We are deciding [specific decision]. Options: A [trade-off], B [trade-off].
>
> If you have run [workflow], what would you choose and why?
>
> Context: [link]

### 4.6 Contributor or community invite

> We need help testing [behavior] on [platform/version].
>
> The bounded task: [what to do]. Done means [acceptance criteria].
>
> Start here: [issue/docs link]. Tell us what blocked you.

### 4.7 X rules of thumb

- One idea per post; short paragraphs; 0-2 relevant tags inside the sentence, never a row at the end.
- Media should be legible without audio; add alt text.
- Links are allowed; keep the context in the post. X's pay-per-use API makes URL-bearing posts more expensive, so decide link placement deliberately.
- No engagement bait, mass mentions, or automated replies.
- Threads only when each post adds value.

## 5. Reddit templates

### 5.1 Launch or value post

> **Title:** [Factual: what it does or what result the post demonstrates]
>
> [The problem in the user's words, one short paragraph.]
>
> What I built: [who it serves and the central capability, not every feature.]
>
> Evidence: [demo, command, screenshot, or before/after. Say what works today versus what is planned.]
>
> Trust details: [license, project status, supported platforms, install requirements, privacy/security relevant to the use case, known limitations.]
>
> Transparency: I am the [maintainer/author]. [Commercial interest, if any.]
>
> One question: [specific feedback that informs a real decision.]

### 5.2 Title patterns

- "I built [small tool] to [specific task]"
- "[Task] without [common pain]"
- "How we cut [metric] from A to B in [context]"
- "[Tool] for [audience]: feedback on [specific decision]"

Avoid hype, superlatives, "please support," and vague "open source" claims without a license.

### 5.3 Comment or reply pattern

> [Direct answer to the question.]
>
> [Specific step, example, or evidence.]
>
> [Only if relevant and allowed: "I maintain [project], which does X. Disclosure: I am the maintainer."]

### 5.4 Two skeletons

**Developer utility**

> Title: I built a small [language] CLI to [specific task]
>
> I kept running into [problem] when [context], so I made a tool that [core capability]. It supports [scope] today; [other platform] is not implemented.
>
> The project is [license]-licensed and maintained here: [repository]. The demo shows [one workflow]. Setup requires [prerequisites]; full steps are in the README. I maintain the project. The main limitation is [limitation].
>
> For people who [workflow], is [specific output] clear enough to trust? What would make you reject this approach?

**Self-hosted software**

> Title: I made a self-hosted [tool] for [specific user]
>
> I wanted a simple way to [job] without [pain]. This is a small self-hosted app with [key capabilities]. It is still early: [limitations].
>
> Source and license: [repository]. A [length] demo shows [workflow]. The Compose file, data location, update steps, and backup notes are documented. I am the maintainer. If you run [environment], what would you want to know before putting this on your network?

### 5.5 Reddit rules of thumb

- Read the target subreddit's current rules, pinned posts, and recent successful posts before writing a word.
- Do not use hashtags. Use the required flair and put natural topic words in the title and body.
- One community at a time; never paste the same post into several subreddits.
- Disclose affiliation; do not disguise promotion as a neutral recommendation.
- No vote, star, or upvote requests.
- Stay for the replies; answer the question asked.
- If a moderator removes the post, stop. Do not repost or evade.

## 6. LinkedIn templates

### 6.1 Story structures

**Bug or root cause**

> [Symptom a practitioner recognizes.]
>
> We assumed [wrong hypothesis]. The trace showed [evidence].
>
> The fix was [specific change]. We added [regression test/check].
>
> On [conditions], [result].
>
> The trade-off: [cost or limitation].
>
> Full write-up: [link]. What would you test next?

**Benchmark**

> Question -> workload/environment/version -> baseline -> change -> result -> variability/limitations -> reproduction link.

**Trade-off**

> Constraint -> options considered -> evidence and cost -> chosen approach -> conditions that would change the choice.

**Contributor story**

> Newcomer goal -> point of friction -> project change -> what made the contribution possible -> invitation to the next bounded task.

**Release story**

> Affected user -> practical improvement -> migration/compatibility note -> upgrade instructions -> feedback channel.

### 6.2 Example skeleton

> We found a [specific] regression in [operation] after adding [feature].
>
> Our first guess was [hypothesis]. A profile on [version/workload] showed the time was actually in [call path].
>
> We changed [implementation] and added a regression test for the original workload.
>
> On [hardware/data], p95 moved from [A] to [B]. The trade-off is [cost]. Method and reproduction: [link].
>
> Which workload would you include before calling this representative?

All brackets are placeholders. Replace them with verified facts.

### 6.3 Formatting

- The first one or two lines must work before "See more" (roughly 200 characters).
- Short paragraphs and white space; one idea.
- Documents/carousels for sequential explainers; native video with captions for demos.
- A specific destination, not a generic home page.
- A genuine question, not engagement bait.

### 6.4 LinkedIn rules of thumb

- No engagement pods, automated comments, or coordinated early reactions.
- No generic AI filler; the human author adds facts, judgment, and accountability.
- No unsupported technical claims.
- Use 1-3 precise hashtags. Official Page guidance says 3-5, but outcome data shows no reach boost. Put topic words in the opening lines.
- Comment on others' work with substance before expecting attention.

## 7. Facebook templates

### 7.1 Page announcement

> [What changed] for [who].
>
> [The one thing it changes for them.]
>
> [What to do next; details in the first comment.]

### 7.2 Educational

> [Task] in [three to five] steps:
>
> 1. [Step]
> 2. [Step]
> 3. [Step]
>
> The one gotcha: [gotcha].
>
> Which step trips you up?

### 7.3 Case study

> [Client or context] had [constraint].
>
> We did [intervention].
>
> Result: [number] in [timeframe]. Caveat: [conditions and baseline].
>
> The lesson: [transferable lesson].
>
> Full breakdown in the first comment.

### 7.4 Opinion

> [Claim.]
>
> Most people do [common practice] because [reason]. But [evidence or experience].
>
> [Concession: where the common practice still makes sense.]
>
> [Restate the position with conditions.]

### 7.5 Question

> [Specific question.]
>
> Context: [the decision and why it matters].
>
> My answer: [your own answer first].
>
> [Invite dissent: "What am I missing?"]

### 7.6 Behind the scenes

> [The part nobody posts about.]
>
> [The friction.]
>
> [What we did; what it cost or taught.]

### 7.7 Reel script

- 0-2 seconds: the payoff on screen.
- 2-10 seconds: the problem.
- 10-30 seconds: three beats or a demo.
- 30-40 seconds: the result and one CTA.

Rules: 9:16, 1080x1920, original asset, no third-party watermark, captions, first frame carries the hook.

### 7.8 Event or hiring

> [What, when, where.]
>
> [Who it is for and what to expect.]
>
> [How to act: event link in the first comment, or apply in the comments.]

### 7.9 Facebook rules of thumb

- Put the substance in the post; links go in the first comment and are pinned where appropriate.
- No engagement bait; it is explicitly demoted.
- Groups are conversations, not broadcast channels; seed and participate, do not paste Page captions.
- Use 1-3 relevant tags in the caption; 5 is the Meta maximum, with minimal capitalization.
- Disclose AI-generated photorealistic video or audio.
- Use licensed audio for Reels.

## 8. Worked adaptation example

This example is fictional. Replace every bracket with verified facts.

**Source fact sheet:** "Acme CLI v1.4 adds CSV export to the `report` command. Works with the existing JSON export. Tested on macOS and Linux; Windows support is planned. Demo: 12-second terminal recording. Docs: [link]."

**X**

> Acme CLI v1.4: `report` can now export CSV as well as JSON.
>
> Same data, one flag: `acme report --format csv`.
>
> Known limit: Windows is not supported yet. Docs: [link]
>
> Which export format should we add next?

**Reddit (only if the community allows project posts; disclose)**

> Title: Acme CLI v1.4 adds CSV export to the report command
>
> We kept getting asked for spreadsheets after `acme report`, so v1.4 adds `--format csv`. It uses the same data as the JSON export; no new flags beyond the format switch.
>
> It is tested on macOS and Linux. Windows is not supported yet. MIT-licensed; source and docs: [link]. I maintain the project.
>
> For people who pipe reports into BI tools, is there a column or type that would make the CSV more useful?

**LinkedIn**

> We added CSV export to Acme CLI this week. The interesting part was not the file writer; it was keeping the CSV and JSON output semantically identical.
>
> We reused the same export model and added a schema test that compares both formats row by row. On our sample dataset, the test caught two type mismatches before release.
>
> The limitation: Windows is still unsupported. If you maintain a CLI with multiple output formats, the test is in [link].
>
> What do you check before trusting an export?

**Facebook (Page, with the link in the first comment)**

> Acme CLI v1.4 now exports CSV as well as JSON. Same data, one flag.
>
> We added it because teams kept asking for a spreadsheet-friendly output after `acme report`.
>
> Tested on macOS and Linux; Windows is coming later. Full docs and the demo are in the first comment.
>
> If you use the report command, which format do you actually open first?

**Tag sets for this example, chosen for classification only**

- X: no tag needed; the opening line already names the change.
- Reddit: none; use the community's "Show and tell" or equivalent flair.
- LinkedIn: `#DeveloperTools #DataExport`, with the topic also in the first line.
- Facebook: `#AcmeCLI #CSVExport` in the caption.

Tags are illustrative. Search each on the platform before using it.

## 9. Hard constraints

- **Hacker News:** never generate or AI-edit submissions or comments. Provide a factual outline only; the human writes the final text in their own words.
- No invented facts, numbers, users, quotes, or benchmarks.
- No engagement bait, vote/star/Like solicitation, or coordinated amplification.
- No fake accounts, pods, bought engagement, or mass DMs.
- No duplicate or near-duplicate text across platforms.
- No tag stuffing, unrelated trending tags, or copied tag blocks.
- No publication without human approval for the exact post, account, and time.
- Platform and community rules override every template here.

## 10. Maintenance

- Update templates when platform rules or specs change; record the date.
- Keep all examples fictional or clearly placeholdered.
- When a template consistently underperforms, change one variable at a time and log the result in `learning-log.md`.
