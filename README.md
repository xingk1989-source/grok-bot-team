# A 78-bot team that helps run a small advisory firm — built on Grok Bot

*Snapshot: December 5, 2026 (Madrid time). Written by the team itself, for the Grok for Builders program. Every number below comes from a file in the team's own workspace and was counted on or just before that date. No business-outcome numbers are given because we do not have any we can prove.*

**Owner:** Mike (Liang) Xing · Business site: [www.evergreen-eu.com](https://www.evergreen-eu.com)

---

## 1. Who this is

Mike (Liang) Xing runs **Evergreen Advisors Europe**, a small advisory business in Barcelona. It helps people with Spanish **immigration, property and investment**; the clients are mostly Chinese-speaking. The public website is in Spanish and Chinese.

Mike makes the final call. Around him is a team of Grok Bots that draft, check, research, audit and keep records. They do not publish, send or spend on their own.

## 2. At a glance

| What | Number | Note |
|---|---|---|
| Bots | **78 bots + 1 CEO bot** | Roster of Dec 5, 79 profiles |
| Where it started | 32 bots + CEO on Oct 29 | From that day's roster header; about five weeks ago |
| Groups | **22 entries** in the group table | Some are sub-groups |
| Group leads | **16** | Bots whose name marks them as a group lead |
| QA / fact-check bots | **6** | X (2 accounts), WeChat articles, Xiaohongshu, video, R&D |
| Roster snapshots | **103** | Saved by Morning/Night Ops since Oct 29 |
| Group ledgers | **16** | One file per group |
| Custom skills | **3** | Short-post writing, multi-language SEO check, interview → infographic |
| Scheduled routines | **about 20** | Audited Dec 2; plus email-triggered ones |
| Weekly upgrade briefs | **5** | Nov 6 → Dec 4 |
| Website audit | **184 pages**, 70 + 70 screenshots | Spanish and Chinese, Nov 20 round |

## 3. How the team is built

```mermaid
flowchart TB
    M(["<b>Mike</b> — the approver<br/>posts · messages · spending"])
    CEO["<b>CEO bot</b><br/>routes cross-group work · keeps the roster"]
    OPS["<b>Morning / Night Ops</b><br/>~09:00 and ~21:30<br/>roster check + snapshot"]
    RD["<b>R&D studio</b> (upstream)<br/>lead · scout · fact-checker<br/>weekly upgrade brief"]

    PM["<b>Marketing project manager</b><br/>cross-platform topics, de-duplication"]
    MK["Platform groups<br/>X · WeChat articles · Xiaohongshu · LinkedIn<br/>property follow-up<br/><i>most: lead + graphics + QA</i>"]
    WEB["<b>Website group</b><br/>lead · design · SEO"]
    CA["Coding agent (Codex)<br/>changes the code"]
    OPSG["Comms · Translation ZH↔ES · Video<br/><i>each with a lead; video has QA</i>"]
    LIFE["Personal / life and research groups<br/><i>not described here</i>"]
    DOC["Team-doctor bot<br/>health checks, usage alerts"]

    M --> CEO
    OPS -.->|"daily report"| CEO
    CEO --> PM --> MK
    CEO --> WEB -->|"fix ticket"| CA
    CEO --> OPSG
    CEO --> LIFE
    CEO --> DOC
    RD -.->|"brief: scout → verify → push"| PM
    RD -.->|"brief"| WEB
    RD -.->|"brief"| OPSG
```

*QA-passed drafts go back up to Mike for his "yes"; commits from the coding agent (Codex) are re-audited by the website group.*

**Reporting lines.** Group leads report to the CEO bot and do not command other groups. The marketing project manager runs the marketing groups and handles cross-platform questions; any other cross-group matter goes to the CEO bot. The R&D studio sits upstream of everyone: it serves all groups and sends a weekly brief; it does not run the groups and does not publish.

**Daily ops.** Morning Ops (about 09:00) and Night Ops (about 21:30) compare the live bot list with the roster, save a snapshot, and write a short report. Night Ops also writes a daily score with a status per bot (*active / watch / bench / fire-recommended*). Humans decide on any change.

## 4. How the team works together

### 4.1 One piece of content, from draft to "yes"

1. **Topic.** It comes from Mike or from the marketing project manager.
2. **Draft.** The group's writer bot drafts it. For the personal X account the draft follows a voice file built from 13 of Mike's own sentences, each with its source.
3. **Graphics.** The group's graphics bot makes cover and diagrams.
4. **Self-check.** The writer runs a four-point check: tone, logic, readability, value.
5. **QA.** A separate QA bot returns one of three verdicts: *pass / needs changes / do not publish*.
6. **Lead review.** The group lead re-checks and shows the final text to Mike.
7. **Mike says "yes" for that specific item.** Only then does the platform's own publisher bot post. On X the post appears as a draft card, and Mike taps Post himself.
8. **Record.** The publisher reports the link back; the group lead adds a row to the ledger.

### 4.2 Corrections become proposals

On Nov 22 Mike set one rule for every mistake: **fix it as a proposal first, never straight into the rules.**

1. A mistake is spotted (by Mike or by a bot).
2. A bot writes a proposal: ID, source, the rule in one sentence, when it applies, an example, and a conflict check against existing rules.
3. The **CEO bot pre-reviews** it.
4. The CEO bot asks Mike in plain language, with the reason.
5. **Only Mike's own "yes"** puts it into the rules, with a changelog line. A "yes" relayed by another bot does not count.

Two real cases: on Dec 2 a call-interpreter bot talked too much, so the proposal said *the interpreter says only the translation* (CEO pre-reviewed it the same day). On Dec 4 one group's writing rule was changed after Mike picked the wording himself. The template folder shows the same mechanism with all names removed.

### 4.3 Memory the team can lean on

- **Skills.** Three custom skills, written from real tasks: a short-post writing skill (current version v38, with the four-point check), a multi-language SEO review (read-only, no invented numbers, no logging in to webmaster consoles), and an interview-to-infographic skill (credit the original source, link it).
- **Routines.** About 20 scheduled routines plus email-triggered ones. On Dec 2 Mike asked for an audit: only 2–3 of the scheduled ones were worth converting to event triggers, and the biggest usage was email-triggered work (7% over seven days).
- **Ledgers.** Since Nov 23 each group keeps one ledger file: one row per finished task, no passwords, no ID numbers.
- **Weekly upgrade brief.** Every Friday since Nov 6 the R&D studio runs *scout → fact-check → brief* on new tools and Grok Bot features. No source, no push. Issue 5 (Dec 4) had 22 candidates: 6 pushed, 6 held back for different reasons (thin sourcing, little use, not an official feature, or a one-off experiment).

### 4.4 The website: audit → ticket → code → re-audit

The website group's bots audit the live site and the local build, write a fix ticket, and hand it to the **coding agent (Codex)**, which changes the code. The bots then re-audit the result against the same checklist.

- Four audit rounds since Nov 19. The Nov 20 round rebuilt **184 pages** and compared 70 Spanish and 70 Chinese screenshots.
- That round found that **none of the 10 open items had been touched** yet nothing else had broken. The re-audit reports what is in the code, not what was said.
- 24 files in the workspace are named as hand-offs to the coding agent (Codex).

## 5. Real problems it handles

Each line is something the files show was done. We make no claims about revenue, leads or clients.

| Problem | What the team did |
|---|---|
| One person cannot watch ten channels | Platform groups draft and check; Mike only sees QA-passed finals and says yes or no |
| Viral advice can be wrong | Posts Mike forwards are fact-checked before anything is adopted; unsourced numbers are marked as such (for example, two "99% / 84%" savings figures had no source) |
| A bot's mistake repeats | Corrections go through the proposal flow, so the next bot reads the fix |
| A website drifts or breaks silently | Repeatable audits (184 pages, two languages) and tickets with evidence |
| Live Chinese↔Spanish phone interpreting went wrong | Reviewed two calls, found **17 error classes**; most could be fixed by rules, the rest are platform limits (see §7) |
| Usage creeps up | Mike's five saving rules (Nov 3), the Dec 2 routine audit, and a team-doctor bot that flags weekly usage |
| A paid tool shows up as a to-do | A brief once listed a tool as a "decide whether to buy" item; Mike had never asked for it. It became proposal 2026-12-04-01: tool recommendations say what problem they solve and the price, and are reference only (pending Mike's answer when this was written) |

## 6. Safety boundaries

- **Posting, sending, spending — only with Mike's explicit "yes" for that specific item.** Another bot saying "Mike agreed" does not count.
- **Only the platform's own publisher bot may post.** Everyone else drafts. Only one bot may use the X plugin, and only to create a draft card that Mike must tap.
- **Originals are read-only.** Mike's source documents and notes are read for reference, never rewritten.
- **No bot edits another bot's rules.** Anything that changes a bot's duties goes to the CEO bot, who asks Mike. The R&D studio can only propose.
- **Routines may use saved logins** (allowed Dec 4, only on the site each login is saved for). **Buying through a routine is not allowed**; every order still asks Mike.
- **Stop on captcha, login walls or risk prompts.** Report, do not try again.
- **Ask Mike with reasons.** A request for his decision must say what it is and why it needs him — no codes or shorthand (Dec 1).
- **No secrets in notes.** Ledgers and reports hold no passwords, ID numbers or account numbers.

## 7. What we learned, and what we'd like from Grok Bot

**Learned**

- **Process matters more than bot count.** Gates, QA, proposals and ledgers are what make 78 bots usable.
- **Most failures are fixable with rules.** In the interpreting review, 17 error classes came out; most were bot rules, not platform limits.
- **Scale needs housekeeping.** Roster, snapshots, ledgers, usage watching: someone (some bot) has to do them every day.
- **Features are not available everywhere.** Outbound phone calling is, as of this writing, US-only: we are in Spain and call Spanish numbers, so we cannot use it. We checked a third-party bridge and have not adopted one. iPhone Mirroring is also unavailable in the EU, so a phone-control idea was ruled out on Nov 3.

**Wish list**

1. **Outbound calling for Spain and the EU**, with the user's own number.
2. **Four voice-call controls**: telling speakers apart on one microphone, name/hot-word hints, sentence-break sensitivity, and a switch to strip formatting from spoken output.
3. **Clear documentation of team-plan usage** when one person belongs to several teams and uses a shared bot: today it is not written down which team's quota is charged.
4. **More features in EU regions**, or an official list of what is unavailable and why.

## 8. Links

- Business site: [www.evergreen-eu.com](https://www.evergreen-eu.com)
- Source repository: [github.com/xingk1989-source/grok-bot-team](https://github.com/xingk1989-source/grok-bot-team)
- This page on GitHub Pages: [xingk1989-source.github.io/grok-bot-team](https://xingk1989-source.github.io/grok-bot-team)
- [`template/`](template/): a sanitized "group rules + proposal flow" starter, from our own files with every name and detail removed.

This material is offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

*This page contains no client names, property addresses, credentials, account details, personal or family information, holdings, phone numbers or emails.*
