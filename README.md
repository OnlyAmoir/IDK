<div align="center">

# IDK

**A calm, monochrome AI chat for Windows — Liquid Glass looks, your own free models.**

[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-1d1d1f?style=flat-square)](#install)
[![Version](https://img.shields.io/badge/version-1.0.0-1d1d1f?style=flat-square)](#install)
[![Electron](https://img.shields.io/badge/Electron-45-1d1d1f?style=flat-square)](#tech-stack)
[![Languages](https://img.shields.io/badge/English%20%7C%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-1d1d1f?style=flat-square)](#english)

[English](#english) · [فارسی](#فارسی)

![IDK — welcome screen](docs/screenshots/welcome-dark.png)

</div>

---

## English

### What is IDK?

IDK is a desktop AI chat client for Windows 10 and 11, built around a calm, monochrome **Liquid Glass** interface. It is a thin, fast shell around the AI providers **you** choose: bring your own API keys, pick from 17 models across 7 providers (8 of them free), and chat in a window that feels native — frosted glass, specular rims, soft shadows and a quiet animated wallpaper.

No accounts, no ads, no telemetry, no middleman. Your keys are encrypted on your PC and your conversations never leave it except to call the provider you selected.

### Screenshots

| Dark | Light |
| --- | --- |
| ![Chat — dark](docs/screenshots/chat-dark.png) | ![Chat — light](docs/screenshots/chat-light.png) |
| **Persian (RTL)** | **Markdown, code & reasoning** |
| ![Persian](docs/screenshots/persian.png) | ![Code](docs/screenshots/chat-code.png) |
| **Model picker** | **Appearance** |
| ![Model picker](docs/screenshots/model-picker.png) | ![Appearance](docs/screenshots/settings-appearance.png) |

### Features

- **Liquid Glass interface** — frosted panels, specular rims, soft shadows, rounded frameless window and an animated monochrome wallpaper.
- **Dark, Light and Auto themes** with four accent tones: Ink, Graphite, Silver and Paper.
- **Fine-grained appearance** — Glass and Contrast sliders, three text sizes, Reduce transparency and Increase contrast switches, all updating live.
- **English and Persian (RTL)** — full right-to-left layout with Vazirmatn and Inter typography.
- **Streaming replies** with a collapsible **Reasoning** panel that shows the model's thinking time.
- **Markdown rendering** — headings, lists, tables, quotes, links, inline code and fenced code blocks with monochrome syntax highlighting and one-click copy.
- **Image attachments** for vision-capable models.
- **Chat history** — search, rename, delete, copy a conversation as Markdown, and regenerate any answer.
- **Bring your own keys** — 7 providers, 17 models, 8 free. Keys are encrypted with Windows DPAPI (Electron `safeStorage`) and stored locally.
- **Native window controls** — custom traffic-light buttons (close, minimize, maximize), drag from the title bar, resize from any edge.
- **Keyboard shortcuts** for everything that matters.

### Models & providers

| Provider | Model | Price | Context | Notes |
| --- | --- | --- | --- | --- |
| Agnes AI | Agnes 3.0 Flash | **Free** | 512K | Fast, agentic, text + image + video in · 20 RPM |
| Agnes AI | Agnes 2.5 Flash | **Free** | 512K | Reasoning, coding, tools, vision |
| OrcaRouter | GLM 5.3 Flash | **Free** | 1.05M | 10 RPM / 50 per day |
| OrcaRouter | DeepSeek V4.1 Flash 1214 | **Free** | 1.05M | 10 RPM / 50 per day |
| OrcaRouter | DeepSeek V4.1 Flash 1017 | Paid | 1.05M | $0.04 / $0.30 per 1M |
| NVIDIA NIM | GLM 5.3 Flash | **Free** | 1M | ~40 RPM / 10k per day |
| NVIDIA NIM | Kimi K3.1 Pro | **Free** | 1M | ~40 RPM |
| OpenRouter | Particle-1 | **Free** | 1.05M | 20 RPM / 50 per day |
| OpenRouter | GLM 5.3 | **Free** | 1.05M | 20 RPM / 50 per day |
| Vercel AI Gateway | DeepSeek V4.1 Flash 1017 | Paid | 1.05M | $5/month free credits |
| Particle | Particle-1 | Paid | 1.05M | $0.07 / $0.50 per 1M |
| Particle | DeepSeek V4.1 Flash 1017 | Paid | 1.05M | $0.05 / $0.90 per 1M |
| Particle | DeepSeek V4.1 Flash 1214 | Paid | 1.05M | $0.05 / $0.90 per 1M |
| Particle | GLM 5.3 Flash | Paid | 1.05M | $0.11 / $0.60 per 1M |
| Particle | Kimi K3.1 Pro | Paid | 1.05M | $2.28 / $11.39 per 1M |
| DeepSeek | DeepSeek V4.1 Flash 1214 | Paid | 1M | $0.15/$0.60 off-peak · $0.30/$1.20 peak |
| DeepSeek | DeepSeek V4 Pro | Paid | 1M | $0.66/$1.98 off-peak · $1.32/$3.96 peak |

Free tiers and limits are set by each provider and may change. You only need a key for the provider of the model you want to use.

### Install

1. Download **`IDK-Setup-1.0.0.exe`** from the Releases page and run it. The installer is per-user, needs no administrator rights, and adds Desktop and Start Menu shortcuts.
   Prefer no installation? Unzip **`IDK-1.0.0-portable.zip`** and run `IDK.exe`.
2. Open **Settings → Providers**, paste an API key for at least one provider (Agnes AI is a good start), press **Save**, then **Test**.
3. Pick a model from the pill above the message box and start chatting.

#### Where to get a key

| Provider | Key page |
| --- | --- |
| Agnes AI | https://platform.agnes-ai.com/settings/apiKeys |
| OrcaRouter | https://www.orcarouter.ai/register |
| NVIDIA NIM | https://build.nvidia.com/z-ai/glm-5-3-flash |
| OpenRouter | https://openrouter.ai/settings/keys |
| Vercel AI Gateway | https://vercel.com/ai-gateway |
| Particle | https://platform.particle.ai/ |
| DeepSeek | https://platform.deepseek.com/api_keys |

### Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + N` | New chat |
| `Ctrl + K` | Focus chat search (or settings search) |
| `Ctrl + ,` | Open / close Settings |
| `Ctrl + B` | Toggle sidebar |
| `Enter` | Send message |
| `Shift + Enter` | New line |
| `Esc` | Close popover, menu, dialog or Settings |

### Privacy & security

- **Local first.** Chats and settings are stored in `%APPDATA%\IDK` (`chats.json` and `config.json`). Nothing is uploaded anywhere except the provider requests you trigger.
- **Encrypted keys.** API keys are encrypted with Windows DPAPI through Electron `safeStorage` and are only decrypted to call the provider they belong to.
- **Locked-down renderer.** The interface runs with context isolation and a strict Content-Security-Policy (`connect-src 'none'`); all network requests happen in the main process.
- **No telemetry, no ads, no accounts.**

### Build from source

IDK has no build step and no runtime dependencies beyond Electron.

```bash
# 1. Get an Electron 45 runtime (or install it with npm)
npm install --save-dev electron@45

# 2. Run the app
npx electron app

# 3. Build the installer (Windows, Inno Setup 6)
#    First copy the Electron runtime to dist\IDK, rename electron.exe to IDK.exe,
#    place the app files in dist\IDK\resources\app, then:
ISCC installer\idk.iss
```

### Tech stack

- **Electron 45** (Chromium 156) with a frameless, transparent window
- **Vanilla JavaScript and CSS** — no framework, no bundler
- **Node `fetch`** with SSE streaming in the main process
- **Inno Setup 6** for the Windows installer

### Project layout

```
app/                 Application source
  main.js            Main process: window, config, keys, streaming, IPC
  preload.js         contextBridge API exposed to the renderer
  catalog.js         Providers and models
  renderer/          UI: index.html, styles.css, app.js, markdown.js, i18n.js
installer/idk.iss    Inno Setup script
docs/screenshots/    Screenshots used in this README
dist/                Built app, portable zip and installer
```

---

## فارسی

### IDK چیست؟

IDK یک کلاینت گفتگوی هوش مصنوعی برای ویندوز ۱۰ و ۱۱ است که حول یک رابط کاربری آرام، تک‌رنگ و **Liquid Glass** ساخته شده. IDK یک پوستهٔ سبک و سریع دور ارائه‌دهنده‌هایی است که **خودت** انتخاب می‌کنی: کلید API خودت را بیاور، از میان ۱۷ مدل در ۷ ارائه‌دهنده (۸ مدل رایگان) انتخاب کن و در پنجره‌ای گفتگو کن که حس بومی ویندوز را می‌دهد — شیشهٔ مات، لبه‌های بازتابنده، سایه‌های نرم و یک پس‌زمینهٔ متحرک و آرام.

بدون حساب کاربری، بدون تبلیغ، بدون ردیابی و بدون واسطه. کلیدهایت روی رایانهٔ خودت رمزنگاری می‌شوند و گفتگوهایت جایی نمی‌روند جز به ارائه‌دهنده‌ای که انتخاب کرده‌ای.

### تصاویر

| تیره | روشن |
| --- | --- |
| ![گفتگو — تیره](docs/screenshots/chat-dark.png) | ![گفتگو — روشن](docs/screenshots/chat-light.png) |
| **فارسی (راست‌به‌چپ)** | **Markdown، کد و استدلال** |
| ![فارسی](docs/screenshots/persian.png) | ![کد](docs/screenshots/chat-code.png) |
| **انتخاب مدل** | **ظاهر** |
| ![انتخاب مدل](docs/screenshots/model-picker.png) | ![ظاهر](docs/screenshots/settings-appearance.png) |

### امکانات

- **رابط Liquid Glass** — پنل‌های مات، لبه‌های بازتابنده، سایه‌های نرم، پنجرهٔ بدون قاب با گوشه‌های گرد و پس‌زمینهٔ متحرک تک‌رنگ.
- **تم تیره، روشن و خودکار** با چهار رنگ تأکیدی: مرکب، گرافیتی، نقره‌ای و کاغذی.
- **تنظیمات دقیق ظاهر** — لغزنده‌های شیشه و کنتراست، سه اندازهٔ متن، و سوییچ‌های کاهش شفافیت و افزایش کنتراست، همه با اعمال زنده.
- **انگلیسی و فارسی (راست‌به‌چپ)** — چیدمان کامل راست‌به‌چپ با فونت‌های وزیرمتن و Inter.
- **پاسخ‌های زنده** همراه با پنل بازشدنی **استدلال** که زمان فکر کردن مدل را نشان می‌دهد.
- **رندر Markdown** — عنوان‌ها، فهرست‌ها، جدول‌ها، نقل‌قول‌ها، پیوندها، کد درون‌خطی و بلوک‌های کد با رنگ‌آمیزی تک‌رنگ و کپی یک‌کلیکی.
- **پیوست تصویر** برای مدل‌های بینایی.
- **تاریخچهٔ گفتگوها** — جستجو، تغییر نام، حذف، کپی گفتگو به‌صورت Markdown و تولید دوبارهٔ هر پاسخ.
- **کلید خودت را بیاور** — ۷ ارائه‌دهنده، ۱۷ مدل، ۸ مدل رایگان. کلیدها با Windows DPAPI (در Electron `safeStorage`) رمزنگاری و به‌صورت محلی ذخیره می‌شوند.
- **کنترل‌های بومی پنجره** — دکمه‌های رنگی سفارشی (بستن، مینیمایز، مکسیمایز)، جابه‌جایی با نوار عنوان و تغییر اندازه از هر لبه.
- **میان‌برهای صفحه‌کلید** برای همهٔ کارهای مهم.

### مدل‌ها و ارائه‌دهنده‌ها

| ارائه‌دهنده | مدل | قیمت | زمینه | توضیح |
| --- | --- | --- | --- | --- |
| Agnes AI | Agnes 3.0 Flash | **رایگان** | 512K | سریع، عامل‌محور، ورودی متن + تصویر + ویدئو · ۲۰ درخواست در دقیقه |
| Agnes AI | Agnes 2.5 Flash | **رایگان** | 512K | استدلال، کدنویسی، ابزارها، بینایی |
| OrcaRouter | GLM 5.3 Flash | **رایگان** | 1.05M | ۱۰ درخواست در دقیقه / ۵۰ در روز |
| OrcaRouter | DeepSeek V4.1 Flash 1214 | **رایگان** | 1.05M | ۱۰ درخواست در دقیقه / ۵۰ در روز |
| OrcaRouter | DeepSeek V4.1 Flash 1017 | پولی | 1.05M | ۰٫۰۴ / ۰٫۳۰ دلار به ازای هر یک میلیون |
| NVIDIA NIM | GLM 5.3 Flash | **رایگان** | 1M | حدود ۴۰ درخواست در دقیقه / ۱۰ هزار در روز |
| NVIDIA NIM | Kimi K3.1 Pro | **رایگان** | 1M | حدود ۴۰ درخواست در دقیقه |
| OpenRouter | Particle-1 | **رایگان** | 1.05M | ۲۰ درخواست در دقیقه / ۵۰ در روز |
| OpenRouter | GLM 5.3 | **رایگان** | 1.05M | ۲۰ درخواست در دقیقه / ۵۰ در روز |
| Vercel AI Gateway | DeepSeek V4.1 Flash 1017 | پولی | 1.05M | ۵ دلار اعتبار رایگان ماهانه |
| Particle | Particle-1 | پولی | 1.05M | ۰٫۰۷ / ۰٫۵۰ دلار به ازای هر یک میلیون |
| Particle | DeepSeek V4.1 Flash 1017 | پولی | 1.05M | ۰٫۰۵ / ۰٫۹۰ دلار به ازای هر یک میلیون |
| Particle | DeepSeek V4.1 Flash 1214 | پولی | 1.05M | ۰٫۰۵ / ۰٫۹۰ دلار به ازای هر یک میلیون |
| Particle | GLM 5.3 Flash | پولی | 1.05M | ۰٫۱۱ / ۰٫۶۰ دلار به ازای هر یک میلیون |
| Particle | Kimi K3.1 Pro | پولی | 1.05M | ۲٫۲۸ / ۱۱٫۳۹ دلار به ازای هر یک میلیون |
| DeepSeek | DeepSeek V4.1 Flash 1214 | پولی | 1M | ۰٫۱۵/۰٫۶۰ ساعت کم‌ترافیک · ۰٫۳۰/۱٫۲۰ ساعت پرترافیک |
| DeepSeek | DeepSeek V4 Pro | پولی | 1M | ۰٫۶۶/۱٫۹۸ ساعت کم‌ترافیک · ۱٫۳۲/۳٫۹۶ ساعت پرترافیک |

سهمیه‌های رایگان را هر ارائه‌دهنده تعیین می‌کند و ممکن است تغییر کند. برای هر مدل فقط به کلید همان ارائه‌دهنده نیاز داری.

### نصب

۱. فایل **`IDK-Setup-1.0.0.exe`** را از بخش Releases دانلود و اجرا کن. نصب‌کننده برای هر کاربر است، به دسترسی ادمین نیاز ندارد و شورتکات دسکتاپ و استارت‌منو می‌سازد.
   اگر نصب نمی‌خواهی، فایل **`IDK-1.0.0-portable.zip`** را باز کن و `IDK.exe` را اجرا کن.
۲. از **تنظیمات ← ارائه‌دهنده‌ها** کلید API حداقل یکی از ارائه‌دهنده‌ها را وارد کن (Agnes AI شروع خوبی است)، **ذخیره** و سپس **آزمایش** را بزن.
۳. از دکمهٔ مدل بالای کادر پیام یک مدل انتخاب کن و شروع به گفتگو کن.

#### دریافت کلید

| ارائه‌دهنده | صفحهٔ کلید |
| --- | --- |
| Agnes AI | https://platform.agnes-ai.com/settings/apiKeys |
| OrcaRouter | https://www.orcarouter.ai/register |
| NVIDIA NIM | https://build.nvidia.com/z-ai/glm-5-3-flash |
| OpenRouter | https://openrouter.ai/settings/keys |
| Vercel AI Gateway | https://vercel.com/ai-gateway |
| Particle | https://platform.particle.ai/ |
| DeepSeek | https://platform.deepseek.com/api_keys |

### میان‌برهای صفحه‌کلید

| میان‌بر | کار |
| --- | --- |
| `Ctrl + N` | گفتگوی جدید |
| `Ctrl + K` | رفتن به جستجوی گفتگوها (یا جستجوی تنظیمات) |
| `Ctrl + ,` | باز و بسته کردن تنظیمات |
| `Ctrl + B` | نمایش یا پنهان کردن نوار کناری |
| `Enter` | ارسال پیام |
| `Shift + Enter` | خط جدید |
| `Esc` | بستن پنجرهٔ بازشو، منو، دیالوگ یا تنظیمات |

### حریم خصوصی و امنیت

- **اول محلی.** گفتگوها و تنظیمات در `%APPDATA%\IDK` (`chats.json` و `config.json`) ذخیره می‌شوند. هیچ چیزی جایی ارسال نمی‌شود جز درخواست‌هایی که خودت به ارائه‌دهنده می‌فرستی.
- **کلیدهای رمزنگاری‌شده.** کلیدهای API با Windows DPAPI از طریق Electron `safeStorage` رمزنگاری می‌شوند و فقط برای فراخوانی همان ارائه‌دهنده باز می‌شوند.
- **رندر ایزوله.** رابط با context isolation و سیاست امنیتی محتوا (`connect-src 'none'`) اجرا می‌شود؛ همهٔ درخواست‌های شبکه در پردازش اصلی انجام می‌شوند.
- **بدون ردیابی، بدون تبلیغ، بدون حساب کاربری.**

### ساخت از سورس

IDK هیچ مرحلهٔ build و هیچ وابستگی اجرایی جز Electron ندارد.

```bash
# ۱. دریافت Electron 45 (یا نصب با npm)
npm install --save-dev electron@45

# ۲. اجرای برنامه
npx electron app

# ۳. ساخت نصب‌کننده (ویندوز، Inno Setup 6)
#    ابتدا runtime الکترون را در dist\IDK کپی کن، electron.exe را به IDK.exe تغییر نام بده،
#    فایل‌های برنامه را در dist\IDK\resources\app بگذار و سپس:
ISCC installer\idk.iss
```

### فناوری‌ها

- **Electron 45** (Chromium 156) با پنجرهٔ بدون قاب و شفاف
- **JavaScript و CSS خالص** — بدون فریم‌ورک و بدون bundler
- **`fetch` در Node** با پخش زندهٔ SSE در پردازش اصلی
- **Inno Setup 6** برای نصب‌کنندهٔ ویندوز

### ساختار پروژه

```
app/                 سورس برنامه
  main.js            پردازش اصلی: پنجره، تنظیمات، کلیدها، پخش زنده، IPC
  preload.js         API پل ارتباطی برای رابط کاربری
  catalog.js         ارائه‌دهنده‌ها و مدل‌ها
  renderer/          رابط کاربری: index.html، styles.css، app.js، markdown.js، i18n.js
installer/idk.iss    اسکریپت Inno Setup
docs/screenshots/    تصاویر این README
dist/                برنامهٔ ساخته‌شده، نسخهٔ پرتابل و نصب‌کننده
```

---

<div align="center">

**IDK 1.0.0** · © 2026 IFYD

</div>
