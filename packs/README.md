# Packs en agents

Een **pack** is de kennis voor een semester of richting. Een **agent** leest een pack en helpt ermee. Zo groeit deze repo verder dan semester 2 zonder dat bestaande bestanden verhuizen.

| Pack | Status | Inhoud |
|------|--------|--------|
| [s2-sde](s2-sde/pack.md) | Gevuld | Semester 2 Software Design & Engineering |
| [s3-software](s3-software/pack.md) | Eerste versie, niet officieel | HBO-i Software niveau 2 |
| Infra, Cybersecurity, Embedded, Business/UX | Nog leeg | |

| Agent | Doet |
|-------|------|
| [progress-checker](../.claude/agents/progress-checker.md) | Vergelijkt een projectrepo met een pack en laat de voortgang zien |
| [software-s3-coach](../.claude/agents/software-s3-coach.md) | Helpt met ontwerp, subsystemen, testen en pipeline |
| [open-learning-coach](../.claude/agents/open-learning-coach.md) | Helpt een eigen leervraag, leerdoelen en bewijs te maken |
| [architecture-coach](../.claude/agents/architecture-coach.md) | Beoordeelt en ontwerpt architectuur (monoliet, modulair, gelaagd, clean, microservices) |

Begrippen voor beginners (class, framework, ORM, database, architectuurstijlen): [software-basics](../skills/software-development/software-basics.md).

De agents staan in `.claude/agents/` (Claude Code). In Cursor, Copilot of Codex: vraag de tool om het agentbestand te lezen en te volgen.

## Een pack toevoegen

1. Maak `packs/<naam>/pack.md` met de kopjes: **Status en bron**, **Uitkomsten**, **Bewijs**, **Kennis**.
2. Noem bij elke uitkomst welk bewijs in een repo te zien is.
3. Zet het pack in de tabel hierboven.

## Een agent toevoegen

Maak `.claude/agents/<naam>.md` met `name` en `description` in de frontmatter, laat de agent eerst dit bestand en het juiste pack lezen, en zet hem in de tabel hierboven.

## Werkwijze van de agents

De agents remmen niet af: ze werken door zonder verplichte stops. Jij kiest en jij controleert; ze laten daarvoor hun aannames en open punten zien.

## Disclaimer

Uitkomsten van packs en agents zijn een beeld van de **voortgang**. Het zijn geen harde eisen en geen beoordeling. Docenten beoordelen, op basis van het portfolio en het gesprek.
