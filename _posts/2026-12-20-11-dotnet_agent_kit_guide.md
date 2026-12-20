---
title: dotnet-agent-kit برای نوشتن کد .NET در سطح ارشد با Claude Code
description: نصب و استفاده از dotnet-agent-kit نسخه‌ی 0.15.0 شامل 37 skill، 3 agent، 8 rule، hookهای محافظ و سرور MCP Roslyn با 24 ابزار فقط‌خواندنی
slug: dotnet_agent_kit_guide
categories: [Claude Code, .NET]
tags: [Claude Code, .NET, AI, dotnet-agent-kit, MCP, Roslyn]
---

**dotnet-agent-kit یک plugin رایگان Claude Code با لایسنس MIT است که کمک می‌کند Claude کد .NET 10 را همان‌طور که تیم شما می‌نویسد تولید کند.** نسخه‌ی 0.15.0 شامل 37 skill (۲۶ skill دانشی و ۱۱ slash command)، ۳ agent، ۸ rule، مجموعه‌ای از hookهای محافظ، ۷ قالب `CLAUDE.md` و یک سرور MCP Roslyn با ۲۴ ابزار فقط‌خواندنی است. نصبش با دو دستور داخل Claude Code انجام می‌شود و ابزار جداگانه‌ای برای نصب ندارد. در این راهنما نشان می‌دهم روزمره چطور از آن استفاده می‌کنم.

این کیت قبلاً `dotnet-claude-kit` نام داشت. در نوامبر ۲۰۲۶ به dotnet-agent-kit تغییر نام دادم و مخزن حالا پیکربندی Cursor، Codex CLI، OpenCode و Kimi Code را هم دارد. اگر با نام قبلی نصبش کرده‌اید، شناسه‌ی plugin عوض شده، پس باید یک بار دوباره نصبش کنید. مراحل دقیق را در بخش [ارتقا از dotnet-claude-kit](#ارتقا-از-dotnet-claude-kit) پایین‌تر آورده‌ام.

من این کیت را ساخته‌ام، پس این متن را به‌عنوان توری از زبان کسی بخوانید که همه‌ی تصمیم‌های طراحی‌اش را گرفته؛ از جمله تصمیم‌هایی که بعداً عوض کرده. مرور می‌کنم Claude Code از ابتدا چه چیزی را در .NET اشتباه می‌زند، کیت هر کدام را چطور حل می‌کند، اندازه‌گیری‌ها چه می‌گویند و کدام بخش‌ها را اول از همه بپذیرید.

همه‌چیز در GitHub در [codewithmukesh/dotnet-agent-kit](https://github.com/codewithmukesh/dotnet-agent-kit) است و صفحه‌ی منابع [.NET Agent Kit](/resources/dotnet-agent-kit/) هر انتشار را دنبال می‌کند. نسخه‌ی فعلی در زمان نوشتن این متن 0.15.0 است.

برویم سراغش.

## چرا Claude Code به‌طور پیش‌فرض کد .NET بد می‌نویسد؟

**Claude Code یک agent کدنویسی همه‌منظوره است، پس تا وقتی به آن نگویید، درباره‌ی معماری، قراردادها یا بودجه‌ی token شما نظر خاصی ندارد.** در پروژه‌های .NET این خودش را در چهار خرابی نشان می‌دهد که مدام تکرار می‌شوند.

**۱. الگوهای قدیمی از داده‌های آموزشی.** اگر از Claude خام برای یک سرویس سفارش بخواهید، معمولاً `DateTime.Now` می‌گیرید به‌جای `TimeProvider`، `new HttpClient()` به‌جای `IHttpClientFactory`، و یک اینترفیس repository دور EF Core بدون دلیل. هیچ‌کدام از اینها در review بلند داد نمی‌زند، اما همه‌شان کدی است که آخرش باید دستی اصلاحشان کنید.

**۲. معماری شانسی.** وقتی به Claude می‌گویید «یک API جدید بساز»، خودش برایتان معماری انتخاب می‌کند، معمولاً یک چیدمان عمومی Clean Architecture، بدون اینکه درباره‌ی دامنه‌ی شما، تیم‌تان یا اینکه پروژه چقدر باید عمر کند بپرسد. نتیجه این است که یک ابزار داخلی CRUDمحور و یک سیستم پرداخت با قواعد کسب‌وکاری غنی، یک ساختار پوشه‌ی یکسان می‌گیرند.

**۳. خواندن گران‌فایل.** Claude راهش را در کدبیس با جستجو و خواندن فایل‌ها پیدا می‌کند. پاسخ به «این متد را چه کسی صدا می‌زند» یعنی grep روی نام و باز کردن کلی فایل، در حالی که کامپایلر همین حالا جواب دقیق را می‌داند. Claude فقط راهی ندارد که از کامپایلر بپرسد.

**۴. نبود دروازه‌ی کیفیت.** از ابتدا حلقه‌ی راستی‌آزمایی وجود ندارد. Claude کد را می‌نویسد، می‌گوید تمام شد و اولین بازخورد واقعی را از build server یا بازبین می‌گیرید.

هر کدام از اینها را می‌شود با prompt کافی در هر جلسه حل کرد. من از تایپ کردن دوباره‌ی همان اصلاحات خسته شدم، پس بسته‌بندی‌شان کردم در یک plugin.

## dotnet-agent-kit چیست؟

**dotnet-agent-kit قراردادهای .NET شما را به Claude Code می‌دهد، مجموعه‌ای از جریان‌های کاری برای حلقه‌های تکراری‌تان، و یک سرور Roslyn برای ناوبری ارزان و دقیق در کد.** دانش در skillهایی زندگی می‌کند که بر اساس نیاز بارگذاری می‌شوند و جریان‌های کاری، hookها و ابزارهای MCP تضمین می‌کنند این دانش واقعاً اعمال و بررسی شود.

نسخه‌ی 0.15.0 این‌ها را همراه دارد:

| بخش | چه چیزی | چه کاری می‌کند |
|------|-----------|--------------|
| skillهای دانشی | ۲۶ | الگوهای به‌روز را یاد می‌دهند: modular slices، minimal APIها، امنیت API، EF Core، تست، resilience، observability، Docker، Aspire و بیشتر |
| skillهای جریان کار | ۱۱ slash command | `/dotnet-init`، `/spec`، `/verify`، `/tdd`، `/scaffold`، `/code-review`، `/build-fix`، `/migrate`، `/de-sloppify`، `/wrap-up`، `/doctor` |
| Agentها | ۳ | `code-reviewer`، `build-error-resolver` و `refactor-cleaner` |
| سرور MCP Roslyn | ۲۴ ابزار فقط‌خواندنی | به Claude اجازه می‌دهد به‌جای خواندن فایل‌ها از کامپایلر بپرسد |
| Ruleها | ۸ | سبک کدنویسی، معماری، امنیت، تست، کارایی، مدیریت خطا، پکیج‌ها و جریان کار |
| Hookها | ۵ hook خودکار | context جلسه، Bash guard، فرمت یک بار در هر نوبت، restore بعد از تغییر `.csproj`، slop guard |
| قالب‌ها | ۷ فایل `CLAUDE.md` | Web API، modular monolith، Blazor، worker service، class library، CLI کنسول و desktop app |
| Starter | ۱ راه‌حل قابل‌اجرا | یک راه‌حل کامل modular-slices که با `dotnet new` نصب می‌کنید |

هر skill دانشی کد کاری، یک جفت الگوی BAD/GOOD و یک جدول تصمیم دارد و CI وقتی skill دانشی از ۴۰۰ خط یا skill جریان کار از ۲۰۰ خط بیشتر شود build را fail می‌کند. در 0.15.0 توضیحات skillها و agentها را هم ۳۹ درصد کوتاه کردم، چون این توضیحات هر جلسه بارگذاری می‌شوند و توضیح کوتاه‌تر یعنی token کمتر قبل از اینکه چیزی تایپ کنید.

شاید متوجه شده باشید نسخه‌های قبلی agentهای متخصص بیشتری داشتند. نسخه‌های قدیمی‌تر ده agent متخصص داشتند، اما دانششان از قبل در skillها بود، پس برگرداندمش به skillها. حالا agent فقط جایی وجود دارد که context جدا یا محدودیت ابزار ارزش هزینه‌ی اضافه را داشته باشد. مثلاً code reviewer اجازه‌ی نوشتن فایل ندارد و refactor cleaner در git worktree خودش اجرا می‌شود.

## وقتی یک مخزن .NET را باز می‌کنید چه می‌شود؟

وقتی plugin نصب شود، برای فعال بودنش لازم نیست چیزی اجرا کنید. یک hook از نوع SessionStart مخزن .NET را تشخیص می‌دهد (یک `.csproj`، `.fsproj`، `.sln` یا `.slnx` در سه سطح) و یک فهرست skill به‌علاوه‌ی خلاصه‌ای کوتاه از ۸ rule به جلسه اضافه می‌کند که حدود ۱.۵ هزار token است. بیرون از مخزن‌های .NET اصلاً چیزی اضافه نمی‌کند.

این hook را افزودم چون pluginها نمی‌توانند ruleهای همیشه‌فعال همراه بیاورند و بدون یک تلنگر، Claude به‌ندرت خودش skillها را بارگذاری می‌کند. در evalهای من، بدون hook جلسه یک skill کیت در حدود ۲ مورد از ۳۶ اجرا بارگذاری شد. با hook، skill منطبق در هر اجرا بارگذاری شد. اگر خواستید خاموشش کنید، `CWM_SESSION_CONTEXT=off` را تنظیم کنید. وقتی پروژه هنوز `CLAUDE.md` ندارد، hook پیشنهاد هم می‌دهد که یک بار `/dotnet-init` اجرا کنید.

بقیه‌ی hookها هم خودشان کار می‌کنند:

- **Bash guard** هر دستور shell را تجزیه می‌کند و دستورهای مخرب مثل force push، `git reset --hard`، `git clean -f` یا `rm -rf` بیرون از خروجی build را مسدود می‌کند. دستورهایی که کل ماشین را تحت تأثیر قرار می‌دهند هم مسدود می‌کند؛ مثل `pkill`، `dotnet build-server shutdown` یا حذف کش NuGet. دستوری که فقط نام یکی از اینها را دارد، مثل الگوی grep یا پیام commit، مجاز است.
- **Format** هر فایل `.cs` را که Claude ویرایش می‌کند در صف می‌گذارد و در پایان نوبت یک‌جا با `dotnet format` یا CSharpier (اگر مخزن شما استفاده می‌کند) فرمتشان می‌کند. فرمت کردن بعد از هر ویرایش تنها حدود ۴ ثانیه طول می‌کشید، پس یک نوبت با ۱۵ ویرایش حدود یک دقیقه منتظر می‌ماند؛ حالا فایل‌ها در پایان نوبت با یک فراخوانی به‌ازای هر پروژه فرمت می‌شوند.
- **Restore** بعد از تغییر `.csproj` دستور `dotnet restore` را اجرا می‌کند.
- **Slop guard** میان‌برهایی را که ویرایش اضافه می‌کند مسدود می‌کند: `#pragma warning disable` بدون دلیل، `[Fact(Skip...)]`، `Assert.True(true)`، بلوک‌های `catch` خالی و stubهای `NotImplementedException` در کد production. تخلف‌هایی که از قبل در فایل بودند هیچ‌وقت مسدود نمی‌شوند.

hook جلسه، hook فرمت و slop guard هر کدام متغیر محیطی برای خاموش شدن دارند و CI در هر push تست‌های رفتار hookها را اجرا می‌کند.

## نصب dotnet-agent-kit چطور است؟

به [Claude Code](https://code.claude.com) و .NET 10 SDK نیاز دارید. Docker اختیاری است و فقط برای تست‌های integration مبتنی بر Testcontainers لازمش دارید. داخل یک جلسه‌ی Claude Code، marketplace را اضافه کنید و plugin را نصب کنید:

```
/plugin marketplace add codewithmukesh/dotnet-agent-kit
/plugin install dotnet-agent-kit
```

همین کل نصب است. skillها، agentها، hookها و پیکربندی سرور MCP از طریق [سیستم plugin کلود کد](https://code.claude.com/docs/en/plugins) سراسری فعال می‌شوند. سرور MCP Roslyn از `.mcp.json` خود plugin با دستور `dotnet dnx CWM.RoslynNavigator@<version> --yes` اجرا می‌شود که پکیج پین‌شده را روی .NET 10 می‌گیرد و اجرا می‌کند، پس دیگر مرحله‌ی `dotnet tool install` در کار نیست. اگر ترجیح می‌دهید، نصب سراسری با `dotnet tool install -g CWM.RoslynNavigator` هنوز کار می‌کند، اما لازم نیست.

بعد از نصب توصیه می‌کنم یک بار `/doctor` اجرا کنید که خود کیت را بررسی می‌کند و یک جدول با راه‌حل چاپ می‌کند: .NET 10 SDK، `dotnet dnx`، bash برای hookها (Git for Windows روی ویندوز)، اینکه آیا navigator راه‌حل شما را بارگذاری کرده، `CLAUDE.md` و ruleهای شما و هر نصب باقی‌مانده با نام قبلی. فقط‌خواندنی است، پس هیچ‌وقت چیزی را تغییر نمی‌دهد.

دو مشکل نصبی که مردم گزارش می‌دهند اینهاست. روی macOS یا Linux، اگر سرور MCP با خطای "No .NET SDKs were found" شکست خورد، `DOTNET_ROOT` را روی ریشه‌ی نصب .NET تنظیم کنید، مثلاً `/usr/local/share/dotnet`. روی ویندوز، اگر اضافه کردن marketplace با خطای "Failed to finalize marketplace cache" (EPERM) شکست خورد، همه‌ی جلسه‌های Claude Code را ببندید، `%USERPROFILE%\.claude\plugins\marketplaces\*dotnet-agent-kit*` را حذف کنید، اگر پوشه‌ی `.claude` زیر OneDrive است همگام‌سازی OneDrive را موقتاً متوقف کنید و اضافه کردن marketplace را دوباره اجرا کنید. این یک مشکل نصب‌کننده‌ی خود Claude Code است و [مستندات مرجع](https://github.com/codewithmukesh/dotnet-agent-kit/blob/main/docs/reference.md#install-options) کیت به آن لینک می‌دهد.

## ارتقا از dotnet-claude-kit

با تغییر نام کیت، شناسه‌ی plugin هم عوض شد، پس نصبی که با نام قبلی انجام شده دیگر به‌روزرسانی نمی‌گیرد. فقط باید یک بار دوباره نصبش کنید:

```
/plugin uninstall dotnet-claude-kit@dotnet-claude-kit
/plugin marketplace remove dotnet-claude-kit
/plugin marketplace add codewithmukesh/dotnet-agent-kit
/plugin install dotnet-agent-kit@dotnet-agent-kit
```

skillها حالا با فضای نام `dotnet-agent-kit:` هستند، مثلاً `/dotnet-agent-kit:verify`. سرور MCP Roslyn هنوز `CWM.RoslynNavigator` نام دارد، پس آنجا چیزی عوض نمی‌شود. اگر مطمئن نیستید نصب قدیمی هنوز هست، `/doctor` را اجرا کنید که وقتی `dotnet-claude-kit` هنوز نصب است هشدار می‌دهد. نصب قدیمی دیگر به‌روز نمی‌شود و هر hook را دو بار اجرا می‌کند، پس ارزش دارد حذفش کنید.

## به‌روزرسانی dotnet-agent-kit چطور است؟

برای به‌روزرسانی، marketplace را تازه کنید تا جدیدترین انتشار را از GitHub بگیرد و بعد بارگذاری مجدد کنید:

```
/plugin marketplace update dotnet-agent-kit
/reload-plugins
```

`/reload-plugins` نسخه‌ی جدید را بدون راه‌اندازی مجدد Claude Code فعال می‌کند و ری‌استارت کامل هم کار می‌کند. اگر ترجیح می‌دهید این کار را دستی نکنید، `/plugin` را باز کنید، به تب **Marketplaces** بروید، dotnet-agent-kit را انتخاب کنید و **Enable auto-update** را روشن کنید. marketplaceهای شخص ثالث به‌طور پیش‌فرض auto-update خاموش دارند، پس این اختیاری است.

دیگر به مرحله‌ی جداگانه برای سرور MCP Roslyn نیاز ندارید. `.mcp.json` پلاگین navigator را به همان نسخه‌ی کیت پین می‌کند و این پین با هر انتشار حرکت می‌کند، پس به‌روز کردن plugin سرور را هم به‌روز می‌کند. تنها استثنا نصب سراسری است که در آن خودتان با `dotnet tool update -g CWM.RoslynNavigator` به‌روزش می‌کنید. برای اطمینان از نسخه‌ی نهایی، نسخه‌ی plugin را در تب **Installed** دستور `/plugin` ببینید یا `/doctor` اجرا کنید.

## اولین جلسه‌ی شما چه شکلی است؟

بعد از نصب plugin، به پروژه‌تان بروید و یک دستور اجرا کنید:

```
/dotnet-init
```

**روی پروژه‌ی موجود**، `/dotnet-init` قبل از پرسیدن هر چیزی کدبیس را می‌خواند. فایل `.slnx` یا `.sln` شما را پیدا می‌کند و هر `.csproj` را از روی SDK و ویژگی‌هایش دسته‌بندی می‌کند: `Microsoft.NET.Sdk.Web` یعنی Web API یا اپلیکیشن Blazor، `Microsoft.NET.Sdk.Worker` یعنی worker service، WPF، WinForms، MAUI یا Avalonia یعنی desktop app، خروجی `Exe` یعنی اپلیکیشن کنسول یا CLI tool، و ارجاع‌های بین‌ماژولی یعنی modular monolith. بعد از skill `instinct-system` استفاده می‌کند تا قراردادهایی که از قبل رعایت می‌کنید را بردارد، تا `CLAUDE.md`ی که می‌سازد پروژه‌ی واقعی شما را توصیف کند.

**روی پوشه‌ی خالی**، می‌پرسد چه می‌سازید، راه‌حل را با `dotnet new sln --format slnx`، قالب پروژه‌ی منطبق، یک `Directory.Build.props` با پیش‌فرض‌های .NET 10 و پوشه‌های `src/` و `tests/` اسکافولد می‌کند و بعد `CLAUDE.md` مناسبش را می‌نویسد.

**اگر از قبل `CLAUDE.md` دارید**، `/dotnet-init` بی‌صدا بازنویسی‌اش نمی‌کند. فایل موجود را می‌خواند و می‌پرسد چطور ادامه دهد:

- **Merge** (گزینه‌ی توصیه‌شده) بخش‌های دست‌نویس شما مثل یادداشت‌های deployment، قراردادهای تیم و قواعد دامنه را نگه می‌دارد و فقط بخش‌های معماری، stack فناوری و قراردادهای کیت را در جا تازه می‌کند.
- **Overwrite** فایل را با نسخه‌ی تازه‌تولیدشده جایگزین می‌کند.
- **Keep** فایل شما را دست‌نخورده می‌گذارد و محتوای تولیدشده را چاپ می‌کند تا هر چه خواستید کپی کنید.

Merge و Overwrite هر دو اول نسخه‌ی اصلی را به `CLAUDE.md.bak` پشتیبان می‌گیرند، پس چیزی که نوشته‌اید از دست نمی‌رود.

**بعد ruleها را نصب می‌کند.** pluginها نمی‌توانند ruleهای همیشه‌بارگذاری‌شده همراه بیاورند، پس hook جلسه فقط یک خلاصه‌ی کوتاه اضافه می‌کند. به‌عنوان آخرین قدم راه‌اندازی، `/dotnet-init` می‌پرسد آیا ۸ rule کیت را در پوشه‌ی `.claude/rules/` پروژه‌تان کپی کند. وقتی آنجا باشند، ruleهای کامل (با مثال‌هایشان) در هر جلسه بارگذاری می‌شوند و برای هم‌تیمی‌هایی که plugin را نصب نکرده‌اند هم کار می‌کنند. اگر فایل ruleی از قبل وجود داشته باشد و فرق کند، diff را نشان می‌دهد و قبل از دست زدن به آن می‌پرسد.

**سؤال‌های معماری جایی است که کیت قوی‌ترین نظر را دارد.** برای یک اپلیکیشن کسب‌وکاری جدید، پیش‌فرض **modular slices** است؛ یک modular monolith که ماژول‌هایش از vertical sliceها ساخته شده‌اند ([ADR-008](https://github.com/codewithmukesh/dotnet-agent-kit/blob/main/knowledge/decisions/008-modular-slices-default.md)). skill `architecture-advisor` از همین پیش‌فرض شروع می‌کند و درباره‌ی پیچیدگی دامنه، اندازه‌ی تیم، مرزهای ماژول و الگوهای موجود می‌پرسد. وقتی جواب‌ها جای دیگری را نشان می‌دهند، Vertical Slice Architecture تک‌پروژه‌ای، Clean Architecture یا DDD را توصیه می‌کند و دلیلش را می‌گوید. در کدبیس موجود، مشاور معماری از معماری موجود پیروی می‌کند مگر اینکه بخواهید عوضش کنید، پس برای استفاده از کیت لازم نیست چیزی را مهاجرت دهید.

بعد از init، همیشه یک دستور دیگر اجرا می‌کنم تا ببینم پروژه واقعاً در چه وضعیتی است:

```
/verify health
```

یک کارنامه با نمره‌ی A تا F در ۸ بُعد می‌سازد: سلامت build، کیفیت کد، معماری، پوشش تست، کد مرده، سطح API، وضعیت امنیتی و مستندسازی. با ابزارهای MCP کار می‌کند، پس هر نمره به داده‌ی کامپایلر تکیه دارد: `detect_antipatterns` برای بوی کد، `get_project_graph` به‌همراه `detect_circular_dependencies` برای معماری، `get_test_coverage_map` برای پوشش تست و `find_dead_code` برای کدی که کسی حذفش نکرده. روی یک پروژه‌ی brownfield، این سریع‌ترین راه گرفتن یک جواب صادقانه از وضعیت کدبیس است.

## جریان کار روزمره‌ی یک feature چه شکلی است؟

حلقه‌ی روزانه‌ی من با کیت سه دستور است: `/spec`، `/scaffold` و `/verify`. وقتی اول تست‌ها را می‌خواهم، به‌جای `/scaffold` از `/tdd` استفاده می‌کنم که red-green-refactor را با xUnit v3 و Testcontainers اجرا می‌کند.

### قدم ۱، `/spec` روی مشخصات توافق می‌کند و پلن را می‌نویسد

`/spec` یک جریان کار در دو فاز است. در فاز اول آن‌قدر سؤال می‌پرسد تا شما و Claude روی یک مشخصه‌ی مکتوب توافق کنید و هر شکاف در ایده را به سؤالی برای شما تبدیل می‌کند. در فاز دوم، مشخصه‌ی تأییدشده را به یک پلن پیاده‌سازی منطبق با معماری شما تبدیل می‌کند و هر دو را در `docs/specs/` می‌نویسد. قبل از تمام شدن این دو فاز هیچ کدی نوشته نمی‌شود، یعنی ابهام در متن حل می‌شود، جایی که تغییر دادنش ارزان است.

نسخه‌های قبلی یک دستور جداگانه‌ی `/plan` داشتند، اما در 0.15.0 پلن فاز دوم `/spec` است، پس فقط به همان یک دستور نیاز دارید.

### قدم ۲، `/scaffold` کل feature را تولید می‌کند

اینجا تفاوت بیشتر از همه دیده می‌شود. اگر از Claude خام یک قابلیت ثبت سفارش بخواهید، معمولاً چیزی شبیه این می‌گیرید:

```csharp
// Vanilla Claude Code output
public class OrderService
{
    private readonly IOrderRepository _repo;  // abstraction over EF Core for no reason

    public async Task<Order> CreateOrder(CreateOrderDto dto)
    {
        var order = new Order();
        order.CreatedAt = DateTime.Now;       // not testable, wrong offset handling
        order.Items = dto.Items.ToList();
        await _repo.AddAsync(order);          // no CancellationToken
        return order;                          // leaks the domain entity to the API
    }
}
```

با کیت نصب‌شده، `/scaffold` اول معماری شما را تشخیص می‌دهد و بعد feature را در پوشه‌ی خودش، `Features/<VerbPhrase>/`، با یک endpoint، یک handler، رکوردهای request و response، یک validator FluentValidation و تست‌های integration تولید می‌کند. کد زیر feature `PlaceOrder` از starter قابل‌اجرای کیت است که همان قراردادها را رعایت می‌کند. endpoint یک کلاس است که خودکار کشف می‌شود، پس `Program.cs` هیچ‌وقت عوض نمی‌شود:

```csharp
internal sealed class PlaceOrderEndpoint : IEndpoint
{
    public void Map(IEndpointRouteBuilder endpoints) =>
        endpoints.MapPost("/", HandleAsync)
            .RequirePermission(OrdersPermissions.Manage)
            .WithName("PlaceOrder")
            .WithSummary("Places an order");

    private static Task<Results<Created<OrderResponse>, ProblemHttpResult>> HandleAsync(
        PlaceOrderRequest request, PlaceOrderHandler handler, CancellationToken ct) =>
        handler.HandleAsync(request, ct);
}
```

handler یک کلاس ساده پشت اینترفیس نشانگر `IHandler` است. مستقیم از `DbContext` ماژول استفاده می‌کند، زمان را از `TimeProvider` می‌گیرد و یک union از `TypedResults` برمی‌گرداند، پس هر خطای قابل‌انتظار یک مقدار برگشتی است:

```csharp
internal sealed class PlaceOrderHandler(OrdersDbContext db, ICatalog catalog, ICurrentUser user, TimeProvider clock) : IHandler
{
    public async Task<Results<Created<OrderResponse>, ProblemHttpResult>> HandleAsync(
        PlaceOrderRequest request, CancellationToken ct)
    {
        if (await catalog.FindProductAsync(request.ProductId, ct) is not { } product)
            return Problems.RuleBroken("orders.product-not-found", "The product does not exist or is no longer sold.");

        if (product.Available < request.Quantity)
            return Problems.RuleBroken("orders.out-of-stock", $"Only {product.Available} left in stock.");

        var order = new Order
        {
            Id = Guid.CreateVersion7(),
            OwnerId = user.Id,
            ProductId = product.Id,
            Quantity = request.Quantity,
            Total = product.Price * request.Quantity,
            PlacedAt = clock.GetUtcNow(),
        };
        db.Orders.Add(order);
        db.Publish(new OrderPlaced(order.Id, order.ProductId, order.Quantity, order.Total), clock);
        await db.SaveChangesAsync(ct);   // the order and its outbox row commit together

        return TypedResults.Created($"{ModuleExtensions.ApiPrefix}/orders/{order.Id}", OrderResponse.From(order));
    }
}
```

هر الگویی در این خروجی یک تصمیم مستندشده در ADRهای کیت است. handler نوع `Results<Created<OrderResponse>, ProblemHttpResult>` را برمی‌گرداند، پس کامپایلر هر شاخه را بررسی می‌کند و OpenAPI هر کد وضعیت را مستند می‌کند. خطاهای کسب‌وکار ProblemDetails با کد پایدار مثل `orders.out-of-stock` هستند که کلاینت‌ها می‌توانند حتی وقتی متن detail عوض شود بر اساسش تصمیم بگیرند. mediator وجود ندارد، چون فراخوانی مستقیم handler خواناتر، دیباگ‌پذیرتر و تست‌پذیرتر است. repository هم وجود ندارد، چون `DbContext` از قبل repository و unit of work است. مالک از token می‌آید و هرگز از request، و رویداد برای ماژول‌های دیگر در همان تراکنش سفارش در outbox می‌رود.

قبل از تمام کردن، `/scaffold` feature را با یک چک‌لیست ۱۰ موردی بررسی می‌کند: یک `IEndpoint` کشف‌شده، permission صریح یا `AllowAnonymous()`، یک handler با `internal sealed` که union `TypedResults` برمی‌گرداند، خطاهای `Problems.*` با کدهای `<module>.<reason>`، یک validator با قواعد واقعی، رکوردهای request و response عمومی با بقیه‌ی چیزها به‌صورت `internal`، خواندن‌های `AsNoTracking()` با listهای صفحه‌بندی‌شده تا حداکثر ۵۰، رویدادهای بین‌ماژولی از طریق outbox، یک `CancellationToken` روی هر فراخوانی async و تست‌ها برای success، 403، 400، هر قاعده‌ی کسب‌وکار و 404 بین‌مستأجری. بعد build می‌کند و تست‌های feature و تست‌های معماری را اجرا می‌کند.

اگر کدبیس شما VSA تک‌پروژه‌ای، Clean Architecture یا DDD استفاده می‌کند، `/scaffold` همان قراردادها را دنبال می‌کند، از جمله `Result<T>` و setup mediator موجودتان، و موارد endpoint، validation، داده، cancellation و تست چک‌لیست را نگه می‌دارد.

### قدم ۳، `/verify` دروازه‌ی کیفیت است

`/verify` یک pipeline ۷ فازی اجرا می‌کند: build، تشخیص analyzerها، اسکن anti-pattern، تست‌ها، بررسی امنیت، فرمت‌بندی و بازبینی diff. هر فاز PASS، WARN یا FAIL را با جزئیات گزارش می‌دهد و build یا تست ناموفق pipeline را متوقف می‌کند، چون فازهای بعدی نمی‌توانند درباره‌ی کد شکسته چیز مفیدی بگویند. قبل از هر commit مهمی اجرایش می‌کنم، چون تفاوت بین «Claude می‌گوید تمام شد» و «ابزارها هم تأیید می‌کنند» همین است.

فاز anti-pattern مظنون‌های همیشگی را می‌گیرد: `async void`، sync-over-async، `new HttpClient()`، `DateTime.Now`، بلوک‌های catch پهن، درج string در قالب لاگ، نبود `CancellationToken` و کوئری‌های خواندن EF بدون `AsNoTracking`.

`/verify` وقتی عمق بیشتری می‌خواهید یک mode هم می‌گیرد:

| دستور | به چه سؤالی جواب می‌دهد |
|---------|--------------------|
| `/verify` | آیا این تغییر آماده‌ی بازبینی است؟ (۷ فاز) |
| `/verify health` | کل پروژه چقدر سالم است؟ (۸ بُعد با نمره‌ی A تا F) |
| `/verify security` | مهاجم از چه چیزی می‌تواند سوءاستفاده کند؟ (۷ لایه، نگاشت‌شده به OWASP Top 10:2025) |
| `/verify architecture` | آیا کد هنوز با معماری اعلام‌شده‌اش می‌خواند؟ |

این حالت‌ها جای دستورهای جداگانه‌ی `/health-check`، `/security-scan` و `/arch-check` نسخه‌های قبلی را می‌گیرند.

## skillهای امنیتی چه چیزهایی را پوشش می‌دهند؟

نسخه‌ی 0.15.0 سه skill امنیتی اضافه کرد و هر API در آنها با مستندات .NET 10 در Microsoft Learn تطبیق داده شد.

- **`resource-authorization`** جلوی دسترسی کاربران به داده‌ی یکدیگر (IDOR) را می‌گیرد. کوئری‌های by-id محدود به مالک، برگرداندن 404 به‌جای 403 برای ردیف کاربر دیگر، `AuthorizationHandler<TRequirement, TResource>` برای دسترسی اشتراکی، فیلترهای نام‌دار مالک و مستأجر در EF Core 10 و تستی که در آن کاربر A سعی می‌کند سفارش کاربر B را بخواند را پوشش می‌دهد. الگو را می‌توانید در handler لغو starter ببینید که روی `o.Id == id && o.OwnerId == ownerId` فیلتر می‌کند، پس سفارش دیگری دقیقاً مثل سفارش ناموجود به نظر می‌رسد.
- **`api-hardening`** هدرهای HSTS و forwarded headers پشت پروکسی را با `KnownIPNetworks` پوشش می‌دهد. ویژگی قدیمی `KnownNetworks` در .NET 10 منسوخ است (ASPDEPR005)، هرچند صفحه‌ی مستندات پروکسی مایکروسافت هنوز آن را نشان می‌دهد. این skill CORS سخت‌گیرانه، محدودیت بدنه‌ی request و آپلود، هدرهای امنیتی و خاموش کردن خطاهای تفصیلی در production را هم پوشش می‌دهد.
- **`rate-limiting`** از middleware داخلی با پارتیشن‌های per-user و per-IP و یک سیاست سخت‌گیرانه برای login استفاده می‌کند. رد شدن‌ها با 429 و هدر `Retry-After` برمی‌گردند و skill توضیح می‌دهد که محدودیت‌ها پشت load balancer با تعداد instanceها ضرب می‌شوند.

`/verify security` هم مطابق آن به‌روز شد و حالا به‌جای ۶ لایه، ۷ لایه را اسکن می‌کند:

| # | لایه | چه چیزی بررسی می‌کند |
|---|-------|---------------|
| ۱ | آسیب‌پذیری پکیج‌ها | `dotnet list package --vulnerable --include-transitive` |
| ۲ | کشف secret | کلیدها و connection stringها در فایل‌های `.cs`، `.json`، `.yml`، `.xml` و `.config` |
| ۳ | الگوهای OWASP | SQL خام، `Html.Raw`، `BinaryFormatter`، MD5 و SHA1، IDOR |
| ۴ | پیکربندی auth | endpointهای بدون علامت از `get_endpoint_map`، بعد تنظیمات اعتبارسنجی JWT |
| ۵ | انتقال و hardening | CORS، HSTS، اعتماد forwarded headers، هدرهای امنیتی، محدودیت بدنه، خطاهای تفصیلی |
| ۶ | محافظت از داده | PII در لاگ‌ها، پاسخ‌های بیش‌ازحد باز، داده‌ی حساس ذخیره‌شده به‌صورت متن ساده |
| ۷ | Rate limiting | نبود limiter، endpointهای auth بدون throttle، bucket مشترک، 503 بدون `Retry-After` |

## سرور MCP Roslyn چطور کمک می‌کند؟

**سرور MCP با نام CWM.RoslynNavigator به Claude اجازه می‌دهد درباره‌ی کد شما از کامپایلر C# بپرسد، پس دیگر برای پیدا کردن مسیرش لازم نیست فایل‌های منبع را جستجو و خواندن کند.** [Roslyn](https://learn.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/) از قبل یک مدل معنایی کامل از راه‌حل شما دارد، با هر نوع، هر ارجاع و هر زنجیره‌ی فراخوانی، و [Model Context Protocol](https://modelcontextprotocol.io/) این مدل را به‌عنوان ابزار قابل‌فراخوانی می‌کند. کیت ۲۴ ابزار از اینها دارد؛ همه فقط‌خواندنی‌اند و مسیر فایل، شماره‌ی خط و قطعه‌های کوتاه با پرچم `Truncated` برمی‌گردانند، پس هیچ فراخوانی‌ای نمی‌تواند پنجره‌ی context شما را سیل کند.

برای اندازه‌گیری اینکه این چه تغییری می‌دهد، از Claude Code (مدل Sonnet 5.5) ۱۱ سؤال روزمره روی هر یک از پنج راه‌حل متن‌باز پرسیدم، از ۹ تا ۲۷۰ پروژه، یک بار با navigator و یک بار بدون آن، و یک داور کور هر جواب را از ۰ تا ۱۰۰ نمره داد.

| اندازه | راه‌حل | پروژه‌ها | زمان ۱۱ سؤال | دقت (۰ تا ۱۰۰) | فراخوانی ابزار |
|---|---|---:|---:|---:|---:|
| کوچک | CleanArchitecture | ۹ | ۱۱۲ ثانیه ← ۶۲ ثانیه | ۵۹ ← ۹۵ | ۲۳ ← ۱۶ |
| کوچک | eShop | ۲۸ | ۹۰ ثانیه ← ۶۴ ثانیه | ۷۸ ← ۹۵ | ۱۷ ← ۱۱ |
| متوسط | Jellyfin | ۴۱ | ۱۶۸ ثانیه ← ۱۲۷ ثانیه | ۷۰ ← ۹۳ | ۲۷ ← ۱۱ |
| بزرگ | OrchardCore | ۲۵۷ | ۱۷۹ ثانیه ← ۱۳۳ ثانیه | ۴۸ ← ۹۱ | ۳۵ ← ۱۱ |
| خیلی بزرگ | ABP Framework | ۲۷۰ | ۱۸۶ ثانیه ← ۱۱۶ ثانیه | ۴۹ ← ۸۶ | ۳۵ ← ۱۳ |
| | **همه‌ی ۵۵ سؤال** | | **۷۳۴ ثانیه ← ۵۰۲ ثانیه (۳۲٪-)** | **۶۱ ← ۹۲** | **۱۳۷ ← ۶۲** |

دقت برد بزرگ‌تر است و سرعت برد کوچک‌تر. بدون navigator، Claude از خطوط منطبق Grep جواب می‌دهد که سریع است اما اغلب غلط. هزینه‌ی کل از ۲.۳۷ دلار به ۲.۰۸ دلار (۱۲٪-) رسید. برای انصاف درباره‌ی محدودیت‌های این بنچمارک: navigator در ۷ سؤال از ۵۵ سؤال کندتر بود، روی دو راه‌حل بزرگ‌تر کمی گران‌تر بود و هر سؤال فقط یک بار در هر بازو اجرا شد. روش کامل و نتایج هر سؤال در [README navigator](https://github.com/codewithmukesh/dotnet-agent-kit/blob/main/mcp/CWM.RoslynNavigator/README.md) است.

این شش ابزار را بیشتر از همه استفاده می‌کنم:

| ابزار | به چه سؤالی جواب می‌دهد | جایگزین چه چیزی است |
|------|--------------------|------------------|
| `find_symbol` | این نوع یا متد کجا تعریف شده؟ | Grep در همه‌ی فایل‌های .cs |
| `find_references` | چه کسانی از این نماد استفاده می‌کنند؟ | Grep به‌علاوه‌ی باز کردن دستی فایل‌ها |
| `get_file_outline` | داخل این فایل چه خبر است؟ | خواندن فایل برای فهمیدن |
| `get_symbol_source` | بدنه‌ی همین یک متد را نشان بده | خواندن کل فایل برای یک متد |
| `get_endpoint_map` | هر مسیر با وضعیت auth آن | Grep روی فراخوانی‌های `Map*` و کنترلرها |
| `analyze_change_impact` | اگر این را عوض کنم چه چیزی می‌شکند؟ | زنجیره‌ی دستی جستجوهای ارجاع |

`get_endpoint_map` ارزش ذکر جداگانه دارد. همه‌ی routeهای راه‌حل را فهرست می‌کند و هر کدام را در یک فراخوانی `authorized`، `anonymous` یا `unmarked` برچسب می‌زند؛ `/verify security` لایه‌ی auth را از همین‌جا شروع می‌کند، چون endpoint بدون علامت خودش یک یافته است. از نسخه‌ی 0.15.0، navigator ابزارهای `get_symbol_at`، `preview_rename` (که نشان می‌دهد تغییر نام چه چیزی را عوض می‌کند بدون اینکه چیزی بنویسد) و `get_workspace_status` را هم دارد که می‌گوید پروژه کامل بارگذاری شده یا نه، تا نتیجه‌ی خالی با جواب کامل اشتباه گرفته نشود.

سرور از طریق پیکربندی MCP خود plugin خودش راه می‌افتد. فایل `.sln` یا `.slnx` شما را تا عمق ۳ سطح پیدا می‌کند و در اولین استفاده راه‌حل را بارگذاری می‌کند. برای مخزن‌هایی که چند راه‌حل دارند می‌توانید `--all-solutions` بدهید تا همه را در یک workspace بارگذاری کند.

## کدام دستورها کدبیس را سالم نگه می‌دارند؟

فراتر از حلقه‌ی feature، این دستورها کارهای نگهداری‌ای را پوشش می‌دهند که معمولاً انجام نمی‌شوند:

1. **/code-review** تغییرات را بر اساس شعاع اثر اولویت‌بندی می‌کند، پس دسترسی داده، امنیت و همزمانی قبل از سبک بازبینی می‌شوند. agent `code-reviewer` پشت آن اجازه‌ی استفاده از ابزارهای Write و Edit را ندارد، پس هیچ‌وقت وسط review نمی‌تواند چیزی را «درست کند»، و حافظه‌ی پروژه را نگه می‌دارد تا قراردادهای شما را بین جلسه‌ها یاد بگیرد.
2. **/build-fix** یک حلقه‌ی کران‌دار اجرا می‌کند: خطاهای کامپایلر را تجزیه کن، الگوهای شناخته‌شده‌ی اصلاح را اعمال کن، دوباره build کن و تکرار کن. به‌طور پیش‌فرض بعد از ۵ تکرار متوقف می‌شود (حداکثر ۱۰) و وقتی یک تکرار تعداد خطاها را کم نکند هم متوقف می‌شود، چون یک حلقه‌ی بی‌کران روی مدل گیج می‌تواند ۳ خطا را به ۴۰ خطا تبدیل کند. نسخه‌ی test-fix همین حلقه برای تست‌های ناموفق وجود دارد.
3. **/de-sloppify** پاکسازی‌ای است که هیچ‌کس داوطلبش نمی‌شود: فرمت‌بندی، usingهای بی‌استفاده، هشدارهای analyzer، کد مرده، sealed کردن کلاس‌ها و انتشار `CancellationToken`. ۷ مرحله را به ترتیب اجرا می‌کند، بین مرحله‌ها build و test می‌گیرد، هر مرحله را جداگانه commit می‌کند و agent `refactor-cleaner` مراحل ساختاری را در یک [git worktree جدا](https://learn.mhkarami97.ir/posts/git_worktrees_claude_code/) انجام می‌دهد تا پاکسازی بد هیچ‌وقت به شاخه‌ی شما دست نزند.
4. **/migrate** تغییرات schema در EF Core، ارتقای نسخه‌ی .NET و به‌روزرسانی‌های NuGet را با rollback مدیریت می‌کند. `/migrate packages` پکیج‌های قدیمی، CVEها و تله‌های لایسنس تجاری را گزارش می‌دهد. MediatR 13+، AutoMapper 15+، MassTransit 9+ و FluentAssertions 8+ همه لایسنس‌شان را عوض کرده‌اند، پس یک update-all بی‌خبر می‌تواند موقعیت قانونی شما را تغییر دهد. همچنین وقتی `net10.0` را هدف گرفته‌اید، پکیج‌های `Microsoft.*` و EF Core را روی 10.x نگه می‌دارد و جای دستور قدیمی `/outdated` را می‌گیرد.
5. **/verify architecture** بررسی می‌کند کد هنوز با معماری اعلام‌شده‌اش می‌خواند: جهت وابستگی‌ها، دست‌دراز کردن ماژول‌ها به هم، نقض لایه‌ها و حلقه‌ها، گزارش‌شده با شاهد فایل و خط. معماری‌ها معمولاً از راه تغییرات کوچک متعدد فرو می‌ریزند، پس اجرایش در جریان PR ارزش دارد.
6. **/wrap-up** تحویل پایان جلسه می‌نویسد که جلسه‌ی بعد بارگذاری می‌کند، و `/wrap-up checkpoint` وسط جلسه پیشرفت شما را ذخیره می‌کند.

## Starter قابل‌اجرا چیست؟

نسخه‌ی 0.15.0 یک starter رایگان و قابل‌اجرا هم دارد در [`starters/modular-slices`](https://github.com/codewithmukesh/dotnet-agent-kit/tree/main/starters/modular-slices). یک راه‌حل کامل با معماری پیش‌فرض کیت است و همان راه‌حلی است که توضیحات skill `modular-slices` به آن ارجاع می‌دهند؛ build و تست شده. از یک clone مخزن، نصب و ساختش این‌طور است:

```bash
dotnet new install ./starters/modular-slices
dotnet new cwm-modular-slices -n Acme.Shop
cd Acme.Shop && dotnet test --solution Acme.Shop.slnx
aspire run
```

تست‌ها برای Testcontainers به Docker در حال اجرا نیاز دارند و `aspire run` PostgreSQL، Migrator، Api و Worker را بالا می‌آورد. محتویاتش اینهاست:

- **دو ماژول**، Catalog و Orders، که فقط از طریق قراردادهای عمومی و outbox هر ماژول با هم حرف می‌زنند.
- **Minimal API**ها با یک `IEndpoint` کشف‌شده به‌ازای هر feature، unionهای `TypedResults` و ProblemDetails، EF Core 10 روی PostgreSQL و OpenAPI داخلی با Scalar.
- **پیش‌فرض‌های امنیتی**: سفارش‌های محدود به مالک (سفارش کاربر دیگر 404 است)، rate limiting و forwarded headers.
- **تست‌ها**: در کل ۳۵ تست، شامل تست‌های integration با xUnit v3 و Testcontainers به‌علاوه‌ی تست‌های معماری که مرز ماژول‌ها را اعمال می‌کنند.
- **میزبانی و CI**: یک Aspire 17 AppHost، یک Dockerfile و یک workflow در GitHub Actions.
- **پیکربندی Claude**: یک `CLAUDE.md` و ۸ rule در `.claude/rules/`.

CI کیت قالب را نصب می‌کند، پروژه‌ای با نام جدید تولید می‌کند، با هشدارها به‌عنوان خطا build می‌کند و در هر تغییر همه‌ی تست‌ها را اجرا می‌کند، پس starter از skillها دور نمی‌افتد. اگر می‌خواهید قراردادهای کیت را در یک راه‌حل واقعی ببینید قبل از اینکه بپذیریدشان، این سریع‌ترین راه است.

## واقعاً کار می‌کند؟ evalها چه می‌گویند؟

نمی‌خواستم کیت را بر اعتماد بگیرید، پس اندازه‌اش می‌گیرم. مخزن ۲۶ مورد eval دارد که با `claude plugin eval` اجرا می‌شوند و هر درخواست یک بار با plugin و یک بار بدون آن جواب داده می‌شود. در اجرای کامل ۲۰۲۶-۱۲-۰۱ روی Claude Sonnet (۲ اجرا برای هر بازو):

- در کل، موارد با plugin نمره‌ی **۰.۹۹ در برابر ۰.۶۲ بدون آن** می‌گیرند.
- فقط در ۱۸ مورد کیفیتی، **۰.۹۹ در برابر ۰.۷۹** است. ۸ مورد دیگر مورد routing هستند که بررسی می‌کنند workflow درست کیت بارگذاری شود، پس بدون plugin نمی‌توانند قبول شوند.
- موردهای امنیتی جدید بیشترین حرکت را داشتند: resource authorization از ۰.۳۳ به ۱.۰ و rate limiting از ۰.۴۰ به ۱.۰ رسید.
- مخالفت با repository عمومی روی EF Core از ۰ به ۱.۰ رسید و برگرداندن unionهای `TypedResults` با ProblemDetails از ۰.۷۵ به ۱.۰.

می‌خواهم درباره‌ی چیزی که این اعداد نشان نمی‌دهند هم صادق باشم. ده مورد از موارد کیفیتی روی این مدل از قبل بدون plugin نمره‌ی ۱.۰ می‌گیرند، از جمله hardening تولیدی پشت پروکسی، چون Sonnet فعلی `KnownIPNetworks` و HSTS را از قبل می‌داند. اینها در مجموعه به‌عنوان بررسی regression می‌مانند. اینها تفاوت نمره روی یک مدل با چند اجرای کم برای هر مورد است، پس لطفاً به‌عنوان جهت بخوانیدشان و نمونه‌ی کوچک را در نظر داشته باشید. می‌توانید مجموعه را خودتان با دستورالعمل [README evalها](https://github.com/codewithmukesh/dotnet-agent-kit/blob/main/evals/README.md) اجرا کنید.

## با سایر agentهای کدنویسی کار می‌کند؟

Claude Code هدف اصلی است و تنها ابزاری است که evalها، تست‌های hook و hook جلسه پوشش می‌دهند. مخزن پیکربندی Cursor (`.cursor/rules/dotnet-rules.md`، تولیدشده از ruleها)، Codex CLI (`.codex/AGENTS.md`)، OpenCode (`opencode.json`) و Kimi Code (`.kimi-plugin/plugin.json`) را هم دارد. اینها همان skillها و ruleها را می‌گیرند و CI تطابق تعداد و نسخه‌شان را بررسی می‌کند، اما هنوز هیچ‌کس سرتاسری تستشان نکرده است. اگر از یکی از آنها استفاده می‌کنید، گزارش و اصلاح خوش‌آمد است. می‌توانید کیت را از طریق [APM](https://github.com/microsoft/apm) هم با دستور `apm install codewithmukesh/dotnet-agent-kit --target claude` نصب کنید.

## جمع‌بندی من، اول چه چیزی را بپذیرید؟

**اگر فقط یک چیز از کیت برمی‌دارید، Roslyn navigator را بردارید. اگر دو چیز، `/dotnet-init` را اضافه کنید و بگذارید ruleها را در پروژه‌تان کپی کند.** ناوبری دقیق و ارزان تغییر می‌دهد Claude روی یک کدبیس واقعی چه کاری می‌تواند بکند، و یک `CLAUDE.md` دقیق به‌علاوه‌ی ruleها کیفیت هر چیزی را که Claude بعد از آن می‌نویسد عوض می‌کند.

بسته به اینکه کجا هستید، ترتیب پذیرش را این‌طور پیشنهاد می‌کنم:

| وضعیت شما | با این شروع کنید | بعد این را اضافه کنید | الان این را رد کنید |
|----------------|-----------|----------|--------------|
| توسعه‌دهنده‌ی تنها، API از صفر | starter یا `/dotnet-init` + `/scaffold` | `/verify` قبل از commitها | instinct system، `/wrap-up` |
| تیم، کدبیس موجود | `/dotnet-init` با ruleها + `/verify health` | `/code-review` و `/verify architecture` در جریان PR | اسکافولد greenfield |
| راه‌حل قدیمی به‌ارث‌رسیده | Roslyn navigator + `/verify health` | `/de-sloppify`، `/migrate packages` | `/spec` تا وقتی build و تست‌ها پایدار شوند |
| ارزیابی خود Claude Code | نصب plugin + starter | حلقه‌ی `/spec`، `/scaffold`، `/verify` | سفارشی‌سازی ruleها و hookها |

چون خودم کیت را ساخته‌ام، سزاوار بررسی سخت‌گیرانه‌تری از یک کیت ساخته‌ی غریبه است. این چیزهایی است که کیت انجام نمی‌دهد:

- **جای قضاوت شما را نمی‌گیرد.** مشاور معماری توصیه می‌کند و شما تصمیم می‌گیرید. اگر هر توصیه‌ای را بدون خواندن دلیلش قبول کنید، فقط تفکر خودتان را خودکار کرده‌اید.
- **نظر دارد و ممکن است با آن مخالف باشید.** unionهای `TypedResults` به‌جای exceptionها، نبود mediator به‌طور پیش‌فرض و نبود repository روی EF Core مواضع مستندشده با ADR پشتشان هستند. اگر تیم شما جور دیگری کار می‌کند، ruleها را در `.claude/rules/` ویرایش کنید، چون فایل‌های Markdown ساده‌اند.
- **context جلسه token خرج می‌کند.** hook جلسه حدود ۱.۵ هزار token به هر جلسه در مخزن .NET اضافه می‌کند و skillها وقتی بارگذاری می‌شوند token می‌گیرند. برای همین CI بودجه‌ی اندازه را اعمال می‌کند و می‌توانید hook را با `CWM_SESSION_CONTEXT=off` خاموش کنید.
- **اولین بارگذاری navigator روی راه‌حل عظیم کمی طول می‌کشد.** سرور مدل معنایی کامل را می‌سازد، پس اولین کوئری روی راه‌حل بزرگ می‌تواند وضعیت loading برگرداند. بعد از آن پاسخ‌ها سریع‌اند.
- **فقط Claude Code سرتاسری تست شده.** بقیه‌ی agentها همان skillها و ruleها را می‌گیرند، اما هیچ‌کس تجربه‌ی کامل را روی آنها تأیید نکرده است.

## نکات کلیدی

- Claude Code در .NET به چهار شکل تکرارشونده شکست می‌خورد: الگوهای قدیمی، معماری شانسی، خواندن گران فایل‌ها و نبود دروازه‌ی کیفیت. dotnet-agent-kit نسخه‌ی 0.15.0 هر کدام را با ۳۷ skill، ۳ agent، ۸ rule، hookهای محافظ و یک سرور MCP Roslyn با ۲۴ ابزار حل می‌کند.
- نصب دو دستور داخل Claude Code است و navigator از طریق `dotnet dnx` راه می‌افتد، پس ابزاری برای نصب نیست. یک hook از نوع SessionStart کیت را در هر مخزن .NET فعال می‌کند.
- `/dotnet-init` یک `CLAUDE.md` مخصوص پروژه تولید می‌کند و ۸ rule را در `.claude/rules/` کپی می‌کند. اپلیکیشن‌های کسب‌وکاری جدید پیش‌فرض modular slices می‌گیرند و کدبیس‌های موجود معماری‌شان را نگه می‌دارند.
- حلقه‌ی روزمره `/spec`، `/scaffold` و `/verify` است، با `/verify health`، `/verify security` و `/verify architecture` برای بررسی‌های عمیق‌تر.
- اندازه‌گیری‌ها عمومی‌اند: navigator دقت را در ۵۵ سؤال از ۶۱ به ۹۲ رساند و evalها با plugin نمره‌ی ۰.۹۹ در برابر ۰.۶۲ بدون آن گرفتند.

## پرسش‌های متداول

### dotnet-agent-kit چیست؟

dotnet-agent-kit یک plugin رایگان و متن‌باز Claude Code است که کمک می‌کند Claude کد مدرن .NET 10 و C# 14 بنویسد. نسخه‌ی 0.15.0 شامل ۳۷ skill (۲۶ skill دانشی و ۱۱ slash command)، ۳ agent، ۸ rule، hookهای محافظ، ۷ قالب CLAUDE.md، سرور MCP Roslyn با ۲۴ ابزار و یک starter قابل‌اجرای modular-slices است.

### آیا dotnet-agent-kit رایگان است؟

بله. کل کیت با لایسنس MIT رایگان است، از جمله سرور MCP `CWM.RoslynNavigator` و starter مدولار-اسلایس. ثبت‌نامی ندارد.

### نصب dotnet-agent-kit چطور است؟

به Claude Code و .NET 10 SDK نیاز دارید. داخل Claude Code دستور `/plugin marketplace add codewithmukesh/dotnet-agent-kit` و بعد `/plugin install dotnet-agent-kit` را اجرا کنید. سرور MCP Roslyn خودش از طریق `dotnet dnx` راه می‌افتد، پس چیز دیگری نصب نمی‌کنید. بعد در پروژه‌تان `/dotnet-init` اجرا کنید تا `CLAUDE.md` تولید شود و ruleها کپی شوند، و اگر چیزی مشکوک بود `/doctor`.

### dotnet-claude-kit نصب کرده‌ام، چطور ارتقا بدهم؟

شناسه‌ی plugin با تغییر نام عوض شد، پس نصب قدیمی دیگر به‌روزرسانی نمی‌گیرد. `/plugin uninstall dotnet-claude-kit@dotnet-claude-kit` و `/plugin marketplace remove dotnet-claude-kit` را اجرا کنید، بعد `/plugin marketplace add codewithmukesh/dotnet-agent-kit` و `/plugin install dotnet-agent-kit@dotnet-agent-kit`. skillها حالا با فضای نام `dotnet-agent-kit:` هستند و سرور MCP Roslyn تغییری نکرده است.

### آیا dotnet-agent-kit روی پروژه‌های موجود brownfield کار می‌کند؟

بله. `/dotnet-init` راه‌حل شما را تشخیص می‌دهد، SDK پروژه‌ها را اسکن می‌کند، stack فناوری‌تان را می‌خواند و یک `CLAUDE.md` تولید می‌کند که با وضعیت موجود می‌خواند، و کیت از معماری موجود شما پیروی می‌کند. بعد `/verify health` کدبیس را در هشت بُعد نمره می‌دهد تا بدانید کجا ایستاده است.

### آیا برای کار کیت به سرور MCP Roslyn نیاز دارم؟

skillها، agentها، دستورها و ruleها بدون آن هم کار می‌کنند، اما سرور خودکار با plugin راه می‌افتد، پس دلیلی ندارد از آن صرف نظر کنید. در یک بنچمارک ۵۵ سؤالی روی پنج راه‌حل متن‌باز، دقت با navigator از ۶۱ به ۹۲ رسید، زمان کل ۳۲ درصد کم شد و فراخوانی ابزارها از ۱۳۷ به ۶۲ رسید.

### dotnet-agent-kit از چه معماری‌هایی پشتیبانی می‌کند؟

اپلیکیشن‌های کسب‌وکاری جدید پیش‌فرض modular slices می‌گیرند؛ یک modular monolith که ماژول‌هایش از vertical sliceها ساخته شده‌اند. skill `architecture-advisor` اول سؤال می‌پرسد و وقتی Vertical Slice Architecture تک‌پروژه‌ای، Clean Architecture یا DDD مناسب‌تر باشند همان را توصیه می‌کند. روی کدبیس موجود، کیت از معماری موجود پیروی می‌کند و `/scaffold` featureها را با همان معماری تولید می‌کند.

### آیا dotnet-agent-kit با Cursor یا دیگر ابزارهای کدنویسی AI کار می‌کند؟

Claude Code هدف اصلی است و تنها ابزاری است که evalها و تست‌های hook پوشش می‌دهند. مخزن پیکربندی Cursor، Codex CLI، OpenCode و Kimi Code را هم با همان skillها و ruleها دارد و CI تطابق تعداد و نسخه‌شان را نگه می‌دارد، اما سرتاسری تست نشده‌اند.

### تفاوتش با نوشتن CLAUDE.md خودم چیست؟

CLAUDE.md دستورات ثابت را نگه می‌دارد. کیت skillهایی اضافه می‌کند که وقتی کار منطبق شد بارگذاری می‌شوند، slash commandهایی که کل جریان کار را اجرا می‌کنند، hookهایی که خودکار فرمت و محافظت می‌کنند، hook جلسه که کیت را فعال نگه می‌دارد و ابزارهای MCP که از کامپایلر سؤال می‌پرسند. دستورات می‌گویند کد خوب چه شکلی است و بقیه‌ی کیت بررسی می‌کند که همان‌طور نوشته شود.

## رفع اشکال

**بعد از نصب چیزی مشکوک است.** اول `/doctor` را اجرا کنید. .NET 10 SDK، `dotnet dnx`، bash برای hookها، بارگذاری راه‌حل توسط navigator، `CLAUDE.md` و ruleها و نصب‌های باقی‌مانده با نام قبلی را بررسی می‌کند و برای هر مشکل راه‌حلی چاپ می‌کند.

**ابزارهای MCP در دسترس نیستند.** مطمئن شوید یک فایل `.sln` یا `.slnx` در سه سطح پوشه از جایی که Claude Code را اجرا کرده‌اید وجود دارد، چون سرور تا همین حد جستجو می‌کند. روی macOS یا Linux اگر خطای "No .NET SDKs were found" دیدید `DOTNET_ROOT` را تنظیم کنید.

**slash commandها ظاهر نمی‌شوند.** داخل Claude Code دستور `/plugin` را اجرا کنید و مطمئن شوید dotnet-agent-kit نصب و فعال است. اگر هنوز نصب قدیمی dotnet-claude-kit را دارید، [مراحل ارتقا](#ارتقا-از-dotnet-claude-kit) را دنبال کنید. اگر کیت را با `--plugin-dir` برای تست محلی بارگذاری کرده‌اید، یادتان باشد این فلگ فقط برای همان جلسه اعمال می‌شود.

**hookها روی ویندوز اجرا نمی‌شوند.** hookها اسکریپت‌های bash هستند، پس به bash نیاز دارند که همراه Git for Windows می‌آید و `/doctor` موجود بودنش را بررسی می‌کند.

**اولین کوئری MCP وضعیت loading برمی‌گرداند.** روی راه‌حل‌های بزرگ طبیعی است، چون سرور در اولین استفاده مدل معنایی کامل را می‌سازد. کمی صبر کنید و دوباره کوئری بزنید، یا `get_workspace_status` را صدا بزنید تا پیشرفت بارگذاری را ببینید.

**دستور /build-fix به سقف تکرار می‌خورد.** ببینید تعداد خطاها در هر دور کم شده یا نه. اگر کم نشده، با `detect_circular_dependencies` دنبال وابستگی‌های حلقه‌ای بگردید و مطمئن شوید پکیج‌ها تمیز restore می‌شوند، چون بعضی خطاهای سطح معماری به دخالت انسان نیاز دارند.

**تست‌های Testcontainers شکست می‌خورند.** با `docker info` مطمئن شوید Docker در حال اجراست و حافظه‌ی کافی دارد. جریان کار تست کیت و starter از پایگاه‌داده‌ی واقعی از طریق [Testcontainers](https://dotnet.testcontainers.org/) استفاده می‌کنند، پس Docker برای آن بخش لازم است.

## خلاصه

Claude Code از ابتدا یک همه‌فن‌حریف قوی است که کد .NET متوسط می‌نویسد. dotnet-agent-kit آن را به یک متخصص .NET تبدیل می‌کند: الگوهای به‌روز .NET 10 از skillها، hook جلسه‌ای که همان skillها را فعال نگه می‌دارد، دروازه‌های کیفیت از دستورهای جریان کار و جواب‌های دقیق درباره‌ی کدبیس از سرور MCP Roslyn، همه با دو دستور نصب.

پیشنهاد من شروع کوچک است: plugin را نصب کنید، `/dotnet-init` را روی پروژه‌ای که خوب می‌شناسید اجرا کنید و بعد `/verify health` را بزنید. اگر کارنامه چیزهایی درباره‌ی کدبیس‌تان به شما گفت که نمی‌دانستید، نشانه‌ی خوبی است که بقیه‌ی کیت هم برایتان مفید خواهد بود. اگر چیزی از صفر شروع می‌کنید، اول starter را امتحان کنید و ببینید قراردادهایش با روش کار تیم شما می‌خواند یا نه.

کیت با لایسنس MIT و پذیرای مشارکت در [github.com/codewithmukesh/dotnet-agent-kit](https://github.com/codewithmukesh/dotnet-agent-kit) است. اگر کدی تولید کرد که با آن مخالف بودید، issue باز کنید و بگویید چرا، و اگر راهنمایی غلط یا قدیمی پیدا کردید، قالب issue مخصوصش وجود دارد. ADRها برای بحث کردن گذاشته شده‌اند.
