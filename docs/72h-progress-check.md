# Voortgangscheck: 72 uur zonder stroom

Eisen, functies en documentatie van [72h-nopower](https://github.com/hetgameboekje/72h-nopower) (main, 31 december 2026).

> **Disclaimer:** dit kijkt naar voortgang, niet naar harde eisen of een beoordeling. Alleen de repo is bekeken. "Niet in de repo" betekent niet dat het niet bestaat: het kan in Teams, Portflow of op een laptop staan.

## 1. Eisen
Bron: de samenvatting in de README. De volledige lijst (`Requirements.docx`) staat niet in de repo.

| Eis | Functie in het dashboard |
|-----|--------------------------|
| Binnen 4 uur inzetbaar, 72 uur autonoom | Niet aangetoond: geen test of meting in de repo |
| Afzender en tijdstip zichtbaar, inhoud ongewijzigd | Aanwezig: verzender en tijd bij berichten; ondertekende pakketten (C# en Meshtastic-modus, niet in MeshCore-berichten) |
| Alleen bevoegden publiceren, wijzigen, intrekken | Deels: versturen met rolkeuze zonder login; wijzigen en intrekken ontbreken |
| Data blijft na herstart | Aanwezig: journaal |
| Mislukte en laatste geslaagde update zichtbaar | Aanwezig: bevestigingen, "niet bevestigd", laatst gezien |
| Bereik controleerbaar met testbericht | Deels: bevestiging per paal; MeshCore bevestigt geen aflevering |
| Werkt zonder internet of mobiel netwerk | Aanwezig in opzet: lokale schermen, LoRa |
| Beheerder ziet energiestatus | Aanwezig: accustand, waarschuwing, geschatte resttijd (C#) |
| Leesbaar zonder eigen telefoon | Hoort bij de paal (e-ink); niet in deze repo |

## 2. Functies met een herkomst
De code verwijst naar ID's. Er is dus een uitgebreidere lijst, maar die staat niet in de repo.

| ID in code | Functie |
|------------|---------|
| UC01, F12 | Bericht uit sjabloon naar alle palen, een gebied of losse palen |
| UC04, F11, F19 | Melding oppakken en afhandelen, met logboek |
| UC05, F01, F02 | Ontvangen via LoRa of import van een bundel |
| UC07 | Ongeldige handtekening weigeren en loggen |
| F05, F06, F07 | Dubbele pakketten negeren, gaten signaleren, bron tonen |
| F17 | Vaste berichten met vertalingen |
| F20 | Logboek als CSV |
| NFR01, 04, 07, 08, 09 | Offline schermen, herstartbestendig, los testbare regels, login (nog niet), ondertekening |

## 3. Documentatie en methodes

| Onderdeel | In de repo | Wat ontbreekt of kan beter |
|-----------|------------|----------------------------|
| Probleem, doelgroep, hoofdvraag, stakeholder | Ja (README) | Deelvragen |
| Eisen met MoSCoW | Deels | Volledige lijst, ID's, prioriteit per eis |
| Use cases | Deels: namen in diagram en code | Uitgeschreven use cases |
| Acceptatiecriteria en tests | Nee | Per eis een test en het resultaat |
| **C4** niveau 1 (context) | Deels: systeemoverzicht | Als C4-context tekenen |
| **C4** niveau 2 (containers) | Deels: docker-compose-schets | Klopt niet met de code (C#/Python, geen Docker of Keycloak) |
| **C4** niveau 3 (componenten) | Deels: lagendiagram | Componenten zoals ze nu in de code zitten |
| Sequentiediagram | Ja: heartbeat | Bericht versturen en bevestigen |
| Datamodel | Nee | ERD |
| Ontwerpbesluiten | Deels: "open besluiten" | Vraag, opties, keuze, reden. Netwerk staat nog open terwijl de POC MeshCore gebruikt |
| **DOT**-onderzoek | Nee: map `onderzoek/` ontbreekt | Per deelvraag strategie, methode, resultaat en conclusie |
| **STARR**-reflecties | Nee: map `reflecties/` ontbreekt | Situatie, Taak, Actie, Resultaat, Reflectie, met eigen aandeel |
| Studieplan, notulen | Nee: mappen ontbreken | Toevoegen of linken in Portflow (let op: publieke repo) |
| Installatie en gebruik | Ja (twee README's) | |

Verschillen om recht te zetten: de README noemt Python als dashboardtaal en een heartbeat van 10 minuten; de C#-configuratie gebruikt 1 uur en schaalt de stoplichtgrenzen mee.

## 4. Grootste winst, in volgorde
1. Eisenlijst met ID, MoSCoW, acceptatietest en status. Dan is van eis tot functie alles te volgen.
2. DOT-onderzoek voor de netwerkkeuze en de database.
3. C4 niveau 1 tot en met 3 die overeenkomen met de code, plus ERD en ontwerpbesluiten.
4. Twee of drie STARR-reflecties over eigen werk, met ontvangen feedback.
5. Daarna pas code: tests, CI en een relationele database.

## Koppeling met de S2-leeruitkomsten
Analyse: onderdeel 1 en 2. Ontwerp: C4, ERD, besluiten. Implementatie: de functies; een relationele database ontbreekt. Managen: branches en pull requests zijn er, tests niet. Professionele standaard: DOT, notulen. Persoonlijk leiderschap: STARR.

Deze check kan niet vaststellen of S2 gehaald is: het project begon na S2.
