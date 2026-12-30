# Deutsches-recht-skills-slim

Ein schlankes Claude-Skill-Plugin für ausgewählte Fragen des deutschen Steuerrechts. Es enthält einen steuerrechtlichen Hauptskill und zwölf gezielte Fachskills für Mandatstransfer, Bescheidverfahren, Einspruch, Außenprüfung, Betriebsausgaben, Vorsteuer, DBA, Lohn, Grundsteuer, Grunderwerbsteuer, Erbschaftsteuer und Selbstanzeige.

## Enthaltene Skills

- `steuerrecht-kern` – Haupt-Router für Rolle, Steuerart, Frist, Verfahrensstand und Quellenprüfung
- `mandat-triage-steuerrecht`
- `bescheid-rechtsbehelf-haftung-bearbeiten`
- `einspruch-finanzamt`
- `aussenpruefung-strategien`
- `betriebsausgaben-werbungskosten-pruefraster`
- `ust-vorsteuerabzug-15-ustg`
- `internationales-steuerrecht-dba-bearbeiten`
- `lohnabrechnung-und-arbeitgeberpflichten`
- `grundsteuer-bundesmodell`
- `grunderwerbsteuer-share-deal`
- `erbsch-betriebsvermoegen-13a-13b-erbstg`
- `selbstanzeige-371-ao`

## Installation

Das Repository kann als Claude-Plugin verwendet werden. Die Skill-Dateien liegen unter `skills/*/SKILL.md`; die Plugin-Metadaten stehen unter `.claude-plugin/plugin.json`.

## Quellenhierarchie

Die zentrale Quellenliste befindet sich in `references/quellen.md`. Sie priorisiert:

1. Gesetze, Verordnungen, Bundesgesetzblatt, Bundesanzeiger, EUR-Lex
2. BMF, BStBl, BZSt und ELSTER
3. BFH, Landes-Finanzgerichte, BVerfG und EuGH/Curia
4. Steuerberaterkammern, BStBK und DATEV
5. lizenzierte Datenbanken wie juris, Haufe, NWB und Beck-Online

Die Steuerart-Normenverknüpfungen liegen in `references/steuergesetze.md`. Dort sind EStG, KStG, GewStG, UStG, AO, FGO, ErbStG, GrEStG, GrStG, BewG, UmwStG, AStG, HGB und SGB IV mit amtlichen Quellen verknüpft.

Amtliche Primärquellen sind bei Gesetzesfassung, Inkrafttreten, Fristen und Bindungswirkung vor Kommentaren und kommerziellen Datenbanken zu prüfen. Entscheidungen müssen Gericht, Datum, Aktenzeichen und freie Fundstelle enthalten. Derzeitige Geltung und steuerjahrbezogene Fassungen sind vor der Beratung zu verifizieren.

## Herkunft

Ausgewählte Inhalte stammen aus [Klotzkette/claude-fuer-deutsches-recht](https://github.com/Klotzkette/claude-fuer-deutsches-recht), Commit `05f872c043edbd63baa3db7ae670ffd09b8cbe3e`. Die Lizenz steht in `LICENSE`.

Die Inhalte dienen als Arbeitsunterstützung und ersetzen keine Prüfung durch Steuerberater, Rechtsanwälte oder zuständige Behörden.