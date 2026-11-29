<div dir="rtl">

<div align="center">

<img src="./docs/assets/pol-community-cover.png" width="100%" alt="تصویر فضایی از Antigravity، متا، جمنای و کلودفلر" />

# 🌌 Pol Cloudflare Bridge

### استودیوی Antigravity، خزانه ۱٬۴۰۴ مهارت آفلاین، آرتیفکت زنده و پل کلودفلر — یکجا روی اندروید

**یک داشبورد · استودیوی کامل ایجنت · خزانه مهارت آفلاین · انتخاب مسیر با تو**

<br/>

<a href="https://github.com/imgutss/pol-cloudflare-bridge/releases/download/1.0.3/Pol-Cloudflare-Bridge-1.0.3.apk"><img src="https://img.shields.io/badge/⬇_دانلود_APK-نسخهٔ_1.0.3-8B5CF6?style=for-the-badge&logo=android&logoColor=white" alt="دانلود نسخه ۱.۰.۳" /></a>
<a href="./README.md"><img src="https://img.shields.io/badge/English_README-Docs-06B6D4?style=for-the-badge" alt="English documentation" /></a>
<a href="https://github.com/imgutss/pol-cloudflare-bridge/stargazers"><img src="https://img.shields.io/badge/⭐_ستاره-حمایت_از_پروژه-F59E0B?style=for-the-badge" alt="حمایت با ستاره" /></a>

<br/><br/>

<img src="https://img.shields.io/badge/Android-8%2B_(API_26–35)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="اندروید ۸ به بالا" />
<img src="https://img.shields.io/badge/مهارت_آفلاین-1,404_مهارت_%7C_48_پکیج-A78BFA?style=flat-square" alt="۱۴۰۴ مهارت آفلاین" />
<img src="https://img.shields.io/badge/Live_Stage-11_کتابخانه_آفلاین-22D3EE?style=flat-square" alt="۱۱ کتابخانه آفلاین" />
<img src="https://img.shields.io/badge/Bridge-Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />

<br/>

[🚀 شروع سریع](#quick-start) · [✨ امکانات جدید 1.0.3](#pol-studio) · [📚 ۱٬۴۰۴ مهارت آفلاین](#skills-vault) · [🌳 معماری](#architecture) · [🧠 هوش مصنوعی آفلاین](#offline) · [📦 دانلود](#download)

</div>

---

## ✨ پنج تجربه در یک داشبورد

| 🪐 استودیوی Antigravity | 🎨 Live Stage و Vibe Studio | 📚 ۱٬۴۰۴ مهارت آفلاین | 🧠 هوش مصنوعی آفلاین | ☁️ پل کلودفلر |
| :---: | :---: | :---: | :---: | :---: |
| موتور ایجنت روی گوشی + ابزارهای MCP | اجرای زنده HTML/3D/SVG + QA خودکار | ۴۸ پکیج · ۴۹ مخزن گیت‌هاب · ۸٬۶۸۰ فایل مرجع | گفت‌وگوی متنی GGUF روی CPU | تونل دوقلو + ورکر شخصی |

> **پُل یک کلاینت مستقل است و محصول رسمی Google یا Cloudflare نیست.** دسترسی و امکانات سرویس‌ها به حساب، مدل، مجوزها و شرایط شبکهٔ تو بستگی دارد.

---

<a id="pol-studio"></a>

## ✨ استودیوی Pol — چه چیزهایی در نسخهٔ 1.0.3 اضافه شد؟

نسخهٔ **`1.0.3`** (`versionCode 48`) یک جهش بزرگ نسبت به `1.0.2` است و Antigravity را به یک استودیوی کامل طراحی، مهندسی و ساخت محتوای تعاملی روی موبایل تبدیل می‌کند:

| قابلیت | توضیح |
| :--- | :--- |
| 🖤 **رابط Liquid Obsidian** | طراحی شیشه‌ای مدرن (Glassmorphism)، چراغ تپندهٔ Live Stage، بازخورد لمسی (Haptic) و جابه‌جایی سریع بین فارسی و انگلیسی. |
| ⚡ **Vibe Studio (`آثار من`)** | ۶ کارت ساخت سریع تک‌کلیکی (کالبدشکافی سه‌بعدی ایزومتریک، دیاگرام تحریریه‌ای SVG، بوم موشن کینتیک، دنیای اسکرول سه‌بعدی، پولیش UI به سبک اپل، انیمیشن Paper-Morph فارسی) + گالری دائمی مدیریت آثار (باز کردن مجدد، خروجی HTML، حذف). |
| 🎭 **آرتیفکت‌های زنده و تعاملی** | اجرای مستقیم پروژه‌های HTML، SVG، Canvas، سه‌بعدی WebGL، فیزیک، صدا و چارت **داخل خود چت** یا به‌صورت تمام‌صفحه روی `LiveStageServer` همراه با **۱۱ کتابخانهٔ کاملاً آفلاین** (`Three.js`، `Rough.js`، `Matter.js`، `ECharts`، `Mermaid`، `KaTeX`، `Tone.js`، `PolBridge`، `Paper-Morph`). |
| 🧪 **تست خودکار WebView (`artifact_verify`)** | بررسی خودکار آرتیفکت در WebView پس‌زمینه برای کشف خطاهای جاوااسکریپت، بوم خالی یا شکستگی چیدمان پیش از نمایش به کاربر. |
| 🔌 **ابزارهای MCP داخلی (`POL-AGENT-V12`)** | ابزارهای محلی `skill_search`، `skill_load`، `skill_load_bundle`، `artifact_publish`، `artifact_verify`، `browser_open`، `browser_snapshot` و `browser_eval` آماده از لحظهٔ اول. |
| 🛡️ **ضدقطعی هوشمند (`PolGoogleRetry`)** | تلاش مجدد خودکار با تأخیر نمایی برای جلوگیری از قطع شدن وسط پاسخ‌های طولانی. |
| 🔀 **تونل دوگانه (Dual Split-Tunnel)** | تنظیم مستقل مسیر مستقیم یا پل کلودفلر برای Antigravity، APIهای سفارشی و مرورگر داخلی. |

---

<a id="skills-vault"></a>

## 📚 خزانهٔ ۱٬۴۰۴ مهارت آفلاین (`48` پکیج · `8,680` فایل مرجع)

تمام فایل‌های `SKILL.md` کامل و بدون خلاصه‌سازی به همراه فایل‌های مرجع و کیت‌های واقعی از **۴۹ مخزن متن‌باز برتر گیت‌هاب** داخل `skills-bundle.zip` (`10,084` فایل بررسی‌شده با CRC سالم) در خود APK گنجانده شده‌اند:

| حوزه | پکیج‌ها و مخازن شاخص |
| :--- | :--- |
| 🎨 **طراحی، موشن و فرانت‌اند** | `taste-skill`، `impeccable` (۲۴ دستور ممیزی و پولیش UI)، `emilkowalski/skills` (انیمیشن و فیزیک فنری به سبک اپل)، `podo/design-agent-skills` (۱۷۱ مهارت)، `mengto` (۲۲۸ مهارت)، `MiniMax-AI/skills` (۲۳ مهارت)، `remotion-dev/skills`، `awesome-motion-design-agent-skills`، `manim-skill` |
| 🧊 **سه‌بعدی، کالبدشکافی و دیاگرام** | `wheresryan22/anatomy` (کالبدشکافی سه‌بعدی ایزومتریک SVG + شیدر WebGL شامل `kit/gl.mjs`)، `cathrynlavery/diagram-design` (بیش از ۴۵ الگوی دیاگرام تحریریه‌ای SVG)، `oso95/scroll-world`، `gamedev` (۸۰ مهارت بازی‌سازی و Three.js) |
| ⚙️ **مهندسی ایجنت و امنیت** | `obra/superpowers` (طوفان فکری، TDD، دیباگ سیستماتیک و اجرای پلن)، `vercel-labs/agent-skills`، `Agent-Skills-for-Context-Engineering`، `pocock`، `addyosmani`، `bughunter` (۸۵ مهارت امنیت و آنالیز APK)، `huggingface` |
| 🧬 **علمی، مارکتینگ و پژوهش** | `anthropics/knowledge-work-plugins` (۲۵۲ مهارت رسمی آنتروپیک در پژوهش، مالی، حقوقی، فروش و عملیات)، `K-Dense` علمی (۱۷۷ مهارت + ۱٬۷۹۷ فایل مرجع)، `coreyhaines31/marketingskills` (۵۳ مهارت سئو، کپی‌رایتینگ، CRO و رشد) |

فهرست کامل و تأییدشدهٔ همهٔ ۴۸ پکیج در [`android/patches/v1.0.3/skills-manifest.json`](./android/patches/v1.0.3/skills-manifest.json) قرار دارد.

---

<a id="architecture"></a>

## 🌳 معماری شاخه‌ای

```mermaid
flowchart TD
    App["📱 POL 1.0.3 · Android Dashboard"]
    App --> AG["🪐 ANTIGRAVITY + POL STUDIO"]
    App --> Web["🌐 IN-APP BROWSER"]
    App --> Off["🧠 OFFLINE CHAT"]
    App --> Settings["⚙️ DUAL SPLIT-TUNNEL & API"]

    AG --> Runtime["Local engine + Liquid Obsidian UI"]
    Runtime --> MCP["MCP RPC · 1,404 Skills · LiveStage · WebView QA"]
    Runtime --> Retry["PolGoogleRetry + Google account"]
    Runtime --> Adapter["Custom OpenAI-compatible API"]
    Settings --> Adapter
    Web --> Proxy["Local CONNECT proxy"]
    Adapter --> Proxy
    Proxy --> WSS["WSS tunnel"]
    WSS --> Worker["☁️ Cloudflare Worker"]
    Worker --> Services["Supported HTTPS destinations"]

    Off --> Models["Downloaded GGUF model"]
    Models --> CPU["ARM64 CPU inference"]
    CPU --> Stream["Incremental text + Markdown"]

    classDef root fill:#18132f,stroke:#a78bfa,color:#fff,stroke-width:2px;
    classDef ag fill:#251943,stroke:#c084fc,color:#fff;
    classDef net fill:#102c38,stroke:#22d3ee,color:#fff;
    classDef off fill:#142d29,stroke:#34d399,color:#fff;
    classDef cloud fill:#402515,stroke:#fb923c,color:#fff;
    class App root;
    class AG,Runtime,MCP,Retry,Adapter ag;
    class Web,Settings,Proxy,WSS,Services net;
    class Off,Models,CPU,Stream off;
    class Worker cloud;
```

> **یادداشت امنیتی و شفافیت:** همانند نسخهٔ `1.0.2`، اعتبارنامهٔ پل موجود در APK عمومی قابل استخراج است؛ آن را افشاشده در نظر بگیر و از ارسال کلیدهای API حساس یا اطلاعات محرمانه از مسیرهای غیرشخصی خودداری کن. اتصال API سفارشی آزمایشی است و سازگاری آن به ارائه‌دهنده بستگی دارد. دسترسی فایل و ترمینال را فقط برای درخواست‌های مورد اعتماد تأیید کن.

---

<a id="offline"></a>

## 🧠 هوش مصنوعی آفلاین و مرورگر داخلی

- **گفت‌وگوی آفلاین متنی:** اجرای مدل‌های GGUF دانلودشده روی CPU معماری ARM64 با نمایش تدریجی متن، نگه‌داشت مدل در حافظه و رندر Markdown. *(ورودی تصویر/دوربین آفلاین و شتاب GPU در این نسخه وجود ندارند.)*
- **مرورگر Gemini و Muse:** ورود مستقیم به Gemini و Muse با اصلاح فضای کیبورد و امکان استفاده از Cloudflare Worker شخصی. *(آی‌پی یا کشور خروجی ثابت تضمین نمی‌شود.)*

---

<a id="quick-start"></a>

## 🚀 شروع سریع

**۱. نصب** — [APK نسخهٔ 1.0.3](https://github.com/imgutss/pol-cloudflare-bridge/releases/download/1.0.3/Pol-Cloudflare-Bridge-1.0.3.apk) را دانلود و نصب کن. به دلیل یکسان بودن کلید امضا و `versionCode 48`، به‌صورت مستقیم روی نسخهٔ `1.0.2` آپدیت می‌شود.

**۲. ورود به استودیوی Antigravity** — کارت **Antigravity** را باز کن، وارد حساب گوگل (یا API سفارشی) شو و از دکمهٔ **Pol Studio** به همهٔ ۱٬۴۰۴ مهارت آفلاین و کارت‌های سریع **Vibe Studio** در تب `آثار من` دسترسی داشته باش.

**۳. تنظیم پل شخصی (اختیاری)** — فایل‌های [`worker/`](./worker/) را روی اکانت کلودفلر خودت مستقر کن و آدرس و کلیدش را در تنظیمات وارد کن.

<a id="download"></a>

## 📦 دانلود و نصب

| نسخه | حجم | پیش‌نیاز | دریافت |
| :---: | :---: | :---: | :---: |
| **1.0.3** (`vc 48`) | حدود **۱۹۶.۳ مگابایت** (`205,824,807` بایت) | اندروید ۸+ (API 26–35)؛ چت آفلاین: ARM64 و رم کافی | [⬇️ دانلود APK](https://github.com/imgutss/pol-cloudflare-bridge/releases/download/1.0.3/Pol-Cloudflare-Bridge-1.0.3.apk) |

<details>
<summary><b>🔍 جزئیات تأیید فایل و وضعیت سورس</b></summary>

- **SHA-256:** `b46506ea3617c2eed99d5792dfb19c3c30f56220787856846e8283ae742060ec`
- **MD5:** `2d9b9bf5fd0a1f79fd6bb8136529d57b`
- **امضای گواهی APK (v2 + v3) SHA-256:** `a3ea64725abcae0896a65018cff38eb6d42a4e4e6de2723939520d503f5faeda`
- **پچ‌های مخزن:** اسکریپت‌های واقعی رابط `1.0.3`، پل Live Stage، موتور Paper-Morph و مانیفست کامل ۴۸ پکیج در [`android/patches/v1.0.3/`](./android/patches/v1.0.3/) قرار دارند؛ سورس کامل قابل بازتولید مستقل APK فعلاً در مخزن منتشر نشده است.
- کتابخانه‌های متن‌باز، مهارت‌های همراه و مدل‌های جداگانه تحت مجوزهای اصلی خود باقی می‌مانند.

</details>

---

<div align="center">

### 🌌 یک پل. یک استودیوی کامل در جیب تو.

[📦 انتشارها](https://github.com/imgutss/pol-cloudflare-bridge/releases) · [📋 تاریخچه تغییرات](./CHANGELOG.md) · [🔒 امنیت](./SECURITY.md) · [🤝 مشارکت](./CONTRIBUTING.md)

**ساخته‌شده توسط [Guts · imgutss](https://github.com/imgutss)**

</div>

</div>
