# Open Learning-voorstel: Niveaukompas

> Voorstel, nog niet besproken met een coach. De regels van Open Learning staan niet in deze repo.

**Probleem:** een student ziet pas bij een review waar bewijs ontbreekt.

**Idee:** een webapp die een projectrepo naast een [pack](../packs/README.md) legt, zichtbaar bewijs verzamelt (tests, pipeline, datamodel, ontwerpbesluiten) en de voortgang in de tijd toont. Een AI-agent licht toe en stelt de volgende stap voor. De app geeft geen cijfer.

**Leervraag:** hoe bouw ik een uitbreidbaar systeem dat voortgang controleerbaar maakt, zonder te doen alsof het beoordeelt?

| Leerdoel | Bewijs |
|----------|--------|
| Subsystemen met duidelijke interfaces (scanner, API, web) | C4-diagrammen en code |
| Relationele database met historie (C#, SQLite) | Datamodel, migraties, ontwerpbesluit EF Core of Dapper |
| Testen en pipeline | Unit- en integratietests, GitHub Actions |
| Verantwoord AI-gebruik | Onderzoek: wanneer klopt het advies niet? Test met studenten |

**Eerste versie:** een repo, een pack, vijf regels die bestanden zoeken, een overzichtspagina.
**Niet in de eerste versie:** inloggen, meerdere scholen, automatische beoordeling.

**Iteraties van een week:** 1) gesprek met coach en eisen, 2) datamodel en scanner, 3) web en historie, 4) agent-toelichting en gebruikerstest.

**Alternatief** als je liever iets buiten het onderwijs bouwt: een kleine data-recovery-tool, met dezelfde leerdoelen voor ontwerp, tests en pipeline.
