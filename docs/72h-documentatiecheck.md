# Documentatiecheck: 72 uur zonder stroom

Wat er aan projectkader, eisen, functies en documentatie te vinden is in [72h-nopower](https://github.com/hetgameboekje/72h-nopower) (31 december 2026).

> **Disclaimer:** dit kijkt naar voortgang, niet naar harde eisen of een beoordeling. "Niet gevonden" betekent niet dat het niet gemaakt is: het kan in Teams, Portflow of op een laptop staan.

## 1. Projectkader

| Onderdeel | Gevonden |
|-----------|----------|
| Hoofdvraag | "Hoe kunnen slechthorende burgers tijdens langdurige uitval van reguliere infrastructuur toegang behouden tot essentiële informatie en communicatie?" |
| Deelvragen | Niet gevonden. Besproken als mogelijke vragen, de uitwerking staat niet in de repo |
| Doelstelling | Niet als doelstelling geformuleerd. De README zegt wel wat onderzocht wordt: hoe kwetsbare inwoners bij een lange stroom- en netwerkuitval toch crisisinformatie krijgen |
| Scope | Informatie van overheid of veiligheidsregio naar inwoner. Meldingen van inwoners zijn iets voor later ("could have") |
| Doelgroep | Doof of slechthorend, blind of slechtziend, laaggeletterd, anderstalig. De hoofdvraag noemt alleen slechthorenden: kies of dat bewust is |
| Opdrachtgever | Veiligheidsregio Brabant-Zuidoost |

## 2. Eisen en functies

| Eis | Functie in het dashboard |
|-----|--------------------------|
| Binnen 4 uur inzetbaar, 72 uur zelfstandig | Niet aangetoond: geen test of meting gevonden |
| Afzender en tijdstip zichtbaar, inhoud ongewijzigd | Grotendeels aanwezig |
| Alleen bevoegden publiceren, wijzigen, intrekken | Deels: versturen kan, zonder inloggen. Wijzigen en intrekken ontbreken |
| Informatie blijft na herstart | Aanwezig |
| Zichtbaar of een update is mislukt | Aanwezig |
| Bereik te controleren met een testbericht | Deels |
| Werkt zonder internet of mobiel netwerk | Aanwezig in opzet |
| Beheerder ziet de energiestatus | Aanwezig |
| Leesbaar zonder eigen telefoon | Hoort bij het informatiepunt, niet bij het dashboard |

Verdere functies: meldingen oppakken en afhandelen, vaste berichten in meerdere talen, een logboek om te downloaden. De code verwijst naar nummers van eisen en use cases, maar de lijst zelf staat niet in de repo.

## 3. Documentatie en methodes

| Onderdeel | Gevonden | Wat ontbreekt of kan beter |
|-----------|----------|----------------------------|
| Eisen met MoSCoW | Deels | Volledige lijst met nummer en prioriteit |
| Use cases | Deels: alleen namen | Uitgeschreven use cases |
| Acceptatietests | Nee | Per eis een test en het resultaat |
| C4 context | Deels: systeemoverzicht | Als contextdiagram tekenen |
| C4 containers en componenten | Deels | Laten kloppen met wat echt gebouwd is |
| Sequentiediagram | Ja, een | Ook voor het versturen van een bericht |
| Datamodel | Nee | Diagram van de gegevens |
| Ontwerpbesluiten | Deels: open punten | Vraag, opties, keuze, reden |
| DOT-onderzoek | Nee | Per deelvraag: strategie, methode, resultaat, conclusie |
| STARR-reflecties | Nee | Situatie, Taak, Actie, Resultaat, Reflectie, met eigen aandeel |
| Studieplan en notulen | Nee | Toevoegen of linken in Portflow (let op: publieke repo) |

De README verwijst naar mappen voor onderzoek, notulen, studieplan en reflecties die er niet zijn.

## 4. Grootste winst, in volgorde
1. Doelstelling en deelvragen vastleggen, passend bij de hoofdvraag.
2. Per deelvraag het DOT-onderzoek.
3. Eisenlijst met nummer, MoSCoW, acceptatietest en status.
4. C4, datamodel en ontwerpbesluiten die kloppen met het resultaat.
5. Twee of drie STARR-reflecties met ontvangen feedback.

## Koppeling met de S2-leeruitkomsten
Analyse: hoofdstuk 1 en 2. Ontwerp: C4, datamodel, besluiten. Implementatie: de functies; een echte database ontbreekt. Managen: werken met aparte versies en controle voor samenvoegen is zichtbaar, automatische tests niet. Professionele standaard: DOT en notulen. Persoonlijk leiderschap: STARR.

Deze check kan niet vaststellen of S2 gehaald is: het project begon na S2.
