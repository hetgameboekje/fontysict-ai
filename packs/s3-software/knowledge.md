# Ontwerpbesluiten, C4 en pipeline

## Besluitenlog
Een bestand per keuze (`0001-database.md`). Een sjabloon:

- **Onderzoeksvraag:** wat moet er gekozen worden, en waarom nu?
- **Criteria:** vooraf vastgesteld, met wanneer iets "goed genoeg" is.
- **Opties:** minstens twee, naast elkaar in een tabel tegen de criteria.
- **Keuze en reden:** noem ook schaalbaarheid en veiligheid.
- **Aannames en risico:** wat moet waar blijven, en wat doe je als het tegenvalt?
- **Gevolgen en controle:** wat wordt moeilijker, en hoe toets je later of de keuze klopte?

Typische vragen: welke database, ORM (EF Core of Dapper), monoliet of losse services, hoe wordt een gebruiker herkend.

## Bewijstabel
Verbind elke eis met een test en de uitkomst.

| Eis (nummer) | Test | Datum en versie | Resultaat | Open punt |
|--------------|------|-----------------|-----------|-----------|
| | | | | |

Noteer ook wat niet getest is. Een mislukte test met uitleg is ook bewijs.

## C4
1. Context: het systeem, de gebruikers en externe systemen.
2. Containers: wat draait los (web-app, database, bridge).
3. Componenten: de onderdelen binnen een container, met hun lagen.

## Kleinste bruikbare pipeline (.NET)
Bij elke pull request: `dotnet restore`, `dotnet build`, `dotnet test`. Laat de pull request pas mergen als dit groen is.

## Testen
Begin bij de regels die geen hardware of database nodig hebben. Test de echte database apart in een integratietest.
