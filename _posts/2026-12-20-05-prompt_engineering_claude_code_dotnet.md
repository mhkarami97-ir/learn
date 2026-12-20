---
title: مهندسی prompt برای Claude Code در پروژه‌های .NET با الگوهای عملی
description: راهنمای نوشتن prompt مؤثر برای Claude Code در پروژه‌های .NET 10 شامل سلسله‌مراتب چهارلایه‌ی دستورات، ده الگوی Bad در برابر Better و ماتریس انتخاب حالت تعامل
slug: prompt_engineering_claude_code_dotnet
categories: [Claude Code, .NET]
tags: [Claude Code, .NET, AI, Prompt Engineering, Workflow]
---

شش ماه پیش این prompt را به Claude Code دادم:

> "Add authentication to my API."

یک پیاده‌سازی JWT سفارشی از صفر ساخت: بیش از ۲۰۰ خط میدل‌ور، تولید توکن، اعتبارسنجی و یک `AuthenticationHandler` سفارشی. هیچ‌کدام با راه‌اندازی Identity موجود در `Program.cs` من نمی‌خواند. دو ساعت طول کشید تا این آشفتگی را باز کنم، همه‌چیز را حذف کنم و از نو شروع کنم.

هفته‌ی پیش این prompt را دادم:

> "Add JWT bearer authentication to the API. Use Microsoft.AspNetCore.Authentication.JwtBearer. Read Program.cs for the existing DI setup. Read appsettings.json for the JWT configuration section. Register the authentication middleware after UseRouting but before UseAuthorization. Add an [Authorize] attribute to all controllers in the Controllers/ folder except AuthController."

کار را در یک ضربه تمام کرد: ترتیب درست میدل‌ور، بسته‌ی درست، اتصال درست تنظیمات، بدون بازکاری.

تفاوت؟ مدل باهوش‌تر نبود. prompt بهتر بود.

**مهندسی prompt برای Claude Code همان مهارتی است که تعیین می‌کند کدنویسی با AI ساعت‌ها برایتان ذخیره می‌کند یا ساعت‌ها از شما می‌گیرد.** بعد از شش ماه استفاده‌ی روزانه از Claude Code برای توسعه‌ی .NET، سیستمی را صیقل داده‌ام که مدام نتایج موفق از بار اول می‌دهد. این راهنما همه‌چیز را پوشش می‌دهد: سلسله‌مراتب چهارلایه‌ی دستورات، ده الگوی واقعی Bad در برابر Better برای .NET و ماتریس تصمیم برای انتخاب حالت تعامل درست.

برویم سراغش.

## مهندسی prompt برای Claude Code چیست؟

**مهندسی prompt برای Claude Code یعنی نوشتن دستورات دقیق و غنی از context که از توانایی Claude Code برای خواندن کل کدبیس شما استفاده کند و کد درست و هم‌سبک با پروژه را از همان تلاش اول تولید کند.**

این ذاتاً با prompt دادن به ChatGPT یا Copilot فرق دارد. Claude Code یک chatbot نیست که بر اساس توصیف شما حدس بزند. دسترسی مستقیم دارد به فایل‌هایتان، ساختار پروژه‌تان، `Program.cs` شما، وابستگی‌های `.csproj` شما و الگوهای موجودتان. کیفیت خروجی کاملاً بستگی دارد به اینکه چقدر خوب این دسترسی را هدایت کنید.

سه چیز، prompt دادن به Claude Code را منحصربه‌فرد می‌کند:

1. **آگاهی از کدبیس**؛ Claude Code فعالانه فایل‌هایتان را می‌خواند. ساختار پروژه را کاوش می‌کند، الگوهای موجود را برمی‌دارد و بدون اینکه بگویید قراردادهای شما را تقلید می‌کند. این مرز مهندسی prompt را جابه‌جا می‌کند: دیگر لازم نیست معماری را توصیف کنید، باید **محدوده و قیدها** را تعریف کنید.
2. **دستورات ماندگار**؛ می‌توانید قواعد را یک بار در `CLAUDE.md` بگذارید تا روی هر prompt اعمال شوند و خودتان را تکرار نکنید. `CLAUDE.md` حالا پربازده‌ترین فایل هر پروژه‌ی .NETی است که رویش کار می‌کنم.
3. **تعامل چندحالته**؛ Plan Mode برای فکر کردن، prompt مستقیم برای انجام دادن، skillها برای خودکارسازی و sub-agentها برای موازی‌سازی. هر حالت نقطه‌ی بهینه‌ی خودش را دارد.

[مستندات رسمی Claude Code](https://code.claude.com/docs/en/overview) قابلیت‌های ابزار را پوشش می‌دهد، اما نشان نمی‌دهد چطور برای پروژه‌های .NET مؤثر prompt بنویسید. این راهنما آن خلأ را پر می‌کند.

شایع‌ترین حالت شکست در ۲۰۲۶ این نیست که Claude Code کدی تولید کند که با الگوهای شما نمی‌خواند؛ این است که Claude Code *بیش از حد مشتاق* باشد: وقتی درخواست تغییر یک فایل را دارید ۱۵ فایل را بازنویسی کند، انتزاع‌هایی اضافه کند که نخواسته‌اید، یا مسائلی را حل کند که نداشتید. مهارت دیگر «اول بخوان، توصیف نکن» نیست؛ **مشخص کردن محدوده، اهداف منفی و معیار راستی‌آزمایی** است تا Claude Code دقیقاً همان چیزی را که خواسته‌اید انجام دهد و همان‌جا بایستد.

## سلسله‌مراتب چهارلایه‌ی دستورات

این چارچوب همه‌چیز را برایم عوض کرد. به‌جای اینکه همه‌ی دستورات را در prompt هر جلسه بگذارم، آن‌ها را بین چهار لایه تقسیم کردم که هر کدام هدف و عمر مشخصی دارند.

### لایه‌ی ۱، CLAUDE.md (context سطح پروژه)

**چه چیزی اینجا می‌رود**: معماری پروژه، stack فناوری، قراردادهای کدنویسی، مسیر فایل‌ها. هر چیزی که Claude Code برای *هر* کاری در این پروژه باید بداند.

```markdown
# Project: InventoryAPI

## Tech Stack
- .NET 10, ASP.NET Core Web API, EF Core 10
- PostgreSQL via Npgsql
- Scalar for API docs (NOT Swagger)
- .slnx solution format

## Architecture
- Vertical slice architecture
- Features/ folder with one folder per feature
- Each feature: Handler, Request, Response, Validator, Endpoint
- No repository pattern, EF Core DbContext injected directly

## Conventions
- Primary constructors for DI
- File-scoped namespaces
- CancellationToken on every async method
- IResult return types for minimal API endpoints
```

**چه زمانی به CLAUDE.md ارتقا دهیم**: اگر یک چیز را در سه prompt جدا گفته‌اید، جایش همین‌جاست. این را ردیابی می‌کنم. وقتی می‌بینم برای بار سوم تایپ می‌کنم «از primary constructor استفاده کن»، به `CLAUDE.md` اضافه‌اش می‌کنم و دیگر هرگز تایپش نمی‌کنم. [راهنمای best practices کلود](https://code.claude.com/docs/en/best-practices) هم همین رویکرد را توصیه می‌کند: زود روی `CLAUDE.md` سرمایه‌گذاری کنید.

### لایه‌ی ۲، ruleها (رفتار هدفمند)

**چه چیزی اینجا می‌رود**: قواعد مشخصی که روی انواع خاصی از فایل‌ها، الگوها یا سناریوها اعمال می‌شوند. ruleها در `.claude/rules/` زندگی می‌کنند و همیشه بارگذاری می‌شوند.

```markdown
# .claude/rules/ef-core.md

- Always use async EF Core methods (ToListAsync, FirstOrDefaultAsync)
- Never use .Result or .Wait() on async calls
- Add CancellationToken parameter to every query method
- Use .AsNoTracking() for read-only queries
- Configure entities with IEntityTypeConfiguration, not OnModelCreating
```

ruleها متمرکزتر از `CLAUDE.md` هستند. جایی که `CLAUDE.md` می‌گوید «این پروژه از EF Core 10 استفاده می‌کند»، یک rule می‌گوید «وقتی کوئری EF Core می‌نویسی، همیشه X، Y و Z را انجام بده».

### لایه‌ی ۳، skillها (جریان‌های کاری قابل‌استفاده‌ی مجدد)

**چه چیزی اینجا می‌رود**: جریان‌های کاری چندمرحله‌ای که مرتب تکرارشان می‌کنید. skillها در `.claude/skills/` زندگی می‌کنند و با `/skillname` فراخوانی می‌شوند.

```markdown
# .claude/skills/endpoint/SKILL.md

Create a new minimal API endpoint:
1. Create Features/[Name]/[Name]Endpoint.cs
2. Create Features/[Name]/[Name]Request.cs with FluentValidation validator
3. Create Features/[Name]/[Name]Response.cs as a record
4. Create Features/[Name]/[Name]Handler.cs with the business logic
5. Register the endpoint in Program.cs using MapGroup
6. Follow the existing pattern in Features/Products/ as reference
```

به‌جای اینکه هر بار برای اندپوینت جدید شش دستور تایپ کنم، `/endpoint CreateOrder` می‌زنم و skill همه‌چیز را انجام می‌دهد.

### لایه‌ی ۴، promptهای جلسه (دستورات یک‌باره)

**چه چیزی اینجا می‌رود**: کار مشخصی که همین حالا باید انجام شود. این همان promptی است که در ترمینال تایپ می‌کنید.

بینش کلیدی: **promptهای جلسه باید لاغر باشند**، چون لایه‌های ۱ تا ۳ از قبل context ماندگار را حمل می‌کنند. اگر `CLAUDE.md` از قبل می‌گوید از primary constructor و file-scoped namespace استفاده می‌کنید، لازم نیست در هر prompt تکرارش کنید.

### چه زمانی از هر لایه استفاده کنیم

| نشانه | لایه‌ی درست |
|--------|-------------|
| یک بار گفتید و خاص همان کار است | prompt جلسه |
| ۳ بار یا بیشتر در کارهای مختلف گفتید | CLAUDE.md |
| روی انواع یا الگوهای خاصی از فایل اعمال می‌شود | rule |
| جریان کاری چندمرحله‌ای که هفتگی تکرارش می‌کنید | skill |
| استاندارد کل تیم برای همه‌ی توسعه‌دهندگان | CLAUDE.md (کامیت‌شده در git) |
| ترجیح شخصی، فقط خودتان | rule (در `.claude/rules/`) |

**نظر من**: بیشتر توسعه‌دهندگان بیش از حد در promptهای جلسه می‌گذارند و کم‌تر از حد در `CLAUDE.md`. تنها تغییری که بیشترین بهبود را در نرخ موفقیت بار اولم داد، انتقال دستورات تکراری به لایه‌ی درست بود. اگر همان context را در هر prompt تایپ می‌کنید، دارد اشتباه می‌کنید.

## ۱۰ الگوی Bad در برابر Better برای .NET

اینها الگوهای واقعی از کار روزانه‌ی من با .NET هستند. هر کدام یک prompt بد، یک prompt بهتر و دلیل اهمیت تفاوت را نشان می‌دهد.

تم همه‌ی این ده مورد یکی است: Claude Code از قبل الگوهای موجود شما را خودکار تقلید می‌کند. اهرم در **محدوده، قیدها و معیارهای راستی‌آزمایی** است؛ چیزهایی که Claude Code نمی‌تواند از کدبیس شما استنتاج کند.

### ۱. ساخت یک اندپوینت جدید API

**بد:**
> "Create an endpoint for creating orders."

**بهتر:**
> "Create a POST /api/orders endpoint following the existing vertical slice convention. The handler should validate the request, check product stock via AppDbContext, create the Order entity, and return the order ID. Only create files under Features/Orders/. Do not modify Program.cs except to register the new MapGroup. Do not add any new packages."

**چرا مهم است**: Claude Code قرارداد `Features/` شما را خودش کشف می‌کند؛ لازم نیست به فایل خاصی اشاره کنید. اهرم در تعریف رفتار، محدوده (فایل‌های زیر `Features/Orders/`) و اهداف منفی (بدون بسته‌ی جدید، `Program.cs` را جز به‌اندازه‌ی لازم دست نزن) است. prompt بد از Claude Code دعوت می‌کند در جاهایی که نخواسته‌اید «کمک» کند.

### ۲. دیباگ یک کوئری کند EF Core

**بد:**
> "My EF Core query is slow, fix it."

**بهتر:**
> "The GET /api/products endpoint takes 3+ seconds for 1,000 records. Target P99 under 200ms. Investigate first - look for N+1 queries, missing indexes, unnecessary tracking. Propose changes with expected impact, then I will approve before you modify anything."

**چرا مهم است**: «کند» قابل اقدام نیست. prompt بهتر خط پایه (بیش از ۳ ثانیه)، هدف (۲۰۰ میلی‌ثانیه) و یک دروازه‌ی راستی‌آزمایی می‌دهد (اول بررسی کن، پیشنهاد بده، قبل از تغییر تأیید بگیر). الگوی «اول بررسی کن، پیشنهاد بده، بعد تغییر بده» جلوی بازنویسی کل لایه‌ی کوئری توسط Claude Code را می‌گیرد، وقتی یک ایندکس جاافتاده کار را راه می‌انداخت.

### ۳. بازنویسی کد قدیمی به C# مدرن

**بد:**
> "Modernize this code."

**بهتر:**
> "Refactor Services/OrderService.cs from constructor injection with private readonly fields to primary constructors. Convert all nested null checks to null-conditional operators and pattern matching. Keep the existing method signatures unchanged. Only modernize the internals. Do not change any business logic."

**چرا مهم است**: «مدرن کن» برای توسعه‌دهندگان مختلف معنای متفاوتی دارد. prompt بهتر دقیقاً می‌گوید کدام مدرن‌سازی‌ها اعمال شوند و صریحاً می‌گوید چه چیزی تغییر نکند. قید «امضای متدها دست‌نخورده بمانند» جلوی تغییرات شکستن‌دهنده را می‌گیرد.

### ۴. نوشتن تست‌های واحد

**بد:**
> "Write tests for the order service."

**بهتر:**
> "Write xUnit tests for Features/Orders/CreateOrderHandler.cs. Read the handler first. Mock AppDbContext using an in-memory SQLite database (not InMemory provider, it does not enforce constraints). Cover: successful order creation, insufficient stock (should throw InvalidOperationException), invalid product ID (should throw NotFoundException). Follow the Arrange-Act-Assert pattern. Use FluentAssertions for assertions."

**چرا مهم است**: بدون جزئیات، تست‌های عمومی خوش‌بینانه می‌گیرید. prompt بهتر فریم‌ورک تست، استراتژی mock (و دلیلش: SQLite به‌جای InMemory)، سناریوهای مشخص و کتابخانه‌ی assertion را نام می‌برد. هر تستی که Claude Code می‌نویسد با مجموعه‌ی تست موجود شما می‌خواند. مشخص کردن صریح سناریوهای تست، پرارزش‌ترین قید برای promptهای تست است.

### ۵. افزودن قابلیت به کد موجود

**بد:**
> "Add caching to the product service."

**بهتر:**
> "Add HybridCache to GetProductsHandler. TTL 5 minutes sliding. Cache key format: products-list-PAGE-PAGESIZE. Invalidate on writes in CreateProductHandler and UpdateProductHandler. Do not modify Program.cs beyond registering AddHybridCache if missing. Do not add any new packages other than Microsoft.Extensions.Caching.Hybrid. Do not refactor surrounding code."

**چرا مهم است**: «کش اضافه کن» باز می‌گذارد: کدام نوع کش؟ چه الگوی کلید؟ چه TTL؟ کی invalidate شود؟ **و چه چیزی دست نخورد؟** prompt بهتر به همه‌ی اینها جواب می‌دهد، از جمله فضای منفی (بدون بازنویسی اطراف، بدون بسته‌ی جدید جز آنچه لازم است). این الگوی مهندسی prompt در ۲۰۲۶ بیشترین دندان را دارد: مهار شعاع انفجار.

### ۶. بازبینی کد و یافتن باگ

**بد:**
> "Review my code for bugs."

**بهتر:**
> "Review Features/Orders/ for these specific issues: (1) missing CancellationToken propagation in async methods, (2) EF Core queries that could cause N+1 problems, (3) missing input validation before database calls, (4) exception handling that swallows errors silently. For each issue found, show the file, line, and a fix."

**چرا مهم است**: «از نظر باگ بررسی کن» خیلی کلی است و پیشنهادهای مبهم می‌گیرید. prompt بهتر یک چک‌لیست از دسته‌های خاص باگ مرتبط با APIهای .NET می‌سازد. Claude Code می‌تواند هر کدام را روشمند بررسی کند.

### ۷. مهاجرت نسخه‌ی .NET

**بد:**
> "Upgrade my project to .NET 10."

**بهتر:**
> "Migrate this solution from .NET 9 to .NET 10. Update all `<TargetFramework>` to `net10.0`. Bump every Microsoft.* and EntityFrameworkCore.* package to its 10.0.0 release. Run `dotnet build` after each phase and fix only errors directly caused by the migration - do not refactor or 'modernize' anything that already builds. Surface any deprecation warnings in a list at the end for me to triage. Do not change application code beyond what the build requires."

**چرا مهم است**: مهاجرت‌ها جایی هستند که «کمک‌کنندگی» Claude Code بیشترین آسیب را می‌زند. بدون قید صریح، primary constructorها را بازنویسی می‌کند، لاگ‌ها را عوض می‌کند، الگوها را مدرن می‌کند؛ همه به بهانه‌ی «وقت که داشتم». prompt بهتر یک معیار راستی‌آزمایی سخت (هر فاز باید build شود) می‌گذارد و بازسازی فرصت‌طلبانه را صریحاً ممنوع می‌کند. فهرست بررسی deprecation هم شما را در جریان نگه می‌دارد بدون اینکه مجبور به تصمیم فوری درباره‌ی هر هشدار شوید.

### ۸. تصمیم‌های معماری

**بد:**
> "Should I use CQRS?"

**بهتر:**
> "Read the current project structure in Features/. I am considering splitting read and write operations into separate handlers with MediatR. Current state: each feature folder has one handler doing both reads and writes. Evaluate whether CQRS would benefit this project given its size (~15 features, single database, no event sourcing). List specific tradeoffs for THIS project, not generic CQRS pros/cons."

**چرا مهم است**: سؤال‌های معماری بدون context پروژه جواب‌های کتاب درسی می‌دهند. prompt بهتر ساختار واقعی و قیدهای پروژه را به Claude Code می‌دهد تا جواب مخصوص کدبیس شما باشد.

### ۹. بهینه‌سازی عملکرد

**بد:**
> "Make my API faster."

**بهتر:**
> "The GET /api/products endpoint returns 50 items per page but takes 800ms. Read Features/Products/GetProductsHandler.cs and Data/Configurations/ProductConfiguration.cs. Profile the generated SQL by enabling EF Core query logging. Check: (1) is AsNoTracking used for read queries, (2) are there missing database indexes on filtered/sorted columns, (3) is Select projection used instead of loading full entities, (4) are related entities loaded efficiently. Target: under 200ms for 50 items."

**چرا مهم است**: «سریع‌ترش کن» نه خط پایه دارد نه هدف. prompt بهتر عملکرد فعلی (۸۰۰ میلی‌ثانیه)، هدف (۲۰۰ میلی‌ثانیه) و چک‌لیست بهینه‌سازی مشخص برای کوئری‌های EF Core را می‌دهد.

### ۱۰. تسک‌های Docker و استقرار

**بد:**
> "Dockerize my app."

**بهتر:**
> "Create a multi-stage Dockerfile for the API. Use mcr.microsoft.com/dotnet/sdk:10.0 for build and mcr.microsoft.com/dotnet/aspnet:10.0 for runtime. Run as non-root user. Expose port 8080. Add a .dockerignore excluding bin/, obj/, .git/, .vs/. Only create the Dockerfile and .dockerignore - do not modify any .csproj or Program.cs. Do not add health check endpoints unless I ask. Do not generate docker-compose.yml."

**چرا مهم است**: «داکرایز کن» از Claude Code دعوت می‌کند همه‌چیز را انجام دهد: Dockerfile، فایل compose، health check، بازنویسی environment variableها و حتی مانیفست Kubernetes اگر پوشه‌ی `k8s/` داشته باشید. prompt بهتر خروجی را دقیقاً به دو فایل محدود می‌کند و اضافه‌های کمک‌کننده‌ای را که یک کار پنج‌دقیقه‌ای را به یک بازبینی پنجاه‌دقیقه‌ای تبدیل می‌کنند صریحاً ممنوع می‌کند.

## ماتریس تصمیم، Plan Mode در برابر prompt مستقیم در برابر skill در برابر subagent

هر کاری به حالت تعامل یکسانی نیاز ندارد. این ماتریسی است که روزانه استفاده می‌کنم:

| معیار | prompt مستقیم | Plan Mode | skill | subagent |
|----------|--------------|-----------|-------|----------|
| **اندازه‌ی کار** | کوچک، تک‌فایل | بزرگ، چندفایل | جریان کاری تکرارشونده | مستقل، قابل موازی‌سازی |
| **اطمینان** | بالا؛ دقیقاً می‌دانید چه می‌خواهید | پایین؛ باید اول کاوش شود | بالا؛ قبلاً انجامش داده‌اید | بالا؛ کارها به هم وابسته نیستند |
| **فایل‌های متأثر** | ۱ تا ۳ فایل | ۵ فایل یا بیشتر | تعریف‌شده با قالب skill | چند ناحیه‌ی مستقل |
| **ریسک** | پایین، برگشت آسان | بالا، برگشت سخت | پایین، الگو آزموده شده | متوسط، هر agent ایزوله کار می‌کند |
| **زمان** | ثانیه | دقیقه (فکر کردن + اجرا) | ثانیه (بعد از ساخت skill) | دقیقه (اجرای موازی) |
| **مثال** | «یک property به ProductResponse اضافه کن» | «لایه‌ی کش این API را طراحی کن» | `/endpoint CreateOrder` | «تست همه‌ی ۵ handler را موازی بنویس» |

### چه زمانی از هر حالت استفاده کنیم

**prompt مستقیم**: تغییر دقیق را می‌دانید. یک فایل، یک کار، اطمینان بالا. بیشتر promptهای روزانه‌ی شما باید مستقیم باشند.

**Plan Mode**: در رویکرد مطمئن نیستید، کار چندین فایل را در بر می‌گیرد یا تغییر برگشت‌ناپذیر است. Plan Mode اول فکر می‌کند، بعد اجرا. کد هدررفته ندارید. برای هر چیزی که ۵ فایل یا بیشتر را دست می‌زند یا تصمیم معماری دارد Plan Mode را به کار می‌برم.

**skill**: کاری را سه بار یا بیشتر انجام داده‌اید و مراحل همیشه یکی است. ساخت skill ده دقیقه طول می‌کشد اما در طول هفته‌ها ساعت‌ها صرفه‌جویی می‌کند. برای ساخت اندپوینت، نوشتن تست، اجرای migration دیتابیس و تولید پست‌های شبکه‌های اجتماعی skill دارم.

**subagent**: چند کار مستقل دارید که به هم وابسته نیستند. به‌جای اجرای ترتیبی، subagentها موازی اجرا می‌شوند. برای نوشتن تست در چند پوشه‌ی feature هم‌زمان از آنها استفاده می‌کنم.

**نظر من**: پیش‌فرض prompt مستقیم است. وقتی مطمئن نیستید به Plan Mode بروید. وقتی دیدید جریان کاری را تکرار می‌کنید skill بسازید. وقتی به موازی‌سازی نیاز دارید subagent به کار ببرید. بیشتر توسعه‌دهندگان برای کارهای ساده بیش از حد از Plan Mode استفاده می‌کنند و برای کارهای تکراری کم از skillها.

## تکنیک‌های پیشرفته

### سطح‌های effort، دستگیره‌ای که prompt شما به آن نمی‌رسد

مدل‌های فعلی کلود از **استدلال تطبیقی** استفاده می‌کنند؛ Claude در هر قدم بر اساس پیچیدگی کار تصمیم می‌گیرد چقدر فکر کند، و prompt پیچیده با چند قید طبیعتاً استدلال بیشتری می‌کشد تا prompt ساده. تا همین حد prompt شما کنترل دارد.

چیزی که prompt شما کنترل نمی‌کند سقف است. آن **سطح effort** است و یک تنظیم است، نه ترفند جمله‌بندی:

```bash
/effort
```

مدل‌های فعلی `low`، `medium`، `high`، `xhigh` و `max` را ارائه می‌دهند، با **`high` به‌عنوان پیش‌فرض**. می‌توانید با `--effort` اجرا کنید یا `CLAUDE_CODE_EFFORT_LEVEL` را در محیط تنظیم کنید.

چرا این برای مهندسی prompt مهم است؟ چون عوض می‌کند یک prompt خوب چه چیزی می‌تواند برایتان بخرد. هیچ مقدار «درباره‌ی tradeoffها با دقت فکر کن» از سقف سطح بالاتر نمی‌رود؛ پس اگر اسکلت‌های استدلال مفصل در prompt برای کارهای معماری می‌نویسید، بالا بردن سطح effort به `xhigh` نسخه‌ی مستقیم کاری است که غیرمستقیم می‌خواهید انجام دهید.

درباره‌ی `max` دانستنش می‌ارزد: فقط برای همان جلسه است و راهنمای رسمی صریح می‌گوید مستعد بیش‌اندیشی است و بازده نزولی دارد. قبل از پذیرفتنش روی یک کار واقعی امتحانش کنید. `low` تا `xhigh` بعد از تنظیم تعاملی بین جلسه‌ها باقی می‌مانند.

برای کار .NET تقسیم‌بندی من ساده است: پیش‌فرض `high` برای کارهای feature، scaffolding و تست. `xhigh` وقتی از Claude می‌خواهم یک tradeoff واقعی معماری را بسنجد؛ جایی که جواب کتاب درسی با جواب درست برای همین کدبیس فرق می‌کند.

### ارجاع به فایل با @

با `@` Claude Code را به فایل‌های مشخصی اشاره دهید:

> "Read @Features/Products/CreateProductHandler.cs and add the same validation pattern to @Features/Orders/CreateOrderHandler.cs"

این سریع‌تر از تایپ مسیر کامل است و مطمئن می‌شوید Claude Code دقیقاً همان فایل‌هایی را که می‌خواهید می‌خواند.

### pipe کردن داده به Claude Code

می‌توانید داده را مستقیم از ترمینال به Claude Code pipe کنید:

```bash
dotnet test --logger "console;verbosity=detailed" 2>&1 | claude "Read these test results. Fix all failing tests. The test project is at tests/InventoryAPI.Tests/"
```

```bash
dotnet build 2>&1 | claude "Fix all build errors. Start with the first error, later errors are often caused by earlier ones."
```

این برای دیباگ فوق‌العاده قدرتمند است. Claude Code خروجی دقیق خطا را می‌بیند، نه توصیف شما از آن را.

### ورودی اسکرین‌شات و تصویر

Claude Code می‌تواند اسکرین‌شات بخواند. وقتی رابط کاربری آن‌طور که انتظار دارید نیست:

> "Read this screenshot @screenshot.png. The product list page shows prices without currency formatting. Read Pages/Products/Index.razor and fix the price display to use `.ToString('C')` formatting."

### حالت compact

در پروژه‌های بزرگ، پنجره‌ی context Claude Code می‌تواند در جلسه‌های طولانی پر شود. از `/compact` استفاده کنید تا گفت‌وگو خلاصه شود و context آزاد شود. بعد از هر کار اصلی `/compact` می‌زنم. پاسخ‌های Claude Code را سریع و متمرکز نگه می‌دارد.

## نظر من، آنچه بعد از ۶ ماه Claude Code برای .NET یاد گرفتم

اینها چیزهایی هستند که بر اساس استفاده‌ی روزانه در چند پروژه‌ی .NET واقعاً نتیجه را عوض می‌کنند:

**۱. مشخص بودن بر طول مقدم است.** prompt سه‌خطی با الزامات دقیق و محدوده‌ی روشن از prompt بیست‌خطی با توصیف‌های مبهم بهتر عمل می‌کند. Claude Code به داستان زندگی شما نیازی ندارد. به معیار و مرز نیاز دارد.

**۲. قیدها مهندسی prompt جدیدند.** شش ماه پیش اهرم در اشاره‌ی Claude Code به فایل درست بود. حالا Claude Code خودش فایل درست را پیدا می‌کند و اهرم به **محدوده و اهداف منفی** جابه‌جا شده: «Program.cs را تغییر نده»، «بسته‌ی جدید اضافه نکن»، «کد اطراف را بازنویسی نکن». هر prompt خوبی در ۲۰۲۶ حداقل یک هدف منفی صریح دارد.

**۳. شعاع انفجار را محدود کنید.** گران‌ترین اشتباه این است که بگذارید Claude Code فراتر از خواسته‌تان «کمک‌کننده» باشد. AIی که وقتی ۳ فایل خواسته‌اید ۱۵ فایل را عوض می‌کند کمک‌کننده نیست؛ یک بازبینی کد ۴۵ دقیقه‌ای است که بودجه‌اش را نداشتید. همیشه مشخص کنید چه فایل‌هایی در محدوده‌اند و چه فایل‌هایی ممنوع.

**۴. سلسله‌مراتب چهارلایه سود مرکب می‌دهد.** یک بعدازظهر طول کشید تا `CLAUDE.md`، ruleها و سه skill را برای پروژه‌ی اصلی‌ام راه بیندازم. این سرمایه‌گذاری در شش ماه صدها بار تایپ تکراری را نجات داده. بازدهش با هر prompt مرکب می‌شود.

**۵. Plan Mode برای کارهای بزرگ اختیاری نیست.** این را به روش سخت یاد گرفتم، وقتی Claude Code یک لایه‌ی کش ساخت که با میدل‌ور Response Compression موجود تعارض داشت. حالا هر چیزی که ۵ فایل یا بیشتر را دست می‌زند اول از Plan Mode می‌گذرد. زمان فکر کردن، زمان بازکاری را نجات می‌دهد.

**۶. مثل یک tech lead که تیکت می‌دهد prompt بنویسید.** بهترین مدل ذهنی برای promptهای Claude Code یک تیکت Jira خوب است: معیار پذیرش روشن، لینک به کد مرتبط، قید روی محدوده و خروجی مورد انتظار. اگر prompt شما تیکت بدی می‌شد، prompt بدی هم خواهد بود.

## از راه‌اندازی صرف‌نظر کنید، .NET Agent Kit

هر چیزی در این راهنما (CLAUDE.md، ruleها، skillها، agentها) ماه‌ها طول کشید تا بسازم و صیقل دهم. کل این سیستم را به‌صورت متن‌باز در [.NET Agent Kit](https://github.com/codewithmukesh/dotnet-agent-kit) منتشر کرده‌ام تا شما از صفر شروع نکنید.

آنچه این کیت آماده در اختیارتان می‌گذارد:

| جزء | تعداد | کار |
|-----------|-------|-------------|
| **skillها** | ۳۷ | ۲۶ skill دانشی برای EF Core، minimal API، امنیت API، Docker، تست، احراز هویت، کش و بیشتر، به‌علاوه‌ی ۱۱ skill جریان کاری زیر |
| **slash commandها** | ۱۱ | `/dotnet-init`، `/spec`، `/verify`، `/tdd`، `/scaffold`، `/code-review`، `/build-fix`، `/migrate`، `/de-sloppify`، `/wrap-up` و `/doctor`. `/verify health` و `/verify security` کارنامه‌ی کدبیس و اسکن امنیتی را پوشش می‌دهند |
| **agentها** | ۳ | `code-reviewer` (فقط‌خواندنی)، `build-error-resolver` و `refactor-cleaner` (در یک git worktree ایزوله اجرا می‌شود) |
| **ruleها** | ۸ | قراردادهای سبک کد، معماری، امنیت، تست، عملکرد، مدیریت خطا، بسته‌ها و جریان کار. `/dotnet-init` می‌تواند آنها را در `.claude/rules/` کپی کند تا همیشه بارگذاری شوند |
| **ابزارهای Roslyn MCP** | ۲۴ | ناوبری معنایی کد فقط‌خواندنی. در بنچمارک ۵۵ سؤالی من، دقت از ۶۱ به ۹۲ و تعداد فراخوانی ابزار از ۱۳۷ به ۶۲ رسید |
| **hookها** | ۵ | context جلسه در مخزن‌های .NET، محافظ Bash، format یک بار در هر نوبت، بازیابی بعد از تغییر `.csproj` و محافظ slop |
| **قالب‌های پروژه** | ۷ | قالب‌های آماده‌ی `CLAUDE.md` برای Web API، Modulith، Blazor، Worker Service، Class Library، Console CLI و Desktop App |

این کیت سلسله‌مراتب چهارلایه‌ی همین راهنما را پیاده می‌کند. قالب‌های `CLAUDE.md` لایه‌ی ۱ (context پروژه) را پوشش می‌دهند. ۸ rule لایه‌ی ۲ (رفتار هدفمند) را. ۳۷ skill همراه ۱۱ slash command لایه‌ی ۳ (جریان‌های کاری قابل‌استفاده‌ی مجدد) را. promptهای جلسه‌ی شما لاغر می‌مانند چون کیت context را حمل می‌کند.

### شروع سریع

داخل Claude Code بازارگاه را اضافه کنید و plugin را نصب کنید. سرور Roslyn MCP خودش از طریق `dotnet dnx` شروع می‌شود، پس چیز دیگری برای نصب نیست:

```bash
/plugin marketplace add codewithmukesh/dotnet-agent-kit
/plugin install dotnet-agent-kit
```

یا `/dotnet-init` را داخل Claude Code اجرا کنید تا پروژه‌تان را خودکار تشخیص دهد و یک `CLAUDE.md` سفارشی بسازد.

کیت یک **مشاور معماری** هم دارد که درباره‌ی پروژه‌تان سؤال می‌پرسد (پیچیدگی دامنه، اندازه‌ی تیم، عمر پروژه، الگوهای موجود). برای اپ‌های کسب‌وکاری از modular sliceها شروع می‌کند؛ یک modular monolith ساخته‌شده از vertical sliceها، و وقتی جواب‌هایتان به آن سمت اشاره کند Vertical Slice تک‌پروژه‌ای، Clean Architecture یا DDD را توصیه می‌کند. روی کدبیس موجود، معماری فعلی‌تان را نگه می‌دارد. این همان ماتریس تصمیم این مقاله است، خودکارشده.

کیت رایگان است، مجوز MIT دارد و [در GitHub در دسترس است](https://github.com/codewithmukesh/dotnet-agent-kit).

## رفع اشکال، شکست‌های رایج prompt و راه‌حل‌های آنها

### Claude Code به CLAUDE.md من توجه نمی‌کند

**دلیل**: فایل `CLAUDE.md` در ریشه‌ی پروژه نیست، یا Claude Code از پوشه‌ی دیگری اجرا شده.

**راه‌حل**: همیشه Claude Code را از پوشه‌ای اجرا کنید که `CLAUDE.md` دارد. در ترمینال Claude Code با `ls CLAUDE.md` بررسی کنید. اگر از monorepo استفاده می‌کنید، `CLAUDE.md` را در ریشه‌ی مخزن بگذارید، نه داخل زیرپوشه.

### Claude Code کدی تولید می‌کند که با الگوهای من نمی‌خواند

**دلیل**: در ۲۰۲۶ Claude Code معمولاً قراردادهای شما را خودکار برمی‌دارد. اگر آنها را از دست می‌دهد، `CLAUDE.md` شما بیش از حد لاغر است یا قراردادهایتان در کدبیس ناهمگون‌اند.

**راه‌حل**: قرارداد را صریح در `CLAUDE.md` مستند کنید («vertical slice architecture، یک پوشه برای هر feature، بدون repository pattern»). اگر کدبیس شما الگوهای ناهمگون دارد، Claude Code هر کدام را اول ببیند برمی‌دارد؛ در این صورت فایل مرجع را در prompt نام ببرید: «مثل قرارداد `Features/Products/` عمل کن» تا Claude Code روی مثال درست لنگر بیندازد.

### Claude Code فایل‌هایی را تغییر می‌دهد که نخواستم دست بزند

**دلیل**: محدوده‌ی prompt بیش از حد گسترده است («پروژه را بازنویسی کن») بدون قید.

**راه‌حل**: قید محدوده‌ی صریح اضافه کنید: «فقط فایل‌های `Features/Orders/` را تغییر بده. `Program.cs` و سرویس‌های مشترک را دست نزن.» برای عملیات پرریسک از git worktree استفاده کنید تا تغییرات ناخواسته ایزوله بمانند.

### Claude Code از الگوهای قدیمی .NET استفاده می‌کند

**دلیل**: بدون context نسخه، Claude Code ممکن است به الگوهای قدیمی‌تر برگردد (سازنده‌های صریح، `Startup.cs`، Swagger).

**راه‌حل**: نسخه‌ی .NET را در `CLAUDE.md` و در prompt جلسه مشخص کنید: «این پروژه .NET 10 است. از minimal API، primary constructor و Scalar برای مستندات API استفاده کن.»

### پنجره‌ی context Claude Code در جلسه‌های طولانی پر می‌شود

**دلیل**: گفت‌وگوهای طولانی با خواندن فایل‌های زیاد و بلوک‌های کد بزرگ پنجره‌ی context را مصرف می‌کنند.

**راه‌حل**: بعد از هر کار اصلی `/compact` بزنید. برای کارهای نامرتبط جلسه‌ی جدید شروع کنید. promptها را متمرکز روی یک کار در هر لحظه نگه دارید.

### Claude Code کد درست اما بیش از حد پیچیده تولید می‌کند

**دلیل**: prompt قید ساده‌بودن ندارد.

**راه‌حل**: قید «ساده نگه دار» اضافه کنید: «ساده‌ترین رویکردی را که کار می‌کند به کار ببر. بدون انتزاع مگر اینکه کاربرد دوم روشنی وجود داشته باشد. برای عملیات یک‌باره utility نساز.»

## پرسش‌های متداول

### مهندسی prompt برای Claude Code چیست؟

مهندسی prompt برای Claude Code یعنی نوشتن دستورات دقیقی که محدوده، قیدها و معیارهای راستی‌آزمایی را تعریف می‌کنند تا Claude Code دقیقاً همان چیزی را که خواسته‌اید انجام دهد و همان‌جا بایستد. Claude Code از قبل الگوهای موجود شما را خودکار کشف و تقلید می‌کند، پس اهرم در ۲۰۲۶ دیگر توصیف معماری نیست، بلکه محدود کردن چیزی است که Claude Code اجازه دارد تغییر دهد.

### چطور برای Claude Code در .NET prompt مؤثر بنویسیم؟

با رعایت سه اصل prompt مؤثر بنویسید: الزامات دقیق را مشخص کنید (TTL پنج دقیقه sliding، P99 زیر ۲۰۰ میلی‌ثانیه)، محدوده را محدود کنید (فقط `Features/Orders/` را تغییر بده) و اهداف منفی صریح بگذارید (`Program.cs` را تغییر نده، بسته‌ی جدید اضافه نکن، کد اطراف را بازنویسی نکن). `CLAUDE.md` را با نسخه‌ی .NET، معماری و قراردادهایتان راه بیندازید تا لازم نباشد این context را در هر prompt تکرار کنید.

### تفاوت CLAUDE.md و promptهای جلسه چیست؟

`CLAUDE.md` context ماندگار پروژه را دارد که به هر کار اعمال می‌شود: stack فناوری، تصمیم‌های معماری، قراردادهای کدنویسی و مسیر فایل‌ها. promptهای جلسه دستورات یک‌باره‌ی کار فعلی را دارند. `CLAUDE.md` در هر جلسه‌ی Claude Code خودکار بارگذاری می‌شود، پس دستورات آن را هرگز لازم نیست تکرار کنید. اگر یک چیز را در سه prompt جلسه تایپ کردید، منتقلش کنید به `CLAUDE.md`.

### چه زمانی Plan Mode در برابر prompt مستقیم استفاده کنم؟

برای کارهای کوچک با اطمینان بالا که ۱ تا ۳ فایل را دست می‌زنند prompt مستقیم. وقتی در رویکرد مطمئن نیستید، کار ۵ فایل یا بیشتر را در بر می‌گیرد یا تغییر برگشت‌سخت است Plan Mode. Plan Mode قبل از نوشتن کد رویکرد را می‌سنجد و از تلاش هدررفته در کارهای پیچیده مثل طراحی لایه‌ی کش یا بازسازی معماری جلوگیری می‌کند.

### چطور Claude Code را وادار کنم استانداردهای کدنویسی‌ام را رعایت کند؟

استانداردهای کدنویسی‌تان را به `CLAUDE.md` در ریشه‌ی پروژه و فایل‌های rule در `.claude/rules/` اضافه کنید. مثال: `.claude/rules/ef-core.md` با قواعدی مثل همیشه از متدهای async استفاده کن، همیشه `CancellationToken` پاس بده و برای کوئری‌های خواندنی `AsNoTracking` به کار ببر. Claude Code اینها را در هر جلسه خودکار بارگذاری می‌کند و روی همه‌ی کد تولیدشده اعمال می‌کند.

### بهترین promptهای Claude Code برای توسعه‌دهندگان C# چیست؟

بهترین promptها در ۲۰۲۶ الگوی قیدمحور را دنبال می‌کنند: الزام دقیق را بگو، محدوده را محدود کن و اهداف منفی صریح اضافه کن. مثال: «HybridCache را به GetProductsHandler اضافه کن با TTL پنج دقیقه sliding. در نوشتن‌ها در CreateProductHandler و UpdateProductHandler invalidate کن. Program.cs را جز برای ثبت AddHybridCache در صورت نبودن تغییر نده. بسته‌ی جدیدی جز Microsoft.Extensions.Caching.Hybrid اضافه نکن. کد اطراف را بازنویسی نکن.» این الگو جلوی بیش‌ازحد مشتاق بودن Claude Code را می‌گیرد که حالا شایع‌ترین حالت شکست است.

### چطور جلوی اشتباهات رایج .NET توسط Claude Code را بگیرم؟

قواعد پیشگیرانه به `CLAUDE.md` یا `.claude/rules/` اضافه کنید. قواعد رایج برای .NET: همیشه از متدهای async EF Core استفاده کن، هرگز روی فراخوانی‌های async از `.Result` یا `.Wait` استفاده نکن، همیشه `CancellationToken` پاس بده، برای کوئری‌های خواندنی `AsNoTracking` به کار ببر، از primary constructor استفاده کن و نسخه‌ی مشخص .NET را هدف بگیر (مثلاً .NET 10). این قواعد اشتباهات را قبل از وقوع می‌گیرند.

### آیا Claude Code از راه‌حل‌های بزرگ .NET با چند پروژه پشتیبانی می‌کند؟

بله، Claude Code راه‌حل‌های بزرگ را خوب مدیریت می‌کند، به شرط اینکه ساختار را در `CLAUDE.md` بدهید. چیدمان راه‌حل (کدام پروژه چه کاری می‌کند)، مسیرهای کلیدی فایل‌ها و وابستگی‌های بین پروژه‌ها را مستند کنید. برای راه‌حل‌های خیلی بزرگ از قید محدوده در promptها استفاده کنید تا Claude Code روی پروژه‌های مشخص متمرکز شود. بین کارها از حالت compact استفاده کنید تا مصرف پنجره‌ی context مدیریت شود و برای کار موازی در پروژه‌های مستقل subagent را در نظر بگیرید.

## جمع‌بندی

اینها همه‌ی آنچه درباره‌ی نوشتن prompt مؤثر برای Claude Code در پروژه‌های .NET می‌دانم را پوشش می‌دهد: سلسله‌مراتب چهارلایه، ده الگوی Bad در برابر Better و ماتریس تصمیم. اینها ابزارهایی هستند که مرا از prompt زدن و دعا کردن به نتایج ثابت از بار اول رساندند.

با `CLAUDE.md` شروع کنید. stack فناوری، قراردادها و معماری‌تان را بنویسید. بعد الگوی قیدمحور را روی prompt بعدی‌تان اعمال کنید: محدوده را محدود کنید، اهداف منفی را نام ببرید، معیار راستی‌آزمایی بگذارید. تفاوت را فوراً حس می‌کنید. یا اگر می‌خواهید در چند دقیقه شروع کنید، [.NET Agent Kit](https://github.com/codewithmukesh/dotnet-agent-kit) را بردارید.

برای ادامه‌ی مسیر، این نوشته‌ها را ببینید:

- [آناتومی پوشه‌ی .claude](https://learn.mhkarami97.ir/posts/anatomy_of_the_claude_folder/) برای اینکه بدانید CLAUDE.md و ruleها و skillها کجای ساختار کامل پوشه می‌نشینند
- [مسلط شدن به CLAUDE.md برای .NET](https://learn.mhkarami97.ir/posts/claude_md_mastery_dotnet/) برای قالب‌های آماده و ساختار حافظه
- [skillها در Claude Code](https://learn.mhkarami97.ir/posts/skills_claude_code/) برای تبدیل جریان‌های کاری تکراری به skill
