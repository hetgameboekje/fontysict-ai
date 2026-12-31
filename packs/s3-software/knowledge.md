# Ontwerpbesluiten, C4 en pipeline

## Ontwerpbesluit (een per keuze)
- **Vraag:** wat moet er gekozen worden?
- **Opties:** minstens twee.
- **Keuze en reden:** noem ook schaalbaarheid en veiligheid.
- **Gevolg:** wat wordt moeilijker door deze keuze?

Typische vragen: welke database, ORM (EF Core of Dapper), monoliet of losse services, hoe wordt een gebruiker herkend.

## C4
1. Context: het systeem, de gebruikers en externe systemen.
2. Containers: wat draait los (web-app, database, bridge).
3. Componenten: de onderdelen binnen een container, met hun lagen.

## Kleinste bruikbare pipeline (.NET)
Bij elke pull request: `dotnet restore`, `dotnet build`, `dotnet test`. Laat de pull request pas mergen als dit groen is.

## Testen
Begin bij de regels die geen hardware of database nodig hebben. Test de echte database apart in een integratietest.
