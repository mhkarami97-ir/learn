---
title: skillهای Claude Code، ساخت جریان‌های کاری قابل‌استفاده‌ی مجدد برای .NET
description: ساخت skill با SKILL.md در Claude Code برای خودکارسازی جریان‌های کاری .NET؛ مرجع frontmatter، آرگومان‌ها، تزریق context، واگذاری به subagent و ۵ الگوی تولیدی
slug: skills_claude_code
categories: [Claude Code, .NET]
tags: [Claude Code, .NET, AI, Skills, Workflow]
---

هر کسی که جدی با Claude Code کار کند، آخرش به یک گورستان prompt می‌رسد. یک بلوک بلند در یک صفحه‌ی Notion برای اسکافولد کردن اندپوینت جدید ASP.NET Core. یک قطعه‌کد در IDE برای migration در EF Core. یک پیام پین‌شده جایی با قراردادهای شکل پاسخ پروژه. هر پروژه‌ای کتابخانه‌ی کوچک خودش از دستورات کپی‌پیست‌شده را جمع می‌کند.

مشکل نوشتن آن promptها نیست؛ مشکل همگام نگه داشتنشان است. همان لحظه که یکی را اصلاح کنید (یک قانون FluentValidation را سخت‌تر کنید، راهنمای الگوی repository را با `DbContext` مستقیم عوض کنید، یک نکته‌ی `CancellationToken` اضافه کنید)، آن را از همه‌ی نسخه‌های دیگرتان فورک کرده‌اید. دفعه‌ی بعد که به آن نیاز پیدا می‌کنید، نسخه‌ی قدیمی را برمی‌دارید و اسکافولد اشتباه درمی‌آید. راه‌حل این است که prompt در یک جا زندگی کند، نسخه‌بندی شود و با یک دستور صدا زده شود. آن جا یک **Skill** است.

برای کارهای .NET، skillهایی که هر روز استفاده می‌کنم همان کارهای تکراری خسته‌کننده‌اند: اسکافولد یک اندپوینت، کمک‌کننده‌ی migration در EF Core، یک handler با الگوی Result، یک تغییر در publish کانتینر، یک پاس بازبینی کد. سمت React هم اسکافولد کامپوننت و بازنویسی route در همین دسته‌اند. هر جریان کاری که آن‌قدر ثبات پیدا کند که مدام همان دستورات را کپی‌پیست می‌کنم، تبدیل به skill می‌شود.

این راهنما پوشش می‌دهد که چطور skill خودتان را بنویسید: فرمت SKILL.md، آرگومان‌ها، تزریق پویای context، واگذاری به subagent و الگوهای طراحی که چند بار بازنویسی طول کشید تا به آن‌ها برسم.

**پیش‌نیاز:** فرض می‌کنم قبلاً با Claude Code کار کرده‌اید و یک `CLAUDE.md` کارآمد در پروژه‌تان دارید. اگر نه، [آناتومی پوشه‌ی .claude](https://learn.mhkarami97.ir/posts/anatomy_of_the_claude_folder/) و [راه‌اندازی CLAUDE.md](https://learn.mhkarami97.ir/posts/claude_md_mastery_dotnet/) این فاصله را پر می‌کنند.

برویم سراغش.

## skill در Claude Code چیست؟

**skill یک فایل Markdown قابل‌استفاده‌ی مجدد است که Claude Code هنگام نیاز آن را به‌عنوان بخشی از prompt خود بارگذاری می‌کند.** دستورات را در فایل `SKILL.md` می‌نویسید، یک نام به آن می‌دهید و با `/skill-name` صدایش می‌زنید؛ دقیقاً مثل یک slash command داخلی. Claude دستورات را می‌خواند و اجرا می‌کند.

قیاس مفید: `CLAUDE.md` قواعد دائمی پروژه است؛ قراردادهایی که هر جلسه خودکار بارگذاری می‌شوند. skill یک رویه است که فقط وقتی کار به آن نیاز دارد از قفسه برمی‌دارید. کسی را مجبور نمی‌کنید دفترچه‌ی runbook استقرار را هر روز بخواند؛ وقت استقرار به دستش می‌دهید.

| جنبه | CLAUDE.md / Rules | Skillها |
|------|-------------------|---------|
| **بارگذاری** | هر جلسه، خودکار | بر اساس نیاز؛ وقتی صدا زده شوند یا Claude مرتبط بودن را تشخیص دهد |
| **هدف** | context پایدار: قراردادها، معماری، ترجیحات | playbookهای مخصوص کار: جریان‌های کاری، generatorها، خودکارسازی‌ها |
| **محدوده** | همه‌ی کارهای Claude در این پروژه | یک کار یا جریان کاری خاص |
| **فراخوانی** | خودکار (همیشه در context) | `/skill-name` یا خودکار وقتی `description` تطبیق پیدا کند |
| **مناسب برای** | «همیشه تورفتگی ۲ فاصله» | «یک اندپوینت ASP.NET Core با DTO و تست بساز» |

**چرا همه‌چیز را در CLAUDE.md نگذاریم؟** رعایت، نه فقط بودجه. هر token در CLAUDE.md به تک‌تک گفت‌وگوها بارگذاری می‌شود. ۵٬۰۰۰ کلمه اسکافولد اندپوینت، playbookهای migration در EF Core، قراردادهای کامپوننت React و چک‌لیست استقرار را آنجا بریزید و در هر گفت‌وگو حدود ۶٬۵۰۰ token دستور اضافه حمل می‌کنید که ۹۰ درصد مواقع Claude به آن نیاز ندارد.

روی پنجره‌های ۱ میلیون tokenی مدل‌های فعلی دیگر بحران بودجه‌ی سابق با پنجره‌ی ۲۰۰K نیست. اما مشکل دوم هرگز نرفت و مهم‌تر هم شد: **یک CLAUDE.md طولانی با ثبات کمتری از یک CLAUDE.md کوتاه رعایت می‌شود.** راهنمای خود Anthropic هدف را زیر ۲۰۰ خط می‌گذارد چون قواعد زیر انبوه نویز دفن می‌شوند. ده قالب جریان کاری داخل CLAUDE.md یعنی ده مجموعه دستور که در هر کار بی‌ربط برای جلب توجه رقابت می‌کنند.

skillها هر دو را حل می‌کنند. بدنه‌ی skill فقط هنگام استفاده بارگذاری می‌شود، پس مطالب مرجع بلند تا وقتی لازم نشوند هزینه‌ای ندارند و قواعدی که هر جلسه مهم‌اند شلوغ نمی‌مانند.

skillها از [استاندارد باز Agent Skills](https://agentskills.io) پیروی می‌کنند؛ یک قابلیت اختصاصی Claude Code نیستند. همان فرمت `SKILL.md` در چند ابزار کدنویسی AI دیگر (Gemini CLI، Cursor، OpenAI Codex، GitHub Copilot و غیره) کار می‌کند، پس سرمایه‌گذاری روی نوشتن skill خوب قابل‌حمل است. طبق [مستندات رسمی Claude Code](https://code.claude.com/docs/en/skills)، Claude Code commandهای سفارشی را هم در skillها ادغام کرده: فایل `.claude/commands/deploy.md` و skill در `.claude/skills/deploy/SKILL.md` هر دو `/deploy` می‌سازند و یکسان کار می‌کنند؛ فرمت skill قابلیت‌های اختیاری بیشتری مثل فایل‌های پشتیبان، frontmatter برای کنترل فراخوانی و بارگذاری خودکار اضافه می‌کند.

### Claude چطور skillها را کشف و بارگذاری می‌کند؟

بارگذاری دو فاز دارد:

1. **فاز کشف (هر جلسه):** Claude پوشه‌های skill را اسکن می‌کند و همه‌ی **`description`ها** را در context بارگذاری می‌کند. این هزینه‌ی token کمی دارد؛ فقط متادیتای frontmatter است، نه محتوای کامل skill.
2. **فاز فراخوانی (بر اساس نیاز):** وقتی `/skill-name` می‌زنید یا تحلیل Claude با `description` یک skill تطبیق پیدا می‌کند، **محتوای کامل SKILL.md** وارد گفت‌وگو می‌شود.

یعنی نوشتن `description` دقیق و مشخص در frontmatter حیاتی است؛ Claude همین را برای تصمیم فراخوانی خودکار استفاده می‌کند.

## اولین skill را چطور بسازیم؟

مثال عملی: فرض کنید مدام از Claude می‌خواهید یک کنترلر جدید ASP.NET Core با الگوی مشخص اسکافولد کند؛ تزریق از طریق سازنده، نوع پاسخ درست، کامنت‌های XML. هر بار باید این را دوباره توضیح دهید. به‌جایش یک skill می‌سازید.

### قدم ۱، ساخت پوشه‌ی skill

skillها در `.claude/skills/` داخل پروژه (برای skillهای مخصوص پروژه) یا `~/.claude/skills/` (برای استفاده در همه‌ی پروژه‌ها) زندگی می‌کنند.

```bash
mkdir -p .claude/skills/scaffold-controller
```

### قدم ۲، نوشتن SKILL.md

فایل `.claude/skills/scaffold-controller/SKILL.md` را بسازید:

```yaml
---
name: scaffold-controller
description: Scaffold an ASP.NET Core controller with constructor injection, proper response types, and XML documentation comments. Use when the user asks to create a new controller or API endpoint.
argument-hint: [entity-name]
---
```

```markdown
# Scaffold ASP.NET Core Controller

Generate a new API controller for the `$ARGUMENTS` entity.

## Requirements

1. **File location**: `src/Api/Controllers/{EntityName}Controller.cs`
2. **Namespace**: Match the project's root namespace + `.Controllers`
3. **Base class**: Inherit from `ControllerBase`
4. **Attributes**: `[ApiController]` and `[Route("api/[controller]")]`
5. **Constructor injection**: Accept the service interface via constructor DI
6. **Response types**: Use `ActionResult<T>` return types with proper status codes
7. **XML comments**: Add `<summary>` docs on every public method
8. **Endpoints to generate**:
   - `GET /api/{entity}` - list all (with pagination parameters)
   - `GET /api/{entity}/{id}` - get by ID
   - `POST /api/{entity}` - create
   - `PUT /api/{entity}/{id}` - update
   - `DELETE /api/{entity}/{id}` - delete

## Code Style

- Use `IActionResult` for delete, `ActionResult<T>` for everything else
- Return `NotFound()` when entity is null, not an empty 200
- Use cancellation tokens on all async methods
- Follow the project's existing naming conventions from CLAUDE.md
```

### قدم ۳، صدا زدن skill

حالا از هر جلسه‌ی Claude Code در پروژه:

```
/scaffold-controller Product
```

Claude محتوای کامل SKILL.md را بارگذاری می‌کند، `$ARGUMENTS` را با «Product» جایگزین می‌کند و کنترلر را دقیقاً بر اساس مشخصات شما می‌سازد. هر بار. بدون کپی‌پیست. بدون drift در prompt.

می‌توانید بگذارید Claude خودش هم فراخوانی کند. اگر بنویسید «یک کنترلر جدید برای موجودیت Order بساز»، Claude توضیحات skillها را چک می‌کند، می‌بیند `scaffold-controller` تطبیق دارد («Scaffold an ASP.NET Core controller... Use when the user asks to create a new controller») و خودکار بارگذاری‌اش می‌کند.

## آناتومی یک SKILL.md

یک skill روی دیسک یک **پوشه** است، نه فایل تکی. نام پوشه نام skill می‌شود. داخل آن `SKILL.md` لازم است و بقیه اختیاری‌اند.

```text
my-skill/
├── SKILL.md          # required: frontmatter + instructions
├── scripts/          # optional: executable code Claude can run
├── references/       # optional: long-form docs loaded on demand
└── assets/           # optional: templates, schemas, sample files
```

خود `SKILL.md` دو بخش دارد: **frontmatter YAML** (پیکربندی) و **بدنه‌ی Markdown** (دستوراتی که Claude دنبال می‌کند).

### مرجع frontmatter

استاندارد Agent Skills مجموعه‌ی کوچک و قابل‌حملی از فیلدها تعریف می‌کند و Claude Code چند افزونه روی آن می‌گذارد. حداقل SKILL.md قانونی فقط دو فیلد است:

```yaml
---
name: my-skill
description: What this skill does and when to use it
---
```

مجموعه‌ی کامل همراه افزونه‌های Claude Code:

```yaml
---
# Agent Skills standard fields
name: my-skill
description: Scaffold an ASP.NET Core endpoint with DTOs, validation, and an integration test. Use when the user asks to add an endpoint or expose a feature over HTTP.
license: MIT
compatibility: Requires .NET 10 SDK and FluentValidation
metadata:
  author: codewithmukesh
  version: "1.0"

# Claude Code extensions
when_to_use: Use when user asks "add an endpoint", "create a route", or "new API"
argument-hint: [HTTP-method] [route] [entity]
arguments: [method, route, entity]
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Write Edit Grep Bash(dotnet build *)
model: sonnet
effort: high
context: fork
agent: Explore
paths: ["src/**/*.cs", "tests/**/*.cs"]
shell: bash
hooks:
  PreToolUse:
    - matcher: "Bash(git commit)"
      hooks:
        - type: command
          command: "./scripts/validate.sh"
---
```

**فیلدهای استاندارد Agent Skills** (قابل‌حمل بین Claude Code، Gemini CLI، Cursor، OpenAI Codex، Copilot و غیره):

| فیلد | لازم | کاربرد |
|-------|----------|--------------|
| `name` | بله | شناسه‌ی skill. باید با نام پوشه یکی باشد. ۱ تا ۶۴ کاراکتر، فقط حروف کوچک، عدد و خط تیره، بدون خط تیره‌ی ابتدا/انتها یا پشت‌سرهم. |
| `description` | بله | skill چه می‌کند و کی استفاده شود. حداکثر ۱٬۰۲۴ کاراکتر طبق استاندارد. برای فراخوانی خودکار حیاتی است؛ عبارت‌هایی که کاربر واقعاً تایپ می‌کند را داخلش بگذارید. |
| `license` | خیر | نام مجوز یا اشاره به `LICENSE.txt` همراه. |
| `compatibility` | خیر | نیازهای محیطی (محصول هدف، بسته‌های سیستمی، دسترسی شبکه). حداکثر ۵۰۰ کاراکتر. |
| `metadata` | خیر | نگاشت دلخواه رشته‌ای برای کلیدهای دلخواه (`author`، `version` و غیره). |
| `allowed-tools` | خیر | رشته‌ی جداشده با فاصله از ابزارهای پیش‌تأییدشده. در استاندارد آزمایشی است؛ Claude Code کامل پیاده‌سازی‌اش کرده. |

**افزونه‌های Claude Code** (فقط Claude Code؛ ابزارهای دیگر ممکن است نادیده بگیرند):

| فیلد | پیش‌فرض | کاربرد |
|-------|---------|--------------|
| `when_to_use` | - | عبارت‌های محرک اضافه که به `description` در فهرست skillها اضافه می‌شوند. سقف ترکیبی با `description` در فهرست Claude Code ۱٬۵۳۶ کاراکتر است (قابل تنظیم با `maxSkillDescriptionChars`). |
| `argument-hint` | - | در تکمیل خودکار نمایش داده می‌شود: `/my-skill [issue-number]` |
| `arguments` | - | آرگومان‌های نام‌دار موقعیتی برای جایگزینی `$name`. با `arguments: [issue, branch]`، `$issue` آرگومان اول و `$branch` دوم را می‌گیرد. |
| `disable-model-invocation` | `false` | با `true` فراخوانی خودکار بسته می‌شود؛ فقط `/name` دستی. همچنین skill در subagentها پیش‌بارگذاری نمی‌شود. |
| `user-invocable` | `true` | با `false` از منوی `/` پنهان می‌شود. دانش پس‌زمینه‌ی مخصوص Claude. |
| `model` | ارث‌بری | بازنویسی مدل فقط برای همین نوبت. در تنظیمات ذخیره نمی‌شود و prompt بعدی مدل جلسه را برمی‌گرداند. |
| `effort` | ارث‌بری | بازنویسی سطح effort: `low`، `medium`، `high`، `xhigh` یا `max`. |
| `context` | - | با `fork` در subagent ایزوله با پنجره‌ی تازه اجرا می‌شود. |
| `agent` | `general-purpose` | نوع subagent وقتی `context: fork` است: `Explore`، `Plan`، `general-purpose` یا agent سفارشی از `.claude/agents/`. |
| `paths` | - | الگوهای glob که بارگذاری خودکار را شرطی می‌کنند. skill فقط وقتی خودکار بارگذاری می‌شود که با فایل‌های منطبق کار کنید. |
| `shell` | `bash` | شل برای بلوک‌های `` !`command` ``. در ویندوز `powershell` بگذارید (نیازمند `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`). |
| `hooks` | - | hookهای چرخه‌ی حیات محدود به همین skill. |

می‌توانید skill را با CLI به نام [`skills-ref`](https://github.com/agentskills/agentskills/tree/main/skills-ref) در برابر استاندارد اعتبارسنجی کنید؛ اگر می‌خواهید skillهایی منتشر کنید که در چند ابزار AI کار کنند مفید است.

### فیلد `allowed-tools`

به‌طور پیش‌فرض Claude Code قبل از اجرای ابزارهایی مثل Write، Edit یا Bash اجازه می‌پرسد. فیلد `allowed-tools` ابزارهای خاص را در طول فعال بودن skill پیش‌تأیید می‌کند تا کار وسط اسکافولد روی هر دیالوگ اجازه متوقف نشود. می‌توانید به هر اندازه‌ای ریز یا کلی باشید:

```yaml
# Broad: allow all Bash and Read operations (space-separated string)
allowed-tools: Bash Read

# Granular: only allow specific command patterns
allowed-tools: Bash(dotnet build *) Bash(dotnet test *) Read Edit

# Very granular: YAML list with domain-scoped web fetches
allowed-tools:
  - Read
  - Grep
  - WebFetch(domain:learn.microsoft.com)
```

سینتکس `Bash()` تطبیق glob دارد: `Bash(dotnet *)` هر دستور شروع‌شده با `dotnet` را اجازه می‌دهد و `Bash(npm install)` فقط همان دستور دقیق را.

نظر من: **در `allowed-tools` مخصوصاً برای `Bash` دقیق باشید.** skillی با `allowed-tools: Bash` می‌تواند هر دستور شل را بدون پرسیدن اجرا کند. برای یک skill پژوهشی فقط‌خواندنی قابل‌اعتماد اشکالی ندارد، اما برای skill استقرار خطرناک است. همیشه مجوز Bash را به دستورات دقیق مورد نیاز محدود کنید.

### ماتریس کنترل فراخوانی

دو فیلد بولی `disable-model-invocation` و `user-invocable` کنترل دقیق اینکه چه کسی skill را صدا بزند می‌دهند:

| پیکربندی | شما `/name` می‌زنید | Claude خودکار | استفاده |
|--------------|------------------|-------------------|----------|
| هر دو پیش‌فرض | بله | بله | بیشتر skillها؛ همه‌جا در دسترس |
| `disable-model-invocation: true` | بله | خیر | عملیات خطرناک: deploy، migration دیتابیس |
| `user-invocable: false` | خیر | بله | دانش پس‌زمینه که Claude باید بداند ولی شما صدا نمی‌زنید |
| هر دو تنظیم | خیر | خیر | عملاً غیرفعال؛ این کار را نکنید |

روی هر skillی که به سیستم‌های بیرونی می‌نویسد `disable-model-invocation: true` می‌گذارم؛ استقرارها، migrationهای EF Core روی محیط‌های مشترک، تغییرات زیرساخت با Terraform. نمی‌خواهم Claude خودش تصمیم بگیرد وقت استقرار production است.

### آرگومان‌ها و متغیرهای جایگزینی

skillها آرگومان‌ها را با جایگزینی رشته می‌گیرند:

| متغیر | محتوا | مثال |
|----------|-----------------|---------|
| `$ARGUMENTS` | همه‌ی آرگومان‌ها به‌صورت یک رشته | `/fix 123 urgent` ← `"123 urgent"` |
| `$ARGUMENTS[0]` یا `$0` | آرگومان اول | `"123"` |
| `$ARGUMENTS[1]` یا `$1` | آرگومان دوم | `"urgent"` |
| `${CLAUDE_SESSION_ID}` | شناسه‌ی جلسه‌ی فعلی | برای لاگ و همبستگی |

اگر skill جایی در بدنه `$ARGUMENTS` را استفاده نکند، Claude Code خودکار `ARGUMENTS: <value>` را به انتهای محتوا اضافه می‌کند. اما توصیه می‌کنم صریح باشید و `$ARGUMENTS` را دقیقاً همان جایی بگذارید که معنا دارد:

```yaml
---
name: migrate-component
argument-hint: [component-name] [source-framework] [target-framework]
---

Migrate the `$0` component from $1 to $2.

1. Read the existing $1 component
2. Analyze its props, state, and lifecycle methods
3. Rewrite in $2 following the project's conventions
4. Preserve all existing behavior and tests
```

فراخوانی: `/migrate-component SearchBar React Vue`

## ساخت یک skill واقعی، تولیدکننده‌ی اندپوینت .NET

یک skill جدی‌تر بسازیم: تولید کامل یک اندپوینت Minimal API در ASP.NET Core همراه DTOهای درخواست/پاسخ، اعتبارسنجی، لایه‌ی سرویس و تست integration. این همان skillی است که در پروژه‌های .NET خودم استفاده می‌کنم.

فایل `.claude/skills/gen-endpoint/SKILL.md`:

```yaml
---
name: gen-endpoint
description: Generate a complete ASP.NET Core Minimal API endpoint with DTOs, validation, service interface, and integration test. Use when asked to create a new endpoint or API route.
argument-hint: [HTTP-method] [route] [entity-name]
allowed-tools: Read Write Edit Grep Glob Bash(dotnet build *)
---
```

````markdown
# Generate Minimal API Endpoint

Create a complete endpoint for **$2** using **$0 $1**.

## Step 1: Analyze the Project Structure

Before generating anything:
- Read the existing project structure using Glob
- Find existing endpoint registrations to match the pattern
- Check for existing DTOs, services, and validation patterns
- Read CLAUDE.md for project-specific conventions

## Step 2: Generate Request and Response DTOs

Location: `src/Api/Contracts/{EntityName}/`

- `{Method}{EntityName}Request.cs` - request DTO with data annotations
- `{EntityName}Response.cs` - response DTO (reuse if it already exists)

Use records for DTOs. Include XML documentation.

## Step 3: Add FluentValidation Validator

Location: `src/Api/Validators/`

- `{Method}{EntityName}RequestValidator.cs`
- Validate all required fields, string lengths, and business rules
- Use `.WithMessage()` for every rule - no default messages

## Step 4: Create or Update Service Interface and Implementation

- Interface: `src/Api/Services/I{EntityName}Service.cs`
- Implementation: `src/Api/Services/{EntityName}Service.cs`
- Add only the method needed for this endpoint
- Use CancellationToken on all async methods
- Return a Result type if the project uses one, otherwise throw on not-found

## Step 5: Register the Endpoint

Location: Follow the project's existing endpoint registration pattern.

```csharp
app.Map{Method}("{route}", async (
    [{FromBody/FromRoute/FromQuery}] {RequestType} request,
    I{EntityName}Service service,
    CancellationToken ct) =>
{
    // implementation
})
.WithName("{Method}{EntityName}")
.WithOpenApi()
.Produces<{ResponseType}>(StatusCodes.Status{XXX})
.ProducesValidationProblem();
```

## Step 6: Register in DI Container

Add the service registration in the appropriate DI extension method.

## Step 7: Generate Integration Test

Location: `tests/Api.IntegrationTests/{EntityName}/`

- Test the happy path
- Test validation failures (400)
- Test not-found scenarios (404) where applicable
- Use WebApplicationFactory

## Step 8: Build Verification

Run `dotnet build` on the solution. Fix any compilation errors before reporting done.
````

حالا تولید یک اندپوینت کامل با DTO، اعتبارسنجی، لایه‌ی سرویس و تست‌ها یک دستور است:

```
/gen-endpoint POST /api/products Product
```

Claude skill را می‌خواند، `$0` را با POST، `$1` را با `/api/products` و `$2` را با Product جایگزین می‌کند، ساختار پروژه‌ی موجودتان را برای تطبیق الگوها تحلیل می‌کند و همه‌چیز را می‌سازد. فیلد `allowed-tools` تضمین می‌کند می‌تواند فایل بخواند، بنویسد، کدبیس را جستجو کند و `dotnet build` اجرا کند، بدون اینکه وسط هر قدم برای اجازه مزاحمتان شود.

## نمی‌خواهید SKILL.md را دستی بنویسید؟ از skill-creator استفاده کنید

همه‌ی بالا فرض می‌کرد `SKILL.md` را دستی از یک قالب می‌نویسید؛ همان روشی که هر skill در dotnet-agent-kit ساخته شد. اما حالا یک skill رسمی از Anthropic منتشر شده که **برای شما skill می‌سازد**: `skill-creator` از [مارکت‌پلیس claude-plugins-official](https://github.com/anthropics/claude-plugins-official).

این یک جریان کاری گفت‌وگویی است، نه generator. مارکت‌پلیس `claude-plugins-official` به‌طور خودکار در هر نصب Claude Code موجود است، پس فقط کافی است پلاگین را نصب کنید:

```bash
# Inside a Claude Code session
/plugin install skill-creator
```

بعد با توصیف خواسته‌تان شروع کنید:

```
/skill-creator I want a skill that scaffolds an EF Core entity with a configuration class and a migration
```

skill شما را در پنج فاز راهنمایی می‌کند:

1. **ثبت قصد**؛ skill چه کاری کند، کی فعال شود، خروجی مورد انتظار چیست.
2. **مصاحبه و تحقیق**؛ درباره‌ی حالت‌های مرزی، ورودی/خروجی نمونه، وابستگی‌ها و skillهای مشابه در پروژه می‌پرسد.
3. **نوشتن SKILL.md**؛ frontmatter و بدنه را طبق همان الگوهای بخش آناتومی می‌نویسد.
4. **تولید promptهای تست و eval (اختیاری)**؛ چند مورد تست کمی پیش‌نویس می‌کند تا واریانس و دقت فعال‌سازی را بسنجید.
5. **بهینه‌سازی description**؛ یک پاس جداگانه فیلد `description` را برای فعال‌سازی خودکار بهتر بازنویسی می‌کند. بیشترین ارزشی که از آن گرفته‌ام همین بخش است.

### skill-creator در برابر نوشتن دستی

| وضعیت | نوشتن دستی SKILL.md | skill-creator |
|---|---|---|
| از قبل prompt کارآمدی برای پیست دارید | بله، سریع‌تر | - |
| اولین skill عمرتان | - | بله، شیب یادگیری کمتر |
| تکرار مبتنی بر eval می‌خواهید | - | بله |
| description خودبهینه برای فراخوانی خودکار می‌خواهید | - | بله |
| skill ساده‌ی ۲۰ خطی | بله | زیادی است |
| کپی الگوی شناخته‌شده روی ۱۰ skill | بله، کپی‌پیست | - |

نظر من: بیشتر skillها را هنوز دستی می‌نویسم چون در آن سریعم و دقیقاً می‌دانم بدنه چطور باید خوانده شود. اما وقتی عبارت‌های محرک واضح نیستند سراغ `skill-creator` می‌روم. بهینه‌سازی `description` به‌تنهایی در skillهایی که نمی‌فهمیدم چرا فراخوانی خودکار از دست می‌رود یا روی promptهای اشتباه فعال می‌شود، ۲ تا ۳ دور بازنویسی را حذف کرد.

## skillها را کجا ذخیره کنیم؟

skillها در سطوح مختلفی ذخیره می‌شوند و ترتیب اولویت مهم است:

| سطح | مکان | در دسترس چه کسی | مناسب برای |
|------|----------|-----------|----------|
| **Enterprise** | تنظیمات مدیریت‌شده | همه‌ی کاربران سازمان | استقرار، امنیت و انطباق سازمانی |
| **Personal** | `~/.claude/skills/my-skill/` | فقط شما، همه‌ی پروژه‌ها | ابزارهای بهره‌وری شخصی |
| **Project** | `.claude/skills/my-skill/` | هر کسی که مخزن را clone کند | جریان‌های کاری تیم، generatorهای پروژه |
| **Plugin** | `<plugin>/skills/my-skill/` | هر جا پلاگین فعال باشد | ابزار توزیع‌شده |

**اولویت در تضاد نام:** Enterprise > Personal > Project. اگر یک `/deploy` هم در سطح شخصی و هم در پروژه دارید، نسخه‌ی شخصی برنده است. skillهای پلاگین از namespace به شکل `plugin-name:skill-name` استفاده می‌کنند، پس هرگز با بقیه تداخل نمی‌کنند؛ `/deploy` پروژه و `/my-kit:deploy` یک پلاگین کنار هم می‌مانند.

### اشتراک skillها با version control

skillهای سطح پروژه در `.claude/skills/` هستند، یعنی وقتی کامیتشان کنید **خودکار نسخه‌بندی می‌شوند**. کل تیم با clone کردن مخزن همان skillها را می‌گیرد.

به این فکر کنید: به‌جای مستند کردن «قالب prompt برای تولید اندپوینت جدید این است» در ویکی‌ای که کسی نمی‌خواند، skill را در مخزن کامیت کنید. اعضای جدید تیم با `git pull` آن را می‌گیرند. به‌روزرسانی‌ها از code review عادی می‌گذرند. skill و کدی که تولید می‌کند در یک مخزن زندگی می‌کنند.

من همه‌ی skillهای پروژه‌ام را نسخه‌بندی می‌کنم. مخزن APIهای .NET و فرانت‌اند Reactم هر کدام پوشه‌ی `.claude/skills/` خودشان را دارند تا هر همکار (انسان یا AI) از لحظه‌ی clone همان جریان‌های اسکافولد، migration و بازبینی را دنبال کند.

### پشتیبانی از monorepo

Claude Code خودکار skillها را در پوشه‌های تودرتوی `.claude/skills/` کشف می‌کند. در یک monorepo هر پکیج می‌تواند skill خودش را داشته باشد:

```
my-monorepo/
├── .claude/skills/shared-lint/SKILL.md
├── packages/
│   ├── api/
│   │   └── .claude/skills/gen-endpoint/SKILL.md
│   └── web/
│       └── .claude/skills/gen-component/SKILL.md
```

وقتی در `packages/api/` کار می‌کنید، Claude هم `shared-lint` مشترک را می‌بیند و هم `gen-endpoint` مخصوص پکیج را. در تضاد نام، skillهای مخصوص پکیج اولویت دارند.

## skillها چه قابلیت‌های پیشرفته‌ای دارند؟

وقتی skillهای پایه عادی شدند، این چهار قابلیت جایی است که skill کارهایی می‌کند که با prompt کپی‌پیست‌شده سخت بود.

### تزریق context پویا با دستورات shell

سینتکس `` !`command` `` دستورات shell را **قبل از دیدن محتوای skill توسط Claude** اجرا می‌کند و داده‌ی زنده را داخل prompt می‌ریزد. این پیش‌پردازش است؛ دستور فوراً اجرا می‌شود و خروجی‌اش جای placeholder را می‌گیرد.

```yaml
---
name: pr-review
description: Review a pull request with full context
context: fork
agent: Explore
allowed-tools: Bash(gh *)
---
```

```markdown
# Pull Request Review

## Context (live data)
- **Changed files:** !`gh pr diff --name-only`
- **PR description:** !`gh pr view --json body --jq .body`
- **Test status:** !`gh pr checks`

## Your Task

Review this PR for:
1. Code quality and .NET best practices
2. Missing null checks or validation
3. Performance concerns
4. Test coverage gaps

Provide feedback as a numbered list with file:line references.
```

### واگذاری به subagent

با `context: fork` skill در یک subagent ایزوله با پنجره‌ی context تازه اجرا می‌شود. فیلد `agent` نوع subagent را تعیین می‌کند؛ مثلاً `Explore` برای تحلیل فقط‌خواندنی یا `Plan` برای تحقیق معماری. این برای کارهایی مناسب است که حجم کاوششان زیاد است و نمی‌خواهید گفت‌وگوی اصلی را شلوغ کند؛ نتیجه به‌صورت خلاصه به جلسه برمی‌گردد.

### بازنویسی مدل

فیلد `model` اجازه می‌دهد skill فارغ از مدل پیش‌فرض جلسه روی مدل دیگری اجرا شود:

```yaml
---
name: quick-lint
description: Quick code style check
model: haiku
---
```

برای بهینه‌سازی هزینه مفید است. یک skill ساده‌ی lint یا فرمت به Opus نیاز ندارد؛ Haiku با کسری از هزینه انجامش می‌دهد. برای skillهای تحلیل فقط‌خواندنی `model: haiku` و برای skillهای تولید کد که کیفیت مهم است اما به استدلال سطح Opus نیاز ندارید `model: sonnet` می‌گذارم.

### Extended Thinking در skillها

کلمه‌ی `ultrathink` را هر جای محتوای skill بگذارید تا حالت extended thinking فعال شود. به Claude زمان استدلال بیشتری برای تحلیل پیچیده می‌دهد:

```yaml
---
name: architecture-review
description: Deep architecture review with extended reasoning
context: fork
agent: general-purpose
---

# Architecture Review (ultrathink)

Analyze the architecture of this .NET solution:
1. Map the dependency graph between projects
2. Identify circular dependencies
3. Evaluate adherence to Clean Architecture principles
4. Flag any violations of SOLID principles
5. Recommend specific refactoring steps
```

`ultrathink` را برای skillهایی نگه می‌دارم که واقعاً استدلال معماری دارند، نه تولید کد ساده. زمان پاسخ و مصرف token را بیشتر می‌کند.

### hookهای محدود به skill

skillها می‌توانند [hookهای چرخه‌ی حیات](https://code.claude.com/docs/en/hooks) خودشان را تعریف کنند که فقط وقتی skill فعال است اجرا می‌شوند:

```yaml
---
name: safe-deploy
description: Deploy with safety checks
disable-model-invocation: true
hooks:
  PreToolUse:
    - matcher: "Bash(git push *)"
      hooks:
        - type: command
          command: "./scripts/pre-push-check.sh"
---
```

این hook اسکریپت `pre-push-check.sh` را قبل از هر `git push` اجرا می‌کند، اما فقط وقتی `/safe-deploy` فعال است؛ جلسه‌های عادی Claude Code را تحت تأثیر قرار نمی‌دهد.

## رد کردن کدهای تکراری، dotnet-agent-kit برای توسعه‌دهندگان .NET

اگر توسعه‌دهنده‌ی .NET هستید لازم نیست همه‌ی این skillها را از صفر بنویسید. من نوشتم و به‌صورت **dotnet-agent-kit** متن‌باز کردم؛ یک پلاگین Claude Code که به محض نصب یک راه‌اندازی کامل .NET 10 / C# 14 می‌دهد.

از نسخه‌ی v0.15.0 این کیت شامل این‌هاست:

- **۳۷ skill**: ۲۶ دانش‌محور شامل معماری (`architecture-advisor`، `modular-slices`)، الگوهای runtime (`ef-core`، `minimal-api`، `authentication`، `caching`، `resilience`، `messaging`)، امنیت API (`resource-authorization`، `api-hardening`، `rate-limiting`)، observability (`logging`، `opentelemetry`) و زیرساخت (`docker`، `aspire`، `ci-cd`)، به‌علاوه ۱۱ skill جریان کاری که مثل slash command اجرا می‌شوند.
- **۱۱ slash command**: `/dotnet-init`، `/spec`، `/verify`، `/tdd`، `/scaffold` (یک برش کامل فیچر با `IEndpoint`، `IHandler` دارای `TypedResults`، validator FluentValidation و تست integration می‌سازد)، `/code-review`، `/build-fix`، `/migrate`، `/de-sloppify`، `/wrap-up` و `/doctor`. دستور `/verify health` کارنامه‌ی درجه‌بندی‌شده‌ی کدبیس می‌دهد و `/verify security` یک اسکن امنیتی ۷ لایه اجرا می‌کند.
- **۳ agent**: `code-reviewer` (فقط‌خواندنی، با حافظه‌ی پروژه)، `build-error-resolver` و `refactor-cleaner` (که در git worktree ایزوله کار می‌کند). دانش دامنه در skillهاست، پس agent فقط جایی هست که context جدا یا محدودیت ابزار ارزش هزینه‌اش را دارد.
- **۲۴ ابزار MCP مبتنی بر Roslyn** که اجازه می‌دهند Claude راه‌حل شما را معنایی query کند: `find_references`، `find_dead_code`، `detect_antipatterns`، `detect_circular_dependencies`، `get_endpoint_map`، `analyze_change_impact` و بیشتر. سرور از طریق `dotnet dnx` اجرا می‌شود، پس چیز اضافه‌ای نصب نمی‌کنید.
- **۸ rule**، hookهای محافظ (یک SessionStart که فهرست skillها را در مخزن‌های .NET بارگذاری می‌کند، یک محافظ Bash، فرمت یک بار در هر نوبت، restore پس از تغییر `.csproj` و یک محافظ slop) و **۷ قالب پروژه**.

### این کیت واقعاً چه کمکی به توسعه‌دهندگان .NET می‌کند؟

سه برد مشخص:

1. **از کار نوشتن skill صرف‌نظر می‌کنید.** پلاگین را نصب کنید و playbookها را همان لحظه بگیرید. دستور `/scaffold` کیت به‌تنهایی جای هفته‌ها نوشتن skill اختصاصی پروژه را می‌گیرد: یک برش کامل فیچر با اعتبارسنجی، مدیریت خطای `TypedResults`، متادیتای OpenAPI و تست integration، در همان معماری‌ای که کدبیس شما دارد.
2. **Claude از تولید الگوهای قدیمی .NET دست می‌کشد.** Claude Code به‌طور پیش‌فرض `DateTime.Now` می‌نویسد، EF Core را داخل انتزاع‌های repository می‌پیچد و `new HttpClient()` می‌سازد، چون همین الگوها در داده‌های آموزشی قدیمی غالب‌اند. ruleها و skillهای کیت خودکار به سمت `TimeProvider`، `DbContext` مستقیم و `IHttpClientFactory` هدایتش می‌کنند. بدون چرخه‌های اصلاح «این الگو را درست کن».
3. **MCP مبتنی بر Roslyn ناوبری کدبیس را دقیق‌تر می‌کند.** به‌جای خواندن کل فایل‌های `.cs` برای پیدا کردن callerها یا تشخیص وابستگی‌های چرخه‌ای، Claude queryهای معنایی Roslyn می‌زند. در بنچمارک من از ۵۵ سؤال روی پنج راه‌حل متن‌باز، دقت از ۶۱ به ۹۲ رسید و فراخوانی ابزار از ۱۳۷ به ۶۲ کاهش یافت.

کیت همچنین یک **پیاده‌سازی مرجع** برای همه‌چیز این مقاله است: skillها همان الگوهای `SKILL.md` را دنبال می‌کنند، مطالب مرجع عمیق را در پوشه‌ی `references/` می‌گذارند که بر اساس نیاز بارگذاری می‌شود، و همان فعال‌سازی خودکار بهینه‌شده‌ی `description` را به کار می‌برند. اگر می‌خواهید طراحی skill را با خواندن skillهای خوب یاد بگیرید، مخزن را clone کنید و `skills/modular-slices/SKILL.md` یا `skills/scaffold/SKILL.md` را بخوانید.

## skill در برابر rule در برابر hook، کدام را کجا؟

Claude Code سه مکانیزم سفارشی‌سازی دارد: skillها، ruleها (CLAUDE.md) و hookها. هر کدام مشکل متفاوتی را حل می‌کنند و قاطی کردنشان یا به context هدررفته می‌رسد یا به خودکارسازی از دست رفته.

تصمیم معمولاً به یک سؤال برای هر کار برمی‌گردد:

| سؤال | اگر بله، استفاده کنید | مثال |
|----------|-------------|-------------|
| Claude باید همیشه این را بداند؟ | **Rules** (CLAUDE.md) | «تورفتگی ۲ فاصله»، «این پروژه Minimal API است نه controller» |
| جریان کاری چندمرحله‌ای تکرارشونده است؟ | **Skills** | «اندپوینت CRUD بساز»، «ماژول فیچر React را اسکافولد کن» |
| چیزی باید خودکار قبل/بعد از ابزار اجرا شود؟ | **Hooks** | «بعد از هر ویرایش فایل `dotnet format` بزن»، «قبل از commit lint کن» |
| آرگومان یا پارامتر لازم دارد؟ | **Skills** | `/gen-endpoint POST /api/products Product` |
| یک قرارداد یک‌خطی است؟ | **Rules** | «همیشه `ILogger<T>`، هرگز `ILoggerFactory`» |
| باید بدون دخالت Claude اجرا شود؟ | **Hooks** | اسکریپت‌های shell که با تغییر فایل یا استفاده از ابزار فعال می‌شوند |
| به context یا subagent جدا نیاز دارد؟ | **Skills** (`context: fork`) | تحقیق عمیق، بازنویسی بزرگ مقیاس |

**قاعده‌ی عملی:** اگر *چه کاری انجام شود* را توصیف می‌کنید، skill. اگر *چیزها چطور هستند* را توصیف می‌کنید، rule. اگر *چه چیزی خودکار باید اتفاق بیفتد* را توصیف می‌کنید، hook.

مثال مشخص: می‌خواهید Claude همیشه بعد از تغییر فایل‌های C# تست‌ها را اجرا کند.

- **به‌عنوان rule** (CLAUDE.md): «بعد از هر تغییر فایل `.cs`، `dotnet test` را اجرا کن.» کار می‌کند اما Claude ممکن است فراموش کند؛ پیشنهاد است نه اجبار.
- **به‌عنوان hook** (settings.json): یک hook از نوع `PostToolUse` روی `Edit` که `dotnet test` را اجرا می‌کند. خودکار، تضمینی، بدون نیاز به دخالت Claude. انتخاب درست همین است.
- **به‌عنوان skill**: زیادی است؛ این یک playbook چندمرحله‌ای نمی‌خواهد.

مثال دیگر: یک فرایند استاندارد برای ساخت migration جدید EF Core می‌خواهید.

- **به‌عنوان rule**: برای CLAUDE.md خیلی پیچیده است؛ ساخت migration یعنی چک کردن DbContext، قراردادهای نام‌گذاری، اجرای دستور و بررسی خروجی.
- **به‌عنوان hook**: برای hook خیلی پیچیده است؛ hookها برای اقدام‌های پیش/پس کوتاه‌اند نه جریان کاری چندمرحله‌ای.
- **به‌عنوان skill**: تطبیق کامل؛ `/gen-migration AddProductTable` یک فرایند قدم‌به‌قدم را راه می‌اندازد.

## skill بد در برابر skill خوب چه شکلی است؟

دو skill با یک هدف. یکی هر بار خروجی نامنظم می‌دهد و دیگری کدی می‌سازد که از اجرای اول با الگوهای پروژه می‌خواند. تفاوت در ساختار است، نه طول.

**بد: همه‌چیز درهم، description مبهم، بدون ساختار:**

```yaml
---
name: gen-code
description: Generate code
---

Generate some code for the user. Make sure it follows best practices
and is well-tested. Use the existing patterns in the project.
```

این skill به‌زور قابل استفاده است. `description` با هر درخواست کدنویسی تطبیق پیدا می‌کند، پس فراخوانی خودکار یا دائم فعال می‌شود یا هرگز (بسته به وزن بقیه‌ی skillها در فهرست). بدنه خیلی کلی است که خروجی یکدست بدهد؛ `/gen-code` روز دوشنبه و جمعه چیدمان فایل، نام‌گذاری و پوشش تست متفاوتی برمی‌گرداند.

**بهتر: `description` مشخص، قدم‌های ساختاریافته، دسترسی محدود:**

```yaml
---
name: gen-service
description: Generate a .NET service class with interface, DI registration, and unit test. Use when the user asks to create a new service or business logic layer.
argument-hint: [service-name]
allowed-tools: Read Write Edit Grep Glob
---

# Generate Service for $ARGUMENTS

## Step 1: Analyze existing services
Find existing service patterns using Grep: interface naming, DI registration location, test structure.

## Step 2: Generate interface
Location: `src/Application/Interfaces/I{ServiceName}Service.cs`
- One method per operation, async with CancellationToken
- XML documentation on every method

## Step 3: Generate implementation
Location: `src/Infrastructure/Services/{ServiceName}Service.cs`
- Constructor inject dependencies (ILogger, DbContext)
- Implement all interface methods

## Step 4: Register in DI
Add scoped registration in the appropriate extension method.

## Step 5: Generate unit test
Location: `tests/Application.UnitTests/{ServiceName}ServiceTests.cs`
- Use NSubstitute for mocking
- Test happy path + error cases
```

نسخه‌ی خوب چهار برابر بلندتر است اما از اولین فراخوانی هزینه‌اش را درمی‌آورد. به Claude دقیقاً می‌گوید فایل‌ها کجا بروند، چه قراردادهایی دنبال شوند و چه چیزی تست شود؛ پس خروجی با بقیه‌ی کدبیس جور درمی‌آید و به دو سه دور prompt اصلاحی نیاز پیدا نمی‌کند. **یک skill ۲۰۰ خطی خوب‌ساختاردهنده context بیشتری از یک skill ۲۰ خطی مبهم ذخیره می‌کند**؛ نسخه‌ی مبهم tokenها را از طریق promptهای اصلاحی هدر می‌دهد که بیشتر از ساختار اضافه هزینه دارد.

## الگوهای طراحی skill که چند بار بازنویسی طول کشید

بیشتر این درس‌ها از ساختن skillهایی آمد که در dotnet-agent-kit منتشر می‌شوند؛ همان‌هایی که دو سه بار قبل از فعال‌سازی مطمئن و خروجی یکدست بازنویسی کردم.

### ۱. description را مثل عبارت جستجو بنویسید

`description` همان چیزی است که Claude برای فراخوانی خودکار استفاده می‌کند. اول مثل یک مستندنویس می‌نوشتم:

```yaml
# Bad - too formal, doesn't match natural language
description: A comprehensive tool for generating ASP.NET Core endpoints with full pipeline integration
```

Claude هرگز خودکار فراخوانی‌اش نمی‌کرد چون کسی نمی‌گوید «ابزار جامع برای تولید». چیزی که توسعه‌دهنده واقعاً تایپ می‌کند «این اندپوینت را اضافه کن» یا «یک route بساز» است. با همین تطبیق دهید:

```yaml
# Good - matches how people actually talk
description: Scaffold a full ASP.NET Core endpoint with DTOs, validation, handler, and integration test. Use when the user says "add an endpoint", "create a route", "new API", or asks to expose a feature over HTTP.
```

عبارت‌هایی که واقعاً تایپ می‌کنید را بگذارید. Claude با متن `description` تطبیق می‌دهد. بازنویسی description برای تطبیق با عبارت‌های محرک طبیعی تنها تغییری بود که فراخوانی خودکار را واقعاً قابل‌استفاده کرد؛ قبلش همیشه دستی `/skill-name` می‌زدم.

### ۲. SKILL.md را زیر ۵۰۰ خط نگه دارید

skill اسکافولد اندپوینتم از ۲۰۰ خط شروع شد و به ۸۰۰ رسید. در ۸۰۰ خط، خود skill حدود ۱۲ درصد پنجره‌ی context را مصرف می‌کرد، قبل از اینکه Claude حتی یک فایل `.cs` بخواند. کیفیت خروجی افت کرد چون جای کمتری برای نگه داشتن handlerها، validatorها و entityهای EF موجود بود که باید با آن‌ها تطبیق می‌داد.

راه‌حل: **مطالب مرجع را به فایل‌های جدا منتقل کنید** و از SKILL.md به آن‌ها ارجاع دهید:

```markdown
# In SKILL.md
For Result-pattern + FluentValidation conventions, read `.claude/docs/endpoint-conventions.md`.
For EF Core configuration rules, read `.claude/docs/ef-core-standards.md`.
```

بعد از بازسازی، skill به حدود ۲۰۰ خط (حدود ۳ درصد context) رسید و مستندات مرجع فقط وقتی Claude واقعاً لازم دارد بارگذاری می‌شوند. این حدود ۹ درصد پنجره‌ی context را آزاد کرد؛ به اندازه‌ی نگه داشتن ۲ تا ۳ فایل `.cs` بیشتر هنگام اسکافولد که معمولاً مهم‌ترین چیز برای تطبیق با الگوهای پروژه است.

[مستندات Claude Code](https://code.claude.com/docs/en/skills) صریحاً توصیه می‌کند `SKILL.md` زیر ۵۰۰ خط بماند و مطالب مرجع تفصیلی به فایل جدا برود.

### ۳. روی skillهای مخرب محافظ بگذارید

اگر skill به چیزی بیرونی می‌نویسد (دیتابیس، API راه دور، ارائه‌دهنده‌ی هاستینگ) فرض کنید Claude می‌تواند خودش تصمیم بگیرد وقت اجرایش است. فراخوانی خودکار روی description تطبیق می‌کند و یک جمله‌ی معمولی در چت کافی است. هر چیزی برگشت‌ناپذیر این را لازم دارد:

```yaml
disable-model-invocation: true
```

بدون استثنا. استقرار، migrationهای EF Core روی دیتابیس مشترک، اجرای Terraform، force-push؛ اگر برگشت‌ناپذیر است Claude حق ندارد تصمیم بگیرد کی اجرا شود.

### ۴. برای قالب‌ها و مثال‌ها از فایل پشتیبان استفاده کنید

به‌جای تزریق یک قالب کد ۵۰ خطی داخل SKILL.md، آن را در فایل پشتیبان بگذارید:

```
.claude/skills/gen-endpoint/
├── SKILL.md
├── templates/
│   ├── endpoint.cs.tmpl
│   ├── dto.cs.tmpl
│   └── test.cs.tmpl
└── examples/
    └── product-endpoint.md
```

در SKILL.md به آن‌ها ارجاع دهید:

```markdown
Read the endpoint template from `templates/endpoint.cs.tmpl` and adapt it.
See `examples/product-endpoint.md` for a complete example of the expected output.
```

این SKILL.md را تمیز نگه می‌دارد و قالب‌ها را مستقل قابل نگهداری می‌کند.

### ۵. هر دو مسیر فراخوانی را تست کنید

یک skill هم دستی (`/skill-name`) صدا زده می‌شود و هم خودکار (Claude با description تطبیق می‌دهد). هر دو را تست کنید:

1. **تست دستی:** `/skill-name` را با آرگومان بزنید. خروجی درست است؟
2. **تست فراخوانی خودکار:** کار را با زبان طبیعی بدون slash command توصیف کنید. Claude skill را برمی‌دارد؟
3. **تست منفی:** کار بی‌ربطی توصیف کنید. Claude از بارگذاری skill خودداری می‌کند؟

skillهایی داشته‌ام که دستی بی‌نقص کار می‌کردند ولی هرگز خودکار فعال نمی‌شدند چون description خیلی مبهم بود. و skillهایی که هر سومین prompt فعال می‌شدند چون description خیلی کلی بود.

## skillهای همراه Claude Code

Claude Code حالا چند skill مبتنی بر prompt همراه دارد که می‌توانید همان لحظه استفاده کنید. برخلاف commandهای داخلی (`/help`، `/compact`) که منطق ثابت اجرا می‌کنند، skillهای همراه به Claude دستورات تفصیلی می‌دهند و اجازه می‌دهند کار را با ابزارها orchestrate کند؛ پس مثل skillهای خودتان رفتار می‌کنند.

> **چه کسی صدایشان می‌زند عوض شده.** Claude بعضی skillهای همراه را وقتی مرتبط به نظر برسند خودکار صدا می‌زند، اما **`/verify` و `/code-review` از نسخه‌ی v2.1.215 به بعد فقط وقتی اجرا می‌شوند که خودتان صریح صدا بزنید.** هر دو طولانی و پرtoken‌اند، پس تغییر کنترل زمان این هزینه را به شما می‌دهد. اگر جریان کاری‌ای ساختید که Claude خودش `/code-review` را فعال کند، دیگر این کار را نمی‌کند؛ خودتان صدا بزنید یا در hook بپیچید.
>
> برای خاموش کردن کامل skillهای همراه، تنظیم `disableBundledSkills` را استفاده کنید. همه را خاموش می‌کند به‌جز `/doctor` که طبق طراحی قابل تایپ می‌ماند.

### `/code-review`

بازبینی چندبعدی تغییرات اخیر از نظر کیفیت، امنیت، فرصت‌های بازاستفاده و بهره‌وری. داخلی چند پاس بازبینی موازی می‌سازد.

```
/code-review
/code-review focus on memory efficiency
```

بعد از هر جلسه‌ی کدنویسی قابل‌توجه اجرایش می‌کنم. منطق تکراری بین فایل‌ها، زنجیره‌های LINQ بیش از حد پیچیده و allocationهای بی‌مورد را می‌گیرد.

### `/doctor`

چکاپ کامل راه‌اندازی. نصب را اعتبارسنجی می‌کند، فایل‌های تنظیمات را از نظر خطا چک می‌کند، آخرین تلاش به‌روزرسانی را گزارش می‌دهد و بخش زیادی از یافته‌ها را خودش درست می‌کند. همچنین برای `CLAUDE.md` کامیت‌شده کاهش حجم پیشنهاد می‌دهد: محتوایی که Claude از کدبیس استنباط می‌کند را حذف و دام‌ها و قراردادهایی که استنباط نمی‌کند را نگه می‌دارد.

```
/doctor
```

قبل از دیباگ دستی مشکلات پیکربندی سراغش بروید. `claude doctor` از shell هم وقتی جلسه اصلاً شروع نمی‌شود هست.

### `/batch`

تغییرات بزرگ‌مقیاس را به‌صورت موازی در کدبیس اجرا می‌کند. هر واحد تغییر git worktree و agent ایزوله‌ی خودش را دارد.

```
/batch update all repository classes to use the new IUnitOfWork interface
/batch add cancellation token support to all service methods
```

هر اجرا ۵ تا ۳۰ agent موازی می‌سازد، پس برای بازنویسی‌های واقعاً کدبیس‌گسترده نگهش دارید، نه کاری که یک پاس Edit کافی است.

### `/debug`

جلسه‌ی فعلی Claude Code را با خواندن لاگ‌های debug عیب‌یابی می‌کند.

```
/debug tools not responding
/debug session keeps compacting
```

وقتی Claude عجیب رفتار می‌کند سراغش می‌روم: ابزارها timeout می‌خورند، context ناگهان کم می‌شود یا دسترسی‌ها کار نمی‌کنند.

### `/loop`، `/claude-api`، `/run`، `/verify` و `/run-skill-generator`

بقیه‌ی skillهای همراه جریان‌های خاصی را کامل می‌کنند:

- `/loop` یک prompt یا skill دیگر را با فاصله‌ی تکرارشونده اجرا می‌کند. برای پول کردن یک مجموعه تست طولانی یا رصد CI خوب است.
- `/claude-api` در ساخت و دیباگ اپ‌هایی که مستقیم از Anthropic SDK استفاده می‌کنند کمک می‌کند؛ prompt caching، مهاجرت مدل، batch API و غیره.
- `/run` و `/verify` اپ را اجرا می‌کنند و تأیید می‌کنند تغییر روی اپ در حال اجرا کار می‌کند، نه فقط تست یا type check.
- `/run-skill-generator` دستور دقیق اجرای پروژه (دستورات نصب، environment variableها، اسکریپت launch) را ثبت می‌کند و به‌عنوان skill مخصوص پروژه می‌نویسد تا `/run` و `/verify` دیگر حدس نزنند.

`/run`، `/verify` و `/run-skill-generator` نسخه‌ی Claude Code v2.1.145 یا بالاتر را لازم دارند.

## دسترسی skillها را چطور کنترل کنیم؟

فراتر از `allowed-tools` در frontmatter، می‌توانید دسترسی skill را سراسری از `settings.json` کنترل کنید:

```json
{
  "permissions": {
    "allow": [
      "Skill(scaffold-controller *)",
      "Skill(gen-endpoint *)"
    ],
    "deny": [
      "Skill(deploy *)"
    ]
  }
}
```

این اجازه می‌دهد skillهای خاص را پیش‌تأیید کنید (بدون دیالوگ تأیید) و بقیه را کاملاً مسدود کنید. در تنظیمات تیمی مفید است که نمی‌خواهید فراخوانی تصادفی skillهای خطرناک ممکن باشد.

برای غیرفعال کردن کامل همه‌ی skillها:

```json
{
  "permissions": {
    "deny": ["Skill"]
  }
}
```

## رفع اشکال مشکلات رایج skillها

### skill در تکمیل خودکار `/` ظاهر نمی‌شود

- ساختار پوشه را چک کنید: `.claude/skills/my-skill/SKILL.md` (نام فایل `SKILL.md` لازم است)
- `name` در frontmatter را چک کنید؛ فقط حروف کوچک و خط تیره، حداکثر ۶۴ کاراکتر
- `user-invocable` را چک کنید؛ اگر `false` باشد در منو ظاهر نمی‌شود
- `/context` را اجرا کنید تا ببینید skill کشف و بارگذاری شده یا نه

### skill خودکار فراخوانی نمی‌شود

- چک کنید `disable-model-invocation` روی `true` نباشد
- `description` را بازنویسی کنید تا عبارت‌هایی که کاربر واقعاً می‌گوید داشته باشد
- ممکن است description خیلی مبهم باشد؛ سناریوهای محرک را مشخص کنید
- `/context` را برای هشدار بودجه‌ی skill اجرا کنید (skillهای زیاد ممکن است بعضی را کنار بگذارند)

### skill بارگذاری می‌شود اما نتیجه‌ی ضعیف می‌دهد

- ممکن است SKILL.md خیلی بلند باشد؛ مطالب مرجع را به فایل جدا ببرید
- دستورات ممکن است مبهم باشند؛ قدم‌های شماره‌دار با معیارهای پذیرش روشن بنویسید
- context کم است؛ با بلوک‌های `` !`command` `` داده‌ی زنده‌ی پروژه تزریق کنید
- اگر گفت‌وگوی اصلی از قبل بزرگ است `context: fork` را امتحان کنید

### آرگومان‌ها جایگزین نمی‌شوند

- مطمئن شوید `$ARGUMENTS`، `$0`، `$1` را به کار می‌برید (نه `{0}` یا `%1`)
- آرگومان‌ها با فاصله جدا می‌شوند؛ اگر آرگومانی فاصله داشته باشد، Claude آن را چند آرگومان می‌گیرد
- اگر هیچ placeholderی برای `$ARGUMENTS` نبود، انتهای prompt رندرشده را برای `ARGUMENTS: <value>` چک کنید

### هشدار «Skill Budget Exceeded»

- skillهای زیادی دارید و descriptionهایشان از بودجه‌ی context (پیش‌فرض ۱ درصد پنجره) بیشتر شده
- `/doctor` را اجرا کنید تا ببینید بودجه سرریز شده و کدام skillها کوتاه می‌شوند
- descriptionها را به عبارت‌های محرک ضروری کوتاه کنید؛ هر description فارغ از بودجه به ۱٬۵۳۶ کاراکتر محدود می‌شود
- بودجه را با تنظیم `skillListingBudgetFraction` (مثلاً `0.02` برای ۲ درصد) یا متغیر محیطی `SLASH_COMMAND_TOOL_CHAR_BUDGET` بالا ببرید
- skillهای کم‌اولویت را در تنظیم `skillOverrides` روی `"name-only"` بگذارید تا بدون description فهرست شوند
- skillهای مرتبط را ادغام کنید یا کم‌استفاده‌ها را روی `disable-model-invocation: true` ببرید

### فایل‌های پشتیبان بارگذاری نمی‌شوند

- در SKILL.md صریح به آن‌ها ارجاع دهید: «`templates/endpoint.cs.tmpl` را بخوان»
- مسیرهای نسبی از پوشه‌ی skill را استفاده کنید
- Claude آن‌ها را مثل فراخوانی ابزار می‌خواند؛ باید فایل قابل دسترس باشند نه محتوای تزریق‌شده

## نکات کلیدی

- **skillها playbookهای Markdown قابل‌استفاده‌ی مجددند** که با `/skill-name` یا تشخیص خودکار Claude از description صدا زده می‌شوند؛ تا وقتی واقعاً لازم نشوند context مصرف نمی‌کنند.
- **frontmatter در SKILL.md** کنترل فراخوانی (دستی یا خودکار)، دسترسی‌ها (`allowed-tools`)، بازنویسی مدل و واگذاری به subagent (`context: fork`) را دارد.
- **از `$ARGUMENTS` و `$0`، `$1`** برای skillهای پارامتری استفاده کنید و از `` !`command` `` برای تزریق داده‌ی زنده قبل از دیدن prompt توسط Claude.
- **skillهای سطح پروژه** (`.claude/skills/`) نسخه‌بندی می‌شوند و با تیم به اشتراک گذاشته می‌شوند؛ مثل کد با آن‌ها رفتار کنید نه مثل مستندات.
- **skill در برابر rule در برابر hook:** skill برای *چه کاری*، rule برای *چیزها چطور هستند*، hook برای *چه چیزی خودکار اتفاق بیفتد*.

## پرسش‌های متداول

### skill در Claude Code چیست؟

skillها فایل‌های Markdown قابل‌استفاده‌ی مجدد (`SKILL.md`) هستند که مثل playbookهای هنگام‌نیاز برای Claude Code عمل می‌کنند. دستورات قدم‌به‌قدمی برای کارهای خاص مثل تولید کد، اجرای جریان کاری یا تحلیل دارند. با slash commandهایی مثل `/skill-name` صدا زده می‌شوند یا Claude وقتی درخواست شما با description تطبیق پیدا کند خودکار فعالشان می‌کند.

### skillها را در سطح پروژه ذخیره کنم یا کاربر؟

skillهای مخصوص پروژه را در `.claude/skills/` داخل مخزن بگذارید تا نسخه‌بندی شوند و با تیم به اشتراک گذاشته شوند. skillهای بهره‌وری شخصی را در `~/.claude/skills/` بگذارید تا در همه‌ی پروژه‌ها در دسترس باشند. وقتی هر دو مکان skill هم‌نام داشته باشند، نسخه‌ی شخصی بر پروژه اولویت دارد. skillهای پلاگین از namespace `plugin-name:skill-name` استفاده می‌کنند پس با هیچ‌کدام تداخل ندارند.

### Claude می‌تواند بدون تایپ slash command Skill را خودکار صدا بزند؟

بله. Claude در شروع جلسه همه‌ی descriptionهای skill را می‌خواند و وقتی درخواست شما با توضیحی تطبیق پیدا کند محتوای کامل skill را خودکار بارگذاری می‌کند. با گذاشتن `disable-model-invocation: true` در frontmatter می‌توانید جلوی این را بگیرید تا فقط از طریق slash command دستی اجرا شود.

### چطور به skill آرگومان پاس دهم؟

آرگومان‌ها را بعد از slash command تایپ کنید، مثلاً `/gen-endpoint POST /api/products Product`. در SKILL.md از `$ARGUMENTS` برای کل رشته‌ی آرگومان‌ها، `$ARGUMENTS[0]` یا `$0` برای آرگومان اول، `$ARGUMENTS[1]` یا `$1` برای دومی و همین‌طور ادامه استفاده کنید. آرگومان‌ها با فاصله جدا می‌شوند.

### تفاوت skillها و ruleهای CLAUDE.md چیست؟

ruleهای CLAUDE.md خودکار در هر جلسه بارگذاری می‌شوند و context پایدار مثل قراردادهای کدنویسی، تصمیم‌های معماری و ترجیحات پروژه را تعریف می‌کنند. skillها هنگام فراخوانی بارگذاری می‌شوند و جریان‌های کاری مخصوص کار مثل تولید کد، رویه‌ی استقرار یا playbookهای تحلیل را تعریف می‌کنند. برای «چیزها چطور هستند» از rule و برای «چه کاری انجام شود» از skill استفاده کنید.

### می‌توانم skill را در subagent با context خودش اجرا کنم؟

بله. در frontmatter مقدار `context: fork` بگذارید تا skill در subagent ایزوله با پنجره‌ی context تازه اجرا شود. آن را با فیلد `agent` ترکیب کنید تا نوع subagent را تعیین کنید (`Explore` برای تحلیل فقط‌خواندنی، `Plan` برای تحقیق معماری، `general-purpose` برای تمام قابلیت‌ها). نتیجه خلاصه و به گفت‌وگوی اصلی برمی‌گردد.

### چطور جلوی فعال شدن تصادفی skill را بگیرم؟

در frontmatter مقدار `disable-model-invocation: true` بگذارید. مطمئن می‌شود skill فقط وقتی اجرا شود که صریحاً slash command را تایپ کنید. این را برای هر skillی با عوارض جانبی مثل استقرار، انتشار، migration دیتابیس یا هر عملیات به‌سختی برگشت‌پذیر استفاده کنید.

### می‌توانم skillها را با تیمم از طریق version control به اشتراک بگذارم؟

بله. skillهای سطح پروژه در `.claude/skills/` داخل مخزن هستند، یعنی در Git کامیت می‌شوند و با هر کسی که مخزن را clone کند به اشتراک گذاشته می‌شوند. اعضای تیم با `git pull` همان skillها را می‌گیرند و به‌روزرسانی‌ها از code review عادی می‌گذرند. این روش توصیه‌شده برای جریان‌های کاری تیمی است.

## خلاصه

skillها آخرش آن گورستان prompt را جمع می‌کنند. به‌جای کپی‌پیست دستورات در Notion و IDE و پیام‌های پین‌شده، رویه‌ی تکرارشونده را یک بار در `SKILL.md` می‌نویسید، در git کامیتش می‌کنید و در هر جلسه با یک دستور صدا می‌زنید یا می‌گذارید Claude وقتی لازمش شد خودش بردارد. توضیحات خوب بنویسید، SKILL.md را زیر ۵۰۰ خط نگه دارید، روی کارهای برگشت‌ناپذیر `disable-model-invocation: true` بگذارید و از فایل‌های پشتیبان برای قالب‌ها و جزئیات استفاده کنید. بعد سراغ dotnet-agent-kit یا پلاگین skill-creator بروید تا از صفر شروع نکنید.
