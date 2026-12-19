<p align="center"><a href="https://galasulin.github.io/linkedin-agent-he/"><img src="docs/showcase/hero.png" alt="linkedin-agent-he: a Hebrew-first LinkedIn agent skill with a Hebrew humanizer and an approval gate" width="100%"></a></p>

<div align="center">

# linkedin-agent-he

**A Hebrew LinkedIn agent that runs as an AI agent skill: it finds topics, writes the post, designs a poster, sends everything for approval, and publishes only after the account owner explicitly approves.**

🇬🇧 English · 🇮🇱 [עברית](README.he.md)

![Hebrew](https://img.shields.io/badge/Hebrew-RTL_native-2F8F5B?style=for-the-badge)
![Playwright](https://img.shields.io/badge/Playwright-browser_publishing-2EAD33?style=for-the-badge)

![Python](https://img.shields.io/badge/he__check.py-no_dependencies-3776AB?style=flat-square&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-in_use-success?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

[**Live demo**](https://galasulin.github.io/linkedin-agent-he/) · [Screens](#screens) · [Architecture](#architecture) · [Tech](#technical-parameters)

</div>

<p align="center"><a href="https://galasulin.github.io/linkedin-agent-he/"><img src="docs/assets/demo.gif" alt="Interactive demo: idea, 3 hooks, draft, humanizer, score, approval card, mock post" width="860"></a><br><sub>The live demo steps through the whole flow with a fictional post and the real output of <code>he_check.py</code>.</sub></p>

## At a glance

| | |
|---|---|
| **Type** | AI agent skill (`SKILL.md`) + a standalone Hebrew text checker (`he_check.py`) + an interactive demo page |
| **Status** | In regular use on the account owner's LinkedIn |
| **Stack** | AI agent skills · Playwright MCP · Python 3 (standard library only) · Google Drive connector |
| **My role** | Workflow, approval and safety rules, Hebrew hook library, humanizer rules, browser publishing steps, the checker, the demo |
| **Live demo** | [galasulin.github.io/linkedin-agent-he](https://galasulin.github.io/linkedin-agent-he/) |
| **Languages** | Hebrew (posts and all agent replies) · English (skill instructions, docs) · demo page in both |

## Screens

<table>
<tr>
<td width="33%"><a href="docs/assets/demo-1.png"><img src="docs/assets/demo-1.png" width="100%"></a><br><sub><b>Idea</b> · one batched question, missing number becomes a placeholder</sub></td>
<td width="33%"><a href="docs/assets/demo-2.png"><img src="docs/assets/demo-2.png" width="100%"></a><br><sub><b>Humanizer</b> · auto-fixes and flagged stock phrases on the draft</sub></td>
<td width="33%"><a href="docs/assets/demo-3.png"><img src="docs/assets/demo-3.png" width="100%"></a><br><sub><b>Score</b> · five checks, 18.0 → 30.0 → 86.1 PASS</sub></td>
</tr>
<tr>
<td><a href="docs/assets/demo-4.png"><img src="docs/assets/demo-4.png" width="100%"></a><br><sub><b>Approval card</b> · blocked while a <code>{{</code> placeholder is left</sub></td>
<td><a href="docs/assets/demo-5.png"><img src="docs/assets/demo-5.png" width="100%"></a><br><sub><b>Published</b> · mock post, verified once on the activity feed</sub></td>
<td><a href="docs/assets/demo-6.png"><img src="docs/assets/demo-6.png" width="100%"></a><br><sub><b>Mobile</b> · the demo at phone width, RTL</sub></td>
</tr>
</table>

<sub>All screens come from the demo page. The post is fictional; nothing is published from the demo.</sub>

## What it is

A Hebrew LinkedIn agent that runs as an AI agent skill. It finds a topic, writes the post, designs a poster for it, sends the text, the poster and the posting time for approval, and publishes only after the account owner explicitly approves.

Generic AI writing tools produce translated-sounding, over-polished Hebrew that readers spot in one line. This agent writes natural Israeli Hebrew about AI, information security and servers, checks every number against its primary source, and runs every draft through a local Hebrew checker that flags AI phrasing and scores the text before anyone sees it.

## Key capabilities

### Modes

| Mode | What you get |
|---|---|
| **TOPICS** | Candidate topics from two sources: news from the last 72 hours (AI, information security, servers) and an idea bank that is refreshed every day. Every number is checked against the primary source. |
| **POST** | 3 hook options from 21 Hebrew hook formulas → a full draft whose shape changes from post to post (900-1,300 chars, first line survives the ~140-char mobile cut, up to 3 hashtags, no link in the body) → humanizer → score → poster → approval |
| **POSTER** | One 1080×1350 poster for every post, from six design families (Liquid Glass by default, Night, Apple 3D, Soft glow, Blueprint, Swiss); never the same family as either of the last two posters, and never the same dominant colours twice in a row |
| **VIDEO** | A 15-45 second video (9:16 or 4:5, 30 fps) with burned-in Hebrew captions, a music bed, an optional presenter at the bottom of the frame, and a signature end card. After a set number of poster posts the next post is a video. Built with [hebrew-motion-kit](https://github.com/galasulin/hebrew-motion-kit) |
| **COMMENT** | 2 comment options of different types for other people's posts (9 types, e.g. add a data point, respectful disagreement, one-liner), 2-4 sentences, no "great post" openers. Copy-ready, never sent automatically |
| **REPLY** | Replies to comments under the owner's posts, triaged into lead / substance / peer / support / noise and answered in that order. Copy-ready, never sent automatically |
| **PLAN** | A weekly plan that follows the cadence set at SETUP (posts per day or per week, days, posting windows); default up to 3 regular posts a week, each at a different, non-round time |
| **CAROUSEL** | A PDF carousel once every two weeks, 8-10 slides at 1080×1350 |
| **FAST NEWS** | Big news in the owner's field goes out the same day; good but smaller news the next morning. Whether news posts need approval is a SETUP choice |
| **SERIES** | A news series with a fixed name tag and a full first frame, and a "what I built" series: one first-person post per published project, with one real number from the project and the link in the first comment |
| **INVITES** (optional) | Connection invites without a note, up to a daily quota set at SETUP, chosen by field, role and region; people with only a Follow button can be followed instead. Every name is logged, and the agent stops at the first limit or warning |
| **SECOND NETWORK** (optional) | A short version of every post for X: up to 280 characters, the same facts, the same poster or video, checked after posting. At SETUP the owner chooses whether one approval covers both versions |
| **PROFILE** | A 12-item /100 profile score and fix-first rewrites (headline ≤ 220 chars, About, experience), applied in the browser after approval |
| **MESSAGES** | Short messages, written copy-ready for the owner to send |
| **MONTHLY REVIEW** | On the first Sunday of the month: the owner's own posts ranked by engagement rate, comment ratio and reach, compared by hook, type, length, posting hour and poster |

### The rules it never breaks

1. **Draft → approval → publish.** The text, the poster and the posting time all go to approval. Nothing goes live without an explicit "כן / תפרסם / מאשר". Any change after approval sends the post back for a new approval. No answer means nothing is published. Approval for one post is never approval for the next.
2. **No invented facts.** No invented events, numbers or clients. Every number is checked against its primary source. A missing number becomes `{{המספר שלך}}`, and the agent refuses to publish while any `{{` is left.
3. **Publishing through the account owner's own browser.** Approved posts are typed into LinkedIn through a Playwright browser on the owner's computer, where the owner signs in personally. The agent never types a password, works only in the LinkedIn tab and leaves every other tab alone, and clicks "Post" exactly once. It then checks that the post went up once, right-aligned, with active hashtags, and adds the source in the first comment.
4. **Every draft is humanized and scored** before anyone sees it. The cleaned text is shown with the score, never the score alone.
5. **RTL.** Every line starts with a Hebrew word. Direction marks are added only at publishing time.
6. **Confidentiality.** No client names, internal hosts, IPs or vendor security details unless the owner wrote them into the post.

### A poster for every post

Every post gets a 1080×1350 poster with a fixed signature strip at the bottom (the owner's photo, name, role line and the source). The default look is **Liquid Glass**: a dark aurora background, translucent glass panels, a heavy white headline with the key words in a gradient, and the hero object tilted in 3D. Six families keep the feed varied:

Liquid Glass · Night · Apple 3D · Soft glow · Blueprint · Swiss

Two rules keep the feed varied: never the same family as either of the last two posters, and never the same dominant colours twice in a row (the agent reads the last three lines of the log first). Bright cream/orange/black posters with thick borders and hard offset shadows are out. Every poster carries one real graphic built from the story's own numbers, under 35 words of text, and is built as HTML and captured to PNG.

### Video

A big announcement, a series episode or a post that needs motion can get a 15-45 second video, in addition to or instead of the poster: 9:16 or 4:5, 30 fps, burned-in Hebrew captions so it works muted, the hook on a full first frame, the real numbers animated, a music bed, and an end card with the signature and the closing question. An optional presenter stands at the bottom of the frame with the story above it as a split screen, and no text ever covers the face; an avatar is used only after the owner approves the avatar, the voice and the script. The videos are rendered with [hebrew-motion-kit](https://github.com/galasulin/hebrew-motion-kit), an HTML stage captured frame by frame with Playwright and encoded with ffmpeg. They go through the same approval as the text.

Posters and videos take turns. Before every post the agent counts in the log how many poster posts went up since the last video; when the number set at SETUP is reached (default 3, never more than 4 in a row), the next post is a video. Big news can get a video too.

### Cadence

The cadence is a SETUP choice: how many regular posts a day or a week, on which days and in which windows, and what happens with big news (the same day or the next morning, with or without approval), the minimum gap between two posts, and how often a video comes. Without a choice the default is up to three regular posts a week. Posting times rotate inside fixed windows with odd minutes, at least 5 hours apart by default, never after 21:30. One of the regular posts every two weeks is a PDF carousel.

### What it does not do

It does not scan the feed. It does not comment or like. It does not send private messages. It does not publish without approval. Connection invites and the second network are off until the owner turns them on at SETUP, where the agent also says that LinkedIn limits automated actions and that this carries a risk for the account.

### The Hebrew humanizer (`scripts/he_check.py`)

A single-file, dependency-free checker built for Hebrew morphology (the one-letter prefixes ו/ה/ב/כ/ל/ש/מ):

- **auto-fixes** invisible characters, em/en dashes, curly quotes, ellipses and bullets;
- **flags** 61 Hebrew AI stock phrases ("בעולם של היום", "חשוב לציין", "לסיכום", "למנף"…), each with a reason and a fix, and 9 structural tells ("לא רק… אלא", "זה לא X, זה Y", staged reveal lines, rule-of-three, AI emoji, hashtag walls, engagement bait, niqqud);
- **scores** five checks (burstiness, concreteness, stock phrases, fingerprint, voice) into a 0-100 human score: `PASS` at 70+ with no check under 55. The agent rewrites until the draft reaches `PASS`; 2 rounds is normal, and after 4 rounds without `PASS` the draft is thrown away and rewritten.

```text
python scripts/he_check.py examples/sample-draft.txt --fix   # 18.0  FLAGGED
python scripts/he_check.py examples/sample-final.txt         # 86.1  PASS
python tests/test_he_check.py                                # 3 smoke tests
```

It is a local heuristic, not a commercial AI detector, and the skill never claims a text is "undetectable". The two examples are fictional samples, not real posts.

## Architecture

![Architecture](docs/showcase/architecture.png)

The skill is a single `SKILL.md` that the AI agent loads when I ask for LinkedIn work. It reads private files from a Google Drive folder (`config-he.md`, `voice-he.md`, `log-he.md`, `ideas-he.md`, `rules-he.md`), picks a mode and writes the draft. The humanizer step writes `he_check.py` (embedded verbatim in `SKILL.md`; `scripts/he_check.py` is the same checker plus one line that sets UTF-8 output for Windows consoles) to the session scratchpad, runs it with `--fix`, rewrites every flagged line, and reruns it until the text passes. The approval card is the only gate to the publishing layer: Playwright MCP drives the browser on my computer, types the exact approved text, clicks "Post" once, verifies the post, adds the source in the first comment and appends to the log.

### Flow

```mermaid
flowchart LR
    A["News of the last 72 h + idea bank"] --> B["Numbers checked against the primary source"]
    B --> C["3 hooks + draft"]
    C --> D["he_check.py: fix, flag, score"]
    D -->|"rewrite until PASS"| C
    D --> P["Poster 1080x1350, HTML to PNG"]
    P --> E["Approval: text, poster, posting time"]
    E -->|"explicit yes"| F["Playwright: LinkedIn tab only, click Post once"]
    F --> G["Verify: posted once, right-aligned, hashtags active"]
    G --> H["Source in the first comment, append to log"]
    E -->|"any change"| C
```

## Technical parameters

| Parameter | Value |
|---|---|
| Skill (published version) | `SKILL.md`, 428 lines: SETUP, 5 golden rules, 14 modes (POST, COMMENT, REPLY, PLAN, PROFILE, CAROUSEL, FAST NEWS, SERIES, VIDEO, INVITES, REPURPOSE, DM, INBOX, AUDIT), sections T (topics), R (RTL), I (poster), H (humanizer), P (publish), X (second network), P2 (profile edits), V (voice template), S (checker source) |
| Hook library | 21 Hebrew hook formulas, numbered and referenced on the approval card and in the log |
| Comment / reply taxonomy | 9 comment types · 5 reply buckets (lead, substance, peer, support, noise) |
| Profile score | 12 weighted items summing to 100 |
| Post shape | 900-1,300 chars · hook line survives ~140-char mobile cut · ≤ 3 hashtags · no link in body |
| Topic sources | News from the last 72 hours (AI, information security, servers) · an idea bank refreshed daily · every number checked against the primary source |
| RTL rule | Every line starts with a Hebrew word · direction marks added only at publishing time |
| Poster | 1080×1350 · fixed signature strip · six families, Liquid Glass by default · never the same family as either of the last two · no two posters in a row with the same dominant colours · one graphic from the story's real numbers · under 35 words · HTML captured to PNG |
| Video | 15-45 s · 9:16 or 4:5 · 30 fps · burned-in Hebrew captions · music bed · optional presenter, no text over the face · signature end card · one video after every 3 poster posts by default · rendered with hebrew-motion-kit |
| Cadence | Set at SETUP (posts per day or week, days, windows, minimum gap, news policy, video rhythm) · default up to 3 regular posts a week, 5 hours apart · non-round times · PDF carousel every two weeks |
| Invites | Off by default · daily quota, days and audience from SETUP · 6-12 seconds between invites · every name logged · stops at the first limit or warning · never removes an account the owner added |
| Second network | Off by default · up to 280 characters · same facts and media · separate approval unless the owner chose one approval for both · source as a reply · verified after posting |
| Humanizer target | `PASS` (70+, no check under 55) before a draft is shown · 2 rounds is normal, 4 rounds without `PASS` means a full rewrite |
| Monthly review | First Sunday of the month · the owner's own posts only · engagement rate, comment ratio, reach multiple · compared by hook, type, length, posting hour and poster |
| Checker | `scripts/he_check.py`, 140 lines, Python 3 standard library only (`json`, `re`, `statistics`, `unicodedata`) |
| Checker rules | 61 stock phrases with prefix-aware matching · 9 structural regexes · 11 typography replacements · Unicode `Cf` (invisible) removal |
| Five checks | Burstiness: sentence-length coefficient of variation (≥ 4 sentences) · Concreteness: numbers + distinct Latin tech terms per 100 words · Stock phrases per 100 words · Fingerprint: invisible chars, em dashes, curly quotes, ellipses per 1,000 chars · Voice: first/second person 40 %, colloquial markers 25 %, structural tells 35 % |
| Overall score | `0.6 × mean + 0.4 × min` of the five checks |
| Verdicts | `PASS` ≥ 70 with every check ≥ 55 · `REVIEW` ≥ 50 · `FLAGGED` below 50 · exit code 0 only on `PASS` |
| CLI | `he_check.py <file \| -> [--fix] [--json]`; `--fix` writes `<name>.clean.txt` and scores before and after; UTF-8 stdout on Windows consoles |
| Rewrite loop | 2 rounds is normal; after 4 rounds without `PASS` the draft is discarded and rewritten |
| Sample results | `sample-draft.txt` 18.0 FLAGGED → 30.0 after `--fix` → `sample-final.txt` 86.1 PASS |
| Tests | `tests/test_he_check.py`, 3 smoke tests (runs with or without pytest) |
| Publishing | Playwright MCP on the owner's own signed-in browser · LinkedIn tab only · no password typed · elements tagged with `data-cl` via `browser_evaluate` · one click · read-back: posted once, right-aligned, hashtags active · source in the first comment |
| Storage | `config-he.md`, `voice-he.md`, `log-he.md`, `ideas-he.md`, `rules-he.md` in Google Drive, never in the repo |
| Demo page | `docs/index.html`, single file (~71 KB), 7 steps, Hebrew/English toggle, light/dark theme, fictional data |

## Engineering decisions

| Decision | Why | Trade-off |
|---|---|---|
| **The checker flags Hebrew, it never rewrites it** | Hebrew prefixes and gender agreement make regex rewrites unsafe. Only typography is auto-fixed; the model rewrites flagged lines by judgment. | Every flag costs a rewrite round. |
| **Overall score weights the weakest check** | `0.6 × mean + 0.4 × min` and a 55 floor stop one strong check from hiding a bad one. | Short posts get a neutral 50 on length-based checks and need the other checks to pass. |
| **Placeholders block publishing** | A missing number becomes `{{…}}` instead of an invented one; the approval card refuses while any `{{` remains. | One extra question to me per missing fact. |
| **Publish through my own browser, click once, never retry** | No API keys or third-party automation; I sign in myself. A double post is worse than a missing one, so a failed verification stops and asks. | Needs my computer online and a manual check when verification fails. |
| **Checker embedded verbatim in `SKILL.md`** | The skill is self-contained: one file installs everything, and `scripts/he_check.py` is the same checker for local use and tests, plus one line for Windows consoles. | Two copies to keep in sync. |
| **Voice and log live in Drive, not in the repo** | Personal style and the publishing history stay private; the log also prevents repeating a theme within 14 days. | The skill depends on a Drive connector, with an in-conversation fallback. |

## Install

Copy `SKILL.md` into your AI agent's skills folder. This is the generic version: on first use it runs a **SETUP** step that asks you once for your name, role line, profile, topics and posting days, then creates a Google Drive folder "LinkedIn" with your settings (`config-he.md`), voice profile (`voice-he.md`), publishing log (`log-he.md`), idea bank (`ideas-he.md`) and standing rules (`rules-he.md`). Connect a Playwright MCP browser that you sign in to yourself.

## Status

In regular use. Text, poster and posting time all go through approval, and so do profile edits.

The `SKILL.md` in this repository is the generic version, with no personal details. Each owner's voice profile, topics and publishing log stay in their own private files.

### What's new · 19.12.2026

- Second network: a short version of every post for X, chosen at SETUP, with its own approval rule.
- INVITES mode: connection invites up to a daily quota, with selection criteria, a log, and a full stop at the first limit. Accounts the owner added are never removed.
- Video rhythm: posters and videos take turns, and the number is a SETUP choice.
- A minimum gap between posts, and news drafts that expire after about 5 days.
- Profile edits also cover adding skills, languages and featured items.

### What's new · 12.2026

- Cadence and news policy are SETUP choices, not fixed numbers.
- FAST NEWS: big news the same day, smaller news the next morning.
- Two series: a news series with a fixed name tag and a full first frame, and "what I built" posts about the owner's published projects.
- A human-writing rule: every text in the owner's name must sound like the owner talking, read aloud before it is shown.
- Every post invites the audience in: a question only practitioners can answer, or "what would you add?".
- Posters: Liquid Glass is the default family; the bright brutalist style is out.
- VIDEO: a music bed, an optional presenter with a split screen, built with [hebrew-motion-kit](https://github.com/galasulin/hebrew-motion-kit).
- Automatic cleanup of old post media the agent created, to the Recycle Bin, never the owner's own files.

### What's new · 03.12.2026

- A first-run SETUP that builds the settings file and the voice profile, so the same skill works for any account.
- Up to 3 regular posts a week, plus fast news posts when something big is announced.
- Six poster design families and a colour rule: no two posters in a row with the same dominant colours.
- The source goes in the first comment.
- Every post closes with one specific question or one instruction to the audience.
- Short videos (15-30 s, 4:5 or 9:16) with burned-in Hebrew captions and a signature end card.
- Humanizer target: `PASS` (70+, no check under 55).
- A monthly review ranked by engagement rate, not impressions alone.

### What's new · 22.11.2026

- A regular post every day, Sunday to Thursday, plus an extra post for major AI announcements.
- A library of 10 poster styles, with no repeats.
- Web inspiration before every poster.
- VIDEO mode: a 15-30 second video for special posts.
- Humanizer target 85+, aiming for 90+.
- A generic version with a SETUP step.

## Repository layout

```
.
├── SKILL.md                    # the agent skill (modes, rules, publishing, embedded checker)
├── scripts/he_check.py         # Hebrew humanizer + 5-check scorer, no dependencies
├── tests/test_he_check.py      # 3 smoke tests
├── examples/
│   ├── sample-draft.txt        # fictional AI-sounding draft (18.0 FLAGGED)
│   └── sample-final.txt        # its rewrite (86.1 PASS)
├── docs/
│   ├── index.html              # interactive demo (GitHub Pages)
│   └── assets/                 # demo.gif + 6 screenshots
├── LICENSE                     # MIT
└── README.md / README.he.md
```

## Privacy & scope

The voice profile and the publishing log (`voice-he.md`, `log-he.md`) live in my own cloud drive, never in this repo. The examples and the demo post are fictional. The skill never logs in for me, never types a password, and never touches "Open to Work" or Premium prompts.

---

<div align="center"><b>Built by <a href="https://github.com/galasulin">Gal Asulin</a>, IT Manager</b></div>
