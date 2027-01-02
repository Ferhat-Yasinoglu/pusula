# README (فارسی)

🌐 **Languages:** 🇺🇸 [English](../../../README.md) · 🇩🇪 [de](../de/README.md) · 🇹🇷 [tr](../tr/README.md)

---

<div align="center">

<img src="../../diagrams/readme-compass-hero.svg" width="100%" alt="Pusula. یک نقطهٔ پایانی. همهٔ ارائه‌دهندگان. یک عقربه مسیر را انتخاب می‌کند. با npx pusula اجرا کنید؛ API و داشبورد روی درگاه 20128 هستند."/>

# 🧭 Pusula

**یک نقطهٔ پایانی برای همهٔ ارائه‌دهندگان هوش مصنوعی، و قطب‌نمایی که مسیر را انتخاب می‌کند.**

[![npm version](https://img.shields.io/npm/v/pusula?color=cb3837&logo=npm)](https://www.npmjs.com/package/pusula)
[![GHCR](https://img.shields.io/badge/GHCR-ghcr.io%2Fferhat--yasinoglu%2Fpusula-2496ED?logo=docker&logoColor=white)](https://github.com/Ferhat-Yasinoglu/pusula/pkgs/container/pusula)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](../../../LICENSE)
[![Stars](https://img.shields.io/github/stars/Ferhat-Yasinoglu/pusula?style=social)](https://github.com/Ferhat-Yasinoglu/pusula)

[وب‌سایت](https://pusula.afghancode.com/landing) · [مستندات](https://pusula.afghancode.com/docs) · [شروع سریع](#quick-start) · [نقشهٔ راه](../../../ROADMAP.md) · [گزارش مشکل](https://github.com/Ferhat-Yasinoglu/pusula/issues)

</div>

Claude Code، Codex، Cursor و دیگر ابزارهایتان را همان‌طور که هستند نگه دارید. نشانی پایهٔ آن‌ها را به Pusula بدهید تا هر درخواست میان 375 ارائه‌دهنده مسیریابی شود (157 مورد لایهٔ رایگان دارند یا کلید نمی‌خواهند) و هر وقت یکی از کار بیفتد یا به سقف نرخ برسد، خودکار به مسیر جایگزین برود.

```bash
npx pusula
```

API و داشبورد روی یک درگاه بالا می‌آیند: `http://localhost:20128`.

| 375 ارائه‌دهنده | 157 مورد رایگان یا بدون کلید |     20 راهبرد مسیریابی     |               16 عامل               | 37 ابزار خط فرمان و عامل |     سرور MCP با 110 ابزار     |
| :-------------: | :--------------------------: | :------------------------: | :---------------------------------: | :----------------------: | :---------------------------: |
|  پشت یک `/v1`   |        در همان فهرست         | یا راهبرد خودتان را بسازید | هر درخواست `auto` را امتیاز می‌دهند |      آمادهٔ استفاده       | stdio · SSE · streamable HTTP |

<div align="center">
  <b>🌐 به ۴ زبان</b>
  <br/><br/>
  <a href="../../../README.md"><img src="../../assets/flags/us.svg" width="30" alt="English (en)" title="English (en)"></a>
  <a href="../tr/README.md"><img src="../../assets/flags/tr.svg" width="30" alt="Türkçe (tr)" title="Türkçe (tr)"></a>
  <a href="../de/README.md"><img src="../../assets/flags/de.svg" width="30" alt="Deutsch (de)" title="Deutsch (de)"></a>
  <a href="README.md"><img src="../../assets/flags/ir.svg" width="30" alt="فارسی (fa)" title="فارسی (fa)"></a>
</div>

<br/>

## 045° · شبکه — هر درخواست، مسیری از آنِ خودش

Pusula پیش از حرکت نقشه را می‌خواند: هر درخواست امتیاز می‌گیرد، از بهترین مسیر فرستاده می‌شود و وقتی راهی بسته شود خودش به مسیر جایگزین می‌رود.

<img src="../../diagrams/tier-cascade.svg" width="100%" alt="جریان درخواست: IDE یا CLI شما یک نقطهٔ پایانی محلی را فراخوانی می‌کند، http://localhost:20128/v1. مسیریاب Pusula تا وقتی مقصد سالمی باقی باشد می‌تواند بین چهار لایهٔ ارائه‌دهنده جابه‌جا شود: اشتراک، کلید API، ارزان و رایگان."/>

<br/>

## 090° · فهرست — 375 ارائه‌دهنده، یک فهرست

از آزمایشگاه‌های بزرگ تا لایه‌های رایگان؛ برای گفت‌وگو و برنامه‌نویسی، جست‌وجوی وب، دریافت صفحهٔ وب، embedding و ویدیو. 157 مورد لایهٔ رایگان دارند یا کلید نمی‌خواهند؛ 4 مورد پل محلی خط فرمان هستند.

لایه‌های رایگان روی هم **حدود ~1.62B توکن رایگان در ماه** می‌شوند. Pusula **467 مدخل لایهٔ رایگان را در 34 کلید استخر تکرارشونده** فهرست می‌کند و هر استخر مشترک را یک بار می‌شمارد؛ سهمیه‌هایی که فقط پس از احراز هویت منطقه‌ای باز می‌شوند جدا نشان داده می‌شوند (+~6M پشت احراز هویت منطقه‌ای) و هرگز به عدد اصلی اضافه نمی‌شوند. عدد زنده در داشبورد در `/dashboard/free-tiers` است و روش محاسبه در [FREE_TIERS.md](docs/reference/FREE_TIERS.md).

<img src="../../diagrams/free-tier-budget.svg" width="100%" alt="کارت بودجهٔ لایهٔ رایگان: حدود 1.62 میلیارد توکن رایگان در ماه، هر استخر مشترک یک بار شمرده می‌شود؛ مقدار مصرف‌شده و باقی‌مانده به‌صورت زنده در داشبورد دیده می‌شود."/>

همهٔ ارائه‌دهندگان با مدل‌ها و نوع احراز هویتشان: [PROVIDER_REFERENCE.md](docs/reference/PROVIDER_REFERENCE.md).

<br/>

## 135° · مسیریابی — مسیریابی‌ای که می‌توان خواند

یک کومبو فهرستی از مدل‌ها به‌اضافهٔ یک راهبرد است. مدل را روی `auto` بگذارید تا Pusula هر نامزد را برای درخواست پیشِ رو امتیاز دهد؛ راهبرد دیگری انتخاب کنید تا ترتیب را خودتان تعیین کنید.

- **20 راهبرد مسیریابی.** هر کدام به پرسش متفاوتی پاسخ می‌دهد: ارزان‌ترین، سریع‌ترین، بیشترین سهمیهٔ باقی‌مانده، بیشترین کانتکست، یا هیئتی که با بحث به پاسخ می‌رسد.
- **`auto` چگونه به یک نامزد امتیاز می‌دهد: 16 عامل.** هر عامل برای هر درخواست از دادهٔ زنده اندازه‌گیری می‌شود؛ وزن‌ها تعیین می‌کنند هر کدام چقدر در تصمیم سهم دارد و برای هر کومبو قابل تنظیم‌اند.

<img src="../../diagrams/strategies-grid.svg" width="100%" alt="جدول جریان راهبردهای مسیریابی: priority، fill-first، weighted، round-robin و بقیه؛ هر کدام به شکل مسیری که یک درخواست میان مقصدهایش طی می‌کند."/>

جدول راهبردها و وزن‌های امتیازدهی: [AUTO-COMBO.md](docs/routing/AUTO-COMBO.md).

<br/>

## 180° · تاب‌آوری — یک کلید خراب نباید یک ارائه‌دهنده را از کار بیندازد

خطاها در کوچک‌ترین دامنه‌ای که آن‌ها را توضیح می‌دهد جدا می‌شوند. مدلی که به سقف نرخ رسیده فقط همان مدل را قفل می‌کند، کلید خراب فقط همان اتصال را موقتاً کنار می‌گذارد، و کل ارائه‌دهنده تنها پس از خطاهای مکرر سمت سرور دور زده می‌شود.

| نوع اتصال | قطع‌کننده پس از این تعداد خطا باز می‌شود | زمان تلاش دوباره |
| --------- | ---------------------------------------: | ---------------: |
| OAuth     |                                    8 خطا |         60 ثانیه |
| کلید API  |                                   12 خطا |         30 ثانیه |
| محلی      |                                    2 خطا |         15 ثانیه |

همهٔ پیش‌فرض‌ها با متغیرهای محیطی قابل تغییرند: [RESILIENCE_GUIDE.md](docs/architecture/RESILIENCE_GUIDE.md).

<img src="../../diagrams/resilience-layers.svg" width="100%" alt="سه لایهٔ تاب‌آوری: قطع‌کنندهٔ مدار برای ارائه‌دهنده، زمان استراحت برای هر اتصال و قفل برای هر مدل؛ هر کدام با دامنهٔ خودش."/>

<br/>

## 225° · ابزارها — ابزارهایی را که دارید نگه دارید

37 ابزار خط فرمان، ویرایشگر و عامل از پیش پیکربندی شده‌اند؛ از جمله Claude Code، Codex CLI و Cursor. یک نشانی پایه را عوض کنید و روال کارتان را نگه دارید.

```txt
Base URL: http://localhost:20128/v1
API key:  از داشبورد ← Endpoints کپی کنید
Model:    auto        (یا هر ارائه‌دهنده/مدل، یا نام کومبویی که ساخته‌اید)
```

درخواست‌ها در قالب‌های OpenAI، Anthropic، Gemini و Responses API همگی پذیرفته می‌شوند. راه‌اندازی هر ابزار: [CLI-TOOLS.md](docs/reference/CLI-TOOLS.md).

<img src="../../diagrams/cli-terminal.svg" width="100%" alt="خط فرمان pusula که ارائه‌دهندگان متصل را در ترمینال فهرست می‌کند."/>

<br/>

## 270° · فشرده‌سازی و MCP — از لایه‌های رایگان بیشتر بهره ببرید

پرامپت‌ها پیش از ارسال فشرده می‌شوند و پاسخ‌های تکراری در حافظهٔ نهان می‌مانند. هر سرآیند پاسخ می‌گوید چه اتفاقی افتاده است. این خط یک پشتهٔ 12 موتوره است؛ هر موتور برچسب بدون‌اتلاف یا بااتلاف دارد و صرفه‌جویی اندازه‌گیری‌شده در بارهای کاری مناسب بین 15٪ تا 95٪ است.

<img src="../../diagrams/compression-pipeline.svg" width="100%" alt="خط فشرده‌سازی: پرامپت پیش از ارسال به ارائه‌دهنده از پشتهٔ موتورها می‌گذرد."/>

همین دروازه یک سرور ابزار و یک عامل هم هست؛ بنابراین مسیریابی، سهمیه و سلامت چیزهایی می‌شوند که یک عامل می‌تواند درباره‌شان بپرسد:

- **سرور MCP با 110 ابزار**، 33 دامنهٔ دسترسی و سه روش انتقال (stdio، SSE، streamable HTTP): [MCP-SERVER.md](docs/frameworks/MCP-SERVER.md)
- **عامل A2A** روی JSON-RPC 2.0: [A2A-SERVER.md](docs/frameworks/A2A-SERVER.md)

موتورها چگونه کار می‌کنند و چگونه تنظیم می‌شوند: [COMPRESSION_GUIDE.md](docs/compression/COMPRESSION_GUIDE.md).

<br/>

## 315° · داشبورد — یک داشبورد، نه یک فایل YAML

ارائه‌دهندگان، کومبوها، کلیدها، مصرف، هزینه‌ها و سلامت در یک صفحهٔ محلی. همه‌چیز روی همان دستگاهی می‌ماند که Pusula را اجرا می‌کند.

<img src="../../screenshots/MainPusula.png" alt="داشبورد Pusula" width="820"/>

- **رمزنگاری‌شده در حالت ذخیره.** اطلاعات ورود با AES-256-GCM در یک فایل محلی SQLite نگه‌داری می‌شود.
- **یک درگاه.** API و داشبورد هر دو روی `20128` هستند.
- **بدون حساب کاربری.** ثبت‌نامی در کار نیست؛ اجرای نخست پوشهٔ داده و کلید رمزنگاری را می‌سازد.

<img src="../../diagrams/privacy-local.svg" width="100%" alt="خصوصی و محلی: کلیدهای شما، دستگاه شما، داده‌های شما."/>

<br/>

<a id="quick-start"></a>

## ⚡ شروع سریع

**در سه گام آماده.** بدون build، بدون فایل پیکربندی.

**1) اجرا کنید**

```bash
npx pusula
```

به Node 22.22.2 یا جدیدتر نیاز دارد (22.x یا 24.x تا 26.x). برای نصب دائمی از `npm install -g pusula` استفاده کنید و سپس `pusula` را اجرا کنید.

**2) ارائه‌دهندگان را وصل کنید**

`http://localhost:20128` را باز کنید، به **Providers** بروید و با OAuth وارد شوید، یک کلید API بچسبانید یا یک لایهٔ رایگان انتخاب کنید. در **Endpoints** برای هر کلاینت خود یک کلید API بسازید.

**3) ابزارهایتان را به آن وصل کنید**

نشانی پایه را `http://localhost:20128/v1` بگذارید و از نام مدل `auto` یا نام کومبویی که ساخته‌اید استفاده کنید.

```bash
# پس از اتصال دست‌کم یک ارائه‌دهنده، `auto` از طریق آن مسیریابی می‌کند:
curl http://localhost:20128/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Hello!"}]}'

# مدل‌هایی را که کلید شما به آن‌ها دسترسی دارد فهرست کنید:
curl http://localhost:20128/v1/models -H "Authorization: Bearer YOUR_KEY"
```

راهنمای کامل: [QUICK-START.md](docs/getting-started/QUICK-START.md) · مشکل در نصب: [TROUBLESHOOTING.md](docs/guides/TROUBLESHOOTING.md)

<br/>

## 📦 روشهای بیشتر نصب — Docker، کد منبع، pnpm، Arch

**🐳 Docker**

```bash
docker run -d --name pusula --restart unless-stopped --stop-timeout 40 \
  -p 127.0.0.1:20128:20128 -v pusula-data:/app/data ferhat-yasinoglu/pusula:latest
```

`:latest` بالاترین نسخهٔ پایدار SemVer **منتشرشده** را دنبال میکند. این برچسب git `main` را دنبال نمیکند. برای GitOps، نسخه را روی `:X.Y.Z` ثابت کنید. به [کانالهای انتشار Docker](docs/guides/DOCKER_GUIDE.md#release-channels) مراجعه کنید. ایمیج مقدار **`PUSULA_MEMORY_MB=1024`** را ثابت تنظیم میکند. این مقدار برای داشبورد و یک گفتوگوی سبک کافی است. **عاملهای کدنویسی** (`POST /v1/responses` از Claude Code، Codex، Grok و …) به heap بسیار بزرگتری برای V8 نیاز دارند؛ در غیر این صورت، با دو context طولانی همپوشان، پردازش در حدود ۱۲ گیگابایت با `FATAL ERROR` مواجه میشود. اندازهٔ کانتینر را بیشتر از heap در نظر بگیرید (بافرهای native خارج از V8 قرار دارند):

| بار کاری                         | Heap (`-e PUSULA_MEMORY_MB`) | کانتینر (`--memory`) |
| -------------------------------- | ---------------------------- | -------------------- |
| داشبورد / گفتوگوی سبک            | `1024` (پیشفرض ایمیج)        | ≥2 g                 |
| یک عامل کدنویسی                  | `8192`                       | ≥10 g                |
| دو `/v1/responses` طولانی همزمان | `10240`–`12288`              | ≥12–16 g             |

```bash
docker run -d --name pusula --restart unless-stopped --stop-timeout 40 \
  -e PUSULA_MEMORY_MB=8192 --memory=10g \
  -p 127.0.0.1:20128:20128 -v pusula-data:/app/data ferhat-yasinoglu/pusula:latest
```

جدول کامل: [راهنمای Docker — RAM زمان اجرا](docs/guides/DOCKER_GUIDE.md#runtime-ram-for-coding-agents).

> **کانال پیشانتشار Docker:** برچسبهای `ferhat-yasinoglu/pusula:next` و
> `ferhat-yasinoglu/pusula:next-web` شاخهٔ پیشفرض فعلی `release/v*` را
> دنبال میکنند. این برچسبهای تغییرپذیر فقط برای آزمایش اصلاحات منتشرنشده در نظر گرفته شدهاند و
> **برای محیط production پشتیبانی نمیشوند**. به
> [کانالهای انتشار Docker](docs/guides/DOCKER_GUIDE.md#release-channels) مراجعه کنید.

**🥟 Bun**

دستور استاندارد `bun install` و نصب سراسری (`bun install -g pusula`) از طریق تشخیص runtime مربوط به Bun پشتیبانی میشوند:

- **`bun:sqlite` داخلی**: هنگام اجرا تحت Bun، ‏Pusula از درایور داخلی `bun:sqlite` متعلق به Bun استفاده میکند و در Node.js یا `sql.js` به `better-sqlite3` بازمیگردد.
- **انتخاب خودکار bundler مبتنی بر Webpack در محیط توسعه**: محیط توسعه (`bun run dev`) بهطور خودکار Bun را تشخیص میدهد و برای جلوگیری از ناسازگاریهای binding بومی V8، ‏Turbopack را به نفع Webpack غیرفعال میکند. buildهای production (`bun run build`) دقیقاً مانند Node از `PUSULA_USE_TURBOPACK` پیروی میکنند: بهصورت پیشفرض Turbopack و با `PUSULA_USE_TURBOPACK=0`، ساخت با Webpack انجام میشود (`Dockerfile.bun` آن را بهصورت یک `--build-arg` ارائه میکند).
- **Dockerfile اختصاصی Bun**: فایل چندمرحلهای `Dockerfile.bun` برای استقرارهای production بومی Bun (`docker build -f Dockerfile.bun -t pusula:bun .`).

```bash
# نصب و اجرا با Bun
bun install
bun run dev
```

**🛠️ از کد منبع**

```bash
cp .env.example .env && npm install
PORT=20128 npm run dev
```

**📦 pnpm**

```bash
pnpm add -g pusula@latest --allow-build=better-sqlite3 --allow-build=@swc/core && pusula
```

**🐧 Arch Linux (AUR)**

```bash
yay -S pusula-bin && systemctl --user enable --now pusula.service
```

**🔧 Nix (Flake)**

```bash
# استفاده از Nix flakes
nix develop
npm run dev

# یا استفاده از devbox
devbox run npm run dev
```

📖 [راهنمای Docker](docs/guides/DOCKER_GUIDE.md) — پروفایلهای Compose، ‏Caddy HTTPS و tunnelهای Cloudflare.

**🦭 Podman**

```bash
# ۱. دایرکتوری دادهٔ bind-mounted را آماده کنید
mkdir -p data

# ۲. فقط Linux + Podman محلی و rootless (هرگز یک کلاینت remote از Podman Machine نباشد):
podman unshare chown 1000:1000 ./data

# ۳. راهنمای runtime را تنظیم کنید، ایمیج محلی Compose را بسازید و اجرا کنید
echo "CONTAINER_HOST=podman" >> .env
podman compose --profile base up -d --build
```

در macOS یا Windows، ‏Podman از یک Podman Machine از راه دور استفاده میکند: از `podman unshare` صرفنظر کنید و
[راهنمای دایرکتوری داده متناسب با توپولوژی](../../../contrib/podman/README.md#data-directory-permissions-by-topology) را دنبال کنید.

📖 [راهنمای Podman](../../../contrib/podman/README.md) — ساختهای Compose، ‏Podman Machine و
راهاندازی Quadlet در Linux/systemd.

**⚡ نصب سریعتر / سبکتر (صرفنظر از build بومی)**

موتور بومی SQLite ‏(`better-sqlite3`) یک وابستگی **اختیاری** است؛ بنابراین نصب سراسری
هرگز منتظر کامپایل از کد منبع نمیماند: اگر binary ازپیشساختهشدهای با
پلتفرم/Node شما سازگار باشد، از آن استفاده میکند و در غیر این صورت، بهطور شفاف به یک موتور pure-JS
(`node:sqlite` در Node 22+، و در غیر این صورت `sql.js` WASM همراه بسته) بازمیگردد — بدون نیاز به ابزارهای build.

برای صرفنظر کامل از آمادهسازی بومی پس از نصب (در CI، محیطهای headless یا دستگاههای کند):

```bash
PUSULA_SKIP_POSTINSTALL=1 npm install -g pusula   # CI=1 نیز از آن صرفنظر میکند
```

برای سریعترین نصبها، **pnpm** را ترجیح دهید (ذخیرهسازی content-addressed + لینکهای سخت — بخش بالا را ببینید).
برای runtime بدون داشبورد و headless، از پروفایل Docker با نام `base` (در بالا) یا
[راهنمای Termux](docs/guides/TERMUX_GUIDE.md) استفاده کنید. CLI و داشبورد وب توسط
همان پردازش و روی یک پورت ارائه میشوند؛ بنابراین در حال حاضر بستهٔ جداگانهای فقط برای CLI وجود ندارد.

<br/>

<div align="center">

## 📧 انجمن و راهنما

> پرسش دارید، باگی پیدا کرده‌اید یا ایده‌ای در سر دارید؟ همه‌چیز در GitHub است.

| کانال                                 | کجا / چگونه                                                                                                                    |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 🐛 **گزارش باگ یا درخواست قابلیت**    | [GitHub Issues](https://github.com/Ferhat-Yasinoglu/pusula/issues) — خروجی `npm run system-info` را پیوست کنید                 |
| 💬 **پرسش و پاسخ، ایده‌ها و گفت‌وگو** | [GitHub Discussions](https://github.com/Ferhat-Yasinoglu/pusula/discussions)                                                   |
| 📦 **کد منبع**                        | [github.com/Ferhat-Yasinoglu/pusula](https://github.com/Ferhat-Yasinoglu/pusula)                                               |
| 🤝 **مشارکت**                         | [CONTRIBUTING.md](CONTRIBUTING.md) · [مدل شاخه‌بندی و انتشار](docs/ops/BRANCHING_MODEL.md) · یک `good first issue` انتخاب کنید |
| 🔒 **گزارش آسیب‌پذیری امنیتی**        | [SECURITY.md](SECURITY.md) · [گزارش محرمانه](https://github.com/Ferhat-Yasinoglu/pusula/security/advisories/new)               |

</div>

---

<br/>
<div align="center">

## 🛠️ پشته فناوری

</div>

<table>
  <tr><th align="left">لایه</th><th align="left">فناوری</th></tr>
  <tr><td nowrap><b>محیط اجرا</b></td><td>Node.js 22.x / 24.x LTS — <code>&gt;=22.22.2 &lt;23 || &gt;=24.0.0 &lt;27</code></td></tr>
  <tr><td nowrap><b>زبان</b></td><td>TypeScript 6.0 — <b>۱۰۰٪ تایپاسکریپت</b> در سراسر <code>src/</code> و <code>open-sse/</code> (صفر <code>any</code> در هسته از نسخه ۲.۰)</td></tr>
  <tr><td nowrap><b>فریمورک</b></td><td>Next.js 16 + React 19 + Tailwind CSS 4</td></tr>
  <tr><td nowrap><b>پایگاه داده</b></td><td>better-sqlite3 (SQLite, WAL journaling) + LowDB (JSON legacy) — ۱۲۲ ماژول دامنه، ۲۱۰ مهاجرت</td></tr>
  <tr><td nowrap><b>حافظه</b></td><td>SQLite FTS5 تماممتن + جاسازیهای برداری کوانتیزه شده int8، واپاشی تایپشده</td></tr>
  <tr><td nowrap><b>شماتیکها</b></td><td>Zod 4 — اعتبارسنجی ورودی/خروجی ابزار MCP + قراردادهای API</td></tr>
  <tr><td nowrap><b>پروتکلها</b></td><td>MCP (stdio / HTTP / SSE) + A2A v0.3 (JSON-RPC 2.0 + SSE)</td></tr>
  <tr><td nowrap><b>جریانسازی</b></td><td>رویدادهای ارسالشده توسط سرور (SSE) + پل WebSocket (`/v1/ws`)</td></tr>
  <tr><td nowrap><b>فشردهسازی</b></td><td>پایپلاین ۱۲ موتوره — RTK, Caveman, LLMLingua-2 (MobileBERT ONNX), GCF, OmniGlyph</td></tr>
  <tr><td nowrap><b>احراز هویت و امنیت</b></td><td>OAuth 2.0 (PKCE) + JWT + کلیدهای API + احراز هویت محدود MCP · AES-256-GCM در حالت استراحت · DOMPurify</td></tr>
  <tr><td nowrap><b>پنهانکاری</b></td><td>wreq-js — جعل اثر انگشت TLS JA3 / JA4، پروکسی ۳ سطحی</td></tr>
  <tr><td nowrap><b>تابآوری</b></td><td>مدارشکن، بازگشت نمایی، ضد ازدحام، خودترمیمی خودکار ترکیبی</td></tr>
  <tr><td nowrap><b>ثبت وقایع</b></td><td>pino — لاگهای JSON ساختاریافته با زمینه درخواست</td></tr>
  <tr><td nowrap><b>آزمایش</b></td><td>Node.js test runner + Vitest — <b>بیش از ۳۹,۰۰۰ اعلان تست استاتیک</b> در بیش از ۵,۱۰۰ فایل تست ردیابی شده (واحد، یکپارچهسازی، E2E، امنیت، اکوسیستم)</td></tr>
  <tr><td nowrap><b>پلتفرمها</b></td><td>دسکتاپ (Electron) · اندروید (Termux) · PWA (هر مرورگری)</td></tr>
  <tr><td nowrap><b>CI/CD</b></td><td>GitHub Actions — انتشار خودکار npm + GHCR در زمان انتشار</td></tr>
  <tr><td nowrap><b>پیوندها</b></td><td><a href="https://github.com/Ferhat-Yasinoglu/pusula">GitHub</a> · <a href="https://www.npmjs.com/package/pusula">npm</a> · <a href="https://github.com/Ferhat-Yasinoglu/pusula/pkgs/container/pusula">GHCR</a></td></tr>
</table>

<div align="center">

<br/>

## 📖 مستندات

</div>

### 📘 شروع به کار

<table>
  <tr><th align="left">سند</th><th align="left">توضیحات</th></tr>
  <tr><td nowrap><b><a href="docs/guides/USER_GUIDE.md">راهنمای کاربر</a></b></td><td>ارائهدهندگان، ترکیبها، یکپارچهسازی CLI و استقرار</td></tr>
  <tr><td nowrap><b><a href="docs/guides/SETUP_GUIDE.md">راهنمای راهاندازی</a></b></td><td>روشهای کامل نصب، پیکربندی ابزارهای CLI، راهاندازی پروتکل و تنظیم مهلت زمانی</td></tr>
  <tr><td nowrap><b><a href="docs/reference/CLI-TOOLS.md">راهنمای ابزارهای CLI</a></b></td><td>راهاندازی اختصاصی هر ابزار برای Claude Code، Codex، Cursor، Cline، OpenClaw، Kilo و Copilot</td></tr>
  <tr><td nowrap><b><a href="docs/guides/REMOTE-MODE.md">حالت راهدور</a></b></td><td>کنترل یک Pusula راهدور (VPS) از CLI لپتاپ خود از طریق توکنهای دسترسی محدودشده</td></tr>
  <tr><td nowrap><b><a href="docs/guides/CLAUDE-CODE-CONFIGURATION.md">پیکربندی Claude Code</a></b></td><td>اتصال Claude Code به Pusula (محلی/راهدور) با <code>launch</code> و پروفایلهای اختصاصی هر مدل</td></tr>
  <tr><td nowrap><b><a href="README.md#-quick-start">شروع سریع</a></b></td><td>نصب ۳ مرحلهای ← اتصال ← پیکربندی</td></tr>
</table>

### 🔧 عملیات و استقرار

<table>
  <tr><th align="left">سند</th><th align="left">توضیحات</th></tr>
  <tr><td nowrap><b><a href="docs/guides/DOCKER_GUIDE.md">راهنمای Docker</a></b></td><td>اجرای Docker، پروفایلهای Compose، HTTPS با Caddy، تونلها و برچسبهای ایمیج</td></tr>
  <tr><td nowrap><b><a href="../../../contrib/podman/README.md">راهنمای Podman</a></b></td><td>یکپارچهسازی Quadlet با systemd، podman-compose و SELinux</td></tr>
  <tr><td nowrap><b><a href="docs/ops/VM_DEPLOYMENT_GUIDE.md">استقرار روی VM</a></b></td><td>راهنمای کامل: راهاندازی VM + nginx + Cloudflare</td></tr>
  <tr><td nowrap><b><a href="docs/ops/FLY_IO_DEPLOYMENT_GUIDE.md">استقرار روی Fly.io</a></b></td><td>استقرار روی Fly.io با فضای ذخیرهسازی پایدار</td></tr>
  <tr><td nowrap><b><a href="docs/guides/TERMUX_GUIDE.md">راهنمای Termux</a></b></td><td>اجرای Pusula روی Android از طریق Termux</td></tr>
  <tr><td nowrap><b><a href="docs/guides/PWA_GUIDE.md">راهنمای PWA</a></b></td><td>نصب برنامه وب پیشرونده، ذخیرهسازی موقت و معماری</td></tr>
  <tr><td nowrap><b><a href="docs/guides/UNINSTALL.md">راهنمای حذف نصب</a></b></td><td>حذف کامل برای همه روشهای نصب</td></tr>
  <tr><td nowrap><b><a href="docs/reference/ENVIRONMENT.md">پیکربندی محیط</a></b></td><td>متغیرها و مراجع کامل <code>.env</code></td></tr>
</table>

### 🧠 قابلیتها و معماری

<table>
  <tr><th align="left">سند</th><th align="left">توضیحات</th></tr>
  <tr><td nowrap><b><a href="docs/architecture/ARCHITECTURE.md">معماری</a></b></td><td>معماری سیستم، جریان داده و سازوکارهای داخلی</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_GUIDE.md">راهنمای فشردهسازی</a></b></td><td>خط لوله ۷ گزینهای: خاموش / سبک / استاندارد / تهاجمی / فوقفشرده / RTK / پشتهای</td></tr>
  <tr><td nowrap><b><a href="docs/compression/RTK_COMPRESSION.md">فشردهسازی RTK</a></b></td><td>فشردهسازی خروجی فرمان، فیلترها، اعتماد، تأیید و بازیابی خروجی خام</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_ENGINES.md">موتورهای فشردهسازی</a></b></td><td>Caveman، RTK، خطوط لوله پشتهای و رابطهای داشبورد/API/MCP</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_RULES_FORMAT.md">قالب قوانین فشردهسازی</a></b></td><td>طرحوارههای بسته قوانین JSON برای فیلترهای Caveman و RTK</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_LANGUAGE_PACKS.md">بستههای زبانی فشردهسازی</a></b></td><td>تشخیص زبان و تألیف بسته قوانین Caveman</td></tr>
  <tr><td nowrap><b><a href="docs/architecture/RESILIENCE_GUIDE.md">راهنمای تابآوری</a></b></td><td>مدارشکنها، دورههای انتظار، صف، جلوگیری از ازدحام ناگهانی و جعل TLS</td></tr>
  <tr><td nowrap><b><a href="docs/routing/AUTO-COMBO.md">موتور ترکیب خودکار</a></b></td><td>امتیازدهی ۱۶ عاملی، بستههای حالت و خودترمیمی</td></tr>
  <tr><td nowrap><b><a href="docs/ops/PROXY_GUIDE.md">راهنمای پروکسی</a></b></td><td>سیستم پروکسی ۳ سطحی، بازارچه 1proxy و عملیات CRUD رجیستری</td></tr>
  <tr><td nowrap><b><a href="docs/reference/FREE_TIERS.md">سطوح رایگان</a></b></td><td>فهرست تجمیعشده: ۳۵ مخزن دورهای مستندشده / ۴۸۹ ورودی سطح رایگان فهرستشده</td></tr>
  <tr><td nowrap><b><a href="docs/guides/FEATURES.md">گالری قابلیتها</a></b></td><td>تور بصری داشبورد همراه با تصاویر صفحه</td></tr>
  <tr><td nowrap><b><a href="docs/architecture/CODEBASE_DOCUMENTATION.md">مستندات کدبیس</a></b></td><td>مرور گامبهگام کدبیس، مناسب برای مبتدیان</td></tr>
</table>

### 🤖 پروتکلها و APIها

<table>
  <tr><th align="left">سند</th><th align="left">توضیحات</th></tr>
  <tr><td nowrap><b><a href="docs/reference/API_REFERENCE.md">مرجع API</a></b></td><td>همه نقاط پایانی همراه با مثال</td></tr>
  <tr><td nowrap><b><a href="../../openapi.yaml">مشخصات OpenAPI</a></b></td><td>مشخصات OpenAPI 3.0</td></tr>
  <tr><td nowrap><b><a href="../../../open-sse/mcp-server/README.md">سرور MCP</a></b></td><td>۱۱۰ ابزار MCP، پیکربندیهای IDE و کلاینتهای Python/TS/Go</td></tr>
  <tr><td nowrap><b><a href="docs/frameworks/MCP-SERVER.md">راهنمای سرور MCP</a></b></td><td>نصب MCP، روشهای انتقال و مرجع ابزارها</td></tr>
  <tr><td nowrap><b><a href="../../../src/lib/a2a/README.md">سرور A2A</a></b></td><td>پروتکل JSON-RPC 2.0، مهارتها، استریم و مدیریت وظایف</td></tr>
  <tr><td nowrap><b><a href="docs/frameworks/A2A-SERVER.md">راهنمای سرور A2A</a></b></td><td>کارت عامل A2A، وظایف، مهارتها و استریم</td></tr>
</table>

### 📋 پروژه و کیفیت

<table>
  <tr><th align="left">سند</th><th align="left">توضیحات</th></tr>
  <tr><td nowrap><b><a href="CONTRIBUTING.md">مشارکت</a></b></td><td>راهاندازی محیط توسعه و دستورالعملها</td></tr>
  <tr><td nowrap><b><a href="docs/ops/BRANCHING_MODEL.md">مدل شاخهبندی و انتشار</a></b></td><td>مقصد PRها (<code>release/*</code>) و معنای <code>main</code> و برچسبها</td></tr>
  <tr><td nowrap><b><a href="CHANGELOG.md">گزارش تغییرات</a></b></td><td>تاریخچه کامل انتشار بهتفکیک نسخه</td></tr>
  <tr><td nowrap><b><a href="SECURITY.md">سیاست امنیتی</a></b></td><td>گزارش آسیبپذیریها و شیوههای امنیتی</td></tr>
  <tr><td nowrap><b><a href="docs/guides/I18N.md">راهنمای i18n</a></b></td><td>پشتیبانی از 42 زبان، گردشکار ترجمه و RTL</td></tr>
  <tr><td nowrap><b><a href="docs/ops/RELEASE_CHECKLIST.md">چکلیست انتشار</a></b></td><td>مراحل اعتبارسنجی پیش از انتشار</td></tr>
  <tr><td nowrap><b><a href="docs/ops/COVERAGE_PLAN.md">برنامه پوشش</a></b></td><td>راهبرد پوشش آزمون برای بیش از 39,000 اعلان آزمون ایستا در بیش از 5,100 فایل آزمون رهگیریشده</td></tr>
</table>

<br/>

<div align="center">

## 👥 مشارکت

</div>

### نحوه مشارکت

1. مخزن را fork کنید
2. از نوک **فعال** شاخه `release/vX.Y.Z` منشعب شوید (نه از `main`) — به [مدل شاخهبندی و انتشار](docs/ops/BRANCHING_MODEL.md) مراجعه کنید
3. شاخه قابلیت خود را ایجاد کنید (`git checkout -b feat/amazing-feature`)
4. تغییرات خود را commit کنید (`git commit -m 'feat: add amazing feature'`)
5. تغییرات را به شاخه push کنید (`git push origin feat/amazing-feature`)
6. یک Pull Request با **base = همان شاخه `release/vX.Y.Z`** باز کنید

برای دستورالعملهای دقیق، به [CONTRIBUTING.md](CONTRIBUTING.md) مراجعه کنید.

### انتشار نسخهای جدید

```bash
# ایجاد یک انتشار — npm publish بهصورت خودکار انجام میشود
VERSION=x.y.z
gh release create "v${VERSION}" --title "v${VERSION}" --generate-notes
```

<br/>

<div align="center">

## 🙏 قدردانی

</div>

Pusula بر شانههای غولها ایستاده است. این پروژه بهعنوان فورکی از **[9router](https://github.com/decolua/9router)** و یک پورت TypeScript از پروژهٔ Go به نام **[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)** آغاز شد — و از آنجا به بعد، هر زیرسامانهٔ زیر از پروژهای متنباز الهام گرفته است که پیشتر این مسیر را پیموده بود. هر یک از آنها بخش مشخصی از Pusula را شکل دادهاند. این پیام سپاس ما به همهٔ آنهاست. 🙏

> ⭐ تعداد ستارهها در ۲۴ اوت ۲۰۲۶ از طریق REST API گیتهاب تأیید شده است — شما هم به این پروژهها ستاره بدهید. این تعداد، تصویری دقیق مربوط به همان تاریخ است و طبیعتاً تغییر خواهد کرد.

### 🧬 تبار و درگاه

<table>
  <tr><th align="left">پروژه</th><th align="center">⭐</th><th align="left">نحوه الهامبخشی آن برای Pusula</th></tr>
  <tr><td nowrap><b><a href="https://github.com/decolua/9router">9router</a></b></td><td align="center">26,161</td><td>پروژه اصلی که این فورک بر پایه آن ساخته شده است — و در اینجا با APIهای چندوجهی و بازنویسی کامل با TypeScript گسترش یافته است.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/router-for-me/CLIProxyAPI">CLIProxyAPI</a></b></td><td align="center">48,497</td><td>پیادهسازی Go که الهامبخش این پورت JavaScript / TypeScript بوده است.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/BerriAI/litellm">LiteLLM</a></b></td><td align="center">57,100</td><td>درگاه هوش مصنوعیای که مجموعهداده عمومی قیمتگذاری آن همگامسازی ردیابی هزینه ما را تغذیه میکند و مدل نرمالسازی ارائهدهندگان آن، مسیریابی ما را شکل داده است.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/miuuyy/codex-chatgpt-web">codex-chatgpt-web</a></b></td><td align="center">1,410</td><td>منبع MIT که در پل داخلی ChatGPT Web → Codex Responses اقتباس شده و شامل آداپتورهای نشست مرورگر، قاببندی پاسخ، میزان استفاده و جستوجوی وب است.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/Alishahryar1/free-claude-code">free-claude-code</a></b></td><td align="center">48,112</td><td>الگوهایی که به بازیابی جریان، نامهای مستعار بدون تفکر، جستوجوی وب جایگزین، محدودیتهای پنجره لغزان، حذف اطلاعات حساس از گزارشها و جریانهای راهاندازی مقاوم منتقل شدهاند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/standardagents/composer-api">composer-api</a></b></td><td align="center">322</td><td>الگوهای انتخاب ابزار، محدودیت خروجی و ثبت ابزار در Cursor Composer که با اجراکننده بومی Cursor سازگار شدهاند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ndycode/codex-multi-auth">codex-multi-auth</a></b></td><td align="center">457</td><td>الگوهای ورود تازه و چرخش توکن نوسازی که به احراز هویت مجدد Codex OAuth منتقل شدهاند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ex-machina-co/opencode-anthropic-auth">opencode-anthropic-auth</a></b></td><td align="center">510</td><td>پیشفرضهای تبدیل سازگار با Claude Code و رفتار سرآیند صورتحساب که در پل پیکربندیمحور Pusula تعمیم یافتهاند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/520mmxx/grok2api-merged">grok2api-merged</a></b></td><td align="center">2</td><td>نگاشتهای مدل Grok، مولد Statsig با TypeError جعلی، پیشفرضهای درخواست و دستگاه، و پردازشگر پاسخ NDJSON آن بهطور اساسی در اجراکننده Grok Web متعلق به Pusula اقتباس شدهاند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/TQZHR/grok2api">TQZHR/grok2api</a></b></td><td align="center">705</td><td>منبع اصلی کد انتقالی در پسِ grok2api-merged؛ پیادهسازیهای مدل، سرآیند، بار داده، Statsig و پردازشگر آن در تبار Grok Web حفظ شدهاند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/chenyme/grok2api">chenyme/grok2api</a></b></td><td align="center">7,520</td><td>منبع MIT زیربنایی برای پیشفرضهای بار داده و دستگاه Grok، مولد Statsig و پردازشگر <code>result.response</code> که از طریق TQZHR و grok2api-merged منتقل شده است.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/miuzhaii/grok2api-pro">grok2api-pro</a></b></td><td align="center">27</td><td>یک منبع انتقالی که grok2api-merged برای لایه مخزن پراکسی خود به آن اعتبار داده است؛ Pusula این اعلام تبار را حفظ میکند، اما ادعای انتقال مخزن پراکسی به اجراکننده محدود Grok Web خود را ندارد.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/CNFlyCat/GrokProxy">GrokProxy</a></b></td><td align="center">50</td><td>پراکسی Grok با احراز هویت مبتنی بر کوکی و الگوی جریانسازی <code>result.response.token</code> آن، الهامبخش انتقال Grok Web در Pusula بودهاند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lianying1716/GrokBridge">GrokBridge</a></b></td><td align="center">5</td><td>پیادهسازی اولیه Grok Web از طراحی بالادستی HTTP/مرورگر آن بهره گرفته است؛ مسیر مستقیم HTTP آن از GrokProxy مشتق شده، بنابراین ادعایی درباره انتقال مستقل کد مطرح نمیشود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/imjustprism/grok-web-api">grok-web-api</a></b></td><td align="center">14</td><td>طرحوارههای Rust مربوط به <code>ChatOptions</code> و پوش پاسخ آن، الهامبخش انواع درخواست و پاسخ جریانی Grok در TypeScript متعلق به Pusula بودهاند.</td></tr>
</table>

### 🗜️ فشردهسازی زمینه و توکن — موتورها

<table>
  <tr><th align="left">پروژه</th><th align="center">⭐</th><th align="left">چگونه الهامبخش Pusula شد</th></tr>
  <tr><td nowrap><b><a href="https://github.com/JuliusBrussee/caveman">Caveman</a></b></td><td align="center">100,538</td><td>پروژهٔ وایرال «چرا وقتی چند توکن کار راه میاندازد، از توکنهای زیاد استفاده کنیم» — فلسفهٔ گفتار غارنشینی آن، زیربنای حالت فشردهسازی استاندارد ما و بیش از ۳۰ قاعدهٔ حذف کلمات زائد/تلخیص است.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/rtk-ai/rtk">RTK – Rust Token Killer</a></b></td><td align="center">77,185</td><td>فشردهسازی پربازده خروجی فرمانها — الهامبخش موتور RTK، زبان اختصاصی فیلتر JSON، بازیابی خروجی خام و خط لولهٔ پشتهای RTK → Caveman ما بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/headroomlabs-ai/headroom">headroom</a></b></td><td align="center">67,310</td><td>فشردهسازی برگشتپذیر زمینه (SmartCrusher) — الهامبخش موتور <code>headroom</code> و الگوی نشانگر بازیابی <code>ccr</code> ما بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/microsoft/LLMLingua">LLMLingua</a></b></td><td align="center">6,598</td><td>پژوهش فشردهسازی پرامپت (LLMLingua / LLMLingua-2) — الهامبخش موتور ناهمگام، ایمن برای کد و دارای رفتار باز در هنگام خرابیِ <code>llmlingua</code> ما بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/atjsh/llmlingua-2-js">llmlingua-2-js</a></b></td><td align="center">31</td><td>نسخهٔ منتقلشده به JS/ONNX ‏(MobileBERT / XLM-RoBERTa) که بهعنوان بکاند رشتهٔ کارگر برای موتور LLMLingua ما استفاده میشود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/leninejunior/troglodita">Troglodita</a></b></td><td align="center">40</td><td>فشردهسازی توکن برای PT-BR — توانبخش بستهٔ زبان pt-BR ما: کاهش حشو و حذف کلمات زائد، تنظیمشده برای دستور زبان پرتغالی برزیلی.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/DietrichGebert/ponytail">ponytail</a></b></td><td align="center">108,957</td><td>مهارت وایرال کدنویسی YAGNI به سبک «توسعهدهندهٔ ارشد تنبل» — الهامبخش سبک خروجی <b>less-code</b> ما بود: هدایت بهسمت کوچکترین تغییرِ کارآمد که حجم کد _تولیدشده_ را کاهش میدهد (همتای محور خروجیِ نثر موجز Caveman).</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ayghri/i-have-adhd">i-have-adhd</a></b></td><td align="center">23,526</td><td>سبک پاسخگویی عملمحور و سازگار با ADHD آن، برای سبک خروجی موجز Pusula در پنج زبان اقتباس شد.</td></tr>
</table>

### 🧩 قالبهای فشرده، پژوهش توکن و ابزارهای آگاه از کد

<table>
  <tr><th align="left">پروژه</th><th align="center">⭐</th><th align="left">چگونه الهامبخش Pusula شد</th></tr>
  <tr><td nowrap><b><a href="https://github.com/toon-format/toon">TOON</a></b></td><td align="center">25,233</td><td>نشانهگذاری شیء توکنمحور — مدل ستونیِ «سرآیند بهعلاوهٔ ردیفها»ی آن، مرحلهٔ فشردهسازی جدولی ما را شکل داد.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/blackwell-systems/gcf">GCF – Graph Compact Format</a></b></td><td align="center">41</td><td>قالب فشردهٔ گراف و طراحی پروفایل عمومی آن، مبنای فشردهسازی جدولی Pusula و قالب کُدک Headroom قرار گرفت.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/blackwell-systems/gcf-typescript">gcf-typescript</a></b></td><td align="center">4</td><td>پیادهسازی MIT برای TypeScript که مستقیماً درون پروژه گنجانده و بهعنوان کُدک پروفایل عمومی Headroom گسترش داده شد.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ooples/token-optimizer-mcp">token-optimizer-mcp</a></b></td><td align="center">494</td><td>کش Brotli/SQLite بهعلاوهٔ تفاضل زمینه در هر نشست — الهامبخش موتور <code>session-dedup</code> ما بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/Mibayy/token-savior">token-savior</a></b></td><td align="center">1,122</td><td>فشردهسازی خروجی Bash بهعلاوهٔ پروفایلهای MCP — الهامبخش رویکرد انصراف سنجیده از فشردهسازی و کاهش مانیفست ابزار MCP ما بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ppgranger/token-saver">token-saver</a></b></td><td align="center">138</td><td>فشردهسازی خروجیِ آگاه از محتوا و ویژهٔ هر نوع فایل، همراه با انصراف آگاه از خرابی — مسیریابی بر اساس نوع و صرفنظر کردن در صورت سود حداقلی را در طراحی ما تأیید کرد.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/alexgreensh/token-optimizer">token-optimizer</a></b></td><td align="center">1,951</td><td>«توکنهای نامرئی را پیدا کنید» — الگوی برونسپاری بههمراه دستگیرهٔ قابلبازیابی آن، بر رویکرد ما به برونسپاری CCR تأثیر گذاشت.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/Shweta-Mishra-ai/tokenmizer">TokenMizer</a></b></td><td align="center">28</td><td>طرح اولیهٔ گراف نشست بهعلاوهٔ حذف خطوط تکراری میان نوبتها که مبنای طراحی session-dedup ما قرار گرفت.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/jessefreitas/OmniCompress">OmniCompress</a></b></td><td align="center">3</td><td>JSON ستونی در Rust بهعلاوهٔ بازیابی مبتنی بر آدرسدهی محتوا و حذف موارد تکراری میان پیامها — طراحی موتورهای <code>headroom</code>/<code>ccr</code>/<code>session-dedup</code> ما و اصل تغییرناپذیرِ سازگاری با کش، یعنی «شکل فشرده مستقل از موقعیت است»، را تأیید کرد.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/atlassian-labs/mcp-compressor">mcp-compressor</a></b></td><td align="center">113</td><td>فشردهسازی طرحواره/توضیحات ابزار MCP — مبنای کاهش تعداد مانیفست ابزار MCP ما قرار گرفت.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/pdavis68/RepoMapper">RepoMapper</a></b></td><td align="center">197</td><td>رتبهبندی نقشهٔ مخزن به سبک Aider — مبنای بررسیهای ما دربارهٔ نقشهٔ مخزن / رتبهبندی بازیابی قرار گرفت.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/mrsimpson/quiet-shell-mcp">quiet-shell-mcp</a></b></td><td align="center">4</td><td>کاهش اعلانی خروجی پوسته بر بستر MCP — فشردهسازی اعلانی خروجی bash ما را تأیید کرد.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/dsherret/ts-morph">ts-morph</a></b></td><td align="center">6,162</td><td>مجموعهابزار API کامپایلر TypeScript — الهامبخش حذف دیدگاهها بر پایهٔ تجزیهگر ما بود که لیترالهای رشته، قالب و عبارت منظم را حفظ میکند.</td></tr>
</table>

### 🧠 حافظه و RAG

<table>
  <tr><th align="left">پروژه</th><th align="center">⭐</th><th align="left">نحوه الهامبخشی آن برای Pusula</th></tr>
  <tr><td nowrap><b><a href="https://github.com/mem0ai/mem0">Mem0</a></b></td><td align="center">63,902</td><td>لایه حافظه عمومی — مدل پروکسی آن بهعنوان مرز نوشتن/خواندن، معماری حافظه ما را شکل داد.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/letta-ai/letta">Letta (MemGPT)</a></b></td><td align="center">24,382</td><td>عاملهای دارای حالت با حافظه لایهبندیشده — الهامبخش مدل لایهبندیشده «کنترل و بازیابی زمینه» (CCR) ما بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/onestardao/WFGY">WFGY</a></b></td><td align="center">1,781</td><td>طبقهبندی ProblemMap شامل 16 حالت شکست تکرارشونده RAG/LLM — واژگان مشترک مورد استفاده در راهنمای عیبیابی ما.</td></tr>
</table>

### 🛰️ بازرسی ترافیک، MITM و پروکسی شفاف

<table>
  <tr><th align="left">پروژه</th><th align="center">⭐</th><th align="left">نحوه الهامبخشی آن برای Pusula</th></tr>
  <tr><td nowrap><b><a href="https://github.com/chouzz/llm-interceptor">llm-interceptor</a></b></td><td align="center">66</td><td>رهگیری/تحلیل MITM ترافیک میان دستیار کدنویسی ↔ LLM، الزامات اولیه «بازرس ترافیک» را شکل داد. چهار ماژولی که پیشتر از آن اقتباس شده بودند — ادغام SSE، عادیسازی مکالمه، پوشاندن اطلاعات محرمانه و پاکسازی هدرها — با پیادهسازیهای مستقل کلینروم مبتنی بر استانداردهای عمومی پروتکل جایگزین شدهاند. دو سطح عبور مستقیم میزبان (<code>passthrough.ts</code> و <code>_internal/bypass.cjs</code>) همچنان پیادهسازیهای داخلی Pusula هستند که بهطور مستقل طبقهبندی شدهاند؛ این دو در چارچوب آن جایگزینی بازنویسی نشدند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/InterceptSuite/ProxyBridge">ProxyBridge</a></b></td><td align="center">5,995</td><td>مسیریابی شفاف پروکسی بهازای هر فرایند — الهامبخش جمعآوری ایمن MITM هنگام خرابی، مهلتهای بیکاری سوکت، انتساب فرایند از طریق <code>/proc</code> و ضبط TPROXY در سامانه ما بود.</td></tr>
</table>

### 📚 دادههای مدل، مشاهدهپذیری و رابط کاربری

<table>
  <tr><th align="left">پروژه</th><th align="center">⭐</th><th align="left">نحوه الهامبخشی آن برای Pusula</th></tr>
  <tr><td nowrap><b><a href="https://github.com/anomalyco/models.dev">models.dev</a></b></td><td align="center">6,555</td><td>پایگاهداده باز مشخصات، قیمتگذاری و قابلیتهای مدلهای هوش مصنوعی — که بهصورت بومی با کاتالوگ مدلهای ما همگامسازی میشود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/xyflow/xyflow">React Flow / xyflow</a></b></td><td align="center">38,108</td><td>کتابخانه گراف مبتنی بر گره که «استودیوی فشردهسازی» و «استودیوی ترکیب/مسیریابی» بلادرنگ ما را پشتیبانی میکند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/langchain-ai/langgraph">LangGraph</a></b></td><td align="center">40,314</td><td>بصریسازی زنده گراف گردشکار در LangGraph Studio الهامبخش نمای آبشاری بلادرنگ استودیوهای ما بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/langfuse/langfuse">Langfuse</a></b></td><td align="center">33,592</td><td>مدل مشاهدهپذیری ردیابی ← گستره ← تولید آن، نمای آبشاری «استودیوی فشردهسازی» ما را شکل داد.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/kiali/kiali">Kiali</a></b></td><td align="center">3,631</td><td>مشاهدهپذیری مش سرویس Istio — الهامبخش نشانهای قطعکننده مدار و جلوههای بصری یالهای خطا در «استودیوی مسیریابی/ترکیب» ما بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lobehub/lobe-icons">lobe-icons</a></b></td><td align="center">2,428</td><td>نشانوارههای برندهای AI/LLM که آیکونهای ارائهدهندگان را در سراسر داشبورد ما نمایش میدهند.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lipis/flag-icons">flag-icons</a></b></td><td align="center">12,354</td><td>پرچمهای SVG با مجوز MIT را که در انتخابگر زبان README استفاده میشوند، فراهم میکند.</td></tr>
</table>

### 🛡️ امنیت

<table>
  <tr><th align="left">پروژه</th><th align="center">⭐</th><th align="left">نحوه الهامبخشی آن برای Pusula</th></tr>
  <tr><td nowrap><b><a href="https://github.com/tldrsec/awesome-secure-defaults">awesome-secure-defaults</a></b></td><td align="center">721</td><td>فهرستی گزینششده از کتابخانههایی با تنظیمات پیشفرض امن که راهنمای انتخابهای امنیتی ما است (Helmet.js، DOMPurify، ssrf-req-filter، safe-regex، Google Tink).</td></tr>
</table>

### 🧭 ابزارهای مکمل

<table>
  <tr><th align="left">پروژه</th><th align="center">⭐</th><th align="left">نحوه الهامبخشی آن برای Pusula</th></tr>
  <tr><td nowrap><b><a href="https://github.com/BlockRunAI/ClawRouter">ClawRouter</a></b></td><td align="center">6,564</td><td>الهامبخش حذف درخواستهای تکراری، مسیر جایگزین اضطراری بدون هزینه، راهبردهای قابلاتصال Auto-Combo و طبقهبندی چندزبانه مقصود بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lbjlaq/Antigravity-Manager">Antigravity-Manager</a></b></td><td align="center">30,652</td><td>بازنگاشت مدل با آگاهی از حساب، اعتبارسنجی مسیر فایل اجرایی و رفتار برچسب طرح آن، زماناجرای Antigravity در Pusula را شکل داد.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/jlcodes99/vscode-antigravity-cockpit">vscode-antigravity-cockpit</a></b></td><td align="center">4,817</td><td>قالب فشرده شمارش معکوس بازنشانی سهمیه آن، الهامبخش نمایش متناظر محدودیت ارائهدهنده در Pusula بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/iOfficeAI/AionUi">AionUi</a></b></td><td align="center">32,230</td><td>یکپارچهسازیهای ACP آن الهامبخش تشخیص خودکار عاملهای CLI نصبشده در Pusula بود.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/steipete/CodexBar">CodexBar</a></b></td><td align="center">20,507</td><td>سطح سهمیه Grok Build را شناسایی کرد؛ سپس Pusula قالب زنده داده روی سیم را بهطور مستقل راستیآزمایی و اصلاح کرد.</td></tr>
</table>

## 📄 مجوز

مجوز MIT - برای جزئیات به [LICENSE](../../../LICENSE) مراجعه کنید.

---

<div align="center">

**[⬆ بازگشت به بالا](#-pusula)** · ساختهشده با ❤️ برای جامعه متنباز هوش مصنوعی.

<sub>Pusula v3.8.51 · Node ≥22.22.2 · مجوز MIT · <a href="https://github.com/Ferhat-Yasinoglu/pusula">github.com/Ferhat-Yasinoglu/pusula</a></sub>

</div>
<!-- GitHub Discussions برای پرسش و پاسخ جامعه فعال شده است -->
