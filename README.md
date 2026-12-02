# ClientManagementApp

ASP.NET Core MVC alkalmazás ügyfelek és a hozzájuk tartozó címek kezelésére. Az alkalmazás SQL Server adatbázist használ, és háttérfolyamatban JSON fájlt generál az ügyféladatokból.

## Fő funkciók

- Ügyfelek létrehozása, módosítása és törlése
- Ügyfelekhez tartozó címek kezelése
- Címtípusok kezelése: szállítási, számlázási és egyéb
- Annak ellenőrzése, hogy egy ügyfélnek ugyanabból a címtípusból ne legyen több
- Ügyfél- és címadatok megjelenítése reszponzív felületen
- JSON-adatok automatikus generálása háttérszolgáltatással

## Technológiák

- .NET 8
- ASP.NET Core MVC
- Entity Framework Core 8
- Microsoft SQL Server / LocalDB
- Bootstrap 5
- Newtonsoft.Json

## Előfeltételek

A projekt futtatásához szükséges:

- .NET 8 SDK
- Visual Studio 2022 vagy újabb, illetve Visual Studio Community 2026
- SQL Server LocalDB vagy elérhető SQL Server példány

## Beállítás

Az alapértelmezett adatbázis-kapcsolat a `ClientManagementApp/appsettings.json` fájlban található:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=ClientManagement;Trusted_Connection=True"
}
```

Ha másik SQL Server példányt használ, módosítsa a `DefaultConnection` értékét. Éles környezetben a kapcsolatot ne verziókezelhető konfigurációs fájlban tárolja; használjon User Secrets-t vagy környezeti változót.

A JSON-generálás időköze az `appsettings.json` fájlban állítható ezredmásodpercben:

```json
"JsonGenerationInterval": 60000
```

A fenti érték 60 másodperces időközt jelent.

## Adatbázis létrehozása

A projekt migrációkat tartalmaz. A projekt könyvtárából futtassa:

```powershell
dotnet restore
dotnet ef database update
```

Ha az Entity Framework Core CLI eszköz még nincs telepítve:

```powershell
dotnet tool install --global dotnet-ef
```

Új migráció létrehozása módosított adatmodell esetén:

```powershell
dotnet ef migrations add MigrationName
dotnet ef database update
```

## Futtatás

A projekt gyökeréből:

```powershell
dotnet run --project .\ClientManagementApp\ClientManagementApp.csproj
```

Ezután nyissa meg a konzolban megjelenő HTTPS vagy HTTP címet. Az alapértelmezett útvonal az ügyfelek listájára mutat:

```text
/Client/Index
```

Visual Studio használata esetén nyissa meg a `ClientManagementApp.sln` megoldást, majd indítsa el a projektet a HTTPS profillal.

## Build és ellenőrzés

```powershell
dotnet build .\ClientManagementApp\ClientManagementApp.csproj
```

A sikeres build után az alkalmazás futtatható a `dotnet run` paranccsal vagy Visual Studio-ból.

## Projektstruktúra

```text
ClientManagementApp/
├── Controllers/       # MVC controllerek az ügyfelekhez és címekhez
├── Data/              # Entity Framework Core DbContext
├── Migrations/        # Adatbázis-migrációk
├── Models/            # Entitás- és view modellek
├── Services/          # Háttérszolgáltatások, például JSON-generálás
├── Views/             # Razor nézetek
└── wwwroot/           # CSS, JavaScript és kliensoldali könyvtárak
```

## Adatmodell

- Egy `Client` több `Address` rekordhoz tartozhat.
- Egy cím egy ügyfélhez kapcsolódik.
- Egy ügyfélnek egy adott címtípusból legfeljebb egy címe lehet.
- Ügyfél törlésekor a kapcsolódó címek is törlődnek.

## Licenc

A projekt licencét a repository tulajdonosa határozza meg.
