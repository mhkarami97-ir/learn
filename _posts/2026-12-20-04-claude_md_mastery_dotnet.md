---
title: CLAUDE.md برای توسعه‌دهندگان .NET، راه‌اندازی کامل با قالب‌های آماده
description: ساختار حافظه‌ی Claude Code، auto memory، چارچوب WHAT-WHY-HOW، سینتکس import، همکاری با AGENTS.md و قالب آماده‌ی CLAUDE.md برای پروژه‌های .NET
slug: claude_md_mastery_dotnet
categories: [Claude Code, .NET]
tags: [Claude Code, .NET, CLAUDE.md, AI, Configuration]
---

فایل CLAUDE.md شما همان تفاوت بین این است که Claude Code یک autocomplete شیک باشد یا یک مهندس ارشد که واقعاً کدبیس شما را می‌فهمد.

ماه‌هاست که روی فایل‌های CLAUDE.md خودم در ده‌ها پروژه‌ی .NET کار می‌کنم؛ از APIهای ساده تا سیستم‌های سازمانی چندمستأجری. الگوهایی که امروز مطرح می‌کنم از استفاده‌ی واقعی، مستندات رسمی Anthropic و درس‌هایی می‌آید که از دیدن Claude در حال پیاده‌سازی بی‌نقص یا کامل از دست دادن هدف به دست آمده.

در [آموزش قبلی Claude Code](https://learn.mhkarami97.ir/posts/claude_code_for_beginners/) CLAUDE.md را به‌عنوان راهی برای آشنا کردن Claude با پروژه معرفی کردم. امروز عمیق می‌رویم: ساختار حافظه، قابلیت جدید auto memory، چارچوب WHAT-WHY-HOW، سینتکس import، همکاری با AGENTS.md و مهم‌تر از همه یک **قالب آماده‌ی تولید برای توسعه‌دهندگان .NET** که همین امروز می‌توانید در پروژه‌هایتان کپی کنید. همه‌چیز با مستندات رسمی تا ژوئن ۲۰۲۶ تطبیق داده شده است.

برویم سراغ اصل مطلب.

## CLAUDE.md چیست و چرا مهم است؟

CLAUDE.md یک فایل Markdown ویژه است که بخشی از system prompt Claude می‌شود. هر بار که جلسه‌ی Claude Code را در پوشه‌ای شامل این فایل شروع کنید، محتوایش خودکار به context بارگذاری می‌شود.

آن را مثل نوشتن مستندات آنبوردینگ برای یک هم‌تیمی تازه در نظر بگیرید؛ با این تفاوت که این هم‌تیمی:

- در طول جلسه حافظه‌ی کامل دارد
- دستورات را دقیق رعایت می‌کند
- هرگز از تکرار حرف‌های شما کلافه نمی‌شود
- می‌تواند تا ۱ میلیون token context نگه دارد (روی Fable 5، Opus 5 و Sonnet 5)

**بدون CLAUDE.md**، Claude هر جلسه را کور شروع می‌کند. ساختار پروژه، قراردادهای کدنویسی، الگوهای موردعلاقه یا حتی روش اجرای تست‌ها را نمی‌داند. آخر سر مدام همان context را تکرار می‌کنید.

**با CLAUDE.md خوب‌نوشته**، Claude از همان قدم اول راه می‌افتد. معماری را می‌داند، الگوهای شما را رعایت می‌کند و از اولین prompt هم‌راستا با کدبیس تصمیم می‌گیرد.

> راهنمایی Anthropic در [مستندات رسمی memory](https://code.claude.com/docs/en/memory) صریح است: هرچه دستورات شما مشخص‌تر و مختصرتر باشند، Claude با ثبات بیشتری رعایتشان می‌کند. تیم‌هایی که CLAUDE.md خود را تکرارشونده بهبود می‌دهند نتایج به‌طور چشمگیری بهتری از کسانی می‌گیرند که یک بار می‌نویسند و رهایش می‌کنند.

## ساختار حافظه‌ی Claude Code، context چطور بارگذاری می‌شود

قبل از نوشتن حتی یک خط، باید سیستم حافظه‌ی Claude Code را بفهمید. سلسله‌مراتبی است و دانستن نحوه‌ی کارش کمک می‌کند دستوراتتان را مؤثر سازمان‌دهی کنید.

![ساختار حافظه‌ی Claude Code شامل سطح کاربر، پروژه و ruleها](/assets/img/claude-md-mastery-dotnet/memory-hierarchy.webp)
_ساختار حافظه‌ی Claude Code_

### سطوح حافظه (از گسترده‌ترین تا خاص‌ترین)

فایل‌ها به این ترتیب بارگذاری می‌شوند، از گسترده‌ترین محدوده تا خاص‌ترین؛ پس دستورات پروژه بعد از دستورات کاربر در context ظاهر می‌شوند و یادداشت‌های محلی شخصی شما آخر از همه خوانده می‌شوند:

1. **Policy مدیریت‌شده**؛ دستورات کل سازمان که IT/DevOps مستقر می‌کند (مثلاً `/etc/claude-code/CLAUDE.md` در لینوکس، `C:\Program Files\ClaudeCode\CLAUDE.md` در ویندوز)
2. **حافظه‌ی کاربر**؛ `~/.claude/CLAUDE.md` برای ترجیحات شخصی سراسری
3. **حافظه‌ی پروژه**؛ `./CLAUDE.md` یا `./.claude/CLAUDE.md` در مخزن شما، به‌علاوه‌ی فایل‌های `.claude/rules/`
4. **حافظه‌ی محلی**؛ `./CLAUDE.local.md` برای ترجیحات شخصی مخصوص پروژه

**نکته‌ی کلیدی:** همه‌ی سطوح با هم جمع می‌شوند؛ جای هم را نمی‌گیرند. همه‌چیز در context به هم چسبیده می‌شود و چون فایل‌های خاص‌تر دیرتر بارگذاری می‌شوند، در تعارض عملاً برنده‌اند. یعنی می‌توانید ترجیحات سراسری در پوشه‌ی خانه داشته باشید و برای هر مخزن راهنمای مخصوص پروژه.

### مکان فایل‌ها و هدفشان

| مکان | هدف | در git کامیت شود؟ |
|----------|---------|----------------|
| `./CLAUDE.md` (یا `./.claude/CLAUDE.md`) | دستورات کل پروژه برای تیم | بله |
| `./CLAUDE.local.md` | ترجیحات شخصی شما در پروژه | نه (به .gitignore اضافه کنید) |
| `./.claude/rules/*.md` | ruleهای مخصوص کار یا پوشه | بله |
| `~/.claude/CLAUDE.md` | ترجیحات سراسری در همه‌ی پروژه‌ها | بی‌ربط |
| `~/.claude/rules/*.md` | ruleهای شخصی اعمال‌شده روی هر پروژه | بی‌ربط |

یک جزئیات دیگر که دانستنش مهم است: Claude از هر جایی که اجرایش کنید **به سمت بالا** در درخت پوشه‌ها می‌رود و هر `CLAUDE.md` و `CLAUDE.local.md` را در مسیر بارگذاری می‌کند. فایل‌های زیرپوشه‌های پایین‌تر بر اساس نیاز، وقتی Claude فایل‌های آن پوشه‌ها را می‌خواند، بارگذاری می‌شوند. در یک monorepo یعنی اجرا از `src/ModuleA/` هنوز CLAUDE.md ریشه‌ی مخزن را برمی‌دارد.

### سینتکس import

برای پروژه‌های بزرگ‌تر می‌توانید دستورات را با سینتکس import بین چند فایل تقسیم کنید:

```markdown
# CLAUDE.md

@.claude/rules/architecture.md
@.claude/rules/testing.md
@.claude/rules/api-conventions.md
```

این CLAUDE.md ریشه را تمیز نگه می‌دارد و دستورات تفصیلی را در فایل‌های متمرکز سازمان می‌دهد. فایل‌های importشده می‌توانند بازگشتی فایل‌های دیگر را import کنند، با **حداکثر عمق چهار پرش**. مسیرهای نسبی نسبت به فایل حاوی import حل می‌شوند، نه پوشه‌ی کاری شما.

یک کار importها **نمی‌کنند**: صرفه‌جویی در context. فایل‌های importشده هنگام راه‌اندازی کنار CLAUDE.mdی که به آنها ارجاع داده باز می‌شوند و بارگذاری می‌شوند. از import برای سازمان‌دهی استفاده کنید؛ وقتی می‌خواهید دستورات فقط برای فایل‌های منطبق بارگذاری شوند، از ruleهای محدود به مسیر با frontmatter استفاده کنید.

> **نکته:** از import برای ارجاع به فایل‌های پوشه‌ی خانه برای ترجیحات فردی که نباید کامیت شوند استفاده کنید: `@~/.claude/my-project-instructions.md`. این مسئله‌ی git worktree را هم حل می‌کند؛ یک CLAUDE.local.md که gitignore شده فقط در worktreeی وجود دارد که ساخته‌اید، اما import از پوشه‌ی خانه همه‌جا همراهتان می‌آید. اولین بار که Claude در پروژه‌ای با import خارجی روبه‌رو شود، یک دیالوگ تأیید نشان می‌دهد.

## Auto memory، یادداشت‌های خود Claude در برابر CLAUDE.md شما

این بزرگ‌ترین تغییر سیستم حافظه‌ی Claude Code از زمانی است که اولین نسخه‌ی این راهنما را منتشر کردم. از نسخه‌ی v2.1.59، Claude Code **auto memory** دارد: Claude هنگام کار برای خودش یادداشت می‌نویسد و در شروع هر جلسه بارگذاری‌شان می‌کند؛ بدون نیاز به هیچ تنظیمی.

اینجا تقسیم کار این دو سیستم:

| | فایل‌های CLAUDE.md | Auto memory |
|---|---|---|
| **چه کسی می‌نویسد** | شما | Claude |
| **چه چیزی دارد** | دستورات و قواعد | آموخته‌ها و الگوها |
| **محدوده** | پروژه، کاربر یا سازمان | به‌ازای هر مخزن، مشترک بین worktreeها |
| **بارگذاری در** | هر جلسه، کامل | هر جلسه (۲۰۰ خط اول یا ۲۵ کیلوبایت از ایندکس) |
| **برای چه** | استانداردهای کدنویسی، جریان کار، معماری | عجیب‌وغریب‌های build، بینش‌های دیباگ، ترجیحاتی که Claude کشف می‌کند |

auto memory در `~/.claude/projects/<project>/memory/` زندگی می‌کند. این پوشه یک ایندکس `MEMORY.md` دارد که در شروع جلسه بارگذاری می‌شود، به‌علاوه‌ی فایل‌های موضوعی (مثل `debugging.md` یا `api-conventions.md`) که Claude بر اساس نیاز می‌خواند:

```plaintext
~/.claude/projects/<project>/memory/
├── MEMORY.md          # ایندکس مختصر، در هر جلسه بارگذاری می‌شود
├── debugging.md       # یادداشت‌های تفصیلی الگوهای دیباگ
└── api-conventions.md # تصمیم‌های طراحی API
```

وقتی در رابط «Writing memory» یا «Recalled memory» را می‌بینید، همین سیستم در حال کار است. همه‌چیز Markdown ساده‌ای است که می‌توانید بخوانید، ویرایش یا حذف کنید؛ `/memory` را اجرا کنید تا مرورش کنید.

**این چه چیزی را در استراتژی CLAUDE.md شما عوض می‌کند:** قبل از auto memory، هر اصلاحی که به Claude می‌دادید از دست می‌رفت مگر اینکه دستی در CLAUDE.md می‌نوشتید. حالا Claude خودش آنها را ثبت می‌کند. قاعده‌ی سرانگشتی من:

- **قواعدی که می‌خواهید اعمال شوند** (معماری، قراردادها، جریان کار) → در CLAUDE.md بنویسید
- **کشفیات و اصلاحات** («تست‌های integration نیاز به Docker در حال اجرا دارند») → یک بار به Claude بگویید؛ auto memory نگهش می‌دارد

یک حالت خرابی که دانستنش مهم است چون بی‌صدا اتفاق می‌افتد: فقط ۲۰۰ خط اول یا ۲۵ کیلوبایت `MEMORY.md` در شروع جلسه بارگذاری می‌شود و **هر چیزی بیشتر از آن به‌سادگی دور ریخته می‌شود**. Claude Code حالا بعد از هر نوشتن فایل را می‌سنجد و Claude را به کوتاه کردنش ترغیب می‌کند؛ یک خط برای هر ورودی، جزئیات به فایل‌های موضوعی و ورودی‌های قدیمی ادغام یا حذف می‌شوند؛ و اگر ایندکس از قبل از حد بیشتر باشد خطا برمی‌گرداند. اگر ماه‌ها Claude را روی یک مخزن اجرا کرده‌اید و به نظر می‌رسد چیزی را که قطعاً یاد گرفته فراموش کرده، اولین چیزی که باید چک کنید ایندکس بیش‌ازحد بزرگ است. توجه کنید این محدودیت فقط برای `MEMORY.md` است؛ فایل‌های CLAUDE.md فارغ از طول کامل بارگذاری می‌شوند.

فایل‌هایی که YAML frontmatter دارند هم در هر به‌روزرسانی یک timestamp `modified` می‌گیرند که سیگنال مفیدی است؛ هم برای شما هنگام audit و هم برای Claude وقتی می‌سنجد یادداشتی که در مارس نوشته هنوز معتبر است یا نه.

auto memory به‌طور پیش‌فرض روشن است. برای خاموش کردنش از `/memory` استفاده کنید یا `"autoMemoryEnabled": false` را در تنظیمات بگذارید. محلی ماشین است؛ یادداشت‌ها بین ماشین‌ها یا با هم‌تیمی‌ها همگام نمی‌شوند و دقیقاً برای همین است که قواعد سطح تیم باید در CLAUDE.md کامیت‌شده بمانند.

## چارچوب WHAT-WHY-HOW

Anthropic توصیه می‌کند CLAUDE.md را حول سه لایه سازمان دهید. این چارچوب تضمین می‌کند Claude context کامل دارد بدون حجم بی‌مورد.

### WHAT، stack فناوری و ساختار شما

دقیقاً به Claude بگویید از چه فناوری‌هایی استفاده می‌کنید و پروژه چطور سازمان یافته است.

```markdown
## Tech Stack
- .NET 10, ASP.NET Core Minimal APIs
- Entity Framework Core 10 with PostgreSQL
- Mediator for CQRS pattern (source-generated)
- FluentValidation for request validation
- Scalar for API documentation (OpenAPI)

## Project Structure
- `src/Api/` - Entry point, endpoints, middleware
- `src/Application/` - Commands, queries, handlers, DTOs
- `src/Domain/` - Entities, value objects, domain events
- `src/Infrastructure/` - EF Core, external integrations
- `tests/` - Unit and integration tests
```

### WHY، هدف و تصمیم‌های معماری

دلیل پشت معماری را توضیح دهید. این کمک می‌کند Claude تصمیم‌هایی هم‌راستا با فلسفه‌ی طراحی شما بگیرد.

```markdown
## Architecture Philosophy
We follow Clean Architecture with CQRS separation:
- **Domain** has zero dependencies - pure business logic
- **Application** orchestrates use cases via Mediator handlers
- **Infrastructure** implements interfaces defined in Application
- **Api** is thin - just endpoint definitions and DI wiring

Why CQRS? We need different read/write models for performance.
Why Mediator? Decouples handlers from HTTP layer, enables pipeline behaviors, source-generated for better performance.
```

### HOW، دستورات و قواعد جریان کار

دستوراتی که Claude باید بداند و قواعد جریان کاری که انتظار دارید رعایت کند را مستند کنید.

```markdown
## Commands
- Build: `dotnet build`
- Test: `dotnet test --no-build`
- Run: `dotnet run --project src/Api`
- Migrations: `dotnet ef migrations add <Name> --project src/Infrastructure --startup-project src/Api`

## Workflow Rules
- ALWAYS create a feature branch before making changes
- Run `dotnet test` after every implementation
- Never modify files in `src/Domain/` without explicit approval
- Keep commits atomic - one logical change per commit
```

## چه چیزهایی بنویسیم و چه چیزهایی نه

اینجاست که بیشتر توسعه‌دهندگان اشتباه می‌کنند. یا خیلی کم می‌نویسند (Claude کور کار می‌کند) یا خیلی زیاد (tokenهای context را روی جزئیات بی‌ربط هدر می‌دهند).

### اینها را بنویسید

1. **Stack فناوری و نسخه‌ها**؛ دقیق: «Entity Framework Core 10» نه فقط «EF Core»
2. **ساختار پروژه**؛ نگاشت پوشه‌ها به هدفشان
3. **دستورات رایج**؛ build، test، run، migrations
4. **قراردادهای کدنویسی**؛ نام‌گذاری، الگوها، ترجیحات سبک
5. **الگوهایی که استفاده می‌کنید**؛ Mediator، الگوی Result، CQRS
6. **الگوهایی که استفاده نمی‌کنید**؛ به همان اندازه مهم برای جلوگیری از پیشنهادهای ناخواسته
7. **اصطلاحات دامنه**؛ واژه‌های کسب‌وکاری که به entityهای کد نگاشت می‌شوند
8. **دستورات تست**؛ تست‌ها چطور اجرا می‌شوند، از چه فریم‌ورک‌هایی استفاده می‌کنید
9. **جریان کار مخزن**؛ نام‌گذاری شاخه، قراردادهای commit، فرایند PR

### اینها را ننویسید

1. **Secretها یا اطلاعات ورود**؛ هرگز کلید API، connection string یا رمز در آن نگذارید
2. **قواعد سبک کد که linterها حل می‌کنند**؛ به‌جایش از Prettier/ESLint/dotnet format استفاده کنید
3. **دانش واضح فریم‌ورک**؛ Claude می‌داند ASP.NET Core چطور کار می‌کند
4. **مستندات بیش‌ازحد**؛ به‌جای کپی کردن محتوا لینک بدهید
5. **زمینه‌ی تاریخی**؛ روی وضعیت فعلی تمرکز کنید، نه تاریخچه‌ی پروژه

> **مهم:** هر کلمه در CLAUDE.md context مصرف می‌کند. راهنمایی رسمی Anthropic هدف‌گذاری **زیر ۲۰۰ خط برای هر فایل** است؛ فایل‌های طولانی‌تر context بیشتری می‌خورند و رعایت را کم می‌کنند. ایده‌آل این است که فایل ریشه ۵۰ تا ۱۰۰ خط باشد و جزئیات در ruleهای محدود به مسیر.

یک ترفند صرفه‌جویی token از مستندات: کامنت‌های HTML سطح بلوک (`<!-- مثل این -->`) در CLAUDE.md قبل از رسیدن محتوا به context Claude حذف می‌شوند. از آنها برای یادداشت‌های نگه‌دارنده استفاده کنید که انسان‌ها لازم دارند اما Claude نه.

## قالب کامل CLAUDE.md برای .NET

این قالب آزموده‌شده‌ی من برای پروژه‌های .NET است. آن را با stack و قراردادهای خاص خودتان تطبیق دهید.

```markdown
# CLAUDE.md - [Project Name]

## Overview
[One-sentence description of what this project does]

## Tech Stack
- .NET 10, ASP.NET Core Minimal APIs
- Entity Framework Core 10 with PostgreSQL
- Mediator for CQRS (source-generated, https://github.com/martinothamar/Mediator)
- FluentValidation for request validation
- Scalar for OpenAPI documentation
- xUnit + FluentAssertions for testing

## Project Structure
- `src/Api/` - Endpoints, middleware, DI configuration
- `src/Application/` - Commands, queries, handlers, validators
- `src/Domain/` - Entities, value objects, enums, domain events
- `src/Infrastructure/` - EF Core, external services, repositories
- `tests/UnitTests/` - Domain and application layer tests
- `tests/IntegrationTests/` - API and database tests

## Commands
- Build: `dotnet build`
- Test: `dotnet test`
- Run API: `dotnet run --project src/Api`
- Add Migration: `dotnet ef migrations add <Name> -p src/Infrastructure -s src/Api`
- Update Database: `dotnet ef database update -p src/Infrastructure -s src/Api`
- Format: `dotnet format`

## Architecture Rules
- Domain layer has ZERO external dependencies
- Application layer defines interfaces, Infrastructure implements them
- All database access goes through EF Core DbContext (no repository pattern)
- Use Mediator for all command/query handling
- API layer is thin - endpoint definitions only

## Code Conventions

### Naming
- Commands: `Create[Entity]Command`, `Update[Entity]Command`
- Queries: `Get[Entity]Query`, `List[Entities]Query`
- Handlers: `[Command/Query]Handler`
- DTOs: `[Entity]Dto`, `Create[Entity]Request`

### Patterns We Use
- Primary constructors for DI
- Records for DTOs and commands
- Result<T> pattern for error handling (no exceptions for flow control)
- File-scoped namespaces
- Always pass CancellationToken to async methods

### Patterns We DON'T Use (Never Suggest)
- Repository pattern (use EF Core directly)
- AutoMapper (write explicit mappings)
- Exceptions for business logic errors
- Stored procedures

## Validation
- All request validation in FluentValidation validators
- Validators auto-registered via assembly scanning
- Validation runs in Mediator pipeline behavior

## Testing
- Unit tests: Domain logic and handlers
- Integration tests: Full API endpoint testing with WebApplicationFactory
- Use FluentAssertions for readable assertions
- Test naming: `[Method]_[Scenario]_[ExpectedResult]`

## Git Workflow
- Branch naming: `feature/`, `bugfix/`, `hotfix/`
- Commit format: `type: description` (feat, fix, refactor, test, docs)
- Always create a branch before changes
- Run tests before committing

## Domain Terms
- [Term 1] - [Maps to Entity/Concept]
- [Term 2] - [Maps to Entity/Concept]
```

## سازمان‌دهی CLAUDE.md برای پروژه‌های بزرگ .NET

برای راه‌حل‌های سازمانی با چند تیم یا ماژول، یک CLAUDE.md واحد دست‌وپاگیر می‌شود. از پوشه‌ی `.claude/rules/` برای سازمان‌دهی دستورات استفاده کنید.

### ساختار پوشه

```plaintext
.claude/
├── rules/
│   ├── architecture.md      # قواعد لایه‌ها و وابستگی‌ها
│   ├── api-conventions.md   # الگوهای اندپوینت
│   ├── testing.md           # الگوها و نام‌گذاری تست
│   ├── database.md          # قراردادهای EF Core
│   └── modules/
│       ├── identity.md      # جزئیات ماژول Identity
│       ├── catalog.md       # جزئیات ماژول Catalog
│       └── orders.md        # جزئیات ماژول Orders
```

### ruleهای محدود به مسیر با frontmatter

می‌توانید ruleها را با frontmatter YAML به مسیرهای خاص محدود کنید:

```markdown
---
paths:
  - src/Modules/Identity/**
  - tests/**/Identity*
---

# Identity Module Rules

This module handles authentication and authorization.

## Patterns
- Use ASP.NET Core Identity for user management
- JWT tokens for API authentication
- Refresh token rotation enabled
- Password rules defined in IdentitySettings

## Testing
- Mock IIdentityService for unit tests
- Use test users defined in IdentityTestData
```

## اشتباهات رایج و راه‌های پرهیز از آنها

### اشتباه اول، استفاده از CLAUDE.md به‌عنوان linter

**غلط:**
```markdown
- Use 4 spaces for indentation
- Always add trailing commas
- Maximum line length: 120 characters
```

**درست:** برای قواعد سبک از `.editorconfig` و `dotnet format` استفاده کنید. CLAUDE.md برای context معماری است، نه فرمت‌بندی.

### اشتباه دوم، گذاشتن همه‌چیز از خروجی /init

دستور `/init` با اسکن پروژه یک CLAUDE.md اولیه می‌سازد. اگر از قبل یکی وجود داشته باشد، به‌جای بازنویسی بهبود پیشنهاد می‌دهد. **همیشه خروجی را بازبینی و هرس کنید.** محتوای خودکارساز معمولاً شامل اینهاست:

- توضیحات تکراری
- الگوهای واضح فریم‌ورک
- فهرست‌های طولانی پوشه‌ها

فقط چیزی را نگه دارید که مخصوص پروژه‌ی شماست.

> **نکته:** قبل از اجرای `/init` متغیر محیطی `CLAUDE_CODE_NEW_INIT=1` را تنظیم کنید تا یک جریان تعاملی چندمرحله‌ای بگیرید؛ کدبیس را با subagent کاوش می‌کند، سؤال تکمیلی می‌پرسد و قبل از نوشتن هر چیزی یک پیشنهاد قابل‌بازبینی نشان می‌دهد.

### اشتباه سوم، فراموش کردن به‌روزرسانی

CLAUDE.md باید همراه کدبیس شما تکامل یابد. وقتی:

- کتابخانه‌ی جدیدی اضافه می‌کنید → stack فناوری را به‌روز کنید
- الگوهای معماری را عوض می‌کنید → قواعد را به‌روز کنید
- ماژول‌های جدید اضافه می‌کنید → ruleهای مخصوص ماژول را اضافه کنید

مثل مستندات زنده با آن رفتار کنید، نه راه‌اندازی یک‌باره.

### اشتباه چهارم، تکرار مستندات رسمی

**غلط:**
```markdown
## How Mediator Works
Mediator is a library that implements the mediator pattern...
[500 words explaining Mediator]
```

**درست:**
```markdown
## Mediator Usage
We use Mediator for CQRS. See: https://github.com/martinothamar/Mediator

Our conventions:
- One handler per file
- Handlers in same folder as command/query
- Pipeline behaviors: Validation → Logging → Transaction
```

## نتیجه‌ی واقعی، قبل و بعد

بگذارید تفاوت یک CLAUDE.md خوب را نشان دهم.

### قبل از CLAUDE.md

**Prompt:** «یک اندپوینت جدید برای ساخت محصول اضافه کن»

**پاسخ Claude:** یک کنترلر با الگوی repository می‌سازد، پیکربندی AutoMapper اضافه می‌کند، اعتبارسنجی را در کنترلر می‌گذارد و الگوهای موجود را نادیده می‌گیرد.

**نتیجه:** ۳۰ دقیقه اصلاح فرض‌های Claude برای هم‌راستا شدن با معماری شما.

### بعد از CLAUDE.md

**Prompt:** «یک اندپوینت جدید برای ساخت محصول اضافه کن»

**پاسخ Claude:** یک `CreateProductCommand` با Mediator می‌سازد، validator FluentValidation اضافه می‌کند، الگوهای DTO شما را به کار می‌برد، ساختار پوشه‌هایتان را رعایت می‌کند و حتی اول شاخه را می‌سازد.

**نتیجه:** کدی که کاملاً با کدبیس شما می‌خواند. Merge کنید و بروید.

## مقایسه‌ی CLAUDE.md با ابزارهای دیگر AI

اگر از دستیارهای دیگر برنامه‌نویسی AI می‌آیید، این‌طور CLAUDE.md با فایل‌های context مشابه مقایسه می‌شود.

| ابزار | فایل | تفاوت‌های کلیدی |
|------|------|-----------------|
| **Claude Code** | `CLAUDE.md` | حافظه‌ی سلسله‌مراتبی، سینتکس import، ruleهای محدود به مسیر |
| **Cursor** | `.cursorrules` | منسوخ به نفع پوشه‌ی `.cursor/rules/` |
| **GitHub Copilot** | `.github/copilot-instructions.md` | ruleهای مخصوص مسیر با الگوهای glob |
| **Windsurf** | `.windsurfrules.md` | سند زنده که فعالانه توسط AI اعمال می‌شود |
| **Aider** | `CONVENTIONS.md` | نکات ساده‌ی گلوله‌ای، بارگذاری با `/read` |

**چه چیزی CLAUDE.md را متفاوت می‌کند:**

- **بارگذاری سلسله‌مراتبی**؛ سطوح مدیریت‌شده، کاربر، پروژه و محلی با هم جمع می‌شوند
- **سینتکس import**؛ ارجاع به فایل‌های دیگر با `@path/to/file.md`
- **ruleهای محدود به مسیر**؛ اعمال قواعد روی مسیرهای خاص با frontmatter
- **auto memory**؛ Claude یادداشت‌های خودش را کنار دستورات شما نگه می‌دارد
- **تا ۱ میلیون token context**؛ می‌تواند دستورات تفصیلی‌تر را جا دهد

اگر از `.cursorrules` در Cursor مهاجرت می‌کنید، ساختار مشابه است اما CLAUDE.md سازمان‌دهی پیشرفته‌تری از طریق پوشه‌ی `.claude/rules/` پشتیبانی می‌کند. حتی بهتر: اجرای `/init` در مخزنی که از قبل `.cursorrules`، `.windsurfrules` یا `.devin/rules/` دارد آنها را می‌خواند و بخش‌های مرتبط را در CLAUDE.md تولیدشده ادغام می‌کند.

## CLAUDE.md در برابر AGENTS.md، به هر دو نیاز دارید؟

تا اواسط ۲۰۲۶ خیلی از مخزن‌ها یک `AGENTS.md` دارند؛ استاندارد بین‌ابزاری که دیگر agentهای کدنویسی می‌خوانند. Claude Code `CLAUDE.md` را می‌خواند، نه `AGENTS.md` را. اگر تیم شما هم از Claude Code و هم از agentهای دیگر استفاده می‌کند، دستورات را دوباره ننویسید. یکی را در دیگری import کنید:

```markdown
@AGENTS.md

## Claude Code

Use plan mode for changes under `src/Billing/`.
```

این یک CLAUDE.md کامل است: خط اول همه‌چیز را از AGENTS.md در شروع جلسه وارد می‌کند و هر چیزی پایین‌ترش مخصوص Claude است. هر دو ابزار حالا همان دستورات را از یک منبع حقیقت می‌خوانند.

اگر چیز مخصوص Claude برای اضافه کردن ندارید، symlink هم کار می‌کند:

```bash
ln -s AGENTS.md CLAUDE.md
```

> **هشدار ویندوز:** ساخت symlink به دسترسی Administrator یا Developer Mode نیاز دارد، پس در ویندوز الگوی import با `@AGENTS.md` امن‌تر است.

نظر من: اگر کاملاً روی Claude Code هستید، فقط CLAUDE.md بنویسید. اگر تیم‌تان ابزارها را ترکیب می‌کند، AGENTS.md را پایه‌ی مشترک کنید و CLAUDE.md را یک پوسته‌ی نازک import به‌علاوه‌ی اضافات نگه دارید. کاری که **نباید** بکنید نگه‌داشتن دو فایل قاعده‌ی واگراست؛ همان چیزی است که باعث می‌شود agentها در یک کدبیس از قراردادهای متفاوت پیروی کنند.

## نکات عملی از استفاده‌ی واقعی

بعد از استفاده از Claude Code در ده‌ها پروژه‌ی .NET، این الگوها به‌طور مداوم نتایج را بهتر می‌کنند.

### ۱. ثبت قواعد وسط جلسه بدون قطع جریان کار

وقتی وسط جلسه الگویی کشف کردید که ارزش نگه‌داشتن دارد، لازم نیست ادیتور را باز کنید. فقط به Claude بگویید:

```
Add this to CLAUDE.md: always use Result<T> instead of throwing
exceptions for validation failures.
```

Claude فایل را به‌روز می‌کند بدون اینکه جریان کارتان قطع شود. اگر فقط بگویید «این را به خاطر بسپار» و نام CLAUDE.md را نبرید، Claude آن را در auto memory ذخیره می‌کند؛ که برای کشفیات شخصی خوب است، اما قواعد تیم جایشان فایل کامیت‌شده است. هر وقت خواستید `/memory` را اجرا کنید تا همه‌ی فایل‌های بارگذاری‌شده را ببینید و یکی را در ادیتور باز کنید.

> **توجه:** راهنماهای قدیمی‌تر (از جمله نسخه‌ی قبلی همین مقاله) از فشردن `#` برای افزودن سریع خاطرت می‌گفتند. آن میان‌بر دیگر بخشی از Claude Code نیست؛ پرسیدن مستقیم از Claude یا استفاده از `/memory` جریان کار فعلی است.

### ۲. دستورات «غیرواضح» خود را مستند کنید

هر پروژه‌ای دستوراتی دارد که واضح نیستند. مستندشان کنید:

```markdown
## Non-Obvious Commands
- Reset test DB: `docker-compose down -v && docker-compose up -d db`
- Generate client: `npm run generate-api-client --prefix src/Web`
- Clear Redis: `docker exec redis redis-cli FLUSHALL`
```

### ۳. راه‌حل‌های موقت خطاها را بنویسید

اگر پروژه‌تان مشکلات شناخته‌شده یا راه‌حل موقت دارد، مستندشان کنید:

```markdown
## Known Issues & Workarounds
- EF Core migration fails on Mac M1: Add `--runtime osx-arm64` flag
- Hot reload breaks SignalR: Restart `dotnet watch` after hub changes
- Tests timeout on first run: Run `dotnet build` first to warm up
```

### ۴. به نمونه‌کدهای مرجع ارجاع دهید

به‌جای توضیح الگوها با نثر، به کد موجود اشاره کنید:

```markdown
## Code Examples
- New command implementation: See `src/Application/Products/Commands/CreateProduct/`
- Integration test pattern: See `tests/IntegrationTests/Products/CreateProductTests.cs`
- Endpoint with auth: See `src/Api/Endpoints/Orders/CreateOrderEndpoint.cs`
```

این token کمتری مصرف می‌کند و الگوهای واقعی کدبیس شما را نشان می‌دهد.

### ۵. پوشه‌ی کاری دستورات را مشخص کنید

دستوراتی که باید از پوشه‌ی خاصی اجرا شوند باید بگویند:

```markdown
## Commands
- API tests: `dotnet test` (run from `tests/Api.IntegrationTests/`)
- Generate migrations: `dotnet ef migrations add <Name>` (run from solution root)
- Frontend build: `npm run build` (run from `src/Web/`)
```

### ۶. بدانید چه چیزی از /compact جان سالم به در می‌برد

جلسه‌های طولانی بالاخره فشرده‌سازی context را فعال می‌کنند. مستندات این را تضمین می‌کنند: **CLAUDE.md ریشه‌ی پروژه شما می‌ماند**؛ بعد از `/compact`، Claude آن را از دیسک دوباره می‌خواند و تزریق می‌کند. فایل‌های CLAUDE.md تودرتو در زیرپوشه‌ها فقط وقتی بارگذاری می‌شوند که Claude دفعه‌ی بعد فایل‌های آنجا را لمس کند. دستوراتی که **فقط در گفت‌وگو** داده‌اید از بین رفته‌اند.

قاعده‌ی عملی: اگر دستوری فراتر از کار فعلی مهم است، قبل از طولانی شدن جلسه به CLAUDE.md منتقلش کنید. «Claude یادش رفت یک ساعت پیش چه گفتم» تقریباً همیشه دستوری بوده که فقط در گفت‌وگو مانده و فشرده‌سازی دورش انداخته.

و اگر در monorepo بزرگی کار می‌کنید که فایل‌های CLAUDE.md تیم‌های دیگر context شما را شلوغ می‌کنند، تنظیم `claudeMdExcludes` اجازه می‌دهد از `.claude/settings.local.json` خودتان با الگوی glob نادیده‌شان بگیرید.

## مرجع سریع، چک‌لیست CLAUDE.md

قبل از کامیت کردن CLAUDE.md بررسی کنید:

- [ ] stack فناوری با نسخه‌های مشخص
- [ ] ساختار پروژه با هدف هر پوشه
- [ ] دستورات build، test و run
- [ ] فلسفه‌ی معماری (چرا، نه فقط چه)
- [ ] قراردادهای نام‌گذاری برای الگوها
- [ ] الگوهایی که استفاده می‌کنید و الگوهایی که دوری می‌کنید
- [ ] جریان کار git و نام‌گذاری شاخه
- [ ] اصطلاحات دامنه نگاشت‌شده به کد
- [ ] بدون secret، اطلاعات ورود یا connection string
- [ ] زیر ۲۰۰ خط (برای جزئیات از ruleهای محدود به مسیر استفاده کنید)
- [ ] آزمایش‌شده با یک prompt واقعی برای اطمینان از اثربخشی

## رفع اشکال CLAUDE.md

وقتی CLAUDE.md کار نمی‌کند، تقریباً همیشه یکی از اینهاست.

### Claude دستورات من را رعایت نمی‌کند

اول بررسی کنید فایل واقعاً بارگذاری شده است. برای این کار از `/context` استفاده کنید، نه `/memory`؛ این تمایز مهم است و خیلی‌ها را گیج می‌کند:

- **`/context`** نشان می‌دهد چه چیزی در **این جلسه** بارگذاری شده. فهرست زیر **Memory files** را چک کنید. اگر فایل شما آنجا نیست، Claude واقعاً نمی‌بیندش.
- **`/memory`** **مکان** فایل‌ها را در محدوده‌ی کاربر و پروژه فهرست می‌کند، از جمله فایل‌هایی که هنوز وجود ندارند. ظاهر شدن یک فایل اینجا هیچ چیزی درباره‌ی بارگذاری شدنش ثابت نمی‌کند.

پس ترتیب دیباگ این است: اول `/context` برای تأیید بارگذاری، بعد `/memory` برای باز کردن و ویرایش هر چیزی که نیاز به اصلاح دارد.

اگر فایل بارگذاری شده، مشکل معمولاً کیفیت دستور است: قواعد مبهم («کد تمیز بنویس») نادیده گرفته می‌شوند، قواعد مشخص («تورفتگی ۲ فاصله»، «قبل از کامیت `dotnet test` را اجرا کن») رعایت می‌شوند. دستورات متناقض بین فایل‌ها را هم چک کنید؛ وقتی دو قاعده تناقض دارند، Claude خودسرانه یکی را انتخاب می‌کند.

برای موارد سرسخت، hookی هست که دقیقاً می‌گوید کدام فایل‌های دستور چه زمانی و چرا بارگذاری شدند:

```json
{
  "hooks": {
    "InstructionsLoaded": [
      { "hooks": [{ "type": "command", "command": "cat >> ~/claude-instructions.log" }] }
    ]
  }
}
```

این ابزار دیباگ ruleهای محدود به مسیر و فایل‌های بارگذاری‌شده‌ی تنبل در زیرپوشه‌هاست، جایی که «آیا این قاعده فعال شد؟» در غیر این صورت حدس زدن است.

### CLAUDE.md من خیلی بزرگ شده

هدف زیر ۲۰۰ خط است. بیشتر از آن، هر جلسه context خرج می‌کنید و رعایت **بدتر** می‌شود، نه بهتر؛ بخش غیرشهودی ماجرا همین است. CLAUDE.md حجیم، کامل نیست.

لازم نیست دستی هرسش کنید. `/doctor` حالا برای CLAUDE.md کامیت‌شده برش‌ها را پیشنهاد می‌دهد و هیوریستیکش همان است که باید باشد: محتوایی را حذف می‌کند که Claude با خواندن کدبیس می‌تواند استنتاج کند (چیدمان پوشه‌ها، فهرست وابستگی‌ها، مرور معماری) و چیزهایی را نگه می‌دارد که نمی‌تواند استنباط کند، مثل دام‌ها، دلایل و قراردادهایی که با پیش‌فرض‌های ابزار فرق دارند.

این هیوریستیک ارزش دارد که درونی‌اش کنید حتی اگر هرگز دستور را اجرا نکنید. **اگر Claude با خواندن سه فایل می‌تواند یادش بگیرد، جای CLAUDE.md نیست.** ساختار راه‌حل شما قابل‌کشف است. دلیلی که در ماژول Orders از MediatR دست کشیدید نه.

توجه کنید تقسیم به importهای `@path` فایل را سازمان می‌دهد اما **context را کم نمی‌کند**؛ فایل‌های importشده هنوز هنگام راه‌اندازی بارگذاری می‌شوند. فقط ruleهای محدود به مسیر واقعاً چیزی را که هر جلسه بارگذاری می‌شود کم می‌کنند.

### بعد از جلسه‌های طولانی دستورات ناپدید می‌شوند

فشرده‌سازی دورشان انداخته. CLAUDE.md ریشه‌ی پروژه از `/compact` جان سالم به در می‌برد، اما دستورات فقط‌گفت‌وگویی نه. هر چیز مهمی را به فایل منتقل کنید.

### importهای من بارگذاری نمی‌شوند

سه دلیل رایج: مسیر غلط است (مسیرهای نسبی نسبت به فایل حاوی import حل می‌شوند، نه پوشه‌ی کاری شما)، از حد بازگشت چهار پرش گذر کرده‌اید، یا در مقطعی دیالوگ تأیید import خارجی را رد کرده‌اید که در آن صورت importها غیرفعال می‌مانند.

### یک قاعده فقط گاهی اعمال می‌شود

اگر rule محدود به مسیر است، این طراحی است؛ وقتی فعال می‌شود که Claude **فایل‌های منطبق با الگو را می‌خواند**، نه در هر استفاده از ابزار. اگر قاعده‌ای لازم دارید که در هر جلسه فعال باشد، frontmatter `paths:` را حذف کنید تا بدون شرط بارگذاری شود.

### قواعد CLAUDE.md باید همیشه اعمال شوند، بدون استثنا

CLAUDE.md context است، نه اجبار. Claude آن را راهنمایی قوی در نظر می‌گیرد، اما تضمینی برای رعایت سخت نیست. برای قواعدی که باید فارغ از تصمیم Claude برقرار بمانند (مثل «هرگز به main push نکن»)، از یک [hook از نوع PreToolUse](https://code.claude.com/docs/en/hooks) یا ورودی `permissions.deny` در [settings](https://code.claude.com/docs/en/settings) استفاده کنید؛ آنها توسط خود کلاینت اعمال می‌شوند.

## جمع‌بندی

- **CLAUDE.md دستوراتی است که شما می‌نویسید؛ auto memory آموخته‌هایی است که Claude می‌نویسد.** از هر دو استفاده کنید: قواعد کامیت‌شده برای تیم، auto memory برای کشفیات شخصی.
- **هدف زیر ۲۰۰ خط برای هر فایل.** فایل‌های طولانی‌تر رعایت را کم می‌کنند. جزئیات را به ruleهای محدود به مسیر در `.claude/rules/` منتقل کنید تا فقط وقتی لازم‌اند بارگذاری شوند.
- **سلسله‌مراتب مدیریت‌شده → کاربر → پروژه → محلی است**، همه با هم جمع می‌شوند. فایل‌های خاص‌تر دیرتر بارگذاری می‌شوند و عملاً برنده‌اند.
- **از قبل AGENTS.md دارید؟ importش کنید.** CLAUDE.mdی که فقط `@AGENTS.md` به‌علاوه‌ی اضافات مخصوص Claude دارد یک منبع حقیقت بین ابزارها نگه می‌دارد.
- **CLAUDE.md راهنمایی می‌کند؛ hookها و settings اجبار می‌کنند.** هر چیزی که هرگز نباید اتفاق بیفتد جای آن permissions یا hookهاست، نه Markdown.

## پرسش‌های متداول

### CLAUDE.md چیست؟

CLAUDE.md یک فایل Markdown ویژه است که بخشی از system prompt Claude Code می‌شود. وقتی جلسه‌ی Claude Code را در پوشه‌ای شامل این فایل شروع کنید، محتوایش خودکار به context بارگذاری می‌شود. مثل مستندات آنبوردینگ عمل می‌کند که ساختار پروژه، قراردادهای کدنویسی، stack فناوری و قواعد جریان کار را به Claude می‌گوید.

### CLAUDE.md را کجا بگذارم؟

فایل اصلی CLAUDE.md را در ریشه‌ی مخزن بگذارید. برای ترجیحات شخصی که نباید کامیت شوند از `CLAUDE.local.md` استفاده کنید (به `.gitignore` اضافه کنید). برای ترجیحات سراسری در همه‌ی پروژه‌ها از `~/.claude/CLAUDE.md` استفاده کنید. برای قواعد مخصوص کار، فایل‌هایی در پوشه‌ی `.claude/rules/` بسازید.

### CLAUDE.md چقدر طولانی باشد؟

راهنمایی رسمی Anthropic این است که هر CLAUDE.md زیر ۲۰۰ خط باشد؛ فایل‌های طولانی‌تر context بیشتری مصرف می‌کنند و قابلیت اطمینان پیروی Claude را کم می‌کنند. ایده‌آل این است که فایل ریشه ۵۰ تا ۱۰۰ خط باشد و دستورات تفصیلی به ruleهای محدود به مسیر در `.claude/rules/` منتقل شوند که فقط وقتی Claude با فایل‌های منطبق کار می‌کند بارگذاری می‌شوند.

### چه چیزهایی در CLAUDE.md بنویسم؟

stack فناوری با نسخه‌های مشخص، ساختار پروژه با هدف پوشه‌ها، دستورات رایج (build، test، run)، قراردادهای کدنویسی، تصمیم‌های معماری با دلیل، الگوهایی که استفاده می‌کنید و الگوهایی که صریحاً دوری می‌کنید، قواعد جریان کار git و اصطلاحات دامنه. هرگز secret یا connection string، قواعد سبکی که linterها حل می‌کنند، یا دانش فریم‌ورکی که Claude از قبل دارد را نگذارید.

### چطور فایل‌های دیگر را در CLAUDE.md import کنم؟

با سینتکس `@` فایل‌های Markdown دیگر را import کنید: `@.claude/rules/architecture.md`. فایل‌های importشده می‌توانند بازگشتی فایل‌های دیگر را import کنند، با حداکثر عمق چهار پرش. توجه کنید importها برای سازمان‌دهی مفیدند اما اندازه‌ی context را کم نمی‌کنند؛ فایل‌های importشده هنوز کامل در شروع جلسه بارگذاری می‌شوند.

### auto memory در Claude Code چیست؟

auto memory (از نسخه‌ی v2.1.59) اجازه می‌دهد Claude هنگام کار برای خودش یادداشت بنویسد؛ دستورات build، بینش‌های دیباگ و ترجیحاتی که اصلاحش کرده‌اید. یادداشت‌ها در پوشه‌ی خانه زیر `.claude/projects` به‌صورت Markdown ساده ذخیره می‌شوند، با ایندکس `MEMORY.md` که در شروع هر جلسه بارگذاری می‌شود. به‌طور پیش‌فرض روشن است و مکمل CLAUDE.md است: شما قواعد را می‌نویسید، Claude آموخته‌ها را.

### تفاوت CLAUDE.md و AGENTS.md چیست؟

AGENTS.md یک استاندارد بین‌ابزاری است که agentهای مختلف کدنویسی می‌خوانند، در حالی که Claude Code `CLAUDE.md` را می‌خواند. اگر مخزن شما هر دو را دارد، از تکرار پرهیز کنید و CLAUDE.md را وادارید AGENTS.md را با سینتکس `@AGENTS.md` import کند و دستورات مخصوص Claude را پایین import اضافه کنید. symlink هم در macOS و Linux کار می‌کند.

### چطور وسط جلسه CLAUDE.md را به‌روز کنم؟

مستقیم از Claude بخواهید: بگویید «این را به CLAUDE.md اضافه کن» و قانون را بگویید؛ Claude فایل را بدون قطع جریان کارتان به‌روز می‌کند. می‌توانید `/memory` را هم اجرا کنید تا همه‌ی فایل‌های حافظه‌ی بارگذاری‌شده را ببینید و یکی را در ادیتور باز کنید. میان‌بر قدیمی افزودن سریع با `#` از اوایل ۲۰۲۶ دیگر وجود ندارد.

## فراتر از CLAUDE.md، skillها و subagentها

CLAUDE.md به Claude می‌گوید **پروژه‌ی شما چیست** و **چطور کار می‌کنید**. اما برای بیشترین بهره‌وری می‌خواهید آن را با دو قابلیت قدرتمند ترکیب کنید:

### skillهای سفارشی

[skillها](https://code.claude.com/docs/en/skills) دستورات قابل‌استفاده‌ی مجددی مثل `/pr`، `/review` و `/migrate` هستند که جریان‌های کاری تیم شما را به promptهای قابل‌اجرا تبدیل می‌کنند. هر کدام یک فایل `SKILL.md` در `.claude/skills/<name>/` است و برخلاف محتوای CLAUDE.md، بدنه‌ی skill فقط وقتی اجرا می‌شود بارگذاری می‌شود؛ پس رویه‌های طولانی تا وقتی لازم نشوند هزینه‌ای ندارند. وقتی skill را اجرا می‌کنید، context CLAUDE.md شما از قبل بارگذاری شده، پس قراردادهای کدنویسی، قواعد معماری و ساختار پروژه در هر اجرای skill اثر می‌گذارند.

این همان قاعده‌ی سرانگشتی است برای اینکه چه چیزی کجا برود: اگر بخشی از CLAUDE.md به یک **رویه‌ی** چندمرحله‌ای تبدیل شده نه یک واقعیت، به skill منتقلش کنید. CLAUDE.md واقعیت‌ها و قواعد را نگه می‌دارد؛ skillها جریان‌های کاری را.

برای مثال، یک skill `/pr` در پروژه‌ای با Clean Architecture توضیحات PR را طوری می‌سازد که ساختار لایه‌های شما را ارجاع می‌دهد، handlerهای Mediator درگیر را نام می‌برد و قراردادهای commit شما را رعایت می‌کند؛ همه چون اول CLAUDE.md شما را می‌خواند.

### subagentها

وقتی Claude با کارهای پیچیده و چندفایلی روبه‌رو می‌شود، [subagent](https://code.claude.com/docs/en/sub-agents)هایی می‌سازد؛ کارگرهای تخصصی که بخش‌های مختلف مسئله را موازی و هرکدام با پنجره‌ی context ایزوله‌ی خودشان انجام می‌دهند. CLAUDE.md پروژه‌ی شما برای آنها هم بارگذاری می‌شود، یعنی همه بدون تکرار شما معماری را می‌فهمند. subagentها این روزها حتی می‌توانند auto memory خودشان را داشته باشند.

یک CLAUDE.md خوب‌نوشته تفاوت بین subagentهایی است که در کدبیس شما سکته می‌کنند و subagentهایی که مثل مهندسان ارشد تیم در آن می‌روند.

> **خط آخر:** CLAUDE.md بنیاد است. skillها و subagentها ضریب‌افزاهایی هستند که روی آن بنیاد ساخته می‌شوند. اول CLAUDE.md را مسلط شوید، بعد با skillها و agentها بالا بروید.

## قدم بعدی

CLAUDE.md یک فایل در سیستمی بزرگ‌تر است. وقتی مال خود را درست کردید، اینها قدم‌های طبیعی بعدی‌اند:

اگر توسعه‌ی نرم‌افزار با کمک AI را جدی می‌گیرید، مسلط شدن به CLAUDE.md بالاترین بازده سرمایه‌گذاری‌ای است که می‌توانید بکنید. Claude را از یک AI عمومی به هم‌تیمی تبدیل می‌کند که واقعاً کدبیس شما را می‌فهمد.

- آناتومی پوشه‌ی `.claude`، ruleها، skillها، agentها، hookها و تنظیمات و اینکه CLAUDE.md کجای ساختار کامل پوشه می‌نشیند
- بیست نکته‌ی پیشرفته‌ی Claude Code، الگوهای جریان کار از یک سال استفاده‌ی روزانه
- آموزش Claude Code برای شروع، نصب، Plan Mode و مبانی توسعه با AI
- مهندسی prompt برای Claude Code، نحوه‌ی نوشتن درخواست‌ها برای نتیجه‌ی درست از بار اول
- promptهای آماده‌ی Claude Code برای توسعه‌دهندگان .NET، یازده prompt برای معماری، scaffolding، EF Core و تست
- الگوی CQRS در ASP.NET Core
- Clean Architecture در ASP.NET Core، الگویی که بنیان قالب‌های CLAUDE.md من است

---

شما چه الگوهایی در فایل‌های CLAUDE.md خودتان مفید یافته‌اید؟ نکاتتان را در کامنت‌ها بنویسید؛ همیشه مشتاقم قالب‌هایم را بر اساس آنچه برای دیگران کار می‌کند بهبود دهم.
