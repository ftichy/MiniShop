---
title: Lokální vývoj
summary: Spuštění celé aplikace na PC jedním příkazem přes .NET Aspire – RabbitMQ, obě služby a dashboard.
order: 1
---

> **V jedné větě:** Při vývoji vše spouští **.NET Aspire AppHost** – nastartuje RabbitMQ v Dockeru, obě služby,
> předá jim adresy a otevře dashboard s trasami, logy a metrikami.

## Spuštění

```text
dotnet run --project src/MiniShop.AppHost
```

| Co | Kde |
| --- | --- |
| Web (objednávky, UI, tato dokumentace) | https://localhost:7180 |
| Inventory.Api (sklad) | https://localhost:7181 |
| Reporting.Api (přehled tržeb, mikroservisy M1) | https://localhost:7182 |
| Notifications.Api (e-maily a oznámení, mikroservisy M2C) | https://localhost:7183 |
| Aspire dashboard | https://localhost:17180 (přihlašovací odkaz vypíše konzole) |
| RabbitMQ management | odkaz v dashboardu (zdroj `messaging`) |
| PostgreSQL | zdroj `postgres` / databáze `minishop` v dashboardu (connection string v detailu) |

Potřeba: .NET SDK podle `global.json` a **Docker** (Docker Desktop) kvůli RabbitMQ a PostgreSQL.

Přes AppHost běží obě služby na **PostgreSQL** (persistentní kontejner, data ve volume
`minishop-postgres-data`, každý modul ve vlastním schématu). Viz [Databáze](../architektura/databaze.md).

## Co AppHost dělá

```mermaid
flowchart LR
    host["AppHost.cs"] -->|"AddRabbitMQ, persistentní kontejner"| mq[["RabbitMQ<br/>v Dockeru"]]
    host -->|"AddProject, WaitFor"| inv["Inventory.Api"]
    host -->|"AddProject, WaitFor"| rep["Reporting.Api"]
    host -->|"AddProject, WithReference"| web["Web"]
    host --> dash["Aspire dashboard"]
    web -.-|"ConnectionStrings:messaging"| mq
    web -.-|"service discovery inventory-api"| inv
    web -.-|"service discovery reporting-api"| rep
    inv -.-> dash
    web -.-> dash
```

- [AppHost.cs](code:src/MiniShop.AppHost/AppHost.cs) popisuje aplikaci jako kód: kdo existuje a kdo potřebuje koho.
  Od Aspire 17 je AppHost obyčejný projekt (`Microsoft.NET.Sdk` + balíček `Aspire.Hosting.AppHost`) a služby registruje
  cestou k projektu – `AddDotnetProject("web", "../MiniShop.Web/MiniShop.Web.csproj")` místo `AddProject<Projects.…>`.
- Orchestrátor (DCP – spouští kontejnery a procesy) a dashboard bere Aspire 17 z **Aspire CLI bundle**. Instalovat CLI
  není nutné: první build AppHostu si stáhne `aspire.cli` ve stejné verzi přes `dotnet dnx` a bundle připraví do
  `~/.aspire` (chce to síť, chvíli trvá). Nainstalované CLI (`irm https://aspire.dev/install.ps1 | iex`) build použije také.
  Potřeba je .NET 10 SDK podle `global.json` – se samotným SDK 11 se nic nesestaví.
- Heslo k RabbitMQ vygeneruje Aspire a uloží do *user secrets* AppHostu; služby ho dostanou v connection stringu.
- Kontejner RabbitMQ je **persistentní** – po zastavení AppHostu běží dál (fronty přežijí restart). Pozor: zastavení
  AppHostu nechá běžet kontejner `messaging-…`.
- Sdílené nastavení služeb (health checky, service discovery, resilience HTTP, OpenTelemetry) je v
  [ServiceDefaults](code:src/MiniShop.ServiceDefaults/ServiceDefaultsExtensions.cs).

## Bez Aspire

```text
docker start minishop-rabbit        # poprvé: docker run -d --name minishop-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:4-management
docker start minishop-postgres      # poprvé: docker run -d --name minishop-postgres -e POSTGRES_DB=minishop -e POSTGRES_USER=minishop -e POSTGRES_PASSWORD=minishop-vyvoj -p 5432:5432 postgres:18-alpine
dotnet run --project src/MiniShop.Inventory.Api
dotnet run --project src/MiniShop.Reporting.Api      # mikroservisy M1: přehled tržeb (bez ní e-shop běží, jen /Admin/Sales hlásí nedostupnost)
dotnet run --project src/MiniShop.Notifications.Api   # mikroservisy M2C: e-maily a oznámení (bez ní stránky oznámení hlásí nedostupnost)
dotnet run --project src/MiniShop.Web
```

Adresy skladu, přehledu tržeb a Notifications najde Web v `Services:inventory-api`, `Services:reporting-api` a `Services:notifications-api` (služba Notifications adresu Webu v `Services:web`) a databázi v `ConnectionStrings:minishop` v `appsettings.Development.json`
(vývojové heslo `minishop-vyvoj` jen pro tento lokální kontejner).

## Přihlášení přes Google lokálně

Volitelné (účty krok 10) – bez nastavení se tlačítko *Přihlásit přes Google* neukáže. OAuth klient z Google Cloud Console
musí mít povolenou adresu návratu `https://localhost:7180/signin-google`. Client ID a tajemství patří do **user secrets**
Webu (mimo repozitář, platí s Aspire i bez něj):

```text
dotnet user-secrets set "Authentication:Google:ClientId" "<client id>" --project src/MiniShop.Web
dotnet user-secrets set "Authentication:Google:ClientSecret" "<tajemství>" --project src/MiniShop.Web
```

V Compose (`deploy/.env`) totéž jako `GOOGLE_CLIENT_ID` a `GOOGLE_CLIENT_SECRET` s adresou návratu
`http://localhost:8080/signin-google`. Víc v [Accounts – přihlášení přes Google](../architektura/moduly/accounts.md#přihlášení-přes-google).

## Databáze

Schémata modulů vznikají sama při startu v databázi `minishop`: `ordering`, `journeys`, `accounts`, `notifications`, `payments`, `reporting`, `reviews` (Web) a
`inventory` (sklad, s ukázkovými produkty). Schéma spravují **EF Core migrace** – při startu se doplní jen chybějící
změny, data zůstanou. Databázi proto **nemaž**; změna schématu = nová migrace
(viz [Sdílené jádro – migrace databází](../architektura/sdilene-jadro.md)).

## Testy

```text
dotnet build MiniShop.slnx
dotnet test MiniShop.slnx
```

Testy potřebují **Docker** (Testcontainers spustí PostgreSQL), RabbitMQ ne – zprávy jdou přes `InProcessIntegrationBus`.

## Proč Aspire

- Jeden příkaz místo několika terminálů a ručního předávání adres.
- **Dashboard** s trasami přes obě služby a RabbitMQ – bez něj se EDA ladí velmi těžko.
- Stejný dashboard běží i v cloudu (jako samostatný kontejner), takže se nemusíte učit dva nástroje.

V cloudu AppHost **neběží** – jeho práci převezme Docker Compose ([Kontejnery](kontejnery.md)).

## Na internetu

- [.NET Aspire – přehled](https://learn.microsoft.com/dotnet/aspire/get-started/aspire-overview)
- [Aspire: service defaults](https://learn.microsoft.com/dotnet/aspire/fundamentals/service-defaults)
