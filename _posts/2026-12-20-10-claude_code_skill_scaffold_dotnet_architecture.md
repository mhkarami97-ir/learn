---
title: ساخت skill در Claude Code برای اسکافولد کردن معماری .NET به سبک خودتان
description: ساخت یک skill سفارشی برای Claude Code که یک vertical slice کامل .NET 10 را با endpoint، handler، validator، EF Core configuration و تست integration تولید می‌کند
slug: claude_code_skill_scaffold_dotnet_architecture
categories: [Claude Code, .NET]
tags: [Claude Code, .NET, AI, Skills, Vertical Slice, EF Core]
---

در چند هفته‌ی اول استفاده از Claude Code روی یک API واقعی .NET، هر جلسه یک چیز را دوباره و دوباره اصلاح می‌کردم. وقتی پروژه minimal API است، controller می‌ساخت. وقتی از Scalar استفاده می‌کردم، Swashbuckle را وصل می‌کرد. همه‌چیز را در یک پوشه‌ی `Services` می‌ریخت، در حالی که کدبیس بر اساس feature سازمان یافته بود. کد کار می‌کرد، اما هیچ‌وقت کد *من* نبود و بیشتر از آنکه وقتم صرف نوشتنش شود، صرف تغییر شکل دادنش می‌کردم.

پس دست از اصلاح کشیدم و شروع کردم به یاد دادن. قراردادهایم را یک بار در یک skill سفارشی Claude Code نوشتم و حالا `/scaffold-feature Products` یک vertical slice کامل تولید می‌کند؛ endpoint، handler، validator، response، EF Core configuration و تست integration؛ دقیقاً با ساختاری که خودم دستی تایپ می‌کردم.

در این مقاله این skill را از یک پوشه‌ی خالی می‌سازم. کار اصلی اینجا .NET است: یک vertical slice تمیز در .NET 10. Claude Code فقط ابزاری است که یاد می‌گیرد آن را بازتولید کند. برویم سراغش.

## skill در Claude Code در یک پاراگراف چیست؟

یک skill در Claude Code یک [پوشه در دایرکتوری `.claude/`](https://learn.mhkarami97.ir/posts/anatomy_of_the_claude_folder/) است که فایل `SKILL.md` دارد و یک جریان کاری تکرارشدنی را به Claude یاد می‌دهد که با یک slash command فراخوانی می‌شود. برای اینکه این skill معماری *شما* را اسکافولد کند، قراردادها و قالب‌های فایل خودتان را در `SKILL.md` می‌نویسید، در صورت نیاز قالب‌های مرجع قرار می‌دهید و آن را با چیزی مثل `/scaffold-feature Products` صدا می‌زنید. Claude skill را می‌خواند، دستورات شما را دنبال می‌کند و کدی مطابق پروژه‌ی شما تولید می‌کند، نه یک آموزش عمومی. همه‌چیز اینجا را روی .NET 10.0.4 و با Claude Code که مدلش Claude Opus بود تست کرده‌ام.

همین کل ایده است. skillها از استاندارد باز [Agent Skills](https://agentskills.io) پیروی می‌کنند و در [راهنمای رسمی Skills در Claude Code](https://code.claude.com/docs/en/skills) مستند شده‌اند؛ بقیه‌ی این مقاله درباره‌ی این است که این کار را برای یک کدبیس .NET چطور خوب انجام دهید.

## چرا خروجی عمومی AI هیچ‌وقت با کدبیس شما جور درنمی‌آید

یک مدل کدنویس، به‌طور پیش‌فرض، کد .NET *به‌طور آماری میانگین* تولید می‌کند. میانگین آموزش‌های .NET در اینترنت از controller، Swagger، ساختار لایه‌ای سه‌پوشه‌ای و `MediatR` استفاده می‌کند. پس حتی اگر پروژه‌ی شما عمداً هیچ‌کدام را انتخاب نکرده باشد، همان را تحویل می‌گیرید.

درد این نیست که خروجی غلط است. کامپایل می‌شود. درد این است که در بیست جای کوچک *ذره‌ای بیرون از هدف است* و شما به یک بازبین تمام‌وقت تبدیل می‌شوید که مدام انحراف را اصلاح می‌کند:

- controller به‌جای minimal API endpoint.
- `services.AddSwaggerGen()` وقتی شما روی Scalar استاندارد کرده‌اید.
- تفکیک تخت `Services/` و `Models/` به‌جای پوشه‌بندی بر اساس feature.
- handler بدون `CancellationToken`.
- data annotation روی entity به‌جای `IEntityTypeConfiguration`.

هر اصلاح سی ثانیه است. در یک feature بیست دقیقه می‌شود و در یک هفته دلیل همان حسی است که «این ابزار انگار با من می‌جنگد». راه‌حل این است که قراردادها را از ذهن‌تان بیرون بیاورید و جایی بگذارید که Claude هر بار بخواند.

## CLAUDE.md یا skill یا subagent، کدام را انتخاب کنم؟

قبل از ساختن skill بدانید کی skill اصلاً ابزار درستی است. سه راه برای [یاد دادن قراردادهایتان به Claude Code](https://learn.mhkarami97.ir/posts/prompt_engineering_claude_code_dotnet/) وجود دارد و این سه جایگزین هم نیستند.

| ابزار | چیست | برای چه خوب است | هزینه |
|------|-----------|----------|------|
| `CLAUDE.md` | حافظه‌ی همیشه‌بارگذاری پروژه | قواعد جهانی که به *هر* پاسخ مربوط‌اند (".NET 10، Scalar نه Swagger، هرگز MediatR") | در هر prompt بارگذاری می‌شود؛ کوتاهش نگه دارید |
| Skill | جریان کاری on-demand پشت یک slash command | یک *رویه‌ی* تکرارشونده با قدم‌ها و قالب‌ها («اسکافولد کردن یک feature slice کامل») | فقط وقتی فراخوانی شود بارگذاری می‌شود؛ می‌تواند بلند و پرجزئیات باشد |
| Subagent | context جداگانه با ابزارهای خودش | کار سنگین، موازی یا ایزوله («کل ماژول را در context تازه‌ای بازبینی کن») | یک agent جدید می‌سازد؛ توکن و ایزوله بودن بیشتر |

**قاعده‌ی من: اصول را در `CLAUDE.md` بگذارید، رویه‌ها را در skillها، و فقط وقتی سراغ subagent بروید که ایزوله بودن context واقعاً چیزی برایتان می‌خرد.** اسکافولد کردن یک feature یک رویه با شکل ثابت و ده‌ها قاعده‌ی کوچک است، پس جای آن skill است. اگر قالب کامل یک slice را در `CLAUDE.md` بچپانم، هر prompt را با دستوراتی پر می‌کنم که ۹۵ درصد مواقع بی‌ربط‌اند. skill تا وقتی صدایش نزنم از سر راه کنار است.

## معماری .NET که کدگذاری می‌کنم، vertical slice

یک skill فقط می‌تواند ساختاری را بازتولید کند که بتوانید دقیق توصیفش کنید. پس قبل از نوشتن skill باید خروجی هدف را قطعی کنم. من از **vertical slice architecture** استفاده می‌کنم: هر feature یک پوشه‌ی خودبسنده است که همه‌چیز آن feature را نگه می‌دارد، به‌جای اینکه یک feature در `Controllers`، `Services`، `Repositories` و `Models` پخش شود.

این همان sliceای است که می‌خواهم برای feature به نام `CreateProduct` تولید شود:

```plaintext
src/Api/
  Features/
    Products/
      CreateProduct/
        CreateProductEndpoint.cs
        CreateProductCommand.cs
        CreateProductHandler.cs
        CreateProductValidator.cs
        CreateProductResponse.cs
      Product.cs
      ProductConfiguration.cs
```

endpoint یک minimal API است، نه controller. اعتبارسنجی می‌کند، یک handler ساده را صدا می‌زند و [typed result](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/responses) برمی‌گرداند:

```csharp
public static class CreateProductEndpoint
{
    public static void MapCreateProduct(this IEndpointRouteBuilder app)
    {
        app.MapPost("/products", Handle)
            .WithName("CreateProduct")
            .WithTags("Products");
    }

    private static async Task<Results<Created<CreateProductResponse>, ValidationProblem>> Handle(
        CreateProductCommand command,
        CreateProductHandler handler,
        IValidator<CreateProductCommand> validator,
        CancellationToken cancellationToken)
    {
        var validation = await validator.ValidateAsync(command, cancellationToken);
        if (!validation.IsValid)
        {
            return TypedResults.ValidationProblem(validation.ToDictionary());
        }

        var response = await handler.HandleAsync(command, cancellationToken);
        return TypedResults.Created($"/products/{response.Id}", response);
    }
}
```

handler یک کلاس ساده است که مستقیم صدا زده می‌شود. بدون MediatR، بدون واسطه‌گری pipeline؛ فقط یک `DbContext` تزریق‌شده در constructor و یک متد:

```csharp
public sealed class CreateProductHandler(AppDbContext db)
{
    public async Task<CreateProductResponse> HandleAsync(
        CreateProductCommand command,
        CancellationToken cancellationToken)
    {
        var product = new Product
        {
            Id = Guid.CreateVersion7(),
            Name = command.Name,
            Price = command.Price
        };

        db.Products.Add(product);
        await db.SaveChangesAsync(cancellationToken);

        return new CreateProductResponse(product.Id, product.Name, product.Price);
    }
}
```

command، response و validator کوچک و قابل‌پیش‌بینی‌اند:

```csharp
public sealed record CreateProductCommand(string Name, decimal Price);

public sealed record CreateProductResponse(Guid Id, string Name, decimal Price);

public sealed class CreateProductValidator : AbstractValidator<CreateProductCommand>
{
    public CreateProductValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(200);
        RuleFor(x => x.Price).GreaterThan(0);
    }
}
```

هر feature از همین شکل پیروی می‌کند. چون این‌قدر یکدست است، دقیقاً همان چیزی است که یک skill می‌تواند به‌طور قابل‌اعتماد تولید کند.

یک قطعه که چیدمان پوشه‌ها پنهانش می‌کند این است که endpoint چطور به اپ می‌رسد. هر endpoint متد الحاقی `Map*` خودش را دارد، پس اتصال یک feature یک خط است؛ بدون controller برای کشف خودکار فریم‌ورک، بدون بلوک ثبت مرکزی برای ویرایش:

```csharp
// Program.cs
app.MapCreateProduct();
// app.MapGetProduct();  app.MapListProducts();  ... as Products grows
```

این یک خط تنها تغییر بیرون از پوشه‌ی feature است؛ دقیقاً نکته‌ی whole slice: یک feature *اضافه* می‌شود، نه اینکه دوباره از چهار پوشه‌ی مشترک رد شود. ثبت آن یک قدم صریح در skill است، پس خروجی اسکافولدشده وصل‌شده و buildشده تحویل داده می‌شود، نه فقط تولیدشده که خودتان وصلش کنید.

## ساخت skill، قدم‌به‌قدم

skill سطح پروژه در `.claude/skills/<name>/SKILL.md` زندگی می‌کند. skillهای شخصی که در همه‌ی مخزن‌ها همراهتان می‌آیند در `~/.claude/skills/<name>/SKILL.md` هستند. چون این قراردادها مخصوص پروژه‌اند، آن را در مخزن می‌گذارم تا کل تیم داشته باشد.

### قدم ۱، ساخت پوشه‌ی skill

```bash
mkdir -p .claude/skills/scaffold-feature/references
```

زیرپوشه‌ی `references` قالب‌های کد را نگه می‌دارد تا `SKILL.md` اصلی خوانا بماند.

### قدم ۲، نوشتن SKILL.md

frontmatter قرارداد است. **نام پوشه**ی skill همان چیزی است که slash command می‌سازد (`/scaffold-feature`)؛ فیلد `name` برچسب نمایشی در فهرست skillهاست، پس آن را هم‌نام پوشه نگه دارید. فیلد `description` است که Claude بر اساس آن تصمیم می‌گیرد skill خودکار مرتبط است یا نه. توضیح مبهم یعنی skill هیچ‌وقت در جای درست فعال نمی‌شود. مشخص بنویسید.

```markdown
---
name: scaffold-feature
description: Use when adding a new feature to this .NET API - scaffolds a complete vertical slice (endpoint, command, handler, validator, response, EF configuration, integration test) following this project's conventions. Triggers on "scaffold feature", "add feature", "new endpoint", "create slice".
---

# /scaffold-feature - Scaffold a Vertical Slice

Generate a complete vertical slice for a new feature in this .NET 10 minimal API.
Follow the conventions below exactly. Do not invent alternative structures.

## Conventions (non-negotiable)
- .NET 10, minimal APIs only. Never generate controllers.
- Scalar for API docs, never Swashbuckle or Swagger.
- One feature = one folder under `src/Api/Features/<Entity>/<UseCase>/`.
- Each use case is self-contained: endpoint, command, handler, validator, response.
- Handlers are plain sealed classes invoked directly from the endpoint. No MediatR.
- Every command has a FluentValidation validator.
- Every endpoint and handler takes a CancellationToken and passes it down.
- EF Core 10. Configure entities with IEntityTypeConfiguration, never data annotations.
- Endpoints return Results<...> from TypedResults. Never raw IActionResult.
- Use Guid.CreateVersion7() for entity ids.

## Steps
1. If the entity and use case were not provided, ask for them.
2. Read references/slice-template.md for the exact file shapes.
3. Generate every file under src/Api/Features/<Entity>/<UseCase>/.
4. Register the endpoint by calling its Map* method in the feature's endpoint wiring.
5. Register the handler and validator in dependency injection.
6. Generate an integration test using WebApplicationFactory under tests/.
7. Run `dotnet build` and fix any errors before reporting done.

## Output
Report each file created and the route registered. Do not summarize the code back to me.
```

دو چیز اینجا کار را می‌راه می‌اندازد. اول اینکه **قراردادها به‌صورت قانون نوشته شده‌اند، نه پیشنهاد**؛ «هرگز controller تولید نکن» هیچ جایی برای برگشت پیش‌فرض میانگین آموزش‌ها باقی نمی‌گذارد. دوم اینکه **قدم‌ها شامل راستی‌آزمایی هستند** (`dotnet build`)، پس skill کدی تحویل نمی‌دهد که کامپایل نمی‌شود.

### قدم ۳، افزودن قالب مرجع

Claude نثر را خوب دنبال می‌کند، اما برای شکل کد، نشان دادن بهتر از گفتن است. من قالب‌های واقعی را در `references/slice-template.md` می‌گذارم و skill را به آن ارجاع می‌دهم. همین کد `CreateProduct` بالا، با جای‌گذارهای `<Entity>` و `<UseCase>` تا Claude بتواند نام‌های واقعی را جایگزین کند. نگه داشتن قالب‌ها در فایل جدا یعنی می‌توانم شکل را بدون دست زدن به منطق skill سخت‌گیرانه‌تر کنم.

### قدم ۴، تأیید کشف شدن

Claude Code پوشه‌های skill را می‌پاید و پوشه‌ی skill جدید را در همان جلسه‌ی جاری پیدا می‌کند؛ وقتی `.claude/skills/` از قبل وجود داشته باشد نیازی به ری‌استارت نیست. تنها استثنا: اگر آن پوشه موقع شروع جلسه وجود نداشته، ری‌استارت کنید تا Claude Code شروع به پایشش کند. بعد از بارگذاری، skill به شکل `/scaffold-feature` ظاهر می‌شود. اگر ظاهر نشد، دلیل معمول frontmatter YAML خراب است؛ فیلدی که نیست یا توضیحی که چندخطی شده بدون تورفتگی درست.

## نمی‌خواهید دستی بنویسیدش؟ بگذارید Claude skill را بسازد

من آن `SKILL.md` را دستی نوشتم چون دقیقاً می‌دانستم بدنه‌اش چطور باید خوانده شود. اما لازم نیست از فایل خالی شروع کنید. Anthropic یک skill رسمی به نام `skill-creator` دارد که skillها را *از طریق گفت‌وگو* برایتان می‌سازد؛ اگر اولین skillتان است، نقطه‌ی شروع عملی‌تری است. مارکت‌پلیس `claude-plugins-official` در هر نصب Claude Code موجود است، پس کافی است پلاگین را اضافه کنید:

```bash
# Inside a Claude Code session
/plugin install skill-creator@claude-plugins-official
```

بعد skill مورد نظر را به انگلیسی ساده توصیف کنید. ترفند این است که همان قراردادهایی را که دستی تایپ می‌کردید به آن بدهید؛ هرچه prompt مشخص‌تر، پیش‌نویس اول به هدف نزدیک‌تر:

```
/skill-creator

Create a skill called `scaffold-feature` that generates a complete vertical
slice for a new feature in my .NET 10 minimal API.

Each slice is one folder under src/Api/Features/<Entity>/<UseCase>/ containing:
- endpoint
- command
- handler
- validator
- response
- an EF Core IEntityTypeConfiguration
- a WebApplicationFactory integration test

Conventions (non-negotiable):
- Minimal APIs only, never controllers
- Scalar for docs, not Swagger
- Plain sealed handlers, no MediatR
- Every method takes a CancellationToken and passes it down

Finish by running dotnet build and fixing any errors.

How you work with me:
- Before writing a single line, relentlessly ask me questions until we both
  reach a shared understanding of every aspect of this skill.
- Never assume anything. If a convention, edge case, or default is ambiguous,
  stop and ask rather than guessing.
```

این کار بی‌صدا یک فایل بیرون نمی‌دهد. از شما سؤال می‌پرسد؛ edge caseها، ورودی‌های نمونه، عبارت‌های محرک؛ بعد frontmatter و بدنه را پیش‌نویس می‌کند و در پایان فیلد `description:` را برای auto-invocation بهتر بازنویسی می‌کند. آن خط «هرگز چیزی را فرض نکن» جای خودش را دارد: `skill-creator` را مجبور می‌کند درباره‌ی تصمیم‌هایی که در غیر این صورت حدس می‌زد سؤال کند، و حدس زدن دقیقاً جایی است که یک skill تولیدشده از معماری شما فاصله می‌گیرد. آن مرحله‌ی تنظیم description سخت‌ترین بخش برای من است، پس حتی وقتی بدنه را خودم می‌نویسم، تنظیم دقیق trigger را به `skill-creator` می‌سپارم. پیش‌نویس را مرور می‌کنید، در `.claude/skills/scaffold-feature/` ذخیره می‌کنید و مشکل صفحه‌ی سفید تمام است.

skill تولیدشده را پیش‌نویس اولیه در نظر بگیرید، نه حرف آخر: هر خط قرارداد را بخوانید، هر چیز مبهم را سخت‌گیرانه‌تر کنید و در قدم بعد قالب مرجع را اضافه کنید. قراردادهای این مقاله دقیقاً همان جزئیاتی است که در آن prompt می‌چسبانید تا پیش‌نویس از *معماری شما* شروع شود نه پیش‌فرض عمومی آموزش‌ها. برای شرح عمیق‌تر جریان پنج‌فازی `skill-creator`، [راهنمای skillهای Claude Code](https://learn.mhkarami97.ir/posts/skills_claude_code/) را ببینید.

## اجرایش، /scaffold-feature Products

با skill در جای خود، اجرا می‌کنم:

```bash
/scaffold-feature CreateProduct on the Products entity
```

Claude skill و قالب مرجعش را می‌خواند و بعد کل slice را زیر `src/Api/Features/Products/CreateProduct/` تولید می‌کند: minimal API endpoint (نه controller)، handler مهرشده با `CancellationToken`، validator، recordها و `IEntityTypeConfiguration`. خط `app.Map*` را اضافه می‌کند، handler و validator را در dependency injection ثبت می‌کند، تست integration با `WebApplicationFactory` می‌نویسد و `dotnet build` را اجرا می‌کند تا کامپایل شدن را تأیید کند.

چیزی که قبلاً بیست دقیقه تایپ به‌علاوه‌ی بیست دقیقه اصلاح بود، حالا یک command و نگاه سریع به diff است. و خروجی *یکدست* است؛ slice دهم دقیقاً مثل اولی به نظر می‌رسد و همین کدبیس در حال رشد را قابل‌پیمایش نگه می‌دارد.

## نظر من، کی ارزش دارد و کی نه

یک skill اسکافولد کردن همان لحظه‌ای جواب می‌دهد که **ساختار تکرارشونده و پایداری دارید و بیش از چند feature برای ساختن**. کل ارزشش یکدستی در حجم است. اگر همه‌ی featureهای کدبیس شما یک شکل‌اند، skill همان یکدستی را کدگذاری و با رشد تیم از آن محافظت می‌کند.

برای یک prototype دم‌دستی، پروژه‌ای که قراردادهایش هر هفته عوض می‌شود یا یک API کوچک با سه endpoint ارزش ندارد. skill یک قرارداد است و نوشتن قرارداد برای قراردادهایی که هنوز تثبیت نکرده‌اید فقط اتلاف است. اول معماری را دستی تثبیت کنید، دو سه slice را همان‌طور که دوست دارید بسازید و *بعد* الگو را به skill استخراج کنید. skill باید تصمیمی را کدگذاری کند که قبلاً گرفته‌اید، هرگز خودش برایتان تصمیم نگیرد.

## سخت‌گیرانه کردن skill وقتی منحرف می‌شود

حتی با skill پرجزئیات، Claude گاهی منحرف می‌شود؛ `try/catch`ی اضافه می‌کند که نخواسته بودید یا نام فایلی را کمی متفاوت می‌گذارد. راه‌حل همان حلقه‌ای است که برای هر دستورالعمل دیگری استفاده می‌کنید: شکاف را پیدا کنید، در skill ببندیدش و اجرای بعدی اصلاح را به ارث می‌برد. سه چیز skill من را روی ریل نگه داشت:

۱. **قراردادها را به‌عنوان قانون سخت بنویسید.** «هرگز controller تولید نکن» کار می‌کند. «minimal API را ترجیح بده» استثنا دعوت می‌کند.
۲. **کد دقیق را در فایل مرجع بگذارید.** وقتی Claude شکل مشخصی برای کپی دارد به‌جای اینکه از نثر استنتاجش کند، انحراف به‌شدت کم می‌شود.
۳. **راستی‌آزمایی را در قدم‌ها بپزید.** پایان دادن با `dotnet build` (و اجرای تست) «درست به نظر می‌رسد» را به «درست است» تبدیل می‌کند و اشتباهات کوچک را قبل از رسیدن به شما می‌گیرد.

skill یک مصنوع زنده است. هر بار که یک چیز را دوبار اصلاح کردید، آن اصلاح جای `SKILL.md` است، نه prompt بعدی شما.

## رد کردن کدهای تکراری، dotnet-agent-kit

ساختن یک skill اسکافولد کردن راه درست یاد گرفتن کارکرد skillهاست. اما بعد از آن می‌بینید یک پروژه‌ی واقعی .NET به یک دوجین skill دیگر نیاز دارد؛ یکی برای migration، یکی برای بازبینی کد، یکی برای اسکن امنیتی، یکی برای هر معماری که پشتیبانی می‌کنید. این یعنی کلی فایل `SKILL.md` برای نوشتن و نگهداری. من از آن مسیر گذشتم و بعد نتیجه را بسته‌بندی کردم تا شما لازم نباشد.

[dotnet-agent-kit](https://github.com/codewithmukesh/dotnet-agent-kit) یک پلاگین متن‌باز Claude Code است که لحظه‌ی نصب یک راه‌اندازی کامل .NET 10 / C# 14 تحویل می‌دهد. دستور `/scaffold` آن نسخه‌ی آماده‌ی همان skillی است که این مقاله می‌سازد: یک feature slice کامل تولید می‌کند؛ `IEndpoint`، `IHandler` که `TypedResults` برمی‌گرداند، validator FluentValidation، متادیتای OpenAPI و تست integration؛ به‌طور پیش‌فرض در sliceهای ماژولار و در صورت نیاز در VSA تک‌پروژه‌ای، Clean Architecture یا DDD. کنار آن agentهایی مثل `code-reviewer` و `build-error-resolver` و ۲۴ ابزار MCP روی Roslyn می‌گیرید که به Claude اجازه می‌دهند solution شما را معنایی جستجو کند؛ پیدا کردن callerها، تشخیص وابستگی‌های حلقه‌ای، نقشه‌ی پوشش تست؛ با کسری از توکنی که خواندن کامل فایل هزینه دارد.

دو دستور و کار راه می‌افتد:

```bash
# Inside a Claude Code session (the Roslyn MCP server starts on its own)
/plugin marketplace add codewithmukesh/dotnet-agent-kit
/plugin install dotnet-agent-kit

# Generate a project-tuned CLAUDE.md
/dotnet-init
```

این Kit یک مرجع عملی هم برای همه‌چیز این مقاله است: هر skill آن همان ساختار «قرارداد به‌عنوان قانون، قالب مرجع، build برای راستی‌آزمایی» را دنبال می‌کند. اگر می‌خواهید قبل از نوشتن skillهای خودتان skillهای خوب‌ساخته ببینید، مخزن را clone کنید و از skill اسکافولد کردن شروع کنید.

## قدم بعدی

آن vertical slice فقط یک الگوی API نیست؛ بلوک سازنده‌ی یک module است. در یک modular monolith هر module مجموعه‌ای از همین sliceها پشت یک مرز روشن است و skill اسکافولد کردن همان چیزی است که هر module را با رشد سیستم یکدست نگه می‌دارد. اول slice را درست کنید، بعد معماری بزرگ‌تر فقط گروه‌بندی sliceها می‌شود نه بازاختراع آن‌ها؛ دقیقاً همان بنیادی که modular monolith رویش ساخته می‌شود.

## نکات کلیدی

- **یک skill در Claude Code یک فایل `SKILL.md` است** در `.claude/skills/<name>/` که یک جریان کاری تکرارشدنی را به Claude یاد می‌دهد و با slash command فراخوانی می‌شود.
- **اصول در `CLAUDE.md`، رویه‌ها در skillها.** اسکافولد کردن feature یک رویه است، پس جای آن skill است که فقط هنگام فراخوانی بارگذاری می‌شود.
- **قراردادها را قانون غیرقابل‌مذاکره بنویسید** و با یک قالب مرجع واقعی پشتیبانی کنید؛ همین جلوی برگشت پیش‌فرض‌های عمومی آموزش‌ها را می‌گیرد.
- **`dotnet build` را در قدم‌های skill بپزید** تا هیچ‌وقت کد غیرقابل‌کامپایل تحویل ندهد.
- **اول الگو را دستی بسازید، بعد استخراج کنید.** skill باید معماری تثبیت‌شده‌ی شما را کدگذاری کند، نه تصمیمش را برایتان بگیرد.

## پرسش‌های متداول

### skill در Claude Code چیست؟

یک skill در Claude Code پوشه‌ای است حاوی فایل `SKILL.md` که یک جریان کاری تکرارشدنی را به Claude یاد می‌دهد. این فایل YAML frontmatter با `name` و `description` دارد، به‌علاوه‌ی دستورات Markdown که Claude وقتی skill را با یک slash command مثل `/scaffold-feature` صدا می‌زنید دنبال می‌کند.

### skillهای Claude Code کجا زندگی می‌کنند؟

skillهای پروژه در `.claude/skills/<name>/SKILL.md` داخل مخزن زندگی می‌کنند تا کل تیم آن را داشته باشد. skillهای شخصی در `~/.claude/skills/<name>/SKILL.md` هستند و در همه‌ی پروژه‌های ماشین همراه شما می‌آیند.

### تفاوت فایل CLAUDE.md و skill چیست؟

CLAUDE.md در هر prompt بارگذاری می‌شود و برای قواعد جهانی کوتاه بهترین است. skill فقط وقتی فراخوانی شود بارگذاری می‌شود، پس می‌تواند بلند و پرجزئیات باشد. از CLAUDE.md برای اصولی استفاده کنید که به هر پاسخ مربوط‌اند و از skill برای رویه‌های چندمرحله‌ای با قالب، مثل اسکافولد کردن یک feature.

### آیا skill در Claude Code می‌تواند یک vertical slice کامل .NET بسازد؟

بله. با نوشتن قراردادها و یک قالب کد مرجع در `SKILL.md`، skill می‌تواند یک vertical slice کامل تولید کند؛ endpoint، command، handler، validator، response، EF Core configuration و تست integration؛ و بعد `dotnet build` را اجرا کند تا کامپایل شدن را تأیید کند.

### چطور جلوی Claude Code را بگیرم که به‌جای minimal API، controller تولید کند؟

آن را به‌عنوان یک قانون سخت در skill بنویسید، مثل «minimal APIs only, never generate controllers» و در یک فایل مرجع قالب واقعی endpoint minimal API را بدهید. نوشتن به‌صورت قانون غیرقابل‌مذاکره به‌جای ترجیح، جلوی برگشت پیش‌فرض عمومی آموزش‌ها را می‌گیرد.

### آیا با .NET 10 کار می‌کند؟

بله. همه‌چیز اینجا روی .NET 10.0.4 با EF Core 10 تست شده است. slice تولیدشده از minimal API، `TypedResults`، `Guid.CreateVersion7` برای شناسه‌ها و `IEntityTypeConfiguration` برای نگاشت EF استفاده می‌کند؛ همه الگوهای فعلی .NET 10.

### وقتی Claude از قراردادهای من منحرف می‌شود، چطور skill را به‌روز کنم؟

با skill مثل یک فایل زنده رفتار کنید. وقتی یک چیز را دوبار اصلاح کردید، آن اصلاح را به‌عنوان قانون سخت به `SKILL.md` اضافه کنید یا قالب مرجع را سخت‌گیرانه‌تر کنید. اجرای بعدی اصلاح را به ارث می‌برد، پس skill در طول زمان بهتر می‌شود به‌جای اینکه همان اشتباه را تکرار کند.

## رفع اشکال

- **skill به‌صورت slash command ظاهر نمی‌شود.** پوشه‌ی skill جدید وقتی `.claude/skills/` از قبل وجود داشته باشد در همان جلسه پیدا می‌شود؛ اگر تازه آن پوشه را ساخته‌اید، ری‌استارت کنید تا Claude Code پایش کند. دلیل معمول دیگر frontmatter YAML خراب است؛ تأیید کنید `description` وجود دارد (همان است که کشف را هدایت می‌کند) و فایل دقیقاً `SKILL.md` نام دارد.
- **skill در زمان اشتباه فعال می‌شود یا هیچ‌وقت.** فیلد `description` تطبیق ارتباط را هدایت می‌کند. اگر مبهم باشد Claude نمی‌فهمد کی صدایش بزند. عبارت‌های محرک مشخص مثل "scaffold feature" و "new endpoint" اضافه کنید.
- **کد تولیدشده هنوز از قراردادهای شما منحرف می‌شود.** شکل‌های دقیق را به `references/slice-template.md` منتقل کنید و از قدم‌ها به آن ارجاع دهید. قراردادهای نثری راهنمایی می‌کنند، اما قالب واقعی چیزی است که Claude کپی می‌کند.
- **بعد از اسکافولد build می‌شکند.** مطمئن شوید قدم آخر skill اجرای `dotnet build` با دستور رفع خطاها قبل از اعلام پایان است. بدون قدم راستی‌آزمایی صریح، skill با خوشحالی کدی برمی‌گرداند که کامپایل نمی‌شود.

## خلاصه

اصلاح همان خروجی عمومی در هر جلسه یک نشانه است، نه یک دردسر. یعنی قراردادهای شما فقط در ذهن شماست، جایی که Claude به آن دسترسی ندارد. انتقال آنها به یک skill سفارشی، Claude Code را از ابزاری که کد .NET *میانگین* می‌نویسد به ابزاری تبدیل می‌کند که کد *شما* را می‌نویسد؛ یک vertical slice کامل، هر بار یکدست و پیش از رسیدن به شما با build راستی‌آزمایی‌شده.

الگو را دستی بسازید، تثبیت کنید و یک بار کدگذاریش کنید. بعد از آن، `/scaffold-feature` تایپ می‌کند و شما فکر می‌کنید.

Happy Coding :)
