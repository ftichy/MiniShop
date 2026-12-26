---
title: Kontejnery a Docker Compose
summary: Jak se služby balí do Docker image a jak je Compose spouští – stejně na PC i ve cloudu.
order: 2
---

> **V jedné větě:** Každá služba má **Dockerfile**, ze kterého vznikne image s hotovou aplikací; **Docker Compose**
> podle `deploy/compose.yaml` spustí všechny kontejnery, propojí je sítí a dá jim trvalé disky (volumes).

> **Přirovnání:** Image je krabice s nábytkem i návodem – všude se poskládá stejně. Compose je plánek bytu:
> kam co patří a co je s čím propojené.

## Image služeb (Dockerfile)

```mermaid
flowchart LR
    subgraph build["Fáze build (SDK, ~800 MB)"]
        r["dotnet restore<br/>(jen .csproj – cache)"] --> p["dotnet publish<br/>pro cílovou architekturu"]
    end
    subgraph final["Výsledná image (runtime, ~120 MB)"]
        app["/app – zkompilovaná aplikace<br/>+ příručka (Web)"]
        data[("/data – databáze, klíče, logy")]
    end
    p -->|"COPY --from=build"| app
```

| Rozhodnutí | Proč |
| --- | --- |
| **Multi-stage build** | V produkční image není SDK ani zdrojáky – menší a bezpečnější. |
| Nejdřív `COPY *.csproj` + `restore` | Docker si vrstvu pamatuje; při změně kódu se balíčky nestahují znovu. |
| `--platform=$BUILDPLATFORM` + `-a $TARGETARCH` | Kompiluje se nativně, výstup pro ARM i x86 – VM v cloudu je ARM. |
| Uživatel `app` (ne root) | Kdyby někdo aplikaci napadl, nemá v kontejneru práva roota. |
| Data v `/data` | Na tuhle složku se připojí volume – data přežijí nový image. |
| Konfigurace přes `ENV` | Cesty k DB, klíčům a logům jde přepsat proměnnou prostředí ([12-factor](https://12factor.net/config)). |

Kód: [Dockerfile Webu](code:src/MiniShop.Web/Dockerfile), [Dockerfile skladu](code:src/MiniShop.Inventory.Api/Dockerfile),
[Dockerfile přehledu tržeb](code:src/MiniShop.Reporting.Api/Dockerfile) (mikroservisy M1), [Dockerfile Notifications](code:src/MiniShop.Notifications.Api/Dockerfile) (M2C),
[.dockerignore](code:.dockerignore) (do image se nesmí dostat lokální databáze, logy ani tajnosti).

Sestavení ručně (z kořene repozitáře): `docker build -f src/MiniShop.Web/Dockerfile -t minishop-web .`

## Docker Compose

```mermaid
flowchart TB
    subgraph net["síť Compose 'minishop'"]
        web["web :8080<br/>(WEB_REPLICAS kopií, produkce 2)"]
        inv["inventory-api :8080<br/>(zvenku nedostupný)"]
        rep["reporting-api :8080<br/>(přehled tržeb, mikroservisy M1)"]
        ntf["notifications-api :8080<br/>(e-maily, push, mikroservisy M2C)"]
        mq["rabbitmq :5672"]
        dash["aspire-dashboard<br/>OTLP :18889"]
        pg["postgres :5432<br/>(jen z VM 127.0.0.1)"]
    end
    wv[("web-data<br/>klíče Data Protection (sdílené kopiemi),<br/>logy (soubor pro každou kopii)")]
    iv[("inventory-data<br/>images/, logy")]
    rv[("rabbitmq-data<br/>fronty")]
    pv[("postgres-data<br/>schéma na modul")]
    web --- wv
    inv --- iv
    mq --- rv
    pg --- pv
    web --> pg
    inv --> pg
    rep --> pg
    rep --> mq
    web -->|"HTTP, bez depends_on"| rep
    ntf --> pg
    ntf --> mq
    web <-->|"HTTP (/api, /internal)"| ntf
    web -->|"depends_on: healthy"| inv
    web --> mq
    inv --> mq
    web -.->|telemetrie| dash
    inv -.->|telemetrie| dash
```

Co dřív dělal Aspire AppHost, dělá teď [compose.yaml](code:deploy/compose.yaml):

| Aspire (AppHost) | Compose |
| --- | --- |
| `AddRabbitMQ(...)` | služba `rabbitmq` (image `rabbitmq:4-management`) |
| `AddPostgres(...).AddDatabase("minishop")` | služba `postgres` (image `postgres:18-alpine`, škálování krok 3 – běží vždy, služby na ni přepne `DATABASE_PROVIDER`; viz [Databáze](../architektura/databaze.md)) |
| `AddDotnetProject("inventory-api", "../…csproj")` | služba `inventory-api` – jméno je zároveň DNS adresa v síti |
| `AddDotnetProject("reporting-api", "../…csproj")` | služba `reporting-api` (mikroservisy M1; Web na ni nečeká – bez ní běží, jen přehled tržeb hlásí nedostupnost) |
| `AddDotnetProject("notifications-api", "../…csproj")` | služba `notifications-api` (mikroservisy M2C; volá interní API Webu přes `Services__web__http__0`, Web na ni nečeká) |
| `WithReference(messaging)` | proměnná `ConnectionStrings__messaging` |
| `WithReference(inventoryApi)` | proměnná `Services__inventory-api__http__0` |
| `WithReference(reportingApi)` | proměnná `Services__reporting-api__http__0` |
| `WaitFor(...)` | `depends_on` + `condition: service_healthy` |
| dashboard | služba `aspire-dashboard` (image `mcr.microsoft.com/aspire/dashboard:17.0`, do Aspire 13.6 `mcr.microsoft.com/dotnet/aspire-dashboard`) |

Důležité detaily:

- **Healthcheck .NET služeb** – image nemá `curl`, proto bash otevře TCP spojení přes `/dev/tcp` a pošle ručně
  `GET /health`. Compose pak ví, kdy je služba opravdu připravená.
- **Volumes** přežijí `docker compose down` i nový image. Smaže je jen `docker compose down -v`.
- **Sklad není publikovaný ven** – dostane se k němu jen Web uvnitř sítě Compose.
- **Pevný `hostname: rabbitmq`** – RabbitMQ ukládá data do složky podle jména stroje; bez něj by po novém
  kontejneru „nenašel“ své fronty.

## Lokálně vs. v cloudu

```text
cd deploy && cp .env.example .env && docker compose up -d --build     # PC → http://localhost:8080
```

Na VM se navíc načte doplněk [compose.cloud.yaml](code:deploy/compose.cloud.yaml) (řádek
`COMPOSE_FILE=compose.yaml:compose.cloud.yaml` v [production.env](code:deploy/production.env)):

- přidá **Caddy** (HTTPS, heslo) – viz [Doména, HTTPS a přístup](https-a-pristup.md),
- Webu a dashboardu **odebere publikované porty** (`ports: !reset []`) – ven jde jen přes Caddy,
- image se berou z **GHCR** (`IMAGE_PREFIX=ghcr.io/ftichy/`, `IMAGE_TAG=sha-…`), lokálně se staví z `build:`.

## Data Protection klíče

ASP.NET podepisuje antiforgery token formulářů klíči. V kontejneru by se po každém restartu (= každém nasazení)
vytvořily nové a otevřený formulář objednávky by skončil chybou 400. Proto je Web ukládá do `/data/keys` na volume.

## Na internetu

- [Docker: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker Compose – přehled](https://docs.docker.com/compose/)
- [Microsoft: .NET v kontejnerech](https://learn.microsoft.com/dotnet/core/docker/introduction)
- [ASP.NET Core Data Protection](https://learn.microsoft.com/aspnet/core/security/data-protection/introduction)
