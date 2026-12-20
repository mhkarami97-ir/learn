---
title: ساخت اولین MCP server در C# با SDK رسمی روی .NET 10
description: ساخت گام‌به‌گام یک MCP server واقعی در C# با ModelContextProtocol 2.1، از ابزارهای ساده و stdio تا HTTP و تغییرات مهم نسخه‌ی 2.0
slug: build_mcp_server_csharp
categories: [Claude Code, .NET]
tags: [Claude Code, .NET, MCP, C#, AI]
---

برای ساخت یک MCP server در C#، یک console app بسازید، پکیج `ModelContextProtocol` را اضافه کنید، کلاس را با `[McpServerToolType]` علامت بزنید، متدهایش را با `[McpServerTool]` و میزبان را با `WithStdioServerTransport()` شروع کنید. همین است کل ماجرا. همه‌چیز را اینجا روی **.NET 10 با `ModelContextProtocol` 2.1.0** ساختم و اجرا کردم.

بخشی که بیشتر راهنماها همین حالا اشتباه می‌گویند نسخه است. SDK رسمی C# در **۲۸ ژوئیه‌ی ۲۰۲۶ به 2.0.0** و در **۵ اوت ۲۰۲۶ به 2.1.0** رسید و نسخه‌ی 2.0 پیش‌فرض‌هایی را عوض کرد که از همان اولین اجرا به آن‌ها برمی‌خورید. تقریباً هر آموزش MCP که پیدا می‌کنید، از جمله پاسخ‌هایی که دستیارهای AI می‌دهند، رفتار 1.x را توصیف می‌کند که دیگر درست نیست.

پس این راهنما یک سرور کارآمد را از یک پوشه‌ی خالی می‌سازد و دقیقاً مشخص می‌کند کدام جا 2.x با آنچه جای دیگر خوانده‌اید فرق دارد. کد نهایی روی [GitHub](https://github.com/codewithmukesh/claude-code-for-dotnet-developers/tree/main/modules/04-mcp-plugins/build-mcp-server-csharp) است.

برویم سراغش.

## MCP server چیست؟

**MCP server برنامه‌ی کوچکی است که ابزارهای تایپ‌دار را از طریق پروتکل Model Context Protocol در اختیار یک کلاینت AI می‌گذارد.** کلاینت از سرور می‌پرسد چه ابزارهایی دارد، JSON schema هر کدام را می‌خواند و وقتی promptی به کاری نیاز دارد که مدل خودش نمی‌تواند انجام دهد، آن ابزارها را صدا می‌زند. MCP یک [مشخصات باز](https://modelcontextprotocol.io/) است که ابتدا Anthropic ساخت و [SDK سی‌شارپ](https://github.com/modelcontextprotocol/csharp-sdk) حالا با همکاری مایکروسافت نگهداری می‌شود.

تصویر ذهنی مفید این است: MCP برای ابزارهای AI همان جایگاهی را دارد که OpenAPI برای APIهای HTTP. یک قرارداد است که می‌گوید «این‌ها کارهایی است که می‌توانم بکنم، این‌ها آرگومان‌ها هستند، این هم چیزی است که برمی‌گردد.» هر کلاینت سازگار با MCP این قرارداد را می‌خواند، پس یک سرور بدون آداپتور جداگانه در VS Code، Visual Studio، Claude Code و Cursor کار می‌کند.

SDK سی‌شارپ زیرساخت JSON-RPC را انجام می‌دهد. شما متدهای C# می‌نویسید و attribute اضافه می‌کنید. اگر با Claude Code یا حالت agent کاپایلوت کار کرده‌اید، بدون نوشتن هیچ MCP serverی از آن‌ها استفاده کرده‌اید؛ [شروع Claude Code](https://learn.mhkarami97.ir/posts/claude_code_for_beginners/) آن سمت ماجرا را پوشش می‌دهد.

## چرا یک توسعه‌دهنده‌ی .NET باید یکی بسازد؟

چون مدل از سیستم‌های شما خبر ندارد. دسترسی به APIهای داخلی، سیستم تیکتینگ، دیتابیس یا وضعیت فعلی هر چیزی ندارد. یک ابزار این شکاف را پر می‌کند و این کار را به شکلی انجام می‌دهد که هر کلاینتی می‌تواند مصرفش کند.

دلیل قوی‌تر این است که شما از قبل منطق را دارید. سرویس‌های دامنه، کوئری‌های EF Core و یکپارچه‌سازی‌هایتان همه در C# موجودند. یک MCP server برش منتخبی از آن‌ها را بدون بازنویسی در پایتون در اختیار agent قرار می‌دهد.

یکی از تنظیمات خودم: [سرور مبتنی بر Roslyn در کیت Claude Code مخصوص .NET من](https://learn.mhkarami97.ir/posts/dotnet_agent_kit_guide/) به agent اجازه می‌دهد از کامپایلر بپرسد یک symbol کجا استفاده شده، به‌جای اینکه grep بزند و حدس بزند. همان ایده، منبع داده‌ی متفاوت.

### کی نباید MCP server بسازید؟

این همان بخشی است که کسی بلند نمی‌گوید: **اگر agent از قبل می‌تواند با یک bearer token و یک سند OpenAPI با REST API شما حرف بزند، یک MCP server تقریباً چیز کمی به شما می‌دهد.** یک پروسه‌ی دیگر برای اجرا، یک چیز دیگر برای نسخه‌بندی، یک حالت خرابی دیگر.

وقتی حداقل یکی از این‌ها درست باشد MCP server بسازید:

- به **دسترسی محلی** نیاز دارید که agent از طریق HTTP نمی‌تواند بگیرد: فایل‌سیستم، یک پروسه‌ی در حال اجرا، یک دیتابیس محلی، یک CLI.
- سطح API شما **برای دادن به مدل خیلی بزرگ است**. یک API با ۳۰۰ اندپوینت نویز است. هشت ابزار خوش‌نام مفید است.
- **کشف تایپ‌دار** می‌خواهید که کلاینت از ابتدا آرگومان‌ها را یاد بگیرد و قبل از فراخوانی اعتبارسنجی کند.
- نیاز دارید چیزی را **داخل یک مرز اعتماد** اجرا کنید که به شبکه باز نمی‌شود.

اگر هیچ‌کدام برقرار نیست، سند OpenAPI را بنویسید و بروید.

## کدام پکیج ModelContextProtocol را لازم دارید؟

SDK پنج پکیج دارد. بیشتر راهنماها سه تا می‌گویند که تا قبل از 2.0 درست بود.

| پکیج | کی استفاده شود |
|---|---|
| `ModelContextProtocol.Core` | فقط به کلاینت یا API سطح پایین سرور نیاز دارید، با کمترین وابستگی |
| `ModelContextProtocol` | **پیش‌فرض.** سرورهای stdio، hosting، تزریق وابستگی، کشف با attribute |
| `ModelContextProtocol.AspNetCore` | سرور از طریق HTTP در دسترس است |
| `ModelContextProtocol.Extensions.Tasks` | ابزارهای طولانی‌مدتی که کلاینت برای تکمیل‌شان polling می‌کند |
| `ModelContextProtocol.Extensions.Apps` | رابط تعاملی تحویلی از سمت سرور (آزمایشی) |

با `ModelContextProtocol` شروع کنید. `Core` را هم می‌آورد، پس انتخاب بین این دو مطرح نیست.

## ساخت پروژه

به [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) نیاز دارید. بررسی کنید:

```bash
dotnet --version
```

یک قالب هم هست (`dotnet new mcpserver` از پکیج پیش‌نمایش `Microsoft.McpServer.ProjectTemplates`) که در [شروع سریع Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/ai/quickstarts/build-mcp-server) پوشش داده شده. برای کار واقعی خوب است، برای یادگیری بد: پروژه‌ی تمام‌شده را به شما می‌دهد و هرگز نمی‌بینید کدام قسمت چه کار می‌کند. به‌جایش از یک console app خالی شروع کنید:

```bash
dotnet new console -n NuGetMcpServer
cd NuGetMcpServer
dotnet add package ModelContextProtocol --version 2.1.0
dotnet add package Microsoft.Extensions.Hosting --version 10.0.11
dotnet add package Microsoft.Extensions.Http --version 10.0.11
```

یک console app، نه یک web app. یک MCP server از نوع stdio از طریق ورودی و خروجی استاندارد حرف می‌زند، پس اصلاً web serverی در کار نیست.

در پایان به ساختاری می‌رسیم شبیه این:

```plaintext
NuGetMcpServer/
├── Services/
│   └── NuGetCatalogClient.cs  # talks to the NuGet feed
├── Tools/
│   └── NuGetTools.cs          # the MCP tools
├── Program.cs                 # host + transport registration
└── NuGetMcpServer.csproj
```

## نوشتن اولین ابزار

یک ابزار یک متد public در یک کلاس است. دو attribute آن را قابل‌دیدن می‌کنند: `[McpServerToolType]` روی کلاس و `[McpServerTool]` روی متد.

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;

namespace NuGetMcpServer.Tools;

[McpServerToolType]
public sealed class EchoTools
{
    [McpServerTool(Name = "echo")]
    [Description("Repeats back whatever message it is given.")]
    public static string Echo(
        [Description("The message to repeat.")] string message) => $"You said: {message}";
}
```

`[Description]` مستندات نیست. تنها چیزی است که مدل هنگام تصمیم‌گیری درباره‌ی صدا زدن ابزار شما می‌خواند و راهی است که مدل معنای هر آرگومان را می‌فهمد. ابزاری با توضیح مبهم نادیده گرفته می‌شود، یا بدتر، با آرگومان‌های بی‌معنی صدا زده می‌شود. آن را مثل توضیح یک ابزار برای هم‌تیمی جدید در چت بنویسید.

این نسخه‌ی اسباب‌بازی بود. حالا یک چیزی بسازیم که ارزش نگه داشتن داشته باشد.

## ساختن چیزی که واقعاً نگهش می‌دارید

هر آموزش MCP یک ابزار echo یا مولد عدد تصادفی می‌سازد و شما کار را تمام می‌کنید بدون اینکه بدانید یک سرور واقعی چه شکلی است. پس این یکی مشکلی را حل می‌کند که همین حالا دارید.

agentهای کدنویس نسخه‌های پکیج NuGet را توهم می‌زنند. با اطمینان می‌نویسند `<PackageReference Include="Serilog.AspNetCore" Version="8.0.1" />` چون آن نسخه وقتی مدل آموزش دیده وجود داشته، و build شما می‌شکند. راه‌حل این است که به agent راهی بدهید پاسخ واقعی را پیدا کند.

اول یک کلاینت نازک روی فید عمومی NuGet. [Package Content API](https://learn.microsoft.com/en-us/nuget/api/package-base-address-resource) همه‌ی نسخه‌های منتشرشده‌ی یک پکیج را فهرست می‌کند:

```csharp
using System.Net;
using System.Net.Http.Json;
using System.Text.Json.Serialization;
using NuGet.Versioning;

namespace NuGetMcpServer.Services;

public sealed class NuGetCatalogClient(HttpClient httpClient)
{
    public async Task<IReadOnlyList<NuGetVersion>> GetVersionsAsync(
        string packageId,
        CancellationToken cancellationToken = default)
    {
        // The feed requires the package ID lowercased with ToLowerInvariant.
        var id = packageId.Trim().ToLowerInvariant();

        using var response = await httpClient.GetAsync(
            $"v3-flatcontainer/{id}/index.json",
            cancellationToken);

        if (response.StatusCode == HttpStatusCode.NotFound)
        {
            return [];
        }

        response.EnsureSuccessStatusCode();

        var index = await response.Content.ReadFromJsonAsync<VersionIndex>(cancellationToken);

        if (index?.Versions is not { Count: > 0 } versions)
        {
            return [];
        }

        return [.. versions
            .Select(v => NuGetVersion.TryParse(v, out var parsed) ? parsed : null)
            .Where(v => v is not null)
            .Select(v => v!)
            .OrderByDescending(v => v, VersionComparer.VersionRelease)];
    }

    private sealed record VersionIndex(
        [property: JsonPropertyName("versions")] IReadOnlyList<string>? Versions);
}
```

دو جزئیات ارزش اشاره دارند. فید برای پکیج ناشناخته ۴۰۴ برمی‌گرداند، پس همان قبل از `EnsureSuccessStatusCode` که آن را به exception تبدیل می‌کند رسیدگی شده. و مستندات NuGet هرگز وعده نمی‌دهد آرایه‌ی `versions` مرتب باشد، پس صریح با `NuGetVersion` مرتبش می‌کنم به‌جای اعتماد به ترتیب. `System.Version` از عهده‌ی این کار برنمی‌آید چون ترتیب prerelease را نمی‌فهمد. یک پکیج دیگر:

```bash
dotnet add package NuGet.Versioning --version 7.9.0
```

حالا ابزارها. به پارامتر سازنده دقت کنید: **کلاس‌های ابزار مثل هر چیز دیگر در .NET از تزریق وابستگی رد می‌شوند.**

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;
using NuGetMcpServer.Services;

namespace NuGetMcpServer.Tools;

[McpServerToolType]
public sealed class NuGetTools(NuGetCatalogClient catalog)
{
    [McpServerTool(Name = "get_latest_package_version")]
    [Description("Gets the latest stable version of a NuGet package. Call this before writing any code that references a package, so the version number is real and current.")]
    public async Task<string> GetLatestPackageVersionAsync(
        [Description("The exact NuGet package ID, for example ModelContextProtocol or Serilog.AspNetCore.")]
        string packageId,
        CancellationToken cancellationToken = default)
    {
        var versions = await catalog.GetVersionsAsync(packageId, cancellationToken);

        if (versions.Count == 0)
        {
            return $"No NuGet package was found with the ID '{packageId}'. Check the spelling.";
        }

        var latestStable = versions.FirstOrDefault(v => !v.IsPrerelease);

        return latestStable is null
            ? $"'{packageId}' has no stable release yet. The latest prerelease is {versions[0]}."
            : $"The latest stable version of {packageId} is {latestStable}.";
    }

    [McpServerTool(Name = "list_package_versions")]
    [Description("Lists the most recent versions of a NuGet package, newest first, including prereleases. Use this to check whether a specific version exists.")]
    public async Task<string> ListPackageVersionsAsync(
        [Description("The exact NuGet package ID.")] string packageId,
        [Description("How many versions to return. Defaults to 10, maximum 50.")] int count = 10,
        CancellationToken cancellationToken = default)
    {
        var versions = await catalog.GetVersionsAsync(packageId, cancellationToken);

        if (versions.Count == 0)
        {
            return $"No NuGet package was found with the ID '{packageId}'. Check the spelling.";
        }

        var take = Math.Clamp(count, 1, 50);
        var selected = versions.Take(take).Select(v => v.ToNormalizedString());

        return $"{packageId} versions (newest first): {string.Join(", ", selected)}";
    }
}
```

`Math.Clamp` مهم‌تر از آنچه به نظر می‌رسد است. مدل آرگومان‌ها را انتخاب می‌کند و مدلی که ۵٬۰۰۰ نسخه بخواهد پنجره‌ی context را با رشته‌های نسخه پر می‌کند و گفت‌وگو را می‌ترکاند. **هر آرگومان ابزار را مثل ورودی نامعتمد رفتار کنید، چون یک مدل زبانی انتخابش کرده.** همان حسی که برای اندپوینت API عمومی دارید.

شناسه‌های بد پکیج یک جمله برمی‌گردانند، نه exception. مدل آن را می‌خواند و خودش اصلاح می‌کند. exception مدیریت‌نشده فقط فراخوانی را شکست می‌دهد.

## سیم‌کشی انتقال stdio

سه ثبت در میزبان، به‌علاوه‌ی یک خط که از بقیه مهم‌تر است:

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using NuGetMcpServer.Services;

var builder = Host.CreateApplicationBuilder(args);

// stdout carries the JSON-RPC stream. Anything else written there corrupts the
// protocol, so every log goes to stderr instead.
builder.Logging.AddConsole(options =>
{
    options.LogToStandardErrorThreshold = LogLevel.Trace;
});

builder.Services.AddHttpClient<NuGetCatalogClient>(client =>
{
    client.BaseAddress = new Uri("https://api.nuget.org/");
    client.Timeout = TimeSpan.FromSeconds(10);
});

builder.Services
    .AddMcpServer()
    .WithStdioServerTransport()
    .WithToolsFromAssembly();

await builder.Build().RunAsync();
```

`LogToStandardErrorThreshold` تنها خط مهم فایل است. **در حالت stdio، stdout کانال پروتکل است.** یک `Console.WriteLine`، یک بنر شروع، یک logger که به stdout می‌نویسد، و کلاینت جایی که باید JSON-RPC باشد آشغال می‌بیند. بدون خطای مفیدی قطع می‌شود. این دلیل شماره‌یک کار نکردن یک MCP server در اولین تلاش است.

`WithToolsFromAssembly()` اسمبلی فعلی را برای کلاس‌های `[McpServerToolType]` اسکن می‌کند. `AddHttpClient<NuGetCatalogClient>` کلاینت تایپ‌دار را ثبت می‌کند و برای همین تزریق سازنده در `NuGetTools` حل می‌شود.

Serilog ترجیح می‌دهید? همان قاعده: sink باید به stderr بنویسد. راهنمای [لاگ ساختاریافته با Serilog](https://learn.mhkarami97.ir/posts/structured_logging_with_serilog_in_aspnet_core/) تنظیم sink را پوشش می‌دهد و اینجا آن را به `Console.Error` وصل می‌کنید.

بسازید:

```bash
dotnet build
```

## چطور MCP server را بدون IDE تست کنیم؟

از MCP Inspector استفاده کنید. سرور شما را اجرا می‌کند، آنچه ارائه می‌دهد فهرست می‌کند و اجازه می‌دهد ابزارها را دستی صدا بزنید:

```bash
npx @modelcontextprotocol/inspector dotnet run
```

یک UI مرورگری باز می‌کند که ابزارها را می‌بینید و صدا می‌زنید. همیشه اول اینجا تست کنید: اگر Inspector ابزارهایتان را نمی‌بیند، هیچ IDEای نخواهد دید و سریع‌تر می‌گوید چرا.

می‌توانید مستقیم از ترمینال هم هدایتش کنید. سه پیام JSON-RPC را در `probe.jsonl` ذخیره کنید:

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"probe","version":"1.0"}}}
{"jsonrpc":"2.0","method":"notifications/initialized"}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_latest_package_version","arguments":{"packageId":"ModelContextProtocol"}}}
```

بعد فایل را داخل stdin بریزید و pipe را چند ثانیه بعد از آخرین خط باز نگه دارید:

```bash
{ cat probe.jsonl; sleep 4; } | dotnet run
```

آن `sleep` کار واقعی انجام می‌دهد. اگر stdin همان لحظه‌ای که آخرین پیام نوشته شد بسته شود، میزبان قبل از تمام شدن درخواست HTTP ابزار شروع به خاموش شدن می‌کند و **هیچ خروجی نمی‌گیرید**. شبیه سرور خراب به نظر می‌رسد و خراب نیست.

بازگشتی‌اش این است:

```json
{"result":{"content":[{"type":"text","text":"The latest stable version of ModelContextProtocol is 2.1.0."}]},"id":2,"jsonrpc":"2.0"}
```

این پاسخ واقعی از کد بالاست و همین‌طور نسخه‌های این مقاله را تأیید کردم.

یک جزئیات در آن handshake ارزش توقف دارد. `2025-11-25` جدیدترین بازبینی‌ای است که `initialize` قبول می‌کند. اگر بازبینی‌ای را بخواهید که این SDK واقعاً با آن هم‌راستاست، سرور ردتان می‌کند:

```json
{"error":{"code":-32022,"message":"Protocol version '2026-07-28' is not available through the initialize handshake.","data":{"supported":["2024-11-05","2025-03-26","2025-06-18","2025-11-25"],"requested":"2026-07-28"}},"id":1,"jsonrpc":"2.0"}
```

این خطا تغییر 2.0 را ملموس می‌کند. `2026-07-28` handshake `initialize` را حذف کرد، پس از طریق discovery قابل‌دسترس است. handshake فقط برای کارکردن کلاینت‌های قدیمی باقی مانده.

یک نکته هم در schema تولیدشده ارزش توجه دارد: `CancellationToken` آرگومان ابزار نیست. SDK آن را حذف می‌کند و از درخواست تأمینش می‌کند، پس cancellation می‌گیرید بدون اینکه به مدل نشانش دهید.

## وصل کردن سرور به VS Code و Claude Code

برای VS Code فایل `.vscode/mcp.json` را در workspace بسازید:

```json
{
  "servers": {
    "nuget": {
      "type": "stdio",
      "command": "dotnet",
      "args": ["run", "--project", "NuGetMcpServer/NuGetMcpServer.csproj"]
    }
  }
}
```

VS Code سرورهای MCP را از ریشه‌ی workspace اجرا می‌کند، پس آن مسیر نسبت به ریشه است، نه نسبت به فایل کانفیگ.

برای Claude Code همان سرور در `.mcp.json` در ریشه‌ی پروژه می‌رود. شکل تقریباً یکسان است، با یک تفاوت که اگر از دستش بدهید وقت‌تان را می‌گیرد: **کلید سطح‌بالا `mcpServers` است، نه `servers`.**

```json
{
  "mcpServers": {
    "nuget": {
      "command": "dotnet",
      "args": ["run", "--project", "NuGetMcpServer/NuGetMcpServer.csproj"]
    }
  }
}
```

Claude Code ورودی بدون `type` را stdio فرض می‌کند، پس می‌توانید حذفش کنید. یا بگذارید خود CLI فایل را بنویسد: `claude mcp add nuget -- dotnet run --project NuGetMcpServer/NuGetMcpServer.csproj`.

کلاینت را ری‌استارت کنید و چیزی از ابزار بپرسید:

> آخرین نسخه‌ی پایدار Serilog.AspNetCore چیست؟

اگر agent بدون صدا زدن ابزار جواب داد، در prompt نامش را ببرید. مدل‌ها وقتی فکر می‌کنند خودشان جواب را می‌دانند ابزار را رد می‌کنند؛ همان خرابی‌ای که این سرور برای رفعش ساخته شده.

## Stdio یا HTTP، کدام انتقال را انتخاب کنید؟

stdio سرور را به‌عنوان پروسه‌ی فرزند کلاینت اجرا می‌کند. HTTP آن را به‌عنوان سرویسی اجرا می‌کند که کلاینت‌ها از شبکه می‌رسند. بیشتر تصمیم درباره‌ی این است که چه کسی اجرایش می‌کند.

| | Stdio | Streamable HTTP |
|---|---|---|
| **چه کسی اجرایش می‌کند** | کلاینت، به‌عنوان پروسه‌ی فرزند | شما، به‌عنوان سرویس میزبانی‌شده |
| **کاربران** | یکی، روی همین ماشین | چندین، از چندین ماشین |
| **احراز هویت** | مرز پروسه همان مرز است | لازم است و کار شماست |
| **قرار گرفتن در شبکه** | هیچ | واقعی است و باید جدی گرفته شود |
| **دسترسی به فایل و پروسه‌ی محلی** | بله | فقط اگر میزبان اجازه دهد |
| **مقیاس‌پذیری** | یک پروسه به‌ازای هر کلاینت | افقی، در 2.x بدون نشست چسبنده |
| **مناسب برای** | ابزار توسعه‌دهنده | سرویس‌های داخلی مشترک |

**پیش‌فرض من stdio است.** سطح شبکه ندارد، احراز هویتی برای اشتباه کردن ندارد و deploy نمی‌خواهد. وقتی چند نفر یا چند ماشین به همان سرور نیاز دارند سراغ HTTP بروید و قبول کنید که تازه یک مسئله‌ی احراز هویت به دوش گرفته‌اید.

## اجرای همان ابزارها روی HTTP

نسخه‌ی HTTP یک اپ ASP.NET Core است که همان کلاس‌های ابزار را دوباره استفاده می‌کند:

```bash
dotnet add package ModelContextProtocol.AspNetCore --version 2.1.0
```

```csharp
using NuGetMcpServer.Services;
using NuGetMcpServer.Tools;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHttpClient<NuGetCatalogClient>(client =>
{
    client.BaseAddress = new Uri("https://api.nuget.org/");
    client.Timeout = TimeSpan.FromSeconds(10);
});

builder.Services
    .AddMcpServer()
    .WithHttpTransport()
    .WithTools<NuGetTools>();

var app = builder.Build();

app.MapMcp("/mcp");

app.Run();
```

`WithTools<NuGetTools>()` یک کلاس خاص را ثبت می‌کند، که وقتی ابزارها در پروژه‌ای ارجاع‌شده‌اند نه همین اسمبلی، همان چیزی است که می‌خواهید. بقیه یک [میزبان minimal API](https://learn.mhkarami97.ir/posts/minimal_apis_aspnet_core/) معمولی است، پس middleware، configuration و hosting که می‌شناسید همه اعمال می‌شوند. هاردکد کردن آدرس فید برای نمونه ایرادی ندارد، اما در هر چیز واقعی به configuration منتقلش کنید با [الگوی options](https://learn.mhkarami97.ir/posts/options_pattern_in_aspnet_core/).

اینجاست که 2.x به‌شدت از آنچه راهنماهای دیگر می‌گویند فاصله می‌گیرد. **`WithHttpTransport()` در SDK نسخه‌ی 2.x به‌طور پیش‌فرض بی‌حالت است.** این را با POST کردن `tools/list` به سرور در حال اجرا بدون هیچ handshake `initialize` تأیید کردم و جواب داد. در 1.x چنین درخواستی به‌خاطر نداشتن نشست رد می‌شد.

بی‌حالت یعنی نه هدر `Mcp-Session-Id`، نه وضعیت نشست سمت سرور و نه نشست چسبنده جلوی آن. دو replica پشت یک load balancer ساده فقط کار می‌کنند. اگر رفتار قدیمی را لازم دارید، صریح بخواهیدش:

```csharp
.WithHttpTransport(options => options.Stateless = false)
```

بی‌حالت بودن [کانتینرایز کردن و ارسالش](https://learn.mhkarami97.ir/posts/docker_guide_for_dotnet_developers/) را هم ساده می‌کند: وفاداری نشستی برای حفظ بین replicaها ندارید.

سروری روی شبکه قبل از اینکه جایی برود به احراز هویت نیاز دارد.

## در SDK نسخه‌ی 2.0 چه عوض شد؟

نسخه‌ی 2.0.0 SDK سی‌شارپ را با بازبینی مشخصات MCP یعنی `2026-07-28` هم‌راستا کرد. اگر آموزش‌های قدیمی‌تر می‌خوانید یا از دستیار AI پاسخ می‌گیرید که قبل از اوت ۲۰۲۶ آموزش دیده، این جدول همان چیزهایی است که اشتباه می‌گوید. جزئیات کامل در [release notes نسخه‌ی v2.0.0](https://github.com/modelcontextprotocol/csharp-sdk/releases/tag/v2.0.0) و [اعلام .NET Blog](https://devblogs.microsoft.com/dotnet/announcing-v20-of-the-official-mcp-csharp-sdk/) است.

| حوزه | 1.x | 2.x |
|---|---|---|
| وضعیت HTTP | نشست‌ها با `Mcp-Session-Id` | **بی‌حالت به‌طور پیش‌فرض** |
| Handshake | `initialize` / `initialized` | اول discovery، با عقب‌نشینی برای همتایان قدیمی |
| Roots، Sampling، Logging | پشتیبانی‌شده | **منسوخ** (`MCP9005`) |
| وضعیت محدود به نشست | پشتیبانی‌شده | هشدار (`MCP9006`) |
| اندپوینت‌های قدیمی SSE | پشتیبانی‌شده | هشدار (`MCP9004`) |
| Tasks | در پکیج اصلی | منتقل‌شده به `Extensions.Tasks`، ناسازگار روی wire |
| نتیجه‌ی ابزار غیرآبجکت | پیچیده شده در `{ "result": value }` | مقدار خام مستقیم برمی‌گردد |
| Callback احراز هویت OAuth | `AuthorizationRedirectDelegate` | `AuthorizationCallbackHandler` (`MCP9007`) |
| `Tool.inputSchema` | اختیاری | **لازم**، بدونش `JsonException` می‌اندازد |

آن کدهای `MCP90xx` تشخیص‌های کامپایلر هستند. اگر build شما هشدارها را خطا می‌گیرد، ارتقا به 2.x تا وقتی مهاجرت یا سرکوبشان کنید می‌شکند.

خبر خوب برای هر چیز این مقاله: **پایه‌ها عوض نشد.** `AddMcpServer()`، attributeها و `WithStdioServerTransport()` همه مثل 1.x در 2.x کار می‌کنند. APIهای پایدار و غیرمنسوخ 1.x همچنان کامپایل می‌شوند. شکستگی متمرکز است در نشست‌های HTTP، قابلیت‌های منسوخ و پیش‌نمایش آزمایشی Tasks.

## نظر من، کی MCP server ارزشش را دارد

بعد از ساختن این یکی، موضع صادقانه‌ام این است که **توضیح ابزار همان کار مهندسی است و پروتکل قسمت آسان.** اجرا کردن سرور بیست دقیقه می‌برد. واداشتن مدل به صدا زدن ابزار درست با آرگومان‌های درست بیشتر طول می‌کشد و اهرمش تقریباً همیشه لحن `[Description]` است، نه کد.

دومین چیزی که به هر تازه‌کار می‌گویم: یک ابزار بسازید که خودتان شخصاً لازم دارید، نه پنج تا که مفید به نظر می‌رسند. این سرور NuGet هست چون خسته شده بودم از درست کردن نسخه‌ی پکیج در کد تولیدشده. یک آزار واقعی و تکرارشونده با سیگنال روشن برای اینکه ابزار کار می‌کند یا نه. ابزاری که کسی صدایش نمی‌زند به شما چیزی یاد نمی‌دهد.

و تعداد ابزارها را کم نگه دارید. هر ابزاری که ارائه می‌دهید گزینه‌ی دیگری است که مدل هر نوبت وزنش می‌کند. هشت ابزار تیز از سی ابزار مبهم بهتر است. همان انضباطی که در اجرای سرورها در [نکات پیشرفته‌ی Claude Code](https://learn.mhkarami97.ir/posts/claude_code_tips_advanced/) به کار می‌برم: حسابرسی کنید چه چیزی وصل است و آنچه هرگز صدایش نمی‌زنید خاموش کنید.

خوب است بدانید مرز کجاست. یک ابزار برای کاری است که مدل خودش نمی‌تواند انجام دهد. برای دادن دستورات و context به agent، [skillها](https://learn.mhkarami97.ir/posts/skills_claude_code/) سبک‌ترند و به سرور نیازی ندارند.

## وقتی سرورتان کار نمی‌کند

**ابزارها در کلاینت ظاهر نمی‌شوند.** هر دو attribute را چک کنید. `[McpServerToolType]` روی کلاس و `[McpServerTool]` روی متد، و کلاس باید در اسمبلی باشد که `WithToolsFromAssembly()` اسکن می‌کند. اگر ابزارها جای دیگری زندگی می‌کنند، از `WithTools<T>()` استفاده کنید.

**کلاینت وصل می‌شود و بلافاصله قطع می‌کند.** چیزی در stdout نوشته شده. دنبال `Console.WriteLine`، logger بدون `LogToStandardErrorThreshold` یا اسکریپت wrapper بگردید که چیزی echo می‌کند. سرور را دستی اجرا کنید و تأیید کنید اولین بایت‌های stdout JSON است.

**`The command "dnx" needed to run ... was not found`.** `dnx` از نسخه‌ی 10 به بعد همراه SDK دات‌نت می‌آید. .NET 10 SDK را نصب کنید.

**agent جواب می‌دهد بدون اینکه ابزار شما را استفاده کند.** در prompt نام ابزار را ببرید. اگر باز امتناع کرد، `[Description]` خیلی مبهم است یا مدل فکر می‌کند دانش خودش کافی است.

**build بعد از ارتقا به 2.x با `MCP9005` یا `MCP9007` می‌شکند.** از قابلیت منسوخی استفاده می‌کنید. جدول مهاجرت بالا را ببینید.

**فراخوانی‌های ابزار گیر می‌کنند.** به `HttpClient` یک timeout بدهید. بدونش یک وابستگی کند کل گفت‌وگو را بی‌بازخورد متوقف می‌کند.

## جمع‌بندی

- **MCP server یک console app با attributeهاست.** `ModelContextProtocol` را اضافه کنید، کلاس را `[McpServerToolType]` و متدها را `[McpServerTool]` بزنید و با `WithStdioServerTransport()` اجرا کنید.
- **در حالت stdio، stdout متعلق به پروتکل است.** هر لاگ را با `LogToStandardErrorThreshold` به stderr بفرستید، وگرنه هیچ چیز کار نمی‌کند.
- **`[Description]` همان رابط است.** تنها چیزی است که مدل هنگام انتخاب ابزار و تفسیر آرگومان‌هایش می‌خواند.
- **SDK نسخه‌ی 2.x به‌طور پیش‌فرض روی HTTP بی‌حالت است.** نه handshake `initialize`، نه هدر نشست، نه نشست چسبنده. آموزش‌های قدیمی‌تر عکسش را می‌گویند.
- **stdio را پیش‌فرض بگیرید.** بدون سطح شبکه، بدون احراز هویت، بدون deploy. وقتی چند ماشین به همان سرور نیاز دارند به HTTP بروید.
- **از روی عادت نسازید.** یک API مستند REST اغلب کافی است. MCP با دسترسی محلی، کشف تایپ‌دار یا برش منتخبی از یک API بزرگ جای خودش را پیدا می‌کند.

## پرسش‌های متداول

### MCP server چیست و چرا یک توسعه‌دهنده‌ی .NET باید یکی بسازد؟

MCP server برنامه‌ای است که ابزارهای تایپ‌دار را از طریق Model Context Protocol در اختیار کلاینت AI می‌گذارد. توسعه‌دهنده‌ی .NET یکی می‌سازد تا به agent دسترسی به سیستم‌هایی بدهد که مدل خودش نمی‌تواند به آن‌ها برسد؛ مثل API داخلی، دیتابیس محلی یا فایل‌سیستم، در حالی که منطق C# موجودش را دوباره استفاده می‌کند نه اینکه در زبانی دیگر بازنویسی کند.

### کدام پکیج NuGet از ModelContextProtocol را لازم دارم؟

با `ModelContextProtocol` شروع کنید. hosting، تزریق وابستگی، انتقال stdio و کشف ابزار با attribute را در خود دارد و `ModelContextProtocol.Core` را خودکار می‌آورد. پکیج `ModelContextProtocol.AspNetCore` را فقط اگر سرور از طریق HTTP در دسترس است اضافه کنید. از نسخه‌ی 2.x به بعد در کل پنج پکیج وجود دارد که دو تای دیگر `Extensions.Tasks` و `Extensions.Apps` هستند.

### برای ساخت MCP server به ASP.NET Core نیاز دارم؟

نه. یک MCP server از نوع stdio یک console application ساده است که از طریق ورودی و خروجی استاندارد ارتباط برقرار می‌کند. ASP.NET Core فقط برای انتقال HTTP لازم است، یعنی پکیج `ModelContextProtocol.AspNetCore`.

### چرا ابزارهای MCP من در VS Code یا Claude Code ظاهر نمی‌شوند؟

شایع‌ترین دلیل یک attribute جاافتاده است. کلاس به `McpServerToolType` و هر متد به `McpServerTool` نیاز دارد و کلاس باید در اسمبلی‌ای باشد که `WithToolsFromAssembly` اسکن می‌کند. دلیل شایع دوم آلوده شدن stdout است؛ جایی که یک `Console.WriteLine` یا logger نوشته‌شده در stdout جریان JSON-RPC را خراب می‌کند. اول با MCP Inspector تست کنید تا مشخص شود کدام‌یک است.

### بین انتقال stdio و HTTP کدام را انتخاب کنم؟

وقتی سرور کنار یک ابزار توسعه‌دهنده روی ماشین محلی اجرا می‌شود از stdio استفاده کنید. در معرض شبکه نیست، احراز هویت نمی‌خواهد و deploy ندارد. وقتی چند کاربر یا ماشین به همان سرور نیاز دارند از Streamable HTTP استفاده کنید و برای احراز هویت برنامه داشته باشید چون سرور قابل‌دسترس از شبکه مسئولیت امن‌سازی‌اش با شماست.

### می‌توانم داخل یک ابزار MCP از تزریق وابستگی استفاده کنم؟

بله. کلاس‌های ابزار از service container حل می‌شوند، پس تزریق سازنده دقیقاً مثل هر جای دیگر .NET کار می‌کند. سرویس‌های خود را مثل همیشه روی `builder.Services` ثبت کنید و SDK هنگام رسیدن فراخوانی کلاس ابزار را با وابستگی‌هایش حل می‌کند.

### در MCP C# SDK نسخه‌ی 2.0 چه عوض شد؟

نسخه‌ی 2.0.0 SDK را با بازبینی مشخصات MCP یعنی 2026-07-28 هم‌راستا کرد. انتقال HTTP به‌طور پیش‌فرض بی‌حالت شد، handshake `initialize` با مذاکره‌ی discovery-first جایگزین شد، Roots، Sampling و Logging با هشدار MCP9005 منسوخ شدند، Tasks به پکیجی جدا منتقل شد و `Tool.inputSchema` هنگام deserialization لازم شد. APIهای پایدار و غیرمنسوخ 1.x بدون تغییر ادامه می‌دهند.

### چطور MCP server را بدون وصل کردن به IDE تست کنم؟

دستور `npx @modelcontextprotocol/inspector` را به‌همراه دستور اجرای خودتان اجرا کنید. سرور را راه می‌اندازد، ابزارهایی که ارائه می‌دهد را فهرست می‌کند و اجازه می‌دهد دستی از یک UI مرورگری صدایشان بزنید. می‌توانید پیام‌های خام JSON-RPC را هم از ترمینال داخل executable ساخته‌شده pipe کنید تا پاسخ‌ها را مستقیم تأیید کنید.

## خلاصه

یک MCP server در C# مقدار کمی کد است: یک console app، یک پکیج، دو attribute و یک میزبان. SDK رسمی JSON-RPC، تولید schema و cancellation را انجام می‌دهد و برای شما نوشتن C# معمولی و فکر کردن به طراحی ابزار می‌ماند.

دو چیزی که تعیین می‌کنند کار می‌کند یا نه، اصلاً پرزرق‌وبرق نیستند. stdout را تمیز نگه دارید و `[Description]` را طوری بنویسید که انگار مدل تنها خواننده‌اش است، چون واقعاً همین‌طور است.

اگر روی SDK نسخه‌ی 2.x هستید یادتان باشد پیش‌فرض‌های HTTP زیر پایتان عوض شد. بی‌حالت بودن عرف جدید است و خیلی از مطالب آنلاین هنوز به آن نرسیده‌اند.

کد کامل کارآمد، هر دو نسخه‌ی stdio و HTTP، روی [GitHub](https://github.com/codewithmukesh/claude-code-for-dotnet-developers/tree/main/modules/04-mcp-plugins/build-mcp-server-csharp) است. کلون کنید، کلاینت‌تان را به آن اشاره دهید و نسخه‌ی یک پکیج را از آن بپرسید.

شما اول چه چیزی را در اختیار یک agent می‌گذارید؟ در کامنت‌ها برایم بنویسید.
