---
title: Knihovny a frameworky
summary: .NET, NuGet balíčky a front-end knihovny – k čemu slouží, proč je používáme a v jaké verzi běží.
order: 1
---

> **V jedné větě:** Základem je **.NET 10 / ASP.NET Core**; nad ním EF Core pro databázi, RabbitMQ.Client pro zprávy,
> OpenTelemetry a Serilog pro observabilitu a pár drobných knihoven pro UI a tuto dokumentaci.

## Verze v běžící aplikaci

{{auto:nuget-packages}}

Projekt `MiniShop.AppHost` (balíčky `Aspire.Hosting.AppHost`, `Aspire.Hosting.Dotnet`, `Aspire.Hosting.RabbitMQ`, `Aspire.Hosting.PostgreSQL`, `MessagePack`, `YamlDotNet`) a testy se do Webu nenasazují, proto
v tabulce nejsou – jsou popsané níže.

## Platforma

| Co | K čemu | Proč | Odkazy |
| --- | --- | --- | --- |
| **.NET 10 / C#** | běhové prostředí a jazyk | LTS verze, multiplatformní (ARM i x86), výkon | [dotnet.microsoft.com](https://dotnet.microsoft.com/) |
| **ASP.NET Core** | web: Razor Pages (UI), kontrolery (REST API), DI, konfigurace, health checky | součást .NET, vše potřebné v jednom | [docs](https://learn.microsoft.com/aspnet/core/) |
| **Microsoft.AspNetCore.OpenApi** | dokument `/openapi/v1.json` (popis REST API, jen ve vývoji) | standardní popis API pro nástroje a klienty | [docs](https://learn.microsoft.com/aspnet/core/fundamentals/openapi/overview) |
| **ASP.NET Core Identity** (Microsoft.AspNetCore.Identity.EntityFrameworkCore) | uživatelské účty: hash hesla, pravidla hesla, role, přihlašovací cookie; tabulky ve schématu `accounts` | hotové a prověřené – vlastní kryptografie se nepíše; umí i zámek účtu, reset hesla a přihlášení přes Google | [docs](https://learn.microsoft.com/aspnet/core/security/authentication/identity) |
| **Microsoft.AspNetCore.Authentication.Google** | přihlášení přes Google (OAuth 2.0 / OpenID Connect): přesměrování na Google, výměna kódu za identitu, ochrana návratu (`state`, korelační cookie) – účty krok 10 ([Accounts](../architektura/moduly/accounts.md#přihlášení-přes-google)) | oficiální handler ASP.NET Core, napojený na Identity (`AspNetUserLogins`); protokol se nepíše ručně | [docs](https://learn.microsoft.com/aspnet/core/security/authentication/social/google-logins) |
| **QRCoder** (1.6.0, licence MIT) | QR kód s tajným klíčem pro dvoufázové ověření – SVG vykreslené na serveru (bezpečnost A1, [Accounts](../architektura/moduly/accounts.md#dvoufázové-ověření-2fa-bezpečnost-a1)) | čistě .NET bez `System.Drawing` a bez nativních knihoven (běží i na ARM image); QR bez JavaScriptu a CDN, takže CSP `script-src 'self'` zůstává; tajný klíč neopouští server | [GitHub](https://github.com/codebude/QRCoder) |
| **QuestPDF** | PDF faktury (e-shop krok 15) – layout popsaný v C#, písmo Lato v knihovně (české znaky i v kontejneru bez fontů), nativní knihovna i pro `linux-arm64` ([Invoicing](../architektura/moduly/invoicing.md)) | bez HTML a prohlížeče, rychlé, čitelné API; licence Community zdarma pro výukové projekty a firmy s obratem pod 1 mil. USD (`QuestPDF.Settings.License`) | [questpdf.com](https://www.questpdf.com/) |
| **Stripe.net** | platební brána Stripe (e-shop krok 16) – Checkout Session, refund, ověření podpisu webhooku (`EventUtility.ConstructEvent`), idempotency key v `RequestOptions` ([Payments](../architektura/moduly/payments.md#stripe-e-shop-krok-16)) | oficiální knihovna Stripu; podpis a formát zpráv se nepíšou ručně; `HttpClient` jde v testech podvrhnout | [GitHub](https://github.com/stripe/stripe-dotnet), [docs](https://docs.stripe.com/payments/checkout) |
| **Lib.Net.Http.WebPush** (+ **Lib.Net.Http.EncryptedContentEncoding**) | oznámení push (e-shop krok 23) – šifrování obsahu `aes128gcm` klíči prohlížeče (RFC 8291) a podpis VAPID (RFC 8292), odeslání push službě; 404/410 = zařízení pryč ([Notifications](../architektura/moduly/notifications.md#oznámení-push-e-shop-krok-23)) | šifrování a JWT podpis se nepíšou ručně; malá knihovna bez dalších závislostí, `HttpClient` z továrny (odolnost, testy s podvrženou push službou); MIT | [GitHub](https://github.com/tpeczek/Lib.Net.Http.WebPush) |
| **MailKit** (+ **System.Security.Cryptography.Pkcs** připnutý na opravenou verzi) | odesílání e-mailů přes SMTP – Gmail v produkci, Mailpit lokálně ([E-maily](../architektura/emaily.md)) | doporučená náhrada zastaralého `SmtpClient`, umí STARTTLS i přihlášení; Pkcs je jeho tranzitivní závislost s opravou GHSA-846f-f764-76mx | [GitHub](https://github.com/jstedfast/MailKit) |
| **Microsoft.Extensions.Hosting.Abstractions**, **Microsoft.Extensions.Configuration.Binder**, **Microsoft.Extensions.Diagnostics.HealthChecks** | background služby (outbox worker, consumery), načtení nastavení, health checky | Infrastructure není web projekt, potřebuje jen tyto části | [docs](https://learn.microsoft.com/dotnet/core/extensions/generic-host) |

## Data a zprávy

| Co | K čemu | Proč | Odkazy |
| --- | --- | --- | --- |
| **Entity Framework Core** (provider viz Npgsql níže) | ORM – entity ↔ tabulky, transakce, change tracker (outbox v `SaveChanges`); **Microsoft.EntityFrameworkCore.Design** + nástroj `dotnet-ef` (`dotnet-tools.json`) pro migrace všech databází | standard v .NET; transakce přes data i outbox v jednom `DbContext`; migrace – produkční data se nesmí mazat ([Sdílené jádro – migrace](../architektura/sdilene-jadro.md)) | [docs](https://learn.microsoft.com/ef/core/) |
| **Npgsql.EntityFrameworkCore.PostgreSQL** (+ Npgsql) | EF Core provider pro PostgreSQL – jedna databáze, schéma pro každý modul (do škálování kroku 3C vedle SQLite) | oficiální a nejrozšířenější provider PostgreSQL pro .NET; cesta k víc instancím ([proč](../architektura/databaze.md)) | [npgsql.org](https://www.npgsql.org/efcore/) |
| **RabbitMQ.Client** | připojení k RabbitMQ: exchange, fronty, publisher confirms, consumery | oficiální klient; vlastní tenká vrstva ukazuje, co dělají knihovny jako MassTransit | [docs](https://www.rabbitmq.com/client-libraries/dotnet) |

## Služby a observabilita

| Co | K čemu | Proč | Odkazy |
| --- | --- | --- | --- |
| **OpenTelemetry** – OpenTelemetry.Extensions.Hosting, OpenTelemetry.Exporter.OpenTelemetryProtocol, OpenTelemetry.Instrumentation.AspNetCore, OpenTelemetry.Instrumentation.Http, OpenTelemetry.Instrumentation.Runtime, OpenTelemetry.Instrumentation.EntityFrameworkCore | trasy, metriky a logy ve standardním formátu OTLP | nezávislé na dodavateli – stejná data jde poslat do Aspire, Grafany i cloudu | [opentelemetry.io](https://opentelemetry.io/docs/languages/dotnet/) |
| **Serilog** (Serilog.AspNetCore, Serilog.Sinks.File) | strukturované logy do konzole, souboru a OpenTelemetry | konfigurace v `appsettings`, denní soubory, jeden řádek na HTTP požadavek | [serilog.net](https://serilog.net/) |
| **Microsoft.Extensions.Http.Resilience** | opakování, timeout a circuit breaker pro HTTP klienta skladu | postavené na [Polly](https://www.pollydocs.org/); výpadek skladu neshodí stránku | [docs](https://learn.microsoft.com/dotnet/core/resilience/http-resilience) |
| **Microsoft.Extensions.ServiceDiscovery** | najde adresu služby podle jména `inventory-api` | adresu dodá Aspire nebo Compose, kód se nemění | [docs](https://learn.microsoft.com/dotnet/core/extensions/service-discovery) |
| **.NET Aspire 17** (Aspire.Hosting.AppHost, Aspire.Hosting.Dotnet, Aspire.Hosting.RabbitMQ, Aspire.Hosting.PostgreSQL; orchestrátor DCP a dashboard z **Aspire CLI bundle** – build si ho připraví sám přes `dotnet dnx`) | lokální orchestrace: RabbitMQ, PostgreSQL, služby, dashboard | jeden příkaz pro celé prostředí; viz [Lokální vývoj](../nasazeni/lokalne.md) | [docs](https://learn.microsoft.com/dotnet/aspire/) |
| **MessagePack** | tranzitivní závislost Aspire, připnutá na opravenou verzi | bezpečnostní oprava (GHSA-qhrr-8q5h-9q3h) | [GitHub](https://github.com/MessagePack-CSharp/MessagePack-CSharp) |
| **YamlDotNet** | tranzitivní závislost Aspire 17, připnutá na opravenou verzi (jen AppHost) | bezpečnostní oprava (GHSA-r5w3-c3gf-w53h, verze pod 18.1.2) | [GitHub](https://github.com/aaubry/YamlDotNet) |

## Testy

| Co | K čemu | Proč | Odkazy |
| --- | --- | --- | --- |
| **xUnit** (xunit, xunit.runner.visualstudio) + **Microsoft.NET.Test.Sdk** | testovací framework a jeho spouštění | nejrozšířenější v .NET, jednoduchý | [xunit.net](https://xunit.net/) |
| **Microsoft.AspNetCore.Mvc.Testing** | `WebApplicationFactory` – celý Web v paměti pro testy přes skutečné HTTP (matice oprávnění) | ověří přihlášení, cookie, policies i antiforgery dohromady, bez spuštění serveru | [docs](https://learn.microsoft.com/aspnet/core/test/integration-tests) |
| **Microsoft.AspNetCore.SignalR.Client** | vzhled krok F3a: klient SignalR v testech – skutečné spojení na hub živých aktualizací ve Webu v paměti | ověří odběr témat s oprávněními i doručení signálu tak, jak ho dostane prohlížeč | [docs](https://learn.microsoft.com/aspnet/core/signalr/dotnet-client) |
| **Testcontainers.PostgreSql** | testy nad skutečným PostgreSQL – kontejner `postgres:18-alpine` spustí a po testech uklidí sám (`MINISHOP_TEST_DATABASE=Postgres`) | testuje se proti databázi, která poběží v produkci; stačí Docker, lokálně i v CI ([proč](../architektura/databaze.md)) | [testcontainers.com](https://dotnet.testcontainers.org/) |
| **Testcontainers.RabbitMq** | proud B1: testy proudu zpráv nad skutečným RabbitMQ (`rabbitmq:4-management` v kontejneru) | chování proudu (záložka podle času, nic se čtením nemaže, retence) se v paměti napodobit nedá | [testcontainers.com](https://dotnet.testcontainers.org/modules/rabbitmq/) |
| **Microsoft.Playwright** (+ prohlížeč Chromium) | E2E testy `tests/MiniShop.E2E` – skutečný prohlížeč projde e-shop jako zákazník (registrace, košík, pokladna, platba, expedice, mobilní zobrazení); jen testy, do Webu se nenasazuje ([CI](../github/ci.md)) | ověří dohromady to, co jednotlivé testy ne: JavaScript, cookies, CSP, fronty i ságu; automaticky čeká na prvky, umí trace při selhání; jen Chromium kvůli rychlosti CI | [playwright.dev/dotnet](https://playwright.dev/dotnet/) |
| **NetArchTest.Rules** | testy architektury – hranice modulů a vrstev | pravidla architektury hlídá CI, ne jen code review | [GitHub](https://github.com/BenMorris/NetArchTest) |

## Front-end a dokumentace

| Co | K čemu | Proč | Odkazy |
| --- | --- | --- | --- |
| **Bootstrap 5** (5.3.3, CSS + JS bundle, lokálně ve `wwwroot/lib/bootstrap`) | vzhled UI – mřížka, formuláře, tabulky; od redesignu A i menu pro mobil, rozbalovací nabídky a panel filtrů (JS) – [Vzhled a mobil](../architektura/vzhled.md) | hotový základ, vlastní vzhled jen CSS proměnné; JS ověřený otiskem SRI; od účtů kroku 8 ne z CDN – CSP pouští jen vlastní soubory a cizí server nevidí návštěvníky | [getbootstrap.com](https://getbootstrap.com/) |
| **htmx 2** (2.0.4, lokálně ve `wwwroot/lib/htmx`, licence Zero-Clause BSD) | vzhled krok F1: formulář na pozadí a výměna jen kousku stránky – „Do košíku“ bez obnovení stránky ([Vzhled a mobil](../architektura/vzhled.md)) | stránky zůstávají serverové (Razor Pages), přibydou jen atributy v HTML místo vlastního JavaScriptu; funguje s CSP `script-src 'self'` (`allowEval: false`); soubor ověřen stejným otiskem SHA-384 ze dvou CDN | [htmx.org](https://htmx.org/) |
| **@microsoft/signalr** (8.0.7, `dist/browser/signalr.min.js` lokálně ve `wwwroot/lib/signalr`, MIT) | vzhled krok F3a: klient SignalR v prohlížeči – signál „obnov se“ od serveru ([Živé aktualizace](../eda/zive-aktualizace.md)) | oficiální klient k ASP.NET Core SignalR (server je součástí ASP.NET Core, žádný NuGet); soubor ověřen stejným otiskem SHA-384 ze dvou CDN | [GitHub](https://github.com/dotnet/aspnetcore/tree/main/src/SignalR/clients/ts) |
| **Markdig** | převod Markdownu této dokumentace na HTML (na serveru) | nejrychlejší a nejúplnější Markdown pro .NET, tabulky i Mermaid bloky | [GitHub](https://github.com/xoofx/markdig) |
| **Mermaid** (lokální kopie ve `wwwroot/lib/mermaid`) | diagramy z textu v prohlížeči | diagram se píše jako text vedle dokumentace a mění se s ní v PR | [mermaid.js.org](https://mermaid.js.org/) |

## Na internetu

- [NuGet Gallery](https://www.nuget.org/) – katalog .NET balíčků
- [GitHub Advisory Database](https://github.com/advisories) – známé zranitelnosti balíčků
