---
title: promptهای آماده‌ی Claude Code برای توسعه‌دهندگان .NET، کتابخانه‌ی کپی‌پیست
description: یازده prompt آماده‌ی Claude Code برای توسعه‌دهندگان .NET؛ معماری، scaffolding، EF Core، تست، Aspire و ممیزی مدرن‌سازی، همراه با دستورات منفی و guardrailهای لازم
slug: claude_code_prompts_dotnet
categories: [Claude Code, .NET]
tags: [Claude Code, .NET, AI, Prompts, Workflow]
---

این یک کتابخانه‌ی کپی‌پیست از ۱۱ prompt برای Claude Code است که کل جریان کاری توسعه‌ی .NET را پوشش می‌دهد: طوفان فکری، تحقیق درباره‌ی فناوری‌ها، انتخاب معماری، scaffolding، دغدغه‌های عرضی، ماندگاری داده با EF Core، کار روی فیچر، تست‌های واحد، تست‌های integration، Aspire و ممیزی مدرن‌سازی. هر prompt ساختار یکسانی دارد و دستورات منفی صریحی حمل می‌کند، چون گفتن اینکه Claude چه کاری را **نباید** بکند نیمی از کار است.

نظریه‌ی این ماجرا را در [راهنمای مهندسی prompt برای Claude Code](https://learn.mhkarami97.ir/posts/prompt_engineering_claude_code_dotnet/) نوشتم. این مقاله عمل است: خود promptها، که در پروژه‌های واقعی .NET 10 پرداخت شده‌اند و آماده‌اند همین حالا در ترمینال‌تان پیست شوند.

برویم سراغش.

## چرا این promptها دستور منفی دارند؟

**یک prompt تولیدی Claude Code پنج بخش دارد: context (اول چه چیزی خوانده شود)، کار (چه چیزی تولید شود)، محدودیت‌ها (نسخه‌ها و قراردادها)، دستورات منفی (چه کاری انجام نشود) و راستی‌آزمایی (Claude چطور ثابت کند کار کرده).** اگر یکی از اینها جا بیفتد، خروجی کامپایل می‌شود اما مال شما نیست.

دستورات منفی بیشترین کار را می‌کنند و مکانیزمش این است. حالت شکست Claude در کارهای .NET به‌ندرت جهل است؛ **ابتکار** است. اگر مهارش نکنید، سراغ محتمل‌ترین مسیر آماری می‌رود: Swashbuckle به‌جای Scalar، یک لایه‌ی repository روی EF Core، AutoMapper برای مپ‌های دو-پراپرتی، بلوک try/catch در هر اندپوینت. هیچ‌کدام در حالت کلی غلط نیستند؛ برای **کدبیس شما** غلط‌اند. یک خط «Do NOT» مسیر پیش‌فرض را قبل از اینکه Claude واردش شود هرس می‌کند، و این بسیار ارزان‌تر از بازبینی و برگرداندنش بعد از تولید است.

هر prompt پایین با قواعد تمام می‌شود. وقتی آن‌ها را با کد خودتان تطبیق می‌دهید، قواعد را نگه دارید؛ بخشی که بار اصلی را می‌کشد همین‌ها هستند. [بهترین شیوه‌های رسمی Claude Code از Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) هم همین را می‌گویند: دستورات مشخص با هدف و محدودیت روشن، موفقیت تلاش اول را به‌شدت بالا می‌برند.

یک نکته‌ی ظریف، چون توصیه‌هایی می‌بینید که ادعا می‌کنند AI دستورات مثبت را بهتر از منع‌ها رعایت می‌کند. هر دو گروه حق دارند و راه‌حل ساده است: **دستور منفی وقتی بهتر کار می‌کند که هم‌نفسش نسخه‌ی مثبت جایگزین را هم بیاورد.** «Swashbuckle اضافه نکن. فقط Scalar.» منع، مسیر پیش‌فرض را می‌بندد و جایگزین می‌گوید Claude به کجا برود. منع بدون جایگزین، دعوت به بداهه‌سازی است. هر قاعده‌ی این کتابخانه به این شکل جفتی نوشته شده و وقتی prompt خودتان را می‌نویسید همین عادت را نگه دارید.

یک چیز دیگر قبل از کتابخانه: هر چیزی داخل `<angle brackets>` یک placeholder است. پرش کنید. promptی با placeholder خالی در واقع یک prompt مبهم است با چند قدم اضافه.

## مرحله ۱، طوفان فکری برای یک فیچر یا محصول

هر پروژه‌ای که روز اول با عجله وارد کدش شدم، تا هفته‌ی سوم هزینه‌اش را دادم. این prompt مجبورتان می‌کند گفت‌وگو اول اتفاق بیفتد و طبیعتاً با Plan Mode جفت می‌شود، که وقتی در حال فکر کردنید جلوی دست‌زدن Claude به فایل‌ها را می‌گیرد.

```text
I want to build: <one-line description of the feature or app>.

Enter plan mode. Before proposing anything, ask me clarifying
questions about users, scale, existing systems, and constraints. Wait
for my answers. Then give me candidate approaches with honest
tradeoffs and the one you would actually pick.

Rules:
- Do NOT write code or create files in this session.
- Do NOT assume greenfield. Ask what already exists first.
- Do NOT pad the list with approaches you would never recommend.
- Do NOT agree with my framing by default. If a simpler version ships
  80% of the value, argue for it.
```

قاعده‌ی آخر همان چیزی است که حاضر نیستم حذفش کنم. دستیاری که همیشه با شما موافق است یک مهر تأیید است، نه همکار.

## مرحله ۲، تحقیق فناوری بدون پاسخ‌های کهنه

داده‌های آموزشی Claude یک تاریخ قطع دارند. NuGet نه. هر promptی که بپرسد «بهترین کتابخانه برای X چیست» بدون اینکه راستی‌آزمایی را اجبار کند، جواب‌های مطمئنی درباره‌ی نسخه‌های ۶ تا ۱۸ ماه قدیمی به شما می‌دهد.

```text
I need to pick a library for <problem, e.g. background jobs in an
ASP.NET Core API>.

Research the current options using web search, official docs, and
GitHub. For each candidate report: latest stable version, .NET 10
compatibility, license, release cadence over the last 12 months, and
open-issue health. Output a comparison table, then a one-paragraph
recommendation for my context: <team size, hosting, constraints>.

Rules:
- Do NOT quote version numbers or feature claims from memory. Your
  training data is stale by definition. Verify every fact.
- Do NOT list more than 4 candidates. Shortlist like a senior dev.
- Do NOT recommend a package with no release in the past year unless
  it is genuinely feature-complete, and say so if it is.
- If two options are effectively tied, say they are tied. Do NOT
  invent a winner.
```

## مرحله ۳، کدام معماری به این اپ می‌خورد؟

این promptی است که بیشتر توسعه‌دهندگان فکر نوشتنش به ذهنشان نمی‌رسد و ماندگارترین پیامدها را دارد. ترفندش این است که ورودی‌هایی را به Claude بدهید که یک معمار واقعی می‌پرسد و بعد جوابی را که با رفلکس می‌دهد ممنوع کنید.

```text
Help me choose the architecture for a new .NET 10 application.

The app: <one-paragraph description>.
Team: <n> developers, <experience level>.
Deployment: <single server / containers / cloud PaaS>.
Domain: <CRUD-heavy / rich business rules / heavy integrations>.

Compare Vertical Slice Architecture, Clean Architecture, and a Modular
Monolith for THIS app specifically. Score each on: time to first
feature, onboarding cost, testability, and resilience to changing
requirements. End with one recommendation and the folder tree it
implies.

Rules:
- Do NOT evaluate microservices. Out of scope for this decision.
- Do NOT default to Clean Architecture because it is popular. Justify
  every layer you propose against my actual requirements.
- Do NOT propose abstractions for problems I have not described.
- Do NOT write code. Reasoning and structure only.
- If my requirements do not justify the ceremony, say "this is
  overkill" out loud. I want the honest answer, not the impressive one.
```

## مرحله ۴، scaffolding محلول پایه

دروازه‌ی تأیید در قدم اول تمام ماجراست. بازبینی یک درخت پوشه ۳۰ ثانیه می‌برد. بازبینی ۴۰ فایل تولیدشده یک ساعت می‌برد و تا آن موقع چیزهایی را پذیرفته‌اید که نباید.

```text
Scaffold the baseline solution for <AppName> using the architecture we
agreed on: <vertical slice / clean architecture / modular monolith>.

Stack: .NET 10, ASP.NET Core Minimal APIs, EF Core 10, xUnit v3.
Solution format: .slnx. API reference UI: Scalar via AddOpenApi() and
MapScalarApiReference().

Steps:
1. Show me the full folder tree first. STOP and wait for my approval.
2. Create projects with the dotnet CLI, wire references, and enable
   Nullable + TreatWarningsAsErrors in Directory.Build.props.
3. Add exactly one health endpoint. Nothing else.
4. Run dotnet build and show me the output.

Rules:
- Do NOT add Swashbuckle or Swagger UI. Scalar only.
- Do NOT add MediatR, AutoMapper, or a repository layer. Patterns get
  decided per feature, not preinstalled.
- Do NOT create WeatherForecast or any demo entities.
- Do NOT install any package outside the stack above without asking.
```

## مرحله ۵، دغدغه‌های عرضی در یک پاس

مدیریت خطا، لاگ‌گیری و اعتبارسنجی به هر درخواستی دست می‌زنند، پس بلافاصله بعد از scaffolding یک‌بار برای همیشه با promptی که primitiveهای دقیق را نام می‌برد راه‌اندازی‌شان می‌کنم. نسخه‌های مبهم این prompt («مدیریت خطا اضافه کن») همان‌طور که «کاغذدیواری try/catch» می‌سازند.

```text
Set up cross-cutting concerns for this solution. Read the Program file
and folder structure first so everything lands where it belongs.

1. Global exception handling with IExceptionHandler, returning RFC 9457
   ProblemDetails responses.
2. Serilog structured logging: console sink in Development, JSON in
   Production, request logging middleware enabled.
3. FluentValidation wired into the endpoint pipeline, returning 400
   ProblemDetails with field-level errors.
4. When done, throw a test exception from the health endpoint, call it,
   show me the ProblemDetails JSON, then remove the test throw.

Rules:
- Do NOT put try/catch in endpoints or handlers. The exception handler
  owns errors.
- Do NOT swallow exceptions and return 200. Fail loudly.
- Do NOT log request bodies, tokens, or connection strings.
- Do NOT write custom middleware where ASP.NET Core ships a built-in.
```

قدم ۴ الگوی محبوب من در کل این کتابخانه است: کاری کنید Claude ثابت کند سیم‌کشی کار می‌کند و بعد خودش جمعش کند. تقریباً در همه‌ی promptهای راه‌اندازی‌ام همین ترفند را به کار می‌برم. اگر می‌خواهید بفهمید Claude چه چیزی را سیم‌کشی می‌کند، هر کدام از این بلوک‌ها مقاله‌ی جداگانه‌ای دارند: مدیریت خطای سراسری، لاگ‌گیری ساختاریافته با Serilog و FluentValidation.

## مرحله ۶، ماندگاری داده با EF Core

EF Core جایی است که خروجی مهارنشده‌ی AI بیشترین آسیب را می‌زند، چون اشتباه‌ها بی‌صدا هستند. `EnsureCreated` عالی کار می‌کند تا اولین مهاجرت لازم شود. `AsNoTracking` کار می‌کند تا پروفایل کنید. این prompt تله‌ها را از اول ممنوع می‌کند.

```text
Add EF Core 10 persistence to this solution with PostgreSQL.

Read the existing entities and features first. Then:
1. Create the DbContext with one IEntityTypeConfiguration class per
   entity. No giant OnModelCreating.
2. Configure table names, max length on every string column, and
   indexes for the query patterns visible in the code.
3. Add the initial migration and show me the SQL via
   dotnet ef migrations script BEFORE anything touches a database.
4. Wire the connection string through configuration. No literals.

Rules:
- Do NOT use EnsureCreated. Migrations are the only schema path.
- Do NOT enable lazy loading proxies.
- Do NOT return IQueryable from any public method.
- Do NOT omit CancellationToken. Every async EF call accepts one.
- Read-only queries use AsNoTracking unless the handler mutates the
  entity.
```

بازبینی اسکریپت مهاجرت در قدم ۳ برای من بیشتر از هر کد ریویوی دیگری نوع‌های ستون بد را گرفته است. [مستندات مهاجرت مایکروسافت](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/) هم همین عادت «اسکریپت اول» را برای تغییرات production توصیه می‌کند. اگر رفتار کوئری EF Core برایتان مبهم است، این دستورات منفی دقیقاً به این دلیل وجود دارند: `EnsureCreated`، lazy loading و برگرداندن `IQueryable`.

## مرحله ۷، اضافه کردن فیچر به کدبیس موجود

این prompt را بیشتر از همه اجرا می‌کنم، و برای همین اولین promptی بود که به skill تبدیلش کردم (پایین‌تر بیشتر). خطِ بارِ اصلی «اول آخرین پوشه‌ی فیچر را کامل بخوان» است؛ کدبیس خودتان را به مشخصات تبدیل می‌کند.

```text
Add a new feature: <one-line description, e.g. "customers can cancel
an order that has not shipped yet">.

Before writing anything, read the most recent feature folder end to
end - endpoint, handler, validator, tests - and list the conventions
you see. Follow them exactly.

Then implement: request/response contracts, validation, the handler
with the real business rules, endpoint mapping, and DI registration.
Business rules to enforce: <rule 1>, <rule 2>.
Finish with tests that prove each rule.

Rules:
- Do NOT introduce a new pattern, package, or folder convention. Match
  what exists even where you disagree, and list objections at the end.
- Do NOT touch unrelated files. If a refactor is tempting, note it,
  don't do it.
- Do NOT leave business rules as TODO stubs. Implement them.
- Do NOT report done until dotnet build and dotnet test both pass.
```

برای نسخه‌های پرریسک این prompt، مثل بازنویسی‌های بزرگ یا ارتقای فریم‌ورک، آن‌ها را در یک git worktree ایزوله اجرا می‌کنم تا یک جلسه‌ی بد هرگز به کپی کاری اصلی‌ام دست نزند.

## مرحله ۸، تست‌های واحدی که ارزش وقتشان را دارند

از یک AI بخواهید «تست واحد» بنویسد و نمایش پوششی می‌گیرید: ۴۰ تست که ثابت می‌کنند C# هنوز کار می‌کند. دستورات منفی اینجا هستند تا کل آن دسته را بکشند.

```text
Write unit tests for <class or handler>. xUnit v3. Prefer real objects
and hand-rolled fakes; reach for a mocking library only when an
interface genuinely needs it.

Cover: the happy path, every business-rule rejection, and the edge
cases a reviewer would probe - empty collections, boundary values,
cancelled tokens. Name tests Method_Scenario_ExpectedOutcome.

Rules:
- Do NOT test the framework. No tests proving EF Core saves data or
  FluentValidation validates.
- Do NOT assert on log output or private state. Observable behavior
  only.
- Do NOT share mutable state between tests.
- Do NOT write one giant [Fact] with ten asserts. One behavior per
  test.
- If the class is hard to test, STOP and tell me. That is a design
  smell to fix, not a mocking puzzle to solve.
```

## مرحله ۹، تست‌های integration با پایگاه‌داده‌ی واقعی

**پروایدر InMemory در EF Core جایگزین تستی برای پایگاه‌داده‌ی رابطه‌ای نیست؛ تراکنش‌ها، محدودیت‌ها و ترجمه‌ی SQL را کاملاً رد می‌کند.** پس اولین دستور منفی اینجا قابل‌مذاکره نیست. Testcontainers موتور واقعی را در یک کانتینر Docker یک‌بارمصرف به شما می‌دهد.

```text
Set up integration tests for this API using WebApplicationFactory and
Testcontainers for PostgreSQL.

1. One shared collection fixture: starts the Postgres container, runs
   EF Core migrations, exposes a configured HttpClient.
2. Per-test isolation by resetting tables between tests. Do not spin
   up a container per test.
3. Write tests for <endpoint>: the success case, a validation failure
   asserting the ProblemDetails body, and an unauthorized request.
4. Run the suite and show me the summary.

Rules:
- Do NOT use the EF Core InMemory provider. Real database or nothing.
- Do NOT arrange test data through the API under test. Seed through
  the DbContext directly.
- Do NOT assert on status codes alone. Assert response bodies.
- Do NOT leave orphaned containers. The fixture owns the lifecycle.
```

## مرحله ۱۰، سیم‌کشی Aspire

Aspire فایل docker-compose، connection stringهای هاردکد و سند آنبوردینگ «روی ماشین من کار می‌کند» را در یک حرکت جایگزین می‌کند. قاعده‌ی راستی‌آزمایی نسخه اینجا از هر جای دیگری مهم‌تر است: Aspire با سرعت منتشر می‌شود و نسخه‌های کهنه‌ی پکیج شایع‌ترین اشتباه Claude در کار با Aspire است.

```text
Add Aspire orchestration to this solution.

1. Create the AppHost and ServiceDefaults projects. Verify the latest
   stable Aspire package versions on NuGet first - do not trust memory.
2. Move PostgreSQL into the AppHost as a container resource and pass
   it to the API with WithReference. Delete the connection string from
   the appsettings file.
3. Wire ServiceDefaults into the API: OpenTelemetry, health checks,
   service discovery, resilience handlers.
4. Run the AppHost and confirm the dashboard shows a trace for one API
   request that hits the database. Show me evidence.

Rules:
- Do NOT keep the old connection string as a fallback. One source of
  truth.
- Do NOT add Docker Compose or Kubernetes manifests. Aspire owns local
  orchestration.
- Do NOT skip the dashboard verification. "It builds" is not "it
  works".
```

تازه با Aspire آشنا می‌شوید؟ [مستندات رسمی Aspire](https://learn.microsoft.com/en-us/dotnet/aspire/get-started/aspire-overview) مدل آن را پوشش می‌دهد.

## مرحله ۱۱، ممیزی مدرن‌سازی

این را هر سه ماه روی پروژه‌های قدیمی اجرا می‌کنم و همیشه قبل از افزودن یک فیچر بزرگ به کدبیس قدیمی‌تر. محدودیت «فقط گزارش» چیزی است که اجرای ساده‌لوحانه‌اش را امن می‌کند.

```text
Audit this solution against current .NET best practices. Report only.
Change nothing.

Check: target frameworks, output of dotnet list package --outdated
(actually run it), deprecated or abandoned packages, obsolete API
usage, nullable annotation gaps, sync-over-async and missing
CancellationToken, and C# 14 features that would genuinely simplify
existing code.

Output a table: finding, file, risk, effort, recommendation. Then STOP
so I can pick what gets fixed.

Rules:
- Do NOT fix anything in this pass. Report only.
- Do NOT flag style preferences as findings. Working idiomatic code is
  not a defect.
- Do NOT recommend a major version bump without listing its breaking
  changes.
- Do NOT trust training data for "latest" versions. Verify against the
  CLI output and nuget.org.
```

## قاعده‌ای که همه‌چیز را به هم می‌دوزد، prompt تکراری یعنی skill

درس بزرگ‌تری که این کتابخانه بعد از چند هفته استفاده یاد می‌دهد این است: **اگر خودتان را دیدید که یک prompt را برای بار سوم پیست می‌کنید، دیگر prompt نیست، skill شده است.**

skill همان دستورات است که به فایل `SKILL.md` داخل مخزن‌تان منتقل شده، با یک slash command صدا زده می‌شود و همراه کدتان نسخه‌بندی می‌شود. همان prompt اضافه‌کردن فیچر در پروژه‌هایم شد `/feature <description>`. prompt تست واحد شد `/unit-tests <class>`. نسخه‌ی پیست‌شده و نسخه‌ی skill کلمات یکسانی دارند؛ تفاوت این است که skill هرگز drift نمی‌کند، هرگز یک کپی کهنه از یک یادداشت قدیمی پیست نمی‌شود و هر بار که پالایشش کنید در یک جا بهتر می‌شود.

هیوریستیک تبدیل من ساده است. promptهایی که هر پروژه یک بار اجرا می‌شوند در همین کتابخانه می‌مانند: طوفان فکری، انتخاب معماری، scaffolding، راه‌اندازی Aspire. promptهایی که هفتگی اجرا می‌شوند skill می‌شوند: کار روی فیچر، تست واحد، تست integration، ممیزی. تکرار سیگنال است و آستانه‌ی من سه بار است.

این دیگر فقط نظر من نیست. [کتابخانه‌ی رسمی prompt در Claude Code](https://code.claude.com/docs/en/prompt-library) هم با همین دستور تمام می‌شود: وقتی یک prompt برای پروژه‌ی شما کار کرد، با ذخیره‌اش به‌عنوان skill تکرارپذیرش کنید تا کل تیم بتواند آن را به‌صورت slash command اجرا کند.

## نظر من، این کتابخانه کجا واقعاً به کار می‌آید؟

بعد از ماه‌ها اجرای گونه‌های مختلف این promptها روی پروژه‌های واقعی .NET، رتبه‌بندی صادقانه‌ام این است: prompt فیچر (مرحله‌ی ۷) بیشترین ارزش کل را می‌دهد چون بیشترین بار اجرا می‌شود، اما prompt معماری (مرحله‌ی ۳) بیشترین ارزش را به‌ازای هر اجرا دارد. یک گفت‌وگوی خوب درباره‌ی معماری قبل از scaffolding از ده جلسه بازنویسی بعدی بهتر است.

اشتباهی که بیشتر از همه در استفاده از promptهای AI می‌بینم انبار کردنشان در جایی مرده است: یک اپ یادداشت، یک صفحه‌ی wiki، یک چت پین‌شده. promptها کد هستند. یک‌بارمصرف‌ها را در یک `prompts.md` در ریشه‌ی مخزن بگذارید، تکراری‌ها را به skill تبدیل کنید و اجازه دهید مثل بقیه‌ی چیزها از طریق pull request تکامل پیدا کنند.

و یک هشدار: دستورات منفی guardrail هستند، نه تضمین. Claude هر چند وقت یک بار از یکی‌شان رد می‌شود، مخصوصاً در عمق یک جلسه‌ی طولانی وقتی قاعده از توجه اخیر خیلی دور شده. راه‌حلش یک prompt طولانی‌تر نیست؛ انتقال قواعد سخت به فایل حافظه‌ی پروژه است که همیشه بارگذاری می‌شود، کوتاه نگه داشتن promptهای جلسه و بازبینی دیف‌ها مثل PR یک توسعه‌دهنده‌ی junior، چون این سطح اعتمادی است که هر AI تا امروز به دست آورده.

کل کتابخانه در یک نگاه:

| مرحله | هدف prompt | مهم‌ترین دستور منفی |
|-------|-------------|------------------------------------------|
| ۱. طوفان فکری | رویکردهای کاندید + یک پیشنهاد | Do NOT agree with my framing by default |
| ۲. تحقیق فناوری | جدول مقایسه‌ی راستی‌آزمایی‌شده | Do NOT quote versions from memory |
| ۳. معماری | یک پیشنهاد موجه | Do NOT default to Clean Architecture |
| ۴. Scaffold | درخت تأییدشده، بعد پروژه‌ها | Do NOT install packages without asking |
| ۵. عرضی | استثناها، لاگ، اعتبارسنجی | Do NOT put try/catch in endpoints |
| ۶. ماندگاری | DbContext + مهاجرت بازبینی‌شده | Do NOT use EnsureCreated |
| ۷. فیچر | ورتیکال اسلایس هم‌قرارداد | Do NOT introduce new patterns |
| ۸. تست واحد | تست‌های رفتار با نام خوب | Do NOT test the framework |
| ۹. تست integration | پایگاه‌داده‌ی واقعی با Testcontainers | Do NOT use the InMemory provider |
| ۱۰. Aspire | ارکستراسیون + trace راستی‌آزمایی‌شده | Do NOT keep fallback connection strings |
| ۱۱. ممیزی | جدول یافته‌ها، بدون تغییر | Do NOT fix anything in this pass |

## رفع اشکال، وقتی prompt بدرفتاری می‌کند

**Claude پکیجی را نصب کرد که ممنوع کرده بودید.** احتمالاً قواعد در دیوار متن دفن شده بودند. فهرست قواعد را کوتاه نگه دارید (۴ تا ۶ خط) و آخر prompt بگذارید؛ و برای ممنوعیت‌های مطلق با یک قاعده‌ی deny در تنظیمات پشتیبانش کنید تا خود فراخوانی ابزار بلاک شود.

**Claude قراردادهای کدبیس شما را نادیده گرفت.** گفتید چه بسازد اما نگفتید چه چیزی بخواند. خط «اول آخرین پوشه‌ی فیچر را کامل بخوان» از مرحله‌ی ۷ راه‌حل است: هرگز فرض نکنید Claude خودش پیش‌دستی به کاوش می‌کند.

**نسخه‌هایی که استفاده کرد کهنه بودند.** رفتار مورد انتظار است، نه باگ. داده‌های آموزشی همیشه از NuGet عقب‌ترند. هر promptی که به نسخه‌ی پکیج دست می‌زند به دستور صریح «راستی‌آزمایی کن، به حافظه اعتماد نکن» نیاز دارد، مثل مراحل ۲، ۱۰ و ۱۱.

**خروجی برای بازبینی خیلی بزرگ بود.** دروازه‌ی تأیید را رد کردید. یک قدم «پلن را نشانم بده و بایست» قبل از تولید اضافه کنید، همان‌طور که مرحله‌ی ۴ روی درخت پوشه گیت می‌گذارد. بازبینی یک پلن ارزان است، بازبینی ۴۰ فایل گران.

**یک prompt در یک مخزن کار می‌کند و در مخزن دیگری شکست می‌خورد.** آن prompt دارد نبود context پروژه را جبران می‌کند. قواعد پایدار (stack، قراردادها، پکیج‌های ممنوع) را به فایل حافظه‌ی آن مخزن منتقل کنید و prompt جلسه را فقط درباره‌ی کار نگه دارید.

## نکات کلیدی

- هر prompt قابل‌اعتماد Claude Code پنج بخش دارد: context، کار، محدودیت‌ها، دستورات منفی و راستی‌آزمایی.
- دستورات منفی پرکارترین خطوط یک prompt هستند چون حالت شکست Claude ابتکار است، نه جهل؛ چیزهای محبوبی را اضافه می‌کند که نخواسته‌اید.
- راستی‌آزمایی را اجبار کنید: درخت پوشه‌ی بازبینی‌شده، SQL مهاجرت، اجرای موفق تست‌ها، trace داشبورد. «کامپایل می‌شود» یعنی «کار می‌کند» نیست.
- هرگز اجازه ندهید AI نسخه‌ی پکیج را از حافظه نقل کند. هر prompt تحقیق، scaffold و ممیزی به دستور صریح راستی‌آزمایی نیاز دارد.
- بار سوم که یک prompt را پیست کردید، به skill تبدیلش کنید. promptهای یک‌بار-در-پروژه در کتابخانه می‌مانند؛ promptهای هفتگی slash command می‌شوند.

## پرسش‌های متداول

### بهترین promptهای Claude Code برای توسعه‌دهندگان .NET چیست؟

ارزشمندترین promptها به مراحل جریان کار نگاشت می‌شوند: انتخاب معماری، scaffolding محلول، راه‌اندازی دغدغه‌های عرضی، ماندگاری EF Core، پیاده‌سازی فیچر، تست‌های واحد و integration و ممیزی مدرن‌سازی. هر کدام باید context برای خواندن اول، کار صریح، محدودیت نسخه‌ها، دستورات منفی و یک قدم راستی‌آزمایی داشته باشند.

### چرا promptهای Claude Code به دستورات منفی نیاز دارند؟

چون دستیارهای کدنویسی AI به‌طور پیش‌فرض سراغ انتخاب‌های آماری محبوب می‌روند، نه انتخاب‌های پروژه‌ی شما. بدون ممنوعیت صریح، Claude تمایل دارد Swagger، AutoMapper، لایه‌ی repository یا بلوک‌های try/catch اضافه کند که نخواسته‌اید. فهرست کوتاهی از قواعد Do NOT این مسیرها را قبل از تولید هرس می‌کند، نه در مرحله‌ی بازبینی کد.

### چه زمانی باید یک prompt را به skill تبدیل کنم؟

وقتی برای بار سوم پیستش می‌کنید. promptهایی که هر پروژه یک بار اجرا می‌شوند، مثل انتخاب معماری یا scaffolding، می‌توانند در یک کتابخانه‌ی prompt بمانند. promptهایی که هفتگی اجرا می‌شوند، مثل اضافه کردن فیچر یا نوشتن تست، جایش در یک فایل SKILL داخل مخزن است تا نسخه‌بندی شود و با slash command صدا زده شود.

### این promptها با Cursor یا GitHub Copilot هم کار می‌کنند؟

عمدتاً بله. ساختار پنج‌بخشی (context، کار، محدودیت‌ها، دستورات منفی، راستی‌آزمایی) به هر ابزار کدنویسی agentic منتقل می‌شود. تفاوت‌ها در قابلیت‌های خاص ابزار است: Plan Mode، skillها و فایل‌های حافظه مفاهیم Claude Code هستند، پس آن ارجاع‌ها برای دستیارهای دیگر باید تطبیق داده شوند.

### چطور جلوی Claude Code را بگیرم که از پکیج‌های کهنه‌ی NuGet استفاده نکند؟

دستور صریح راستی‌آزمایی نسخه‌ها در برابر nuget.org یا CLI دات‌نت اضافه کنید به‌جای اعتماد به داده‌های آموزشی، و کاری کنید Claude هر جا لازم است `dotnet list package --outdated` را اجرا کند. داده‌های آموزشی مدل همیشه ماه‌ها از فیدهای پکیج عقب‌ترند، پس راستی‌آزمایی باید بخشی از prompt باشد.

### آیا این promptها باید در فایل حافظه‌ی پروژه‌ی من باشند؟

فقط قواعد پایدار و همیشه‌درست، مثل stack، پکیج‌های ممنوع و قراردادها. فایل حافظه در هر جلسه بارگذاری می‌شود، پس دستورات مخصوص یک کار در آن context را هدر می‌دهند. promptهای یک‌بارمصرف کار را در یک کتابخانه نگه دارید و promptهای تکراری را به skillهایی تبدیل کنید که بر اساس نیاز بارگذاری می‌شوند.

### دستورات مثبت بهترند یا منفی؟

هر دو، کنار هم. دستور منفی وقتی بهتر کار می‌کند که در همان نفس جایگزینش را نام ببرد، مثلاً «Swashbuckle اضافه نکن، فقط Scalar». منع، مسیر پیش‌فرض آماری را می‌بندد و نیمه‌ی مثبت می‌گوید مدل به کجا برود. منع بدون جایگزین، دعوت به بداهه‌سازی است.

### آیا Claude Code می‌تواند معماری اپ من را انتخاب کند؟

می‌تواند اگر ورودی‌هایی را به او بدهید که یک معمار می‌پرسد: پیچیدگی دامنه، اندازه‌ی تیم، مدل استقرار و نرخ تغییر انتظاری، پیشنهاد خوبی بدهد. خروجی را یک نظر اول قوی برای به‌چالش‌کشیدن بدانید، نه یک تصمیم. پیامدهای معماری را شما می‌پذیرید، پس تصمیم نهایی با شماست.

## جمع‌بندی

حالا کل کتابخانه را دارید: ۱۱ prompt ساختاریافته که هر مرحله‌ی ساختن یک اپ .NET با Claude Code را پوشش می‌دهند، از اولین گفت‌وگوی طوفان فکری تا ممیزی سه‌ماهه‌ی مدرن‌سازی. پیست کنید، placeholderها را پر کنید، دستورات منفی را نگه دارید و ببینید چقدر کمتر وقت صرف برگرداندن شور و شوق AI می‌کنید.

و قاعده‌ی خروج را یادتان باشد: همین لحظه که یک prompt به کار روتین تبدیل شد، به skill ارتقایش دهید. این‌طور است که یک کتابخانه‌ی prompt از یک سند تبدیل به بخشی از کدبیس می‌شود.

اگر این مطلب برایتان مفید بود، با تیم‌تان به اشتراک بگذارید؛ و اگر مرحله‌ی جریان کاری‌ای می‌شناسید که promptش را جا انداخته‌ام، کامنت بگذارید.
