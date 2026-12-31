# Voortgangscheck: 72 uur zonder stroom

Vergelijking van [72h-nopower](https://github.com/hetgameboekje/72h-nopower) (main, gecontroleerd op 31 december 2026) met de S2-leeruitkomsten en HBO-i Software niveau 2.

> **Disclaimer:** dit kijkt naar voortgang. Het zijn geen harde eisen en geen beoordeling. Alleen wat in de repo staat is meegeteld; portfolio, feedback en documenten in Teams zijn niet gezien.

## Lees dit eerst
- S2 liep van februari tot juli 2026. Het 72h-project begon daarna. Deze check **kan niet bevestigen dat S2 gehaald is**; dat staat in de officiële beoordeling. Hij laat wel zien welke S2-onderdelen in het nieuwe werk terugkomen.
- 72h is groepswerk. Voor een portfolio moet per onderdeel duidelijk zijn wat je eigen bijdrage is.

## Eisen van het project (uit de README)
Inzetbaar binnen 4 uur, 72 uur autonoom, berichten ongewijzigd met afzender en tijd, alleen bevoegden publiceren, data blijft na herstart, mislukte updates zichtbaar, werkt zonder internet of mobiel netwerk, leesbaar zonder eigen telefoon, energiestatus zichtbaar. De volledige lijst (`Requirements.docx`) staat niet in de repo.

## Wat is opgeleverd
- C#/ASP.NET-dashboard met lagen (`Domain`, `Application`, `Infrastructure`, `Presentation`), dependency injection, SignalR, simulator, journaal dat na herstart wordt afgespeeld en HMAC-handtekeningen. Het bouwt zonder waarschuwingen en de simulator geeft data terug.
- Python-dashboard met MeshCore-radio (de POC). Het compileert; niet getest met radio.

## S2-leeruitkomsten

| LO | Beeld | Zichtbaar | Ontbreekt in de repo |
|----|-------|-----------|----------------------|
| 1 Analyse | Deels | Doelgroep, stakeholder, kern-eisen, MoSCoW | Volledige requirements, acceptatiecriteria, validatie door stakeholder |
| 2 Ontwerp | Deels | Architectuur- en sequentiediagrammen, SOLID-toelichting | Datamodel, class/C4-componentdiagram, ontwerpbesluiten. README en code lopen uiteen (Docker en Keycloak staan beschreven maar zijn er niet) |
| 3 Implementatie | Deels | Werkende web-app, lagen, interfaces | **Relationele database** (nu geheugen en JSON-regels), echte login (rol komt uit een header die de browser kiest) |
| 4 Managen | Deels | Feature branches, pull requests, branchafspraak | **Geautomatiseerde tests** (geen enkele), CI-pipeline |
| 5 Professionele standaard | Deels | Scrum, rolverdeling, README | Notulen, onderzoek en bord staan niet in de repo (links in de README werken niet) |
| 6 Persoonlijk leiderschap | Niet zichtbaar | | Reflecties en feedback |

## HBO-i Software niveau 2
- **Meerdere subsystemen:** zichtbaar (dashboard, radiobrug, radiomodule).
- **Requirements met kwaliteitseisen:** deels (security en beschikbaarheid staan erin).
- **Advies uit onderzoek:** deels; de netwerkkeuze staat in de README nog open en het onderzoek staat niet in de repo.
- **Ontwikkelstraat voor een team:** nog niet (geen CI of tests).

## Grootste winst, in volgorde
1. Testproject voor `StatusRules` en `IngestPipeline`, plus een GitHub Actions-workflow.
2. SQLite achter de bestaande repository-interfaces, met datamodel.
3. Ontwerpbesluiten (database, ORM, monoliet, login) en een C4-componentdiagram. Leg ook uit waarom er een C#- en een Python-versie is.
4. README gelijktrekken met de code en onderzoek en eisen toevoegen of linken.
5. Per LO een korte reflectie met ontvangen feedback in het portfolio.
