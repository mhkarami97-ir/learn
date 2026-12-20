---
title: آناتومی پوشه‌ی .claude و هر فایلی که داخلش است
description: راهنمای کامل فایل‌ها و پوشه‌های .claude در Claude Code شامل CLAUDE.md، rules، skills، agents، docs، settings.json و پوشه‌ی سراسری ~/.claude با مثال‌های .NET
slug: anatomy_of_the_claude_folder
categories: [Claude Code, .NET]
tags: [Claude Code, .NET, AI, Skills, Configuration]
---

بیشتر کاربران Claude Code می‌دانند پوشه‌ی `.claude` وجود دارد. دیده‌اند که در ریشه‌ی پروژه‌شان ظاهر می‌شود. بعضی‌ها حتی بازش کرده‌اند. اما بعد از ماه‌ها ساختن با Claude Code این را دیده‌ام: تقریباً هیچ‌کس واقعاً نمی‌داند هر فایل داخلش چه کاری می‌کند، کی بارگذاری می‌شود یا این قطعات چطور کنار هم می‌نشینند.

این یک فرصت از دست رفته است. پوشه‌ی `.claude` مرکز کنترل رفتار Claude در پروژه‌ی شماست. دستورات شما، جریان‌های کاری سفارشی‌تان، قواعد دسترسی‌تان و حتی حافظه‌ی Claude بین جلسه‌ها را نگه می‌دارد. فاصله‌ی بین راه‌اندازی یک تازه‌کار (یک `CLAUDE.md` بیست‌خطی) و یک پروژه‌ی خوب‌پیکربندی‌شده عظیم است و این فاصله مستقیماً به این ترجمه می‌شود که Claude چقدر برای تیم شما مفید باشد.

در این مقاله، هر فایل و پوشه‌ی داخل `.claude/` را قدم‌به‌قدم مرور می‌کنم، توضیح می‌دهم هر کدام کی بارگذاری می‌شود و چطور با هم تعامل دارند، و مثال‌های عملی نشان می‌دهم که می‌توانید برای پروژه‌های .NET خودتان تطبیق دهید. بدون جعبه‌ی سیاه. بدون حدس. فقط یک نقشه‌ی روشن از اینکه چه چیزی کجا می‌رود و چرا.

پوشه‌ی `.claude` پنج زیرسیستم متمایز را کنترل می‌کند: **دستورات** (`CLAUDE.md` و rules)، **جریان‌های کاری** (skillها و commandها)، **متخصص‌ها** (agentها)، **دسترسی‌ها** (`settings.json`) و **حافظه** (پوشه‌ی سراسری `~/.claude/`). وقتی بفهمید این قطعات چطور کنار هم می‌نشینند، پیکربندی Claude دیگر شبیه حدس زدن نمی‌شود.

**پیش‌نیاز:** این راهنما فرض می‌کند Claude Code را نصب کرده‌اید و حداقل یک جلسه اجرا کرده‌اید. اگر نه، اول با راهنمای شروع Claude Code شروع کنید و بعد به اینجا برگردید.

برویم سراغش.

## تصویر کامل، داخل .claude/ چه خبر است؟

قبل از ورود به هر بخش، ساختار کامل این است. هر پروژه‌ای به همه‌ی اینها نیاز ندارد، اما یک راه‌اندازی بالغ `.claude` این‌طور به نظر می‌رسد:

```plaintext
your-project/
├── CLAUDE.md                    # دستورات تیم (کامیت می‌شود)
├── .mcp.json                    # پیکربندی سرور MCP (کامیت می‌شود)
├── .worktreeinclude             # فایل‌هایی که به worktreeهای جدید کپی می‌شوند
│
└── .claude/
    ├── settings.json            # دسترسی‌ها + پیکربندی (کامیت می‌شود)
    ├── settings.local.json      # بازنویسی‌های شخصی دسترسی (gitignore می‌شود)
    │
    ├── rules/                   # فایل‌های دستور مدولار
    │   ├── dotnet-conventions.md # همیشه بارگذاری می‌شود
    │   ├── ef-core.md           # محدود به مسیر DbContext/Migrations
    │   └── api-design.md        # محدود به مسیر کنترلرهای API
    │
    ├── skills/                  # جریان‌های کاری قابل‌استفاده‌ی مجدد
    │   ├── code-review/
    │   │   └── SKILL.md
    │   └── fix-issue/
    │       └── SKILL.md
    │
    ├── agents/                  # شخصیت‌های subagent تخصصی
    │   ├── code-reviewer.md
    │   └── security-auditor.md
    │
    ├── workflows/               # اسکریپت‌های هماهنگی چند-agent
    ├── output-styles/           # شخصیت‌های جایگزین پاسخ
    ├── agent-memory/            # حافظه‌ی پایدار هر subagent
    │   └── code-reviewer/
    │       └── MEMORY.md
    │
    ├── docs/                    # اسناد مرجع مشترک
    │   ├── architecture.md
    │   └── coding-standards.md
    │
    └── worktrees/               # جلسه‌های ایزوله‌ی git worktree

~/.claude/                       # سراسری (شخصی، همه‌ی پروژه‌ها)
├── CLAUDE.md                    # دستورات سراسری شما
├── settings.json                # تنظیمات سراسری شما
├── keybindings.json             # میان‌برهای صفحه‌کلید سفارشی
├── themes/                      # تم‌های رنگی سفارشی
├── rules/                       # قواعد شخصی (همه‌ی پروژه‌ها)
├── skills/                      # skillهای شخصی (همه‌ی پروژه‌ها)
├── agents/                      # agentهای شخصی (همه‌ی پروژه‌ها)
├── workflows/                   # اسکریپت‌های جریان کار شخصی
├── output-styles/               # سبک‌های پاسخ شخصی
└── projects/                    # تاریخچه‌ی جلسه + auto-memory
    └── <project>/memory/
        ├── MEMORY.md            # ایندکس، هر جلسه بارگذاری می‌شود
        └── debugging.md         # فایل موضوعی، بر اساس نیاز خوانده می‌شود
```

فایل‌های زیادی است. یکی‌یکی بازشان می‌کنیم.

چهار مورد از اینها بعد از اولین انتشار این راهنما اضافه شدند، پس ارزش دارد همان اول نامشان را ببریم، حتی اگر بیشتر راه‌اندازی‌ها روز اول به آنها نیاز نداشته باشند:

| مسیر | برای چه کاری است |
|---|---|
| `.claude/workflows/` | اسکریپت‌هایی که بسیاری از sub-agentها را به‌صورت قطعی هماهنگ می‌کنند؛ حلقه‌ها، fan-out و مراحل راستی‌آزمایی، به‌جای اینکه هماهنگی را به مدل بسپارند |
| `.claude/agent-memory/<name>/` | حافظه‌ی پایدار برای یک subagent خاص، جدا از auto memory گفت‌وگوی اصلی شما. بازبینی که عجایب این مخزن را بین جلسه‌ها به یاد می‌آورد |
| `.claude/output-styles/` | شخصیت پاسخ Claude را بدون دست زدن به دستورات عوض می‌کند. برای سبک حالت آموزش که همراه توضیح پیش می‌رود مفید است |
| `.worktreeinclude` | در ریشه‌ی پروژه می‌نشیند و فایل‌های gitignored را فهرست می‌کند که باید باز هم به worktree جدید کپی شوند. نمونه‌ی واضح در .NET یک `appsettings.Development.json` محلی است که worktree تازه در غیر این صورت ندارد |

`~/.claude/keybindings.json` و `~/.claude/themes/` فایل‌های مخصوص ماشین شخصی‌اند: میان‌برهای سفارشی و پالت‌های رنگی که می‌توانید با `/theme` بسازید یا داخل یک plugin منتشر کنید.

## دو پوشه، نه یکی

قبل از هر چیز باید بدانید **دو** پوشه‌ی `.claude` وجود دارد، نه یکی.

**سطح پروژه** (`.claude/` در ریشه‌ی مخزن): پیکربندی تیم را نگه می‌دارد. آن را در git کامیت می‌کنید. همه‌ی اعضای تیم همان قواعد، همان skillها و همان سیاست‌های دسترسی را می‌گیرند.

**سراسری** (`~/.claude/` در پوشه‌ی خانه): ترجیحات شخصی و وضعیت محلی ماشین شما را نگه می‌دارد. تاریخچه‌ی جلسه، auto-memory و تنظیمات سراسری که روی هر پروژه‌ای که کار می‌کنید اعمال می‌شود.

این تمایز مهم است چون تعیین می‌کند چه چیزی مشترک می‌شود و چه چیزی شخصی می‌ماند. استانداردهای کدنویسی تیم شما در پوشه‌ی پروژه می‌رود. ترجیح شخصی شما برای پیام‌های خطای پرجزئیات در پوشه‌ی سراسری.

ترتیب کامل اولویت، از بالاترین به پایین‌ترین:

| اولویت | منبع | مکان |
|----------|--------|----------|
| ۱ (بالاترین) | policy مدیریت‌شده | سطح سیستم (تنظیم IT) |
| ۲ | آرگومان‌های CLI | فلگ‌های خط فرمان |
| ۳ | بازنویسی‌های محلی | `.claude/settings.local.json` |
| ۴ | تنظیمات پروژه | `.claude/settings.json` |
| ۵ (پایین‌ترین) | تنظیمات کاربر | `~/.claude/settings.json` |

وقتی دو تنظیم تعارض دارند، منبع با اولویت بالاتر برنده است. یعنی تیم شما می‌تواند پیش‌فرض‌های پروژه را تعیین کند، اما هر توسعه‌دهنده می‌تواند محلی بازنویسی‌شان کند بدون اینکه روی بقیه اثر بگذارد.

## CLAUDE.md، پربازده‌ترین فایل

این مهم‌ترین فایل کل سیستم است. وقتی جلسه‌ی Claude Code را شروع می‌کنید، اولین چیزی که می‌خواند `CLAUDE.md` است. محتوای آن را مستقیم در system prompt بارگذاری می‌کند و برای کل گفت‌وگو در نظر دارد.

ساده بگویم: هر چه در CLAUDE.md بنویسید، Claude رعایت می‌کند. اگر به Claude بگویید همیشه تست‌ها را قبل از پیاده‌سازی بنویسد، می‌نویسد. اگر بگویید «هرگز برای مدیریت خطا از `Console.WriteLine` استفاده نکن، همیشه از انتزاع `ILogger` استفاده کن»، هر بار همین را رعایت می‌کند.

قبلاً [تحلیل کاملی از CLAUDE.md](https://learn.mhkarami97.ir/posts/claude_md_mastery_dotnet/) نوشته‌ام، پس این بخش را روی آنچه در بافت پوشه‌ی بزرگ‌تر `.claude` لازم است متمرکز می‌کنم.

### CLAUDE.md کجا می‌تواند باشد

Claude Code از پوشه‌ی کاری فعلی **درخت پوشه‌ها را به سمت بالا** طی می‌کند و هر `CLAUDE.md` را که پیدا کند بارگذاری می‌کند:

| مکان | محدوده | مشترک؟ |
|----------|-------|---------|
| `./CLAUDE.md` (ریشه‌ی پروژه) | دستورات تیم | از طریق git |
| `./.claude/CLAUDE.md` (داخل پوشه) | مکان جایگزین | از طریق git |
| `./CLAUDE.local.md` | ترجیحات شخصی پروژه | فقط شما (gitignored) |
| `~/.claude/CLAUDE.md` | شخصی، همه‌ی پروژه‌ها | فقط شما |
| مسیر policy مدیریت‌شده | کل سازمان | همه‌ی کاربران |

اگر در `src/Api/Handlers/` کار می‌کنید و در آن زیرپوشه `CLAUDE.md` وجود دارد، Claude آن را **بر اساس نیاز** وقتی فایل‌های آنجا را می‌خواند بارگذاری می‌کند. فایل‌های CLAUDE.md پوشه‌های والد در راه‌اندازی بارگذاری می‌شوند. یعنی می‌توانید در یک monorepo دستورات مخصوص هر پوشه را داشته باشید بدون اینکه فایل ریشه شلوغ شود.

### یک CLAUDE.md خوب چه شکلی است

نمونه‌ی عملی CLAUDE.md برای یک پروژه‌ی .NET API:

```markdown
# Acme API

ASP.NET Core 10 Web API with Clean Architecture.

## Commands

dotnet build src/Acme.sln          # Build
dotnet test tests/Acme.Tests/      # Run tests (xUnit)
dotnet format src/Acme.sln         # Format code
dotnet ef database update           # Apply migrations

## Architecture

- Clean Architecture: Api → Application → Domain → Infrastructure
- Minimal APIs with endpoint classes in `src/Api/Endpoints/`
- MediatR for CQRS: commands in Application/Commands/, queries in Application/Queries/
- EF Core 10 with PostgreSQL

## Key Paths

| What | Where |
|------|-------|
| Endpoints | `src/Api/Endpoints/` |
| Domain entities | `src/Domain/Entities/` |
| EF migrations | `src/Infrastructure/Persistence/Migrations/` |
| Integration tests | `tests/Acme.IntegrationTests/` |

## Conventions

- Use Scalar for API docs (not Swagger)
- Return `Results<Ok<T>, NotFound, ValidationProblem>` from endpoints
- All handlers take `CancellationToken` as last parameter
- Use FluentValidation for request validation
- Never expose stack traces to the client

## Watch Out For

- Tests use a real PostgreSQL via Testcontainers, not mocks
- Strict TypeScript in the React frontend: no unused imports
- The `src/Shared/` project is referenced by both Api and Workers - changes there affect both
```

حدود ۳۵ خط است. به Claude همه‌چیز لازم را می‌دهد که بدون روشن‌سازی مدام به‌طور مؤثر در این کدبیس کار کند. به ساختار توجه کنید: **دستورات، معماری، مسیرها، قراردادها، هشدارها**. این ۹۵ درصد آنچه Claude لازم است بداند را پوشش می‌دهد.

### چه چیزهایی در CLAUDE.md ننویسیم

- هر چیزی که linter یا formatter از قبل حلش می‌کند (تورفتگی، ترتیب import)
- مستندات کامل که می‌توانید به‌جایش لینک بدهید
- پاراگراف‌های طولانی توضیح تئوری
- قطعه‌کدها (جای آنها skillها یا docs است)

### اندازه و اثربخشی

**هدف زیر ۲۰۰ خط.** فایل‌های طولانی‌تر از این، context زیادی مصرف می‌کنند و رعایت دستورات توسط Claude واقعاً افت می‌کند. اگر شلوغ می‌شود، این نشانه‌ی آن است که دستورات را به فایل‌های `.claude/rules/` منتقل کنید.

یک چیز دیگر که دانستنش می‌ارزد: CLAUDE.md **از فشرده‌سازی جان سالم به در می‌برد**. وقتی `/compact` می‌زنید یا Claude خودکار فشرده می‌کند، `CLAUDE.md` را دوباره از دیسک می‌خواند. دستوراتی که فقط در گفت‌وگو می‌دهید بعد از فشرده‌سازی از دست می‌روند، اما دستورات CLAUDE.md می‌مانند. این CLAUDE.md را قابل‌اعتمادترین راه دادن دستورات دائمی به Claude می‌کند.

### بازنویسی‌های شخصی با @import

گاهی ترجیحی دارید که مخصوص شماست، نه کل تیم. مثلاً می‌خواهید Claude از test runner دیگری استفاده کند یا در جلسه‌های دیباگ خروجی پرجزئیات‌تر را دوست دارید.

روش پیشنهادی این است که از `~/.claude/CLAUDE.md` برای ترجیحات شخصی که در همه‌ی پروژه‌ها اعمال می‌شود استفاده کنید، یا با سینتکس `@import` یک فایل شخصی را وارد کنید:

```markdown
# In your project CLAUDE.md
@~/.claude/my-dotnet-preferences.md
```

سینتکس `@import` مسیرهای نسبی و مطلق را پشتیبانی می‌کند و حداکثر عمق **۵ پرش** import بازگشتی دارد. اولین برخورد با import خارجی برای امنیت یک دیالوگ تأیید باز می‌کند.

این بازنویسی‌های شخصی شما را تمیز و جدا از پیکربندی تیم نگه می‌دارد.

## پوشه‌ی rules/، دستورات مدولار و محدود به مسیر

`CLAUDE.md` برای پروژه‌های کوچک عالی است. اما وقتی دستوراتتان از ۲۰۰ خط بیشتر شد، یا چند نفر از اعضای تیم باید بخش‌های مختلف را نگه دارند، به مدولار بودن نیاز دارید. این همان کاری است که `.claude/rules/` ارائه می‌دهد.

هر فایل Markdown داخل `.claude/rules/` همراه CLAUDE.md شما بارگذاری می‌شود. به‌جای یک فایل غول‌آسا، دستورات را بر اساس نگرانی تقسیم می‌کنید:

```plaintext
.claude/rules/
├── code-style.md        # قراردادهای C#، الگوهای نام‌گذاری
├── testing.md           # الزامات تست، قواعد mock
├── api-conventions.md   # استانداردهای REST، شکل پاسخ‌ها
└── security.md          # الگوهای احراز هویت، مدیریت secret
```

هر فایل متمرکز و به‌روزرسانی‌اش آسان می‌ماند. عضو تیمی که مالک قراردادهای API است `api-conventions.md` را ویرایش می‌کند. کسی که مالک استانداردهای تست است `testing.md` را. هیچ‌کس روی کار دیگری قدم نمی‌گذارد.

Claude Code فایل‌ها را **بازگشتی** کشف می‌کند، پس می‌توانید در زیرپوشه‌ها هم سازمان‌دهی کنید:

```plaintext
.claude/rules/
├── backend/
│   ├── ef-core.md
│   └── api-design.md
└── frontend/
    ├── react-conventions.md
    └── testing.md
```

### ruleهای بدون محدوده‌ی مسیر (همیشه بارگذاری می‌شوند)

ruleهایی که frontmatter ندارند در هر جلسه هنگام راه‌اندازی بارگذاری می‌شوند. اینها برای دستوراتی هستند که Claude فارغ از اینکه کدام فایل را ویرایش می‌کند لازم دارد:

```markdown
# .NET Conventions

## General

- Target .NET 10 for all new code
- Use file-scoped namespaces everywhere
- Primary constructors for dependency injection
- Records for DTOs and value objects
- `async/await` with CancellationToken on every async method

## Naming

- Interfaces prefixed with `I` (IUserRepository, IEmailService)
- Async methods suffixed with `Async` (GetUserAsync, SendEmailAsync)
- Private fields prefixed with `_` (_logger, _repository)

## Error Handling

- Use Result<T> pattern, never throw for expected failures
- Global exception handler in middleware for unexpected errors
- Never expose internal exception details to API consumers
```

این در هر جلسه بارگذاری می‌شود چون این قراردادها به هر فایل C# پروژه مربوط‌اند.

### ruleهای محدود به مسیر (بر اساس نیاز بارگذاری می‌شوند)

اینجا جایی است که ruleها قدرتمند می‌شوند. یک بلوک frontmatter با `paths` اضافه کنید و rule فقط وقتی فعال می‌شود که Claude با فایل‌های منطبق کار می‌کند:

```markdown
---
paths:
  - "src/Infrastructure/Persistence/**/*.cs"
  - "**/*DbContext*.cs"
  - "**/Migrations/**"
---

# EF Core Rules

- Always use `HasMaxLength()` on string properties - never rely on defaults
- Add an index for every foreign key column
- Use `ValueConverter` for enum-to-string mapping in the database
- Migration names must be descriptive: `AddUserEmailIndex` not `Migration_001`
- Always include a `Down()` method that reverses the migration
- Run `dotnet ef migrations script` to verify SQL before applying
```

این rule فقط وقتی بارگذاری می‌شود که Claude در حال ویرایش فایل‌های مرتبط با EF Core است. وقتی روی کامپوننت‌های React یا اندپوینت‌های API کار می‌کند، این قواعد دیتابیس context مصرف نمی‌کنند. وقتی فایل migration باز می‌کند، خودکار فعال می‌شوند.

الگوهای glob از سینتکس استاندارد پشتیبانی می‌کنند:

| الگو | منطبق با |
|---------|---------|
| `**/*.ts` | همه‌ی فایل‌های TypeScript در هر جایی |
| `src/Api/**/*.cs` | فایل‌های C# فقط زیر `src/Api/` |
| `*.md` | فایل‌های Markdown فقط در ریشه‌ی پروژه |
| `src/**/*.{ts,tsx}` | گسترش آکولادی برای چند پسوند |
| `**/*DbContext*.cs` | هر فایلی که بنیان‌گذارش «DbContext» دارد |

مثال دیگر: قواعد طراحی API که فقط هنگام ویرایش کد اندپوینت بارگذاری می‌شوند:

```markdown
---
paths:
  - "src/Api/Endpoints/**/*.cs"
  - "src/Api/Controllers/**/*.cs"
---

# API Design Rules

- All endpoints return `Results<Ok<T>, NotFound, ValidationProblem>`
- Use typed results, never `IResult` directly
- Group endpoints by feature: `Endpoints/Users/`, `Endpoints/Orders/`
- Every POST/PUT endpoint has a FluentValidation validator
- Response DTOs live next to their endpoint, not in a shared folder
- Use `[ProducesResponseType]` attributes for Scalar documentation
```

### چه زمانی از CLAUDE.md جدا کنیم

قاعده‌ی سرانگشتی من: اگر بخشی از CLAUDE.md بیشتر از ۱۵ تا ۲۰ خط است و به یک نگرانی خاص (تست، طراحی API، فرمت) مربوط می‌شود، آن را به فایل rule ببرید. اگر فقط به انواع خاصی از فایل مربوط است، محدوده‌ی مسیر اضافه کنید.

برای پروژه‌های .NET یک تقسیم‌بندی عملی این‌طور است:

```plaintext
.claude/rules/
├── dotnet-conventions.md          # بدون paths - همیشه بارگذاری می‌شود
├── ef-core.md                     # paths: ["**/*DbContext*.cs", "**/Migrations/**"]
├── api-conventions.md             # paths: ["src/Api/**/*.cs"]
├── test-standards.md              # paths: ["tests/**/*.cs"]
└── docker.md                      # paths: ["**/Dockerfile*", "docker-compose*.yml"]
```

### ruleهای سطح کاربر

ruleهای شخصی در `~/.claude/rules/` روی هر پروژه‌ای اعمال می‌شوند. **قبل از** ruleهای پروژه بارگذاری می‌شوند و در تعارض، ruleهای پروژه اولویت بالاتر دارند. جای خوبی برای ترجیحات کدنویسی شخصی است که همه‌جا می‌خواهید.

## پوشه‌ی skills/، جایی که جدی می‌شود

اگر CLAUDE.md دفترچه‌ی راهنما باشد، skillها موتور خودکارسازی‌اند. هر skill یک جریان کاری قابل‌استفاده‌ی مجدد است که Claude می‌تواند با یک slash command صدا بزند یا بر اساس گفت‌وگوی شما خودکار فعالش کند.

قبلاً [تحلیل کاملی از skillها](https://learn.mhkarami97.ir/posts/skills_claude_code/) نوشته‌ام. اینجا روی این تمرکز می‌کنم که skillها چطور در اکوسیستم بزرگ‌تر `.claude` جا می‌گیرند و مثال‌های عملی می‌دهم.

### تفاوت skillها با ruleها

این تمایز حیاتی است و خیلی‌ها را گیج می‌کند:

| | ruleها | skillها |
|---|---|---|
| **کی بارگذاری می‌شوند** | هنگام راه‌اندازی (یا با دسترسی به فایل برای محدود به مسیر) | بر اساس نیاز، وقتی فراخوانی شوند |
| **چطور فراخوانی می‌شوند** | خودکار؛ Claude بی‌صدا می‌خواندشان | `/skill-name` یا دعوت خودکار توسط Claude |
| **هدف** | دستورات غیرفعال («همیشه X کن») | جریان‌های کاری فعال («این توالی قدم‌ها را انجام بده») |
| **اندازه** | کوتاه (۱۰ تا ۵۰ خط) | بلند (۵۰ تا ۳۰۰ خط) |
| **هزینه‌ی context** | همیشه context مصرف می‌کند | فقط وقتی فعال است |

ruleها به Claude می‌گویند **چطور رفتار کند**. skillها می‌گویند **چه کاری انجام دهد**.

### قالب SKILL.md

هر skill در زیرپوشه‌ی خودش زندگی می‌کند با یک فایل `SKILL.md` به‌عنوان نقطه‌ی ورود:

```plaintext
.claude/skills/
├── code-review/
│   └── SKILL.md       # نقطه‌ی ورود لازم
├── fix-issue/
│   └── SKILL.md
└── deploy/
    ├── SKILL.md
    └── templates/
        └── release-notes.md    # فایل پشتیبان
```

skillها می‌توانند فایل‌های پشتیبان را کنار SKILL.md جمع کنند. با سینتکس `@` داخل skill به آنها ارجاع دهید: `@templates/release-notes.md` هنگام اجرای skill محتوای قالب را وارد می‌کند.

SKILL.md از frontmatter YAML برای پیکربندی رفتار استفاده می‌کند:

```yaml
---
name: code-review
description: Review the current branch for bugs, security issues, and code
  quality. Use when the user asks to review code, check a PR, or audit changes.
allowed-tools: Read Grep Glob Bash
argument-hint: [branch-name]
---

# /code-review - Code Review

Review all changes on the current branch against main.

## Workflow

### Step 1: Get the Diff
!`git diff main...HEAD --stat`

### Step 2: Read Changed Files
Read every modified file in full. Don't just look at the diff - understand
the surrounding context.

### Step 3: Check Against Standards
Read `.claude/docs/coding-standards.md` for the team's quality bar.

### Step 4: Report
For each file, report:
- **Bugs**: Logic errors, null reference risks, race conditions
- **Security**: Injection risks, auth gaps, exposed secrets
- **Quality**: Naming, complexity, missing error handling
- **Tests**: Is the change covered? What test cases are missing?

Rate overall: APPROVE, REQUEST CHANGES, or NEEDS DISCUSSION.
```

### مرجع فیلدهای frontmatter

فهرست کامل فیلدهایی که می‌توانید در frontmatter SKILL.md استفاده کنید:

| فیلد | چه کاری می‌کند | مثال |
|-------|-------------|---------|
| `name` | نام slash command (حداکثر ۶۴ کاراکتر) | `code-review` می‌شود `/code-review` |
| `description` | کی Claude این skill را خودکار فراخوانی کند | «برای بازبینی کیفیت کد استفاده کن» |
| `allowed-tools` | ابزارهایی که بدون پرسیدن اجازه اجرا می‌شوند (رشته‌ی جداشده با فاصله یا فهرست YAML) | `Read Grep Glob` |
| `model` | بازنویسی مدل برای این skill | `sonnet` (ارزان‌تر برای کارهای ساده) |
| `argument-hint` | راهنمای تکمیل خودکار در منوی slash | `[branch-name]` |
| `context` | روی `fork` بگذارید تا در context ایزوله‌ی subagent اجرا شود | `fork` |
| `agent` | نوع subagent وقتی `context: fork` است | `Explore`، `Plan` یا agent سفارشی |
| `effort` | بازنویسی سطح effort | `high`، `low` |
| `disable-model-invocation` | جلوی فراخوانی خودکار توسط Claude را می‌گیرد | `true` |
| `user-invocable` | از منوی `/` پنهان می‌شود (فقط دانش پس‌زمینه) | `false` |
| `hooks` | hookهای چرخه‌ی حیات محدود به این skill | (مستندات hookها) |

فیلد `description` مخصوصاً مهم است. Claude در شروع جلسه همه‌ی توضیحات skillها را می‌خواند و از آنها برای تصمیم‌گیری درباره‌ی فراخوانی خودکار استفاده می‌کند. اگر توضیحتان مبهم باشد، Claude skill را در زمان اشتباه صدا می‌زند. اگر مشخص باشد، درست می‌زند. نوشتن خوب این توضیحات خودش یک هنر است؛ الگوهایش را در [مهندسی prompt برای Claude Code](https://learn.mhkarami97.ir/posts/prompt_engineering_claude_code_dotnet/) گفته‌ام.

### تزریق shell با !backticks

سینتکس `` !`command` `` دستورات shell را **قبل از** رسیدن محتوای skill به Claude اجرا می‌کند و خروجی را تزریق می‌کند. این پیش‌پردازش است، نه چیزی که Claude اجرا کند:

```markdown
## Current PR Context

- Changed files: !`git diff main...HEAD --name-only`
- Test results: !`dotnet test --no-build --verbosity quiet 2>&1 | tail -5`
- Branch: !`git branch --show-current`
```

وقتی skill را فراخوانی می‌کنید، Claude خروجی واقعی آن دستورات را می‌بیند، نه خود دستورات را. این skillها را پویا و آگاه از context می‌کند.

### جایگزینی رشته‌ها

| متغیر | توضیح |
|----------|-------------|
| `$ARGUMENTS` | همه‌ی آرگومان‌های داده‌شده هنگام فراخوانی |
| `$ARGUMENTS[0]` یا `$0` | اولین آرگومان بر اساس ایندکس صفر |
| `${CLAUDE_SESSION_ID}` | شناسه‌ی جلسه‌ی فعلی |
| `${CLAUDE_SKILL_DIR}` | پوشه‌ی حاوی فایل SKILL.md |

یک skill که با `/fix-issue 234` فراخوانی شود، `$ARGUMENTS` را با `234` جایگزین می‌کند.

### ساخت skillی که داده‌ها را زنجیره می‌کند

مثال کاربردی‌تر: skillی که یک issue گیت‌هاب را بررسی و اصلاح می‌کند:

```markdown
---
name: fix-issue
description: Investigate and fix a GitHub issue. Use when the user mentions
  an issue number or asks to fix a bug from GitHub.
argument-hint: [issue-number]
allowed-tools: Read Edit Write Grep Glob Bash
---

# /fix-issue - Investigate and Fix a GitHub Issue

## Step 1: Understand the Issue

!`gh issue view $ARGUMENTS --json title,body,labels,comments`

## Step 2: Reproduce

Based on the issue description, identify the failing behavior.
Run the relevant test suite to see if there's already a failing test:

dotnet test --filter "Category=Integration" --verbosity normal

## Step 3: Find the Root Cause

Trace the issue through the codebase. Don't just fix the symptom -
understand why it's happening.

## Step 4: Fix and Test

1. Implement the fix with minimal changes
2. Write a test that would have caught this issue
3. Run the full test suite to check for regressions
4. Verify the fix against the original issue description

## Step 5: Summary

Report what you found, what you changed, and what test you added.
```

این skill زنجیره‌ای کار می‌کند: issue گیت‌هاب را می‌گیرد، به بازتولیدش کمک می‌کند، ریشه‌ی مشکل را پیدا می‌کند و اصلاحش می‌کند. هر قدم روی قدم قبلی ساخته می‌شود. این قدرت skillهاست؛ فقط prompt نیستند، جریان‌های کاری چندمرحله‌ای‌اند.

### فراخوانی خودکار در برابر دستی

skillها دو راه فراخوانی دارند:

| چطور | چه اتفاقی می‌افتد |
|-----|-------------|
| **دستی** | تایپ می‌کنید `/fix-issue 234` |
| **خودکار** | می‌گویید «می‌شود issue 234 در گیت‌هاب را نگاه کنی؟» و Claude توضیحات skillها را می‌خواند، با قصد شما تطبیق می‌دهد و `/fix-issue` را خودکار صدا می‌زند |

می‌توانید این رفتار را کنترل کنید:

| frontmatter | کاربر فراخوانی | Claude فراخوانی | کی استفاده |
|-------------|-------------|----------------|-------------|
| (پیش‌فرض) | بله | بله | بیشتر skillها |
| `disable-model-invocation: true` | بله | نه | عملیات مخرب یا گران |
| `user-invocable: false` | نه | بله | skillهای دانش پس‌زمینه |

از `disable-model-invocation: true` برای skillهای deploy و هر چیزی که منابع production را تغییر می‌دهد استفاده می‌کنم. می‌خواهم در فراخوانی آنها عمدی باشم.

### بودجه‌ی context skillها

توضیحات skillها حدود **۱ درصد پنجره‌ی context** را مصرف می‌کنند (با سقف **۸٬۰۰۰ کاراکتر**) و هر توضیح جداگانه در فهرست به **۲۵۰ کاراکتر** محدود می‌شود، فارغ از بودجه. اگر skillهای زیادی با توضیحات بلند دارید، توضیحات کوتاه می‌شوند تا جا شوند و این می‌تواند کلیدواژه‌هایی را که Claude برای تطبیق درخواست لازم دارد حذف کند. برای بررسی `/context` اجرا کنید. کاربرد اصلی را در ۲۵۰ کاراکتر اول بگذارید و روی skillهای کم‌استفاده `disable-model-invocation: true` بگذارید تا کاملاً از context Claude حذف شوند. برای بالا بردن بودجه، متغیر محیطی `SLASH_COMMAND_TOOL_CHAR_BUDGET` را تنظیم کنید.

### skillها کجا زندگی می‌کنند

| مکان | نمایش به‌صورت | اولویت |
|----------|---------|----------|
| `.claude/skills/deploy/SKILL.md` | `/deploy` | سطح پروژه |
| `~/.claude/skills/standup/SKILL.md` | `/standup` | شخصی، همه‌ی پروژه‌ها |

skillهای شخصی در `~/.claude/skills/` در همه‌ی پروژه‌هایتان در دسترس‌اند. نامزدهای خوب: تولیدکننده‌ی پیام commit بر اساس قرارداد شما، کمک‌کننده‌ی standup روزانه یا اسکن سریع امنیتی.

## پوشه‌ی commands/، پیش‌درآمد skillها

قبل از وجود skillها، پوشه‌ی `commands/` راه ساخت slash command سفارشی بود. هر فایل Markdown که در `.claude/commands/` می‌انداختید یک command می‌ساخت.

فایلی با نام `review.md` دستور `/project:review` را می‌سازد. فایلی با نام `fix-issue.md` دستور `/project:fix-issue` را. نام فایل نام command است.

نمونه‌ی ساده:

```markdown
---
description: Quick health check of the project
---

## Build Status
!`dotnet build --verbosity quiet 2>&1 | tail -3`

## Test Results
!`dotnet test --no-build --verbosity quiet 2>&1 | tail -5`

## Pending Migrations
!`dotnet ef migrations list --no-build 2>&1 | grep "(Pending)"`

Summarize the project health: build status, test results, and any
pending migrations that need to be applied.
```

### command در برابر skill، واقعیت

**commandها در سیستم skillها ادغام شده‌اند.** فایل `.claude/commands/deploy.md` و skill در `.claude/skills/deploy/SKILL.md` هر دو دستور `/deploy` را می‌سازند و یکسان کار می‌کنند. فایل‌های command موجود هنوز کار می‌کنند، اما اگر skill و command هم‌نام باشند، **skill اولویت دارد**.

بعد از استفاده از هر دو، اینها را یاد گرفته‌ام:

| از **command** استفاده کن وقتی... | از **skill** استفاده کن وقتی... |
|--------------------------|------------------------|
| یک prompt تک‌فایلی است | به فایل‌های پشتیبان کنارش نیاز دارد |
| همیشه دستی فراخوانی‌اش می‌کنید | Claude باید بر اساس context خودکار صدایش بزند |
| ساده است (کمتر از ۵۰ خط) | جریان کاری چندمرحله‌ای است (۵۰ تا ۳۰۰ خط) |
| محدودیت ابزار خاصی لازم ندارد | می‌خواهید محدود کنید کدام ابزارها در دسترس باشند |

اگر از صفر شروع می‌کنید، **فقط از skillها استفاده کنید**. ذاتاً توانمندترند. commandها ساده‌تر ساخته می‌شوند (تک‌فایل، بدون نیاز به پوشه)، اما این تقریباً تنها مزیتشان است.

### commandهای شخصی در برابر پروژه

| مکان | نمایش به‌صورت | مشترک؟ |
|----------|---------|---------|
| `.claude/commands/review.md` | `/project:review` | از طریق git |
| `~/.claude/commands/standup.md` | `/user:standup` | فقط شما |

## پوشه‌ی agents/، شخصیت‌های subagent تخصصی

وقتی کاری به‌قدری پیچیده است که از یک متخصص اختصاصی سود می‌برد، یک شخصیت subagent در `.claude/agents/` تعریف می‌کنید. هر agent یک فایل Markdown با system prompt، دسترسی ابزار و ترجیح مدل خودش است.

```plaintext
.claude/agents/
├── code-reviewer.md
├── security-auditor.md
└── documentation-writer.md
```

یک فایل agent واقعی این‌طور است:

```markdown
---
name: security-auditor
description: Security specialist. Use PROACTIVELY when reviewing code for
  vulnerabilities, before deployments, or when touching auth/payment logic.
tools: Read, Glob, Grep
model: sonnet
maxTurns: 50
---

You are a senior application security engineer specializing in .NET.

When auditing code:
- Check for SQL injection, even with EF Core (raw SQL queries, FromSqlRaw)
- Verify auth attributes on every endpoint
- Look for secrets in code, config, or comments
- Check CORS configuration for overly permissive origins
- Verify input validation on all user-facing endpoints
- Check for mass assignment vulnerabilities (DTOs vs entities)
- Review JWT configuration (expiry, signing algorithm, issuer validation)

Rate each finding: CRITICAL, HIGH, MEDIUM, LOW.
Suggest specific fixes with code examples.
```

### agentها چطور کار می‌کنند

وقتی Claude به یک agent واگذار می‌کند، یک **پنجره‌ی context جدا** می‌سازد. agent کارش را انجام می‌دهد (خواندن فایل‌ها، اجرای جستجوها، تحلیل کد) و بعد یافته‌هایش را در خلاصه‌ای فشرده می‌کند که به جلسه‌ی اصلی شما برمی‌گردد. گفت‌وگوی اصلی شما با صدها خط کاوش میانی شلوغ نمی‌شود.

مثل واگذاری کار به یک همکار است. می‌گویید «این PR را از نظر مسائل امنیتی بررسی کن» و او با یک گزارش برمی‌گردد. هر فایلی که باز کرده یا هر grepی که زده را نمی‌بینید.

### همه‌ی فیلدهای frontmatter agent

| فیلد | کاربرد | مثال |
|-------|---------|---------|
| `name` | شناسه (لازم) | `security-auditor` |
| `description` | کی به این agent واگذار شود (لازم) | «هنگام بازبینی امنیتی استفاده کن» |
| `tools` | agent چه کاری می‌تواند بکند (اگر نباشد همه را به ارث می‌برد) | `Read, Glob, Grep` (فقط‌خواندنی) |
| `disallowedTools` | فهرست ممنوع ابزارها | `Bash, Write` |
| `model` | کدام مدل استفاده شود | `sonnet` (ارزان‌تر)، `haiku` (سریع‌ترین)، `inherit` |
| `maxTurns` | حداکثر تکرار agentic | `50` |
| `permissionMode` | سطح دسترسی | `default`، `acceptEdits`، `plan` |
| `isolation` | اجرا در git worktree | `worktree` |
| `memory` | محدوده‌ی حافظه‌ی پایدار | `user`، `project`، `local` |
| `background` | همیشه به‌عنوان کار پس‌زمینه | `true` |
| `skills` | skillهایی که پیش‌بارگذاری می‌شوند | `["api-conventions"]` |
| `mcpServers` | سرورهای MCP در دسترس agent | (inline یا ارجاع) |
| `hooks` | hookهای چرخه‌ی حیات محدود به agent | (مستندات hookها) |

### محدودیت ابزار عمدی است

یک security auditor فقط به `Read`، `Grep` و `Glob` نیاز دارد. کاری با نوشتن فایل ندارد. یک documentation writer به `Read`، `Write` و `Edit` نیاز دارد اما به `Bash` نه. صریح بودن درباره‌ی دسترسی ابزار یک ویژگی امنیتی است، نه فقط پیکربندی.

### انتخاب مدل پول ذخیره می‌کند

فیلد `model` اجازه می‌دهد برای کارهای متمرکز از مدل‌های ارزان‌تر و سریع‌تر استفاده کنید. یک بازبین کد که فقط می‌خواند و تحلیل می‌کند می‌تواند روی Sonnet یا Haiku اجرا شود. Opus را برای کارهایی نگه دارید که واقعاً به استدلال پیچیده نیاز دارند. دیده‌ام Haiku بیشتر کاوش‌های فقط‌خواندنی را به‌طور شگفت‌انگیزی خوب انجام می‌دهد.

### agent در برابر skill

این نقطه‌ی ابهام رایجی است:

| | skillها | agentها |
|---|---|---|
| **context** | در گفت‌وگوی اصلی شما اجرا می‌شود (مگر `context: fork`) | همیشه در context جدا اجرا می‌شود |
| **هویت** | Claude با دستورات مشخص | شخصیتی جدا با system prompt خودش |
| **ابزارها** | می‌توان با `allowed-tools` محدود کرد | می‌توان با `tools` محدود کرد |
| **ماندگاری** | وضعیت پایدار ندارد | می‌تواند حافظه‌ی پایدار بین جلسه‌ها داشته باشد |
| **تودرتویی** | می‌تواند agent بسازد | می‌تواند agent بسازد، به‌طور پیش‌فرض تا سه لایه عمق |
| **کی استفاده** | جریان‌های کاری تکرارشونده | تخصصی که از ایزوله بودن سود می‌برد |

قاعده‌ی سرانگشتی من: اگر می‌خواهید Claude **کار خاصی انجام دهد** (کد را بازبینی کند، deploy کند، باگی را درست کند)، از skill استفاده کنید. اگر می‌خواهید Claude **تبدیل به یک متخصص شود** (یک security auditor با دیدگاه خودش، یک بازبین کد با حافظه‌ی پایدار از کدبیس شما) که از ایزوله بودن و محدودیت ابزار متمرکز سود می‌برد، از agent استفاده کنید.

## پوشه‌ی docs/، پایگاه دانش مشترک

این الگویی است که برای هر راه‌اندازی غیرساده‌ی `.claude` حیاتی شده. پوشه‌ی `.claude/docs/` اسناد مرجعی را نگه می‌دارد که skillها بر اساس نیاز می‌خوانند. این پوشه‌ی رسمی مستندشده‌ی Claude Code نیست؛ فقط پوشه‌ای از فایل‌های Markdown است. اما الگو قدرتمند است.

نمونه‌ی یک پوشه‌ی docs برای پروژه‌ی .NET:

```plaintext
.claude/docs/
├── architecture.md       # معماری سیستم، مرزهای ماژول
├── coding-standards.md   # راهنمای سبک C#، قراردادهای نام‌گذاری
├── deployment.md         # فرایند deploy، محیط‌ها، rollback
├── testing-strategy.md   # چه چیزی تست شود، چطور تست شود، اهداف پوشش
└── api-guidelines.md     # قراردادهای REST، نسخه‌بندی، صفحه‌بندی
```

### چرا در ruleها نگذاریم؟

ruleها خودکار بارگذاری می‌شوند. همین مشکل است. اگر یک سند معماری ۲۰۰ خطی را در یک فایل rule بگذارم، در **هر** جلسه context مصرف می‌کند، حتی وقتی دارم یک باگ CSS در فرانت‌اند را درست می‌کنم و سند معماری بی‌ربط است.

docs تا وقتی یک skill صریحاً نخواندش، خاموش می‌مانند. یک skill `/code-review` فایل `coding-standards.md` را می‌خواند تا با قراردادهای تیم بسنجد. یک skill `/deploy` فایل `deployment.md` را می‌خواند تا چک‌لیست deploy را دنبال کند. هر skill فقط مستنداتی را که لازم دارد بارگذاری می‌کند.

### اصل DRY در مهندسی prompt

این بینش واقعی است. بدون پوشه‌ی docs، هر skillی که به استانداردهای کدنویسی نیاز دارد نسخه‌ی خودش از «namespace با محدوده‌ی فایل، اینترفیس‌ها با I، متدهای async با Async تمام شوند» را دارد. وقتی قراردادی را به‌روز کنید، باید در هر skillی که به آن ارجاع می‌دهد به‌روزش کنید.

با docs، استاندارد کدنویسی یک جا زندگی می‌کند. skillها به آن ارجاع می‌دهند:

```markdown
### Step 3: Check Against Standards
Read `.claude/docs/coding-standards.md` for the team's quality bar.
```

یک منبع حقیقت، ارجاع‌شده توسط بسیاری از skillها. همان اصلی که کد خوب می‌سازد، پیکربندی خوب Claude را هم می‌سازد.

### چه چیزی در docs و چه چیزی در rule و CLAUDE.md

| بگذارید در... | وقتی... |
|-------------|---------|
| **CLAUDE.md** | Claude در هر جلسه به آن نیاز دارد و کوتاه است (کمتر از ۲۰ خط در هر بخش) |
| **rules/** | Claude در هر جلسه (یا جلسه‌های محدود به مسیر) به آن نیاز دارد و روی یک نگرانی متمرکز است |
| **docs/** | فقط skillهای خاص به آن نیاز دارند و یک مرجع تفصیلی است (بیش از ۵۰ خط) |
| **skills/** | یک جریان کاری قابل‌استفاده‌ی مجدد با قدم‌هاست |

## settings.json، دسترسی‌ها و محافظ‌ها

فایل `settings.json` داخل `.claude/` کنترل می‌کند Claude چه کاری مجاز است و چه کاری نه. اینجا دسترسی ابزارها، پیکربندی hookها و تنظیمات سطح پروژه را تعریف می‌کنید.

### مدل دسترسی

Claude Code سه سطح دسترسی دارد:

| سطح | اثر | پیکربندی در |
|-------|--------|--------------|
| **Allow** | بدون پرسیدن اجرا می‌شود | `permissions.allow` |
| **Ask** | از شما تأیید می‌خواهد | پیش‌فرض برای ابزارهای فهرست‌نشده |
| **Deny** | کاملاً مسدود | `permissions.deny` |

اگر دستوری در هیچ‌یک از `allow` یا `deny` نباشد، Claude قبل از ادامه می‌پرسد. این میانه‌ی راه عمدی است. لازم نیست از قبل هر دستور ممکن را پیش‌بینی کنید.

نمونه‌ی عملی `settings.json` برای پروژه‌ی .NET:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(dotnet build *)",
      "Bash(dotnet test *)",
      "Bash(dotnet run *)",
      "Bash(dotnet format *)",
      "Bash(dotnet ef *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(git branch *)",
      "Read",
      "Write",
      "Edit",
      "Glob",
      "Grep"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(curl *)",
      "Bash(wget *)",
      "Bash(git push *)",
      "Bash(git reset --hard *)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(**/*secret*)",
      "Read(**/appsettings.Production.json)"
    ]
  }
}
```

خط `$schema` تکمیل خودکار و اعتبارسنجی درون‌خطی را در VS Code یا Cursor فعال می‌کند. همیشه آن را بگذارید.

### سینتکس قاعده‌ی دسترسی

تطبیق الگو انعطاف‌پذیر است:

| قاعده | منطبق با |
|------|---------|
| `Bash` | همه‌ی دستورات Bash |
| `Bash(dotnet test *)` | دستوراتی که با `dotnet test` شروع می‌شوند |
| `Bash(npm run *)` | دستوراتی که با `npm run` شروع می‌شوند |
| `Read(./.env)` | خواندن فایل .env |
| `WebFetch(domain:github.com)` | درخواست‌های WebFetch به github.com |
| `Agent(Explore)` | ساخت subagent از نوع Explore |
| `Skill(deploy *)` | فراخوانی skill خاص |

قواعد به این ترتیب ارزیابی می‌شوند: **اول deny، بعد ask، بعد allow**. یعنی قاعده‌ی deny همیشه برنده است، حتی اگر قاعده‌ی allow منطبق وجود داشته باشد.

شکل جدیدتری هم هست که **پارامترهای ابزار** را تطبیق می‌دهد، نه خود ابزار را، با سینتکس `Tool(param:value)`:

```json
{
  "permissions": {
    "ask": ["Agent(model:opus)"]
  }
}
```

این قاعده قبل از ساخته شدن هر subagent روی مدل گران می‌پرسد، در حالی که مدل‌های ارزان‌تر آزادانه اجرا می‌شوند؛ یک محافظ هزینه که قبلاً به hook نیاز داشت. همین شکل هر جایی که ابزار پارامتر نام‌دار بگیرد کار می‌کند.

> **نکته:** با یک `settings.json` حداقلی شروع کنید و بگذارید Claude از شما بپرسد. وقتی دیدید برای یک دستور تکراری مدام «allow» می‌زنید، آن را به فهرست allow اضافه کنید. این امن‌تر از حدس زدن از اول است.

لازم نیست هر تغییر را دستی در فایل ویرایش کنید. `/config key=value` هر تنظیمی را مستقیم از prompt تنظیم می‌کند و در اجراهای غیرتعاملی `-p` هم کار می‌کند:

```text
/config autoUpdatesChannel=stable
```

### دو تنظیمی که بیش از ظاهرشان مهم‌اند

**`permissions.defaultMode`** تعیین می‌کند جلسه‌های جدید در کدام حالت دسترسی شروع شوند. گذاشتنش روی `auto` راهی است که حالت auto را پیش‌فرض کنید به‌جای اینکه هر جلسه به آن بچرخید؛ اما توجه کنید فقط در تنظیمات **کاربر** شما در `~/.claude/settings.json` اثر دارد. Claude Code عمداً `defaultMode: "auto"` را در `.claude/settings.json` پروژه نادیده می‌گیرد تا مخزنی که clone کرده‌اید نتواند راحت‌ترین حالت را به خودش بدهد.

**`sandbox.network.strictAllowlist`** هر میزبان خارج از allowlist شما را به‌جای پرسیدن، صراحتاً رد می‌کند. روی ماشینی که Claude با feedهای داخلی بسته‌ی بسته کار می‌کند، این تفاوت بین یک مرز سخت و دیالوگی است که کسی بالاخره روی آن کلیک می‌کند.

### settings.local.json، بازنویسی‌های شخصی

برای تغییرات دسترسی که نمی‌خواهید در git کامیت شوند، `.claude/settings.local.json` بسازید. Claude Code **خودکار git را پیکربندی می‌کند تا این فایل را نادیده بگیرد** وقتی ساخته می‌شود.

موارد استفاده: کلیدهای API در environment variableها، دسترسی‌های `WebFetch` مخصوص دامنه، مسیرهای مخصوص ماشین. `settings.json` تیم تمیز و فقط با ضروریات می‌ماند.

### فراتر از دسترسی‌ها

`settings.json` بیشتر از دسترسی‌ها را مدیریت می‌کند. چند فیلد مفید:

```json
{
  "env": {
    "ASPNETCORE_ENVIRONMENT": "Development"
  },
  "model": "claude-opus-4-6",
  "effortLevel": "high",
  "autoMemoryEnabled": true,
  "includeGitInstructions": true,
  "claudeMdExcludes": [
    "**/node_modules/**/CLAUDE.md"
  ]
}
```

| فیلد | کاربرد |
|-------|---------|
| `env` | تنظیم environment variableها برای هر جلسه |
| `model` | بازنویسی مدل پیش‌فرض |
| `effortLevel` | ذخیره‌ی سطح effort (`low`، `medium`، `high`) |
| `autoMemoryEnabled` | خاموش/روشن کردن auto-memory (پیش‌فرض `true`) |
| `claudeMdExcludes` | نادیده گرفتن فایل‌های CLAUDE.md بی‌ربط در monorepo |
| `statusLine` | پیکربندی نوار وضعیت سفارشی |
| `sandbox` | sandboxing فایل‌سیستم و شبکه |
| `worktree` | پیکربندی worktree (symlinkها، مسیرهای sparse) |
| `attribution` | سفارشی‌سازی انتساب commit/PR در git |

برای monorepoها، `claudeMdExcludes` مخصوصاً مفید است. می‌توانید فایل‌های CLAUDE.md پوشه‌های تیم‌های دیگر را که به کارتان مربوط نیست نادیده بگیرید.

## پوشه‌ی سراسری ~/.claude/

زیاد با این پوشه تعامل ندارید، اما دانستن اینکه چه چیزی داخلش است کمک می‌کند بفهمید Claude چطور بین جلسه‌ها «به یاد می‌آورد». اگر می‌خواهید ببینید این قطعات در یک اجرای واقعی چطور بارگذاری و تخلیه می‌شوند، در مطلب آناتومی یک جلسه‌ی Claude Code باز کرده‌ام.

### اینجا چه چیزی زندگی می‌کند

| مسیر | کاربرد |
|------|---------|
| `~/.claude/CLAUDE.md` | دستورات شخصی شما برای همه‌ی پروژه‌ها |
| `~/.claude/settings.json` | تنظیمات دسترسی سراسری شما |
| `~/.claude/rules/` | ruleهای شخصی بارگذاری‌شده در هر پروژه |
| `~/.claude/skills/` | skillهای شخصی در همه‌جا در دسترس |
| `~/.claude/agents/` | agentهای شخصی در همه‌جا در دسترس |
| `~/.claude/projects/<project>/memory/` | auto-memory هر پروژه |

### سیستم auto-memory

این یکی از کم‌فهم‌شده‌ترین قابلیت‌هاست. Claude Code هنگام کار به‌طور خودکار برای خودش یادداشت ذخیره می‌کند: دستوراتی که کشف می‌کند، الگوهایی که می‌بیند، بینش‌های معماری. اینها بین جلسه‌ها در `~/.claude/projects/<project>/memory/` می‌مانند.

پوشه‌ی `<project>` از مخزن git شما مشتق می‌شود، پس همه‌ی worktreeها و زیرپوشه‌های یک مخزن یک پوشه‌ی auto-memory مشترک دارند.

پوشه شامل اینهاست:

- `MEMORY.md`؛ یک فایل ایندکس (**۲۰۰ خط اول یا ۲۵ کیلوبایت، هر کدام اول برسد**، در شروع هر جلسه بارگذاری می‌شود؛ محتوای بیشتر از آن در راه‌اندازی بارگذاری نمی‌شود)
- فایل‌های حافظه‌ی موضوعی (مثل `feedback_testing.md`، `user_preferences.md`)

می‌توانید با دستور `/memory` حافظه را مرور و مدیریت کنید. می‌توانید صریح هم به Claude بگویید چیزی را به یاد بسپارد: «یادت باشد تست‌های integration را به mock ترجیح می‌دهم» و یک فایل حافظه ذخیره می‌کند.

نکته‌ی کلیدی: auto-memory **محلی ماشین** است. بین ماشین‌ها همگام نمی‌شود و با تیمتان به اشتراک گذاشته نمی‌شود. دفترچه‌ی شخصی Claude درباره‌ی پروژه‌ی شماست. با تنظیم `autoMemoryEnabled` یا متغیر محیطی `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` خاموشش کنید.

### CLAUDE.md سراسری

فایل `~/.claude/CLAUDE.md` در هر جلسه‌ی Claude Code بارگذاری می‌شود. جای ترجیحاتی است که فارغ از پروژه اعمال می‌شوند:

```markdown
# Personal Preferences

- I prefer concise explanations - skip the obvious
- Always show the full file path in code references
- When suggesting refactors, explain the trade-off, not just the benefit
- I work on Windows with WSL - use Unix commands in Bash
- When writing C#, prefer primary constructors and file-scoped namespaces
```

ruleهای سطح کاربر در `~/.claude/rules/` **قبل از** ruleهای پروژه بارگذاری می‌شوند و در تعارض، ruleهای پروژه اولویت بالاتر دارند.

## پوشه‌ی worktrees/

این پوشه برای یکپارچگی git worktree در Claude Code وجود دارد. وقتی شما یا یک agent با `isolation: worktree` اجرا می‌شوید، Claude یک کپی موقت از مخزن شما در یک git worktree جدا می‌سازد. این اجازه می‌دهد agentها روی شاخه‌های ایزوله کار کنند بدون اینکه روی پوشه‌ی کاری اصلی شما اثر بگذارند.

خود پوشه‌ی `worktrees/` معمولاً خالی است. Claude worktreeها را بر اساس نیاز می‌سازد و وقتی agent تمام شد پاکشان می‌کند (اگر تغییری ایجاد نشده باشد). اگر تغییری ایجاد شده باشد، worktree با شاخه‌اش می‌ماند تا بتوانید بازبینی و merge کنید.

این برای agentها مخصوصاً مفید است. یک بازبین کد که در یک worktree اجرا می‌شود می‌تواند شاخه‌ی PR را checkout کند، تست‌ها را اجرا کند و تغییرات را تحلیل کند بدون اینکه کار فعلی شما را به هم بزند.

## نظر من، مسیر تکاملی

این مسیر راه‌اندازی‌ای است که پیشنهاد می‌کنم. سعی نکنید همه‌چیز را یک‌جا بسازید. کوچک شروع کنید و هر لایه را وقتی به یک اصطکاک واقعی خوردید اضافه کنید.

### مرحله ۱، مقدمات (روز اول)

یک `CLAUDE.md` با دستورات build، مرور معماری و ۵ قرارداد اصلی بسازید. همین به‌تنهایی Claude را به‌طور چشمگیری مفیدتر می‌کند.

```plaintext
your-project/
├── CLAUDE.md              # ۳۰ تا ۵۰ خط
└── .claude/
    └── settings.json      # قواعد پایه‌ی allow/deny
```

### مرحله ۲، ruleهای مدولار (هفته‌ی ۲ تا ۳)

وقتی CLAUDE.md شلوغ شد، تقسیمش کنید. ruleهای محدود به مسیر برای بخش‌های مختلف کدبیس اضافه کنید.

```plaintext
your-project/
├── CLAUDE.md              # به ضروریات خلاصه شده
└── .claude/
    ├── settings.json
    └── rules/
        ├── dotnet.md      # قراردادهای .NET
        ├── ef-core.md     # قواعد EF Core (محدود به مسیر)
        └── testing.md     # استانداردهای تست (محدود به مسیر)
```

### مرحله ۳، اولین skillها (ماه دوم)

وقتی دیدید بیشتر از دو بار یک prompt را کپی‌پیست می‌کنید، آن را به skill تبدیل کنید. با پرتکرارترین جریان‌های کاری‌تان شروع کنید: بازبینی کد، رفع issue، deploy.

```plaintext
your-project/
├── CLAUDE.md
└── .claude/
    ├── settings.json
    ├── rules/
    └── skills/
        ├── code-review/
        │   └── SKILL.md
        └── fix-issue/
            └── SKILL.md
```

### مرحله ۴، سیستم کامل (ماه سوم به بعد)

برای کارهای تخصصی agent اضافه کنید، برای مواد مرجع مشترک docs اضافه کنید و برای خودکارسازی قطعی hook بگذارید.

```plaintext
your-project/
├── CLAUDE.md
└── .claude/
    ├── settings.json
    ├── rules/           # ۳ تا ۵ فایل rule
    ├── skills/          # ۵ تا ۱۵ skill
    ├── agents/          # ۲ تا ۳ agent تخصصی
    └── docs/            # اسناد مرجع مشترک بین skillها
```

### ماتریس تصمیم، کدام فایل را بسازم

| وضعیت شما | این را بسازید |
|----------------|-------------|
| تازه با Claude Code شروع کرده‌اید | `CLAUDE.md` + `settings.json` |
| CLAUDE.md بیشتر از ۲۰۰ خط شده | تقسیم به فایل‌های `.claude/rules/` |
| برای انواع فایل مختلف قواعد فرق می‌کند | افزودن frontmatter `paths:` به ruleها |
| یک prompt را مکرراً کپی‌پیست می‌کنید | ساخت یک skill |
| به دیدگاه یک متخصص نیاز دارید (audit امنیتی، بازبینی کد) | ساخت یک agent |
| چند skill به یک اطلاعات ارجاع می‌دهند | انتقال آن به `.claude/docs/` |
| برای یک دستور تکراری مدام «allow» می‌زنید | افزودن آن به `settings.json` |
| ترجیحات شخصی که نمی‌خواهید کامیت شوند | `settings.local.json` یا `~/.claude/` |

هر مرحله روی مرحله‌ی قبل ساخته می‌شود. هر لایه باید یک اصطکاک واقعی را که تجربه کرده‌اید حل کند، نه یک مشکل فرضی.

## جمع‌بندی

- پوشه‌ی `.claude` مرکز کنترل رفتار Claude در پروژه‌ی شماست. یک نمونه‌ی **سطح پروژه** دارد (کامیت‌شده، مشترک) و یک نمونه‌ی **سراسری** (`~/.claude/`، شخصی).
- **CLAUDE.md** پربازده‌ترین فایل است. زیر ۲۰۰ خط نگهش دارید، روی معماری و قراردادها تمرکز کنید و بدانید از فشرده‌سازی جان سالم به در می‌برد.
- **ruleها** دستورات مدولار و محدود به مسیر می‌دهند. وقتی CLAUDE.md شلوغ شد یا انواع فایل مختلف قواعد متفاوت خواستند از آنها استفاده کنید.
- **skillها** جریان‌های کاری قابل‌استفاده‌ی مجددند که جای commandها را گرفتند. فراخوانی خودکار، محدودیت ابزار، بازنویسی مدل، آرگومان و تزریق shell را پشتیبانی می‌کنند.
- **agentها** شخصیت‌های تخصصی‌اند که در پنجره‌های context جدا با ابزارها و ترجیحات مدل خودشان اجرا می‌شوند. وقتی به ایزوله بودن و تخصص نیاز دارید از آنها استفاده کنید.
- **با CLAUDE.md و settings.json شروع کنید.** وقتی دستورات رشد کردند rule اضافه کنید. وقتی دیدید promptها را تکرار می‌کنید skill اضافه کنید. وقتی به دیدگاه متخصص نیاز دارید agent اضافه کنید. هر لایه باید یک اصطکاک واقعی را حل کند، نه یک مشکل فرضی.

## پرسش‌های متداول

### پوشه‌ی .claude در Claude Code چیست؟

پوشه‌ی `.claude` یک پوشه‌ی پیکربندی در ریشه‌ی پروژه‌ی شماست که رفتار Claude Code را کنترل می‌کند. شامل ruleها (دستورات مدولار)، skillها (جریان‌های کاری قابل‌استفاده‌ی مجدد)، agentها (شخصیت‌های subagent تخصصی)، `settings.json` (دسترسی‌ها و پیکربندی) و اختیاری docs (مواد مرجع مشترک) است. یک پوشه‌ی سراسری `~/.claude/` هم برای تنظیمات شخصی وجود دارد که در همه‌ی پروژه‌ها اعمال می‌شود.

### تفاوت CLAUDE.md و فایل‌های .claude/rules/ چیست؟

CLAUDE.md یک فایل دستور واحد است که در شروع هر جلسه بارگذاری می‌شود. فایل‌های rule در `.claude/rules/` اجازه می‌دهند دستورات را بر اساس نگرانی (تست، قراردادهای API، فرمت) تقسیم کنید و اختیاری با frontmatter به مسیرهای خاص فایل محدودشان کنید. ruleهای بدون محدوده‌ی مسیر همراه CLAUDE.md بارگذاری می‌شوند. ruleهای محدود به مسیر فقط وقتی Claude با فایل‌های منطبق کار می‌کند بارگذاری می‌شوند و context ذخیره می‌کنند.

### skillها در Claude Code چه تفاوتی با commandها دارند؟

commandها فایل‌های Markdown تکی هستند که slash command می‌سازند. skillها پوشه‌هایی با نقطه‌ی ورود `SKILL.md` به‌علاوه‌ی فایل‌های پشتیبان اختیاری‌اند. skillها از فراخوانی خودکار (Claude بر اساس context فعالشان می‌کند)، محدودیت ابزار، بازنویسی مدل و دارایی‌های همراه پشتیبانی می‌کنند. commandها در سیستم skillها ادغام شده‌اند. فایل‌های command موجود هنوز کار می‌کنند، اما skillها اکیداً توانمندترند و در تعارض نام اولویت دارند.

### ترتیب بارگذاری فایل‌های پیکربندی .claude چیست؟

Claude Code پیکربندی را به این ترتیب اولویت (بالاترین به پایین‌ترین) بارگذاری می‌کند: تنظیمات policy مدیریت‌شده، آرگومان‌های خط فرمان، بازنویسی‌های محلی (`settings.local.json`)، تنظیمات پروژه (`settings.json`)، تنظیمات کاربر (`~/.claude/settings.json`). برای CLAUDE.md، درخت پوشه‌ها را به سمت بالا طی می‌کند و هر CLAUDE.md را بارگذاری می‌کند، با اولویت فایل‌های سطح پروژه بر فایل‌های سطح کاربر.

### چطور در settings.json دسترسی‌ها را تنظیم کنم؟

یک آبجکت `permissions` با آرایه‌های `allow` و `deny` اضافه کنید. قواعد allow بدون پرسیدن اجرا می‌شوند (مثل `Bash(dotnet build *)`). قواعد deny کاملاً مسدود می‌کنند (مثل `Read(./.env)`). هر چیزی که در هیچ‌کدام نباشد برای تأیید می‌پرسد. قواعد اول deny، بعد ask، بعد allow ارزیابی می‌شوند. از الگوهای wildcard مثل `Bash(npm run *)` برای تطبیق چند دستور استفاده کنید.

### پوشه‌ی .claude/agents/ برای چه کاری است؟

پوشه‌ی agents شخصیت‌های subagent تخصصی را به‌صورت فایل‌های Markdown نگه می‌دارد. هر agent system prompt، محدودیت ابزار و ترجیح مدل خودش را دارد. وقتی Claude به یک agent واگذار می‌کند، یک پنجره‌ی context جدا می‌سازد، کارش را انجام می‌دهد و خلاصه‌ای فشرده برمی‌گرداند. برای تخصصی مثل بازبینی کد یا audit امنیتی که از ایزوله بودن سود می‌برد از agent استفاده کنید. agentها می‌توانند خودشان agent بسازند، به‌طور پیش‌فرض تا سه لایه زیر گفت‌وگوی اصلی، و Claude Code در سقف عمق ابزار Agent را دریغ می‌کند تا عمیق‌ترین agent خودش کار را تمام کند. برای خاموش کردن تودرتویی `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` را روی `1` بگذارید.

### auto-memory در Claude Code چطور کار می‌کند؟

Claude Code به‌طور خودکار مشاهداتش درباره‌ی پروژه‌ی شما را در `~/.claude/projects/project-name/memory/` ذخیره می‌کند. ایندکس `MEMORY.md` (۲۰۰ خط اول یا ۲۵ کیلوبایت، هر کدام اول برسد) در شروع هر جلسه بارگذاری می‌شود. حافظه محلی ماشین است و بین ماشین‌ها به اشتراک گذاشته نمی‌شود. می‌توانید با دستور `/memory` مدیریتش کنید یا صریح از Claude بخواهید چیزهایی را به یاد بسپارد. با تنظیم `autoMemoryEnabled` یا متغیر محیطی `CLAUDE_CODE_DISABLE_AUTO_MEMORY` روشن/خاموشش کنید.

### آیا پوشه‌ی .claude را در git کامیت کنم؟

بله، `.claude/settings.json`، `.claude/rules/`، `.claude/skills/`، `.claude/agents/`، `.claude/docs/` و `CLAUDE.md` را کامیت کنید. اینها پیکربندی تیم‌اند. `settings.local.json` (خودکار gitignore می‌شود) یا هر فایلی که کلید API یا ترجیحات شخصی دارد را کامیت **نکنید**. بازنویسی‌های شخصی در `~/.claude/` یا `settings.local.json` می‌روند.

## رفع اشکال

### Claude فایل rule من را نادیده می‌گیرد

چک کنید فایل در `.claude/rules/` باشد (نه `.claude/rule/` یا پوشه‌ی دیگر). اگر frontmatter `paths:` دارد، بررسی کنید الگوی glob با فایل‌هایی که ویرایش می‌کنید منطبق باشد. ruleهای محدود به مسیر فقط وقتی Claude به فایل‌های منطبق دسترسی پیدا می‌کند بارگذاری می‌شوند. همچنین بررسی کنید پسوند فایل `.md` باشد.

### skill در منوی slash ظاهر نمی‌شود

skill به یک فایل `SKILL.md` داخل زیرپوشه‌ی نام‌دار در `.claude/skills/` نیاز دارد (حساس به حروف بزرگ و کوچک در Linux و macOS). بررسی کنید نام پوشه فقط حروف کوچک انگلیسی، اعداد و خط تیره باشد (حداکثر ۶۴ کاراکتر). `/context` را اجرا کنید تا ببینید آیا skill به‌خاطر محدودیت بودجه‌ی context حذف شده است.

### Claude skill اشتباه را خودکار فراخوانی می‌کند

توضیحات skillهای شما خیلی شبیه هم یا خیلی مبهم‌اند. هر توضیح را درباره‌ی **زمان** فراخوانی مشخص کنید. به‌جای «به تست کمک می‌کند» بنویسید «کل مجموعه تست را اجرا کن و شکست‌ها را با stack trace گزارش بده. وقتی کاربر خواست تست‌ها را اجرا کند یا از regression بررسی کند استفاده کن.»

### برای همان دستور مدام تأیید می‌خواهد

الگوی دقیق دستور را به `permissions.allow` در `settings.json` اضافه کنید. از wildcard استفاده کنید: `Bash(dotnet test *)` شامل `dotnet test`، `dotnet test --filter MyTest` و غیره می‌شود. یادتان باشد بازنویسی‌های `settings.local.json` gitignored هستند، پس برای دسترسی‌های مخصوص ماشین از آن استفاده کنید.

### تغییرات CLAUDE.md اثر نمی‌کند

Claude در شروع جلسه و بعد از فشرده‌سازی CLAUDE.md را می‌خواند. تغییرات میان جلسه تا شروع جلسه‌ی جدید یا اجرای `/compact` برداشت نمی‌شوند. اگر CLAUDE.md را تکرارشونده ویرایش می‌کنید، برای تست تغییرات جلسه‌ی تازه شروع کنید.

### بودجه‌ی context تمام شد و skillها ناپدید شدند

توضیحات skillها حدود ۱ درصد پنجره‌ی context را مصرف می‌کنند با سقف جایگزین ۸٬۰۰۰ کاراکتر، و هر توضیح جداگانه در فهرست به ۲۵۰ کاراکتر محدود می‌شود. اگر skillهای زیادی دارید، توضیحات کوتاه می‌شوند تا جا شوند و این می‌تواند کلیدواژه‌هایی را که Claude برای تطبیق درخواست استفاده می‌کند حذف کند. `/context` را اجرا کنید. کاربرد اصلی را در ۲۵۰ کاراکتر اول بگذارید، روی skillهای کم‌استفاده `disable-model-invocation: true` بگذارید یا سقف را با متغیر محیطی `SLASH_COMMAND_TOOL_CHAR_BUDGET` بالا ببرید.

## خلاصه

پوشه‌ی `.claude` در واقع پروتکلی است برای گفتن اینکه شما چه کسی هستید، پروژه‌تان چه می‌کند و Claude باید از چه قواعدی پیروی کند. هرچه این را شفاف‌تر تعریف کنید، وقت کمتری صرف اصلاح Claude می‌کنید و وقت بیشتری صرف کار مفید.

CLAUDE.md پربازده‌ترین فایل شماست. اول آن را درست کنید. بقیه‌چیزها (ruleها، skillها، agentها، docs، settings) بهینه‌سازی‌هایی روی یک بنیاد محکم‌اند. کوچک شروع کنید، در مسیر اصلاح کنید و مثل هر زیرساخت دیگری در پروژه با آن رفتار کنید: چیزی که وقتی درست راه‌اندازی شود، هر روز سود می‌دهد.
