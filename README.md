# Winery Management System

Predmet: **Elementi razvoja softvera (ERS)**, FTN Novi Sad (PSI / E3).

Slojevita C# konzolna aplikacija (.NET 8, x64) za rad vinarije: vinogradi, proizvodnja vina, pakovanje na palete, skladištenje, prodaja i fakture. Podaci se čuvaju lokalno u XML fajlu, a servisni sloj je pokriven NUnit/Moq unit testovima.

![Winery Management System](docs/console-and-tests.png)

## Funkcionalnosti

- Prijava i registracija korisnika sa ulogama `GlavniEnolog` i `KelarMajstor`.
- Pregled kataloga vina i prodaja (količina, zapremina boce, adresa, tip prodaje i način plaćanja).
- Pregled faktura i stavki (dostupno samo ulozi `GlavniEnolog`).
- Servisi za vinograd (sadnja, šećer, berba), proizvodnju, pakovanje i oba skladišta (vinski i lokalni podrum).
- Automatsko punjenje početnih demo podataka ako je baza prazna i logovanje događaja u `log.txt`.

## Arhitektura (`ERS_PROJEKAT.sln`)

| Projekat | Uloga |
| --- | --- |
| `Application` | Ulazna tačka (`Program.cs`) i ručno povezivanje zavisnosti |
| `Domain` | Modeli, enumeracije, konstante i interfejsi repozitorijuma/servisa |
| `Services` | Poslovna logika (autentifikacija, vinograd, proizvodnja, skladišta, prodaja, log) |
| `Database` | XML serijalizacija (`XmlSerializer`), repozitorijumi i demo podaci |
| `Presentation` | Konzolni meniji, unos i formatiran ispis |
| `Tests` | 99 NUnit 4.4 + Moq 4.20 unit testova |

## Pokretanje (Windows, .NET 8 SDK)

```powershell
dotnet restore ERS_PROJEKAT.sln
dotnet build ERS_PROJEKAT.sln --configuration Release --no-restore
dotnet run --project Application/Application.csproj --configuration Release --no-build
```

Demo nalozi za lokalni rad:

| Korisničko ime | Lozinka | Uloga |
| --- | --- | --- |
| `enolog` | `enolog123` | Glavni enolog (uključuje pregled faktura) |
| `kelar` | `kelar123` | Kelar majstor |

## Testovi

```powershell
dotnet test Tests/Tests.csproj --configuration Release --no-build
```

## Ograničenja

Pošto je u pitanju studentski projekat sa XML bazom, lozinke se u `baza/baza.xml` čuvaju u običnom tekstu, nema transakcija ni zaključavanja kod paralelnog pristupa. Za produkciju bi trebalo dodati hashovanje lozinki i relacionu bazu.
