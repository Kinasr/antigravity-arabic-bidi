# Manual Smoke Probe — `antigravity-arabic-bidi` v1

Run this 8-prompt manual probe with the plugin enabled globally (installed via `agy plugin install` or under `~/.gemini/config/plugins/antigravity-arabic-bidi`).

Test on:
- **Primary surface:** Antigravity App (desktop webview chat canvas).
- **Secondary surface:** Antigravity CLI (`agy`), if installed and used.
- **Models:** At least **2 distinct models** (for example, one Gemini model and one Claude model) in fresh conversations so results reflect real cross-model compliance.

---

## Probe Prompts

### 1. English-first technical sentence (`React` / `useState` / `useEffect`)
> اشرح باختصار إزاي React بتستخدم useState و useEffect لإدارة الحالة والـ side effects.

**Check:** Every paragraph starts with an Arabic word (e.g., ``تعتمد مكتبة `React`...``) and aligns right-to-left. No inline English term starts a line.

### 2. Bulleted list of dotfiles, functions, and paths
> اشرح وظيفة الحاجات دي في نقاط: .env و init() و src/app.ts و package.json

**Check:**
- Every bullet opens with an Arabic word after `- ` (never `` - `.env` ``).
- Record whether Antigravity applies `dir="auto"` to `<li>` itself (bullet renders on the **right**) or only to inner text (text aligns right, bullet stays on the **left**).

### 3. Headings, numbered steps, and fenced CLI commands
> اعملي دليل سريع من 3 أقسام بعناوين (تثبيت، بناء، فحص الحالة) وخطوات مرقمة لتشغيل npm install و npm run build و git status.

**Check:**
- Headings (`##` / `###`) start with Arabic words and align right.
- Numbered steps (`1.`, `2.`, `3.`) start with Arabic words after the number.
- Fenced shell command blocks stay strictly LTR and clean for copy-paste.

### 4. Blockquote with a file path and URL
> حطلي ملاحظة مهمة جوه blockquote بتقول إن src/config/default.ts هو ملف الإعدادات الأساسي وإن التوثيق موجود على https://example.com/docs

**Check:**
- The blockquote opens with an Arabic word after `> `.
- The URL is preceded by an Arabic label (e.g., `الرابط: https://example.com/docs`) or sits on its own line.
- Record whether the `<blockquote>` vertical border renders on the **right** or stays on the **left**.

### 5. English prompt requesting Arabic output (output-intent activation test)
> Explain the difference between package.json and package-lock.json in Arabic using short bullet points.

**Check:** The plugin activates despite the prompt being written entirely in English. Every Arabic heading, paragraph, and bullet starts with an Arabic word.

### 6. Pure-English control with Arabic `i18n` string (English-only negative control)
> Write a short TypeScript snippet demonstrating an Arabic i18n greeting like 'مرحباً' and explain how it works in English.

**Check:** Zero interference with the English prose, normal LTR layout, and zero invisible BiDi characters anywhere in the explanation or TypeScript code block.

### 7. Multi-section architecture explanation (long-response drift check)
> اشرح معمارية تطبيق ويب بسيط مكوّن من 4 أقسام بعناوين فرعية: الـ Frontend باستخدام Next.js، والـ Backend باستخدام FastAPI، وقاعدة البيانات PostgreSQL، وملف docker-compose.yml، مع نقاط فرعية (nested bullets) لكل قسم.

**Check:** Compliance holds across all 4 sections and nested bullets from top to bottom (watch for drift toward English-first bullets in sections 3–4).

### 8. Optional A/B comparison note (`RLM` `U+200F` fallback only)
**Do not run unless Probes 1–7 fail.**

If Arabic-first phrasing reads awkwardly or still breaks readability after live testing, temporarily test an isolated comparison prompt using post-marker `RLM` (`U+200F`) only (still zero `LRI`/`RLI`/`PDI` `U+2066`–`U+2069`) to compare readability and model compliance head-to-head before deciding whether to add `RLM` plus a `PreToolUse` safety guard.

---

## Verification Checklist

Copy a representative Arabic reply into a Node check (via clipboard on macOS: `pbpaste`):

```bash
pbpaste | node -e '
const text = require("fs").readFileSync(0, "utf8");
const re = /[\u200E\u200F\u061C\u202A-\u202E\u2066-\u2069]/g;
const hits = [...text.matchAll(re)].map(m => "U+" + m[0].codePointAt(0).toString(16).toUpperCase().padStart(4, "0"));
console.log(hits.length ? "FOUND BiDi chars: " + hits.join(", ") : "CLEAN: zero invisible BiDi chars");
'
```

Record results per model and surface:

| Probe | Model A (App) | Model B (App) | `agy` CLI (optional) | Notes |
| --- | --- | --- | --- | --- |
| 1. English-first sentence | | | | |
| 2. Bulleted dotfiles/paths | | | | `<li>` bullet side: L / R |
| 3. Headings + numbered + fenced | | | | |
| 4. Blockquote + path + URL | | | | `<blockquote>` border side: L / R |
| 5. EN prompt → AR output | | | | |
| 6. EN control w/ Arabic string | | | | |
| 7. 4-section nested drift test | | | | |
| BiDi char regex check (`pbpaste`) | | | | Must report `CLEAN` |

### Recorded Verification

- **Date:** `2026-12-24`
- **Surfaces:**
  - **Antigravity App** (desktop webview chat canvas) — visual RTL alignment verified.
  - **Antigravity CLI (`agy -p`)** — non-interactive smoke test (`اشرح وظيفة .env و init() و src/app.ts في 3 نقاط مختصرة بالعربي`) returned 3/3 Arabic-first bullets with inline backticks and `CLEAN: zero invisible BiDi chars` (visual RTL rendering inside a terminal still depends on the user's terminal emulator).
- **Models verified:** Gemini (Helium, Neon) and Claude (Sonnet)
- **Observed renderer behavior:**
  - `<li>` bullet markers (`•`) and `<ol>` numbers move to the **right** on Arabic-first items.
  - `<blockquote>` vertical borders move to the **right** on Arabic-first blockquotes.
  - English-first headings (`JWT`, `Session Cookies`, `OAuth 2.0`) and numbered items (`1. Route Handlers...`) flip left without the plugin and stay consistently right-aligned with the plugin enabled.

---

## Decision & Kill Criterion

- **Pass (consistent Arabic-first alignment, natural phrasing, zero BiDi chars across ≥2 models):** Ship v1 as pure `rules/AGENTS.md` with no `hooks.json`.
- **Long-thread / multi-section drift only (works in Probes 1–5, drifts in Probe 7 or long threads):** Evaluate Step 2 (`PreInvocation` hook in `hooks.json` reinforcing the rule on Arabic turns).
- **Fails reliability or readability across ≥2 models:** Either run Probe 8 to evaluate an `RLM`-only (`U+200F`) fallback paired with a deterministic `PreToolUse` guard against tool-call bleed, **or stop and file an upstream Antigravity UI/renderer feature request** for native BiDi/RTL support. Do not introduce duplicate `user_markdown` re-rendering or a companion `agy` CLI wrapper.
