# antigravity-arabic-bidi

A minimal, zero-dependency native Antigravity plugin that improves mixed Arabic and English readability and RTL alignment using **Arabic-first structural phrasing** — with **zero invisible Unicode control characters**.

Inspired by [amElnagdy/claude-arabic-bidi](https://github.com/amElnagdy/claude-arabic-bidi), adapted for Antigravity's native plugin model (which provides rules/hooks rather than UI rendering interceptors).

## The Problem

Under per-block `dir="auto"` rendering, any Arabic paragraph, heading, bullet item, or blockquote that starts with an English word, dotfile, function name, or URL flips left-to-right. Mixed technical responses end up jumping back and forth between right and left alignment.

![Before and after comparison showing mixed Arabic/English alignment in Antigravity](assets/before-after.png)

## How v1 Works

`rules/AGENTS.md` instructs the model to:

1. **Start every Arabic block with an Arabic word** (immediately after `#`, `-`, `1.`, or `>`), keeping `dir="auto"` anchored right-to-left (e.g., `ملف .env` instead of `.env`, `مكتبة React` instead of `React`).
2. **Isolate technical tokens with Markdown** — inline backticks for paths, identifiers, flags, and short English terms; fenced code blocks for multi-line code and commands; Arabic labels before URLs.
3. **Emit zero invisible Unicode characters** — no `U+200E`, `U+200F`, `U+061C`, `U+202A`–`U+202E`, or `U+2066`–`U+2069` anywhere in prose, code, URLs, or tool calls.
4. **Stay inactive on pure-English turns** (including English threads that quote Arabic `i18n` strings) while activating on Arabic output intent (including English prompts asking for an Arabic reply).

Why Arabic-first instead of invisible marks?

- Zero Trojan Source (`CVE-2021-42574`) exposure and zero risk of BiDi marks leaking into `write_file`, `edit_file`, or `run_command`.
- Zero copy-paste pollution when copying snippets into terminals, Slack, Jira, or docs.
- Zero tofu (`□`) glyphs or line-width breakage in `agy` CLI terminals.
- No hook script runtime, latency, or cross-platform PATH fragility.

> **Zero-patch native plugin:** Unlike community RTL mods that patch Electron/workbench CSS or JS files—triggering "Installation is corrupt" / `[Unsupported]` warnings and breaking across updates—this plugin ships only native Antigravity rules. It fixes assistant output readability under `dir="auto"` with zero app modifications, while intentionally leaving the input composer and IDE chrome untouched.

## Installation

### Option 1 — Paste a prompt into Antigravity (Easiest)

Click the Copy button on the prompt below and paste it into any Antigravity chat:

```text
Install the Antigravity plugin from https://github.com/Kinasr/antigravity-arabic-bidi globally for me. Run `agy plugin install https://github.com/Kinasr/antigravity-arabic-bidi` first; if the `agy` CLI isn't available, clone the repository into `~/.gemini/config/plugins/antigravity-arabic-bidi`. Confirm that the plugin is installed and enabled.
```

### Option 2 — One-command CLI (`agy`)

```bash
agy plugin install https://github.com/Kinasr/antigravity-arabic-bidi
```

Manage the plugin with `agy plugin list`, `agy plugin disable antigravity-arabic-bidi`, `agy plugin uninstall antigravity-arabic-bidi`, or under **Customizations / Plugins** in Antigravity (`Arabic BiDi`).

### Option 3 — Manual install / local development

```bash
# Direct clone into global plugins
git clone https://github.com/Kinasr/antigravity-arabic-bidi.git ~/.gemini/config/plugins/antigravity-arabic-bidi

# Or symlink from a local checkout (for development)
ln -s /path/to/antigravity-arabic-bidi ~/.gemini/config/plugins/antigravity-arabic-bidi
```

## v1 Scope & Non-Goals

- **In scope (v1):** Chat paragraphs, headings, bullet/numbered lists, blockquotes, English-first technical sentences, inline code/paths, and labeled URLs.
- **Deferred past v1:** Markdown tables, persistent `.md` artifact files, `hooks.json` (`PreInvocation` / `PreToolUse`), and automated test harnesses.
- **Out of scope:** User input composer, duplicate `user_markdown` re-rendering, and companion `agy` CLI wrappers.

## Verification

See [docs/smoke-probe.md](docs/smoke-probe.md) for the 8-prompt manual smoke probe, checklist, and decision/kill criteria across models and surfaces.

Verified in the **Antigravity App** across **Gemini (Helium, Neon)** and **Claude (Sonnet)**: Arabic-first paragraphs, headings, bullet/numbered lists, and blockquotes stay right-aligned, with both list markers and blockquote borders moving to the right.

## Credits

This project was inspired by [amElnagdy/claude-arabic-bidi](https://github.com/amElnagdy/claude-arabic-bidi) by Ahmed Nagdy (`amElnagdy`), which solves mixed Arabic/English BiDi readability in Claude Code. `antigravity-arabic-bidi` brings that goal to Google Antigravity using native plugin rules and Arabic-first structural phrasing.

---

## النسخة العربية

إضافة أصلية خفيفة لبيئة `Antigravity` تحسن قراءة النصوص المختلطة بين العربية والإنجليزية ومحاذاة الاتجاه من اليمين إلى اليسار باستخدام **صياغة تبدأ بالعربية** بدون أي محارف `Unicode` مخفية.

استُلهمت فكرة هذه الإضافة من مشروع [amElnagdy/claude-arabic-bidi](https://github.com/amElnagdy/claude-arabic-bidi)، لكنها مصممة لتناسب نموذج الإضافات الرسمي في `Antigravity`.

### المشكلة

عند عرض النصوص بنمط `dir="auto"` لكل كتلة، أي فقرة أو عنوان أو عنصر قائمة أو اقتباس يبدأ بكلمة إنجليزية أو اسم ملف أو دالة أو رابط ينقلب اتجاهه من اليسار إلى اليمين. يؤدي ذلك إلى قفز المحاذاة بين اليمين واليسار داخل نفس الرد التقني.

![مقارنة قبل وبعد تفعيل الإضافة لمحاذاة النصوص المختلطة بين العربية والإنجليزية في Antigravity](assets/before-after.png)

### كيف تعمل النسخة الأولى

يوجه الملف `rules/AGENTS.md` النموذج إلى القواعد التالية:

- بدء كل فقرة وعنوان وعنصر قائمة واقتباس عربي بكلمة عربية مباشرة بعد علامة `Markdown` (مثل: `ملف .env` أو `مكتبة React`).
- تغليف أسماء الملفات والمسارات والمعرفات والمصطلحات التقنية القصيرة بعلامات `` `...` ``، ووضع الأوامر والأكواد متعددة الأسطر داخل كتل كود مستقلة، وتقديم الروابط بوصف عربي مثل `الرابط: https://...`.
- منع استخدام أي محارف تحكم مخفية للاتجاه مثل `U+200E` و`U+200F` و`U+061C` و`U+202A`–`U+202E` و`U+2066`–`U+2069` في الردود أو الأكواد أو أدوات تعديل الملفات.
- التفعيل فقط عند وجود نية لإخراج رد عربي (بما في ذلك الطلبات الإنجليزية التي تطلب شرحًا بالعربية)، والبقاء غير نشط تمامًا في الردود الإنجليزية الخالصة حتى لو احتوت على نصوص ترجمة عربية.

### لماذا الصياغة العربية أولًا؟

- تحمي من ثغرة `Trojan Source` (`CVE-2021-42574`) وتمنع تسرب المحارف المخفية إلى ملفات المشروع أو الأوامر.
- تحافظ على نظافة النص عند النسخ واللصق في الطرفية أو أدوات التواصل والتوثيق.
- تتجنب ظهور مربعات غريبة (`□`) أو أخطاء حساب العرض في طرفية `agy`.
- تعمل بدون أي سكريبتات `hooks` أو اعتماديات إضافية أو تأخير في الاستجابة.

> **إضافة أصلية بدون تعديل ملفات التطبيق:** على عكس الحلول التي تعدّل ملفات `Electron` أو الواجهة بحقن `CSS` و`JS`—مما يسبب تحذيرات تلف التثبيت أو يتعطل مع التحديثات—تعتمد هذه الإضافة على قواعد `Antigravity` الرسمية فقط لتحسين قراءة ردود النموذج ضمن `dir="auto"`، دون تعديل مربع الإدخال أو واجهة التطبيق.

### التثبيت

#### الطريقة الأولى — انسخ هذا البرومبت والصقه مباشرة لوكيل `Antigravity` (الأسهل)

اضغط زر النسخ في الصندوق التالي والصق الرسالة داخل أي محادثة في `Antigravity`:

```text
ثبّت لي إضافة Antigravity من الرابط https://github.com/Kinasr/antigravity-arabic-bidi بشكل عام على جهازي. نفّذ الأمر `agy plugin install https://github.com/Kinasr/antigravity-arabic-bidi` أولًا، وإذا لم يكن `agy` متاحًا فانسخ المستودع داخل `~/.gemini/config/plugins/antigravity-arabic-bidi` وتأكد أن الإضافة مفعّلة وجاهزة للعمل.
```

#### الطريقة الثانية — التثبيت بأمر واحد عبر `agy`

```bash
agy plugin install https://github.com/Kinasr/antigravity-arabic-bidi
```

يمكنك إدارة الإضافة باستخدام الأوامر `agy plugin list` و`agy plugin disable antigravity-arabic-bidi` و`agy plugin uninstall antigravity-arabic-bidi`، أو من صفحة **Customizations / Plugins** باسم `Arabic BiDi`.

#### الطريقة الثالثة — التثبيت اليدوي أو للتطوير المحلي

```bash
# نسخ المستودع مباشرة داخل مجلد الإضافات العام
git clone https://github.com/Kinasr/antigravity-arabic-bidi.git ~/.gemini/config/plugins/antigravity-arabic-bidi

# أو ربط نسخة محلية برابط رمزي للتطوير
ln -s /path/to/antigravity-arabic-bidi ~/.gemini/config/plugins/antigravity-arabic-bidi
```

### نطاق النسخة الأولى

- يشمل النطاق الحالي فقرات المحادثة والعناوين والقوائم النقطية والمرقمة والاقتباسات والمصطلحات البرمجية والروابط.
- يؤجل النطاق الجداول وملفات `artifacts` بصيغة `.md` وملف `hooks.json` وأدوات الاختبار الآلي إلى ما بعد النسخة الأولى.
- يخرج عن النطاق مربع إدخال المستخدم وإعادة عرض الردود المكررة وأي غلاف خارجي لسطر أوامر `agy`.

راجع ملف [docs/smoke-probe.md](docs/smoke-probe.md) لتنفيذ الاختبار اليدوي المكون من 8 مطالبات ومعايير القرار.

تم التحقق عمليًا في تطبيق `Antigravity` عبر نماذج `Gemini` (`Helium` و`Neon`) و`Claude` (`Sonnet`): تبقى الفقرات والعناوين والقوائم والاقتباسات محاذية لليمين مع انتقال نقاط القوائم وحد الاقتباس الجانبي إلى اليمين.

### شكر وإلهام

استُلهمت هذه الإضافة من مشروع [amElnagdy/claude-arabic-bidi](https://github.com/amElnagdy/claude-arabic-bidi) للمطور أحمد نجدي (`amElnagdy`)، الذي قدّم الحل الأصلي لمشكلة قراءة النصوص المختلطة بين العربية والإنجليزية في `Claude Code`. تنقل إضافة `antigravity-arabic-bidi` الفكرة نفسها إلى `Google Antigravity` باستخدام قواعد الإضافات الأصلية والصياغة العربية أولًا.
