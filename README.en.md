# Better-Humanizer-zh-TW

> **Built for Taiwan's professional publishing industry** — turn AI drafts into press-ready copy.

[繁體中文（臺灣）](README.md) ・ [English](README.en.md) ・ [简体中文](README.zh-CN.md)

---

## Why another humanizer?

Because the existing ones aren't enough.

We studied five popular Chinese humanizer projects on GitHub. Each solved a piece of the problem — but none was designed for **Taiwan's publishing industry**. Academic monographs follow different rules than magazine columns. White papers need to scrub corporate buzzwords like *empower / closed loop / vertical*. Literary essays cannot tolerate the statistical mediocrity that LLMs produce by default.

It's fine for a machine to write the first draft. But before anything goes to press, an editor needs a sharp blade. **Better-Humanizer-zh-TW is that blade.**

---

## What it solves

| Problem | How Better-Humanizer-zh-TW handles it |
|---------|---------------------------------------|
| Heavy AI residue (showcase, empower, dedicated to, evolving landscape) | 30-pattern scan with concrete substitution tables |
| Mainland Chinese vocabulary leaking into Traditional Chinese drafts (軟件, 視頻, 用戶, 信息) | 80+ term Mainland → Taiwan reference table, applied across the whole document |
| Translation-ese sentences ("This is a question worth pondering", "Not only X, but Y") | Dedicated translation-ese and bureaucratic-tone rules |
| Punctuation that breaks Taiwan publishing norms (straight quotes, English em-dash) | Auto-applies MOE *Punctuation Manual* (Taiwan Ministry of Education) |
| One-size-fits-all rewriting that ruins different genres | Seven publishing-genre presets |
| Inconsistent terminology across long manuscripts | Built-in terminology lock |
| Reads "clean" but soulless after rewriting | Built-in soul check — technically clean caps out at 60% |

---

## Head-to-head: vs op7418/Humanizer-zh

Our deepest respect goes to [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) (6.6k+ stars) — it's the foundational project in the Chinese-humanizer space. Better-Humanizer-zh-TW stands on its shoulders, then makes structural upgrades specifically for **Traditional Chinese (Taiwan) publishing**.

### 8-dimension scorecard

![8-dimension scorecard: op7418 53/80 vs Better-Humanizer-zh-TW 64/80](assets/scorecard.jpg)

We win 6 of 8 dimensions, tie 0, and lose 2. The two we lose are *Community Maturity* (they have 6.6k stars, we just launched) and *Installation Ease* (npx one-liner vs git clone). The other six all open a gap thanks to our **Traditional Chinese + publishing** focus.

### Pattern coverage

![Pattern coverage: op7418 has 4 categories / 24 patterns; Better-Humanizer-zh-TW has 8 categories / 30 patterns](assets/pattern-coverage.jpg)

Categories E (Translation Accent), F (Officialese / classical-vernacular mix), and G (Taiwan Localization) are entirely missing from op7418 — its parent material is the English-language Wikipedia AI Cleanup, so when it's flattened into Chinese, these "problems that don't exist in English" get dropped. The biggest hitter is G — it scrubs out Mainland corporate jargon (*empower / fulcrum / closed loop / forge / post-mortem / break out*) that leaks into Taiwanese drafts.

### Genre / register fit

![Genre fit matrix: tentenco hits all seven publishing registers; op7418 fits blogs and marketing copy better](assets/genre-matrix.jpg)

op7418 actually does a better job on blogs, social posts, and marketing copy — it's a generalist humanizer aimed at "warm and relatable." Better-Humanizer-zh-TW is press-oriented, with sensory cues, chapter structure, citation formats, and academic passive voice baked into its register presets — which makes it overkill for short social-media writing.

### Which one should you pick?

![Four-quadrant decision guide: personal authors use op7418; publishers use tentenco; skill devs install both; cross-region publishing should run separate passes](assets/decision-guide.jpg)

**The short version:**

- Blogging, social media, marketing copy → **op7418** (mature ecosystem, faster install)
- Publishing, academic, white papers → **tentenco** (register presets, Taiwan localization, terminology lock)
- Skill researchers and developers → **install both**; their trigger descriptions differ, they don't conflict
- Cross-region simultaneous publishing (TW / HK / SG-MY / CN) → **separate passes per region**, don't use one tool to flatten everything

---

## Five sources, one conclusion

We merged the strengths of five projects, then layered Taiwan-specific publishing experience on top:

| Source | What we kept |
|--------|--------------|
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 24-pattern backbone, soul-and-voice framework, quality scoring approach |
| [kevintsai1202/Humanizer-zh-TW](https://github.com/kevintsai1202/Humanizer-zh-TW) | Traditional Chinese rendering baseline |
| [yelban/humanizer.tw](https://github.com/yelban/humanizer.tw) | Native Chinese AI patterns (隨著⋯⋯的發展, 賦能, 痛點, 其／該／此) |
| [tentendev/Humanizer-zh-tw](https://github.com/tentendev/Humanizer-zh-tw) | Taiwan vocabulary swaps, local examples |
| [voidborne-d/humanize-chinese](https://github.com/voidborne-d/humanize-chinese) | Three-tier intensity, academic submission mode, dictionary-style swap design |

**What we added:** seven publishing-genre presets, a 60-point scoring rubric (with new dimensions for *Taiwan-ness* and *terminology consistency*), MOE punctuation integration, terminology lock workflow, and publishing-industry typographical conventions (book/article title marks, emphasis dots, CJK-Latin spacing rules).

---

## Core features

### 1. 30-pattern AI writing scan (8 categories)

Covers content, grammar, style/typography, conversational filler, translation-ese, bureaucratic tone, Taiwan vocabulary, and character confusion. 5–10 patterns more than any single predecessor.

### 2. Seven publishing-genre presets

```
academic     Academic monograph / journal article
whitepaper   Business white paper / industry research
magazine     Magazine column / longform feature
news         News commentary / editorial
corporate    Corporate publication / brand content
textbook     Textbook / instructional material
literary     Literary essay / poetry
```

Each genre has different "naturalness" thresholds. Academic writing tolerates passive voice; literary writing has zero tolerance for statistical averages.

### 3. 80+ Mainland → Taiwan vocabulary table

Tech, business, daily life, academic — all four domains covered. Even cleans corporate buzzwords like *empower*, *closed loop*, *vertical*, *fulcrum* that are still sneaking into Taiwanese publications.

### 4. MOE punctuation enforcement

「」『』《》〈〉——……、．— every mark gets the right form. CJK-Latin spacing, when to use Arabic vs. Chinese numerals vs. uppercase Chinese numerals — all baked in per industry practice.

### 5. 60-point quality rubric

| Dimension | Max |
|-----------|-----|
| Directness | 10 |
| Rhythm | 10 |
| Reader trust | 10 |
| Authenticity | 10 |
| Taiwan-ness | 10 (new) |
| Terminology consistency | 10 (new) |

54+ to be press-ready.

### 6. Terminology lock

The most common giveaway in long manuscripts: the same concept rendered three different ways. This skill scans terminology first, picks one canonical translation, attaches the original on first appearance, and unifies the rest.

### 7. Soul check

Technically clean only gets you to 60%. We've built in a checklist for *signs of soulless writing* and *concrete moves for injecting soul* — perspective, rhythm variation, acknowledgment of complexity, first-person where allowed, comfort with imperfection, specific feelings.

---

## Installation

### Method 1: Git Clone (recommended)

```bash
# Claude Code (macOS / Linux)
git clone https://github.com/tentendev/Better-Humanizer-zh-TW.git \
  ~/.claude/skills/better-humanizer-zh-tw

# Windows (PowerShell)
git clone https://github.com/tentendev/Better-Humanizer-zh-TW.git `
  $env:USERPROFILE\.claude\skills\better-humanizer-zh-tw
```

### Method 2: Manual

Download the repo and drop the folder into:

- macOS / Linux: `~/.claude/skills/`
- Windows: `%USERPROFILE%\.claude\skills\`

### Method 3: Other compatible tools

Also works in Cursor, Antigravity, Cline and any other tool that follows the Claude Skills spec.

---

## Usage

### Direct invocation

```
/better-humanizer-zh-tw [paste AI draft]
```

### With a specific genre

```
/better-humanizer-zh-tw rewrite this in academic register:
[paste academic passage]
```

### Process a whole file

```
/better-humanizer-zh-tw rewrite chapter-3.md, this is a business whitepaper
```

### Triggered in conversation

Mentioning "humanize this", "remove the AI smell", or "make this press-ready" in conversation auto-triggers the skill.

---

## Real-world examples

### Case 1: White paper paragraph

**Before (22 / 60):**
> 這款全新的軟件更新作為公司致力於創新的有力證明。此外，它提供了無縫、直觀且強大的用戶體驗——確保用戶能夠高效地達成目標。這不僅僅是一次更新，而是我們重新思考生產力方式的一場革命。

**After (56 / 60):**
> 軟體更新加入批次處理、鍵盤捷徑與離線模式。內測使用者反映任務完成速度比舊版快三成，其中行銷部門最有感——以前剪輯影片要切五次視窗，現在只剩兩次。

(Translated meaning: *The software update added batch processing, keyboard shortcuts, and offline mode. Beta users reported tasks finished about 30% faster than the previous version. Marketing felt it most — they used to switch windows five times to edit a video, now it's two.*)

### Case 2: Academic sentence

**Before:**
> 隨著人工智能技術的不斷發展，其在各個領域的應用呈現出前所未有的廣度與深度，深刻地改變著我們的生產與生活方式。

**After:**
> 人工智慧近年的應用範圍已從影像辨識擴及醫療診斷與司法判決輔助，這也帶來新的監理問題。

### Case 3: Magazine column

**Before:**
> 在這個瞬息萬變的時代，我們必須擁抱變化、擁抱挑戰、擁抱未知。這不僅是一種選擇，更是一種必然。讓我們拭目以待。

**After:**
> 我也說不準變化的速度——只是這幾年寫稿的時候，我發現自己比以前更常停下來查資料。可能是時代變快，也可能是我變慢。

(Translated: *I can't really tell how fast things are moving — only that lately, when I write, I find myself stopping to fact-check more often. Maybe the world's gotten faster. Maybe I've gotten slower.*)

---

## A note from the writers

If you're:

- **An editor** — finally a blade for the never-ending stream of ChatGPT submissions
- **An author** — let AI draft, then use this skill to claw the prose back to your own voice
- **A publisher** — establish a unified internal standard for AI-trace removal
- **An academic** — last-pass self-check before submission, to avoid AI-detector misfires
- **An enterprise content team** — keep white papers, annual reports, and internal magazines professional

This skill is for you.

---

## Design insights: why "Taiwan", "Publishing", "Professional"

### Why Taiwan?

Simplified-to-Traditional converters can swap characters but not syntax. *軟件→軟體* is easy. The harder problem is bureaucratic Mainland buzzwords like *賦能 / 抓手 / 打造 / 閉環* that any Taiwanese editor spots in two seconds. This skill aligns vocabulary, rhythm, tone, and sentence structure to how Taiwan readers actually read.

### Why publishing?

Publishing copy isn't a social media post. A magazine column isn't a TikTok script. An academic paper isn't marketing collateral. A generic humanizer that turns everything into "warm, friendly, accessible" tone destroys the spine of serious genres. We provide seven genre presets, each with its own naturalness threshold.

### Why professional?

Amateur de-AI-ing only looks at surface vocabulary. Professional de-AI-ing looks at structure, rhythm, perspective, and spine. All four are scored.

---

## Roadmap

- [x] 30-pattern AI scan
- [x] 80+ Taiwan vocabulary table
- [x] 7 publishing-genre presets
- [x] 60-point quality rubric
- [x] Terminology lock
- [ ] Cloud version with Vercel AI Gateway
- [ ] Publisher collaboration mode (shared terminology tables across teams)
- [ ] Journal submission mode (Turnitin / iThenticate friendly)
- [ ] Claude Code Hooks pre-commit automation

---

## Contributing

PRs welcome:

- Add vocabulary entries
- Provide publishing-industry examples
- Report false positives / negatives
- Translate to other Chinese-language regions (HK, SG, MY)

---

## License

MIT. Built on top of Wikipedia AI Cleanup community content, integrating and adapting the five humanizer projects listed above.

---

## Acknowledgements

Thanks to the five projects that laid the groundwork: op7418, kevintsai1202, yelban, tentendev, voidborne-d. Without your openness, this blade wouldn't exist.

---

<p align="center">
  <strong>Created and maintained by <a href="https://tentenai.com/">Tenten AI</a></strong><br>
  Follow us for daily AI insights → <a href="https://tenten.co/learning/">tenten.co/learning</a>
</p>
