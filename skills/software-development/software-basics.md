# Softwarebasis voor beginners

Wat je moet kunnen uitleggen voordat je over architectuur praat.

## Bouwstenen van code

| Begrip | Wat het is | Controlevraag |
|--------|------------|---------------|
| Variabele | Een naam voor een waarde, met een type | Zegt de naam wat erin zit? |
| Functie / methode | Een stuk code met invoer en uitvoer; een methode hoort bij een class | Doet hij één ding? |
| Class | Bouwplan met gegevens (velden, properties) en gedrag (methodes) | Heeft hij één reden om te veranderen? |
| Object | Eén exemplaar van een class | |
| Constructor | Zet een nieuw object in een geldige toestand | Kan er een half object ontstaan? |
| Encapsulatie | Gegevens afschermen (`private`), toegang via methodes | Kan iemand anders de regels omzeilen? |
| Interface | Afspraak over wát iets kan, niet hoe | Kun je de implementatie vervangen? |
| Overerving | Een class is een bijzondere vorm van een andere | Is het echt een "is een"? Anders: compositie |
| Compositie | Een class gebruikt een ander object | |

```csharp
public class Ticket                      // class
{
    private string _status = "open";     // variabele (veld)
    public string Title { get; }         // property
    public Ticket(string title)          // constructor
    {
        if (string.IsNullOrWhiteSpace(title)) throw new ArgumentException("Titel is verplicht");
        Title = title;
    }
    public bool IsOpen() => _status == "open";  // methode
    public void Close() => _status = "closed";
}
```

## Library en framework

Een **library** roep jij aan. Een **framework** roept jouw code aan en bepaalt de structuur (inversion of control). ASP.NET Core is een framework: jij schrijft controllers, het framework roept ze aan. Dapper is een library.

## Databases

- Een relationele database bewaart **rijen** in **tabellen** met vaste kolommen en typen.
- **Primary key**: maakt elke rij uniek. **Foreign key**: verwijst naar een rij in een andere tabel.
- Relaties: 1-op-veel; veel-op-veel via een koppeltabel.
- **Normaliseren**: elk gegeven op één plek (meestal tot 3NF).
- **SQL**: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `JOIN`, `WHERE`.
- **Index**: sneller zoeken, iets trager schrijven.
- **Transactie**: alles lukt of niets.
- **Geparametriseerde query**: waarden apart meegeven, tegen SQL-injectie.
- Filter en pagineer in de database, niet eerst alles ophalen en dan in code filteren.

## Data ophalen: drie niveaus

| Aanpak | Jij schrijft | Past als |
|--------|--------------|----------|
| Kaal (ADO.NET, PDO) | SQL én het omzetten van rijen naar objecten | Je wilt zien wat er gebeurt, weinig queries |
| Micro-ORM ([Dapper](https://github.com/DapperLib/Dapper)) | SQL; het omzetten gaat vanzelf | Je wilt controle over SQL met minder herhaalcode |
| Volledige ORM ([EF Core](https://learn.microsoft.com/ef/core/)) | Classes en LINQ; SQL en migraties worden gegenereerd | Veel standaard CRUD en een schema dat vaak verandert |

Een ORM vervangt geen databasekennis: je moet kunnen lezen welke SQL eruit komt.

## Architectuurstijlen

| Stijl | Kern | Let op |
|-------|------|--------|
| Monoliet | Eén applicatie, samen uitgerold | Prima startpunt; kan verstrengeld raken |
| Modulaire monoliet | Eén applicatie, modules met duidelijke grenzen | Modules niet in elkaars tabellen laten graaien |
| Gelaagd | Presentatie → logica → data | Logica hangt aan de database |
| Clean / hexagonaal | Logica in het midden; database en UI hangen eraan via interfaces | Meer bestanden, wel testbaar |
| Microservices | Losse diensten, los uitgerold | Netwerk, beheer en fouten maken het veel complexer |
| MVC | Model, view, controller: indeling van de presentatie | Geen volledige architectuur op zich |

Bron: [Microsoft, common web application architectures](https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures).

## Kun je dit uitleggen over je eigen project?

1. Volg één actie van knop tot database en noem elke class onderweg.
2. Waar staat de belangrijkste bedrijfsregel, en staat hij op één plek?
3. Wat moet je aanpassen als je een andere database kiest?
4. Welke test faalt als de regel stukgaat?
