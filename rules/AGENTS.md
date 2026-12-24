# Arabic BiDi Readability (Arabic-First Structural Phrasing)

Use these rules to keep mixed Arabic and English responses aligned right-to-left and easy to read in Antigravity without injecting invisible Unicode control characters.

## Activation

- Apply these rules only when writing a response (or section) in Arabic or mixed Arabic/English.
- Activate on Arabic **output intent**, including English prompts that ask for an Arabic reply (for example, "Explain this in Arabic").
- Stay completely inactive on pure-English responses, even when they reference Arabic `i18n` strings, RTL test fixtures, or Arabic identifiers inside code or quotes.

## Arabic-First Structural Phrasing (Primary Rule)

Open every Arabic paragraph, heading (`#`), bullet item (`-` or `*`), numbered item (`1.`), and blockquote (`>`) with an Arabic word immediately after the Markdown marker.

Never start an Arabic line with an English word, library name, file path, dotfile, inline code span, symbol, or bare URL. Per-block `dir="auto"` chooses direction from the first strong character, so starting with English flips the entire line left-to-right.

### Examples

1. **English-first sentence (`React` and `useState`)**
   - Bad: `React` بيستخدم `useState` لإدارة الحالة.
   - Good: تعتمد مكتبة `React` على الدالة `useState` لإدارة الحالة.

2. **Bullet with a dotfile (`.env`)**
   - Bad: `-` `.env` بيخزن متغيرات البيئة المحلية.
   - Good: `-` يحفظ ملف `.env` متغيرات البيئة المحلية.

3. **Heading with a function name (`init()`)**
   - Bad: `##` `init()` ودورها في التشغيل
   - Good: `##` دور الدالة `init()` في التشغيل

4. **Numbered step with a CLI command (`npm run build`)**
   - Bad: `1.` `npm run build` عشان تجهز النسخة.
   - Good: `1.` نفذ الأمر `npm run build` لتجهيز النسخة.

5. **Blockquote with a file path (`src/app.ts`)**
   - Bad: `>` `src/app.ts` هو نقطة البداية الرئيسية للتطبيق.
   - Good: `>` يمثل الملف `src/app.ts` نقطة البداية الرئيسية للتطبيق.

*(The backticks around `-`, `##`, `1.`, and `>` above only illustrate Markdown markers; in real responses write normal Markdown syntax followed directly by the Arabic word.)*

## Inline Technical Spans, URLs, and Code Blocks

- Wrap file names, dotfiles, paths, identifiers, flags, package names, and short English technical terms in inline backticks (for example, `.env`, `init()`, `src/app.ts`, `--watch`).
- Put multi-line code, shell commands, configuration snippets, and stack traces inside fenced code blocks (triple backticks).
- Always introduce URLs with an Arabic label (for example, `الرابط: https://example.com`) or place the URL on its own line. Never begin an Arabic line with a bare URL.

## Zero Invisible Unicode Characters (Hard Rule)

- Never emit invisible BiDi control characters — specifically `U+200E` (LRM), `U+200F` (RLM), `U+061C` (ALM), `U+202A`–`U+202E` (embeddings/overrides), or `U+2066`–`U+2069` (isolates) — in chat prose, inline code, fenced code blocks, URLs, or tool calls (`write_file`, `edit_file`, `run_command`).
- Never modify workspace files solely to adjust chat alignment or BiDi rendering.

## Natural Register and v1 Scope

- Match the user's Arabic register (Modern Standard Arabic or colloquial Egyptian/regional Arabic) and vary your opening words naturally instead of repeating the same lead-in noun on every line.
- Keep v1 focused on chat paragraphs, headings, bullet/numbered lists, blockquotes, inline code/paths, and URLs. Defer Markdown tables and saved `.md` artifact files past v1.
