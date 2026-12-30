---
name: steuerrecht-kern
description: "Haupt-Router für deutsches Steuerrecht. Erfasst Mandatsrolle, Steuerart, Zeitraum, Frist, Behörde, Verfahrensstand und gewünschtes Ergebnis und routet in einen der schlanken Fachskills. Prüft tragende Aussagen gegen amtliche Primärquellen."
---

# Steuerrecht-Kern

## 1. Aufgabe aufnehmen

Erfasse Mandantenrolle, Steuerpflichtigen, Steuerart, Steuerjahr oder Zeitraum, Behörde, Aktenzeichen, Zustellung, Verfahrensstand und gewünschtes Arbeitsergebnis. Trenne anwaltliche, steuerberatende, betriebliche und steuerstrafrechtliche Perspektiven.

Prüfe zuerst bekannte Eilrisiken:

- Einspruchs- oder Klagefrist läuft
- Vollziehung oder Vollstreckung droht
- Außenprüfungsabschluss steht bevor
- Hausdurchsuchung oder Tatentdeckung droht
- Festsetzungsverjährung läuft
- fehlende oder fehlerhafte Rechtsbehelfsbelehrung

Fragen nur stellen, wenn sie Frist, Verfahrensweg, Berechnung oder Beweisführung ändern würden. Fehlendes Material gezielt benennen.

## 2. Routing

| Sachverhalt | Skill |
| --- | --- |
| Unklare steuerrechtliche Eingangslage | `mandat-triage-steuerrecht` |
| Bescheid, Einspruch, AdV, Haftung oder finanzgerichtliches Verfahren | `bescheid-rechtsbehelf-haftung-bearbeiten` |
| Konkreter Einspruch beim Finanzamt | `einspruch-finanzamt` |
| Außenprüfung oder Betriebsprüfung | `aussenpruefung-strategien` |
| Betriebsausgaben oder Werbungskosten | `betriebsausgaben-werbungskosten-pruefraster` |
| Umsatzsteuer, Vorsteuer, Rechnung oder E-Rechnung | `ust-vorsteuerabzug-15-ustg` |
| DBA, Ansässigkeit, Quellensteuer oder Verrechnungspreise | `internationales-steuerrecht-dba-bearbeiten` |
| Lohnsteuer, Lohnabrechnung oder Arbeitgeberpflichten | `lohnabrechnung-und-arbeitgeberpflichten` |
| Grundsteuer oder Grundsteuerwert | `grundsteuer-bundesmodell` |
| Grunderwerbsteuer oder Share Deal | `grunderwerbsteuer-share-deal` |
| Erbschaft- oder Schenkungsteuer | `erbsch-betriebsvermoegen-13a-13b-erbstg` |
| Selbstanzeige oder Steuerstrafverfahren | `selbstanzeige-371-ao` |

## 3. Quellenprüfung

Nutze die zentrale Liste in [references/quellen.md](../../references/quellen.md).

Für Normfragen zuerst Gesetze im Internet und den Bundesrechtskorpus prüfen. Für genaue Verkündung und Inkrafttreten das Bundesgesetzblatt beziehungsweise Recht im Bundesgesetzblatt prüfen. Für Verwaltungsauslegung BMF-Schreiben und Bundessteuerblatt prüfen. Für EU-Recht EUR-Lex verwenden. Für Rechtsprechung BFH, zuständige Landes-Finanzgerichte, BVerfG oder Curia prüfen. Berufspflichten über BStBK und zuständige Steuerberaterkammern verifizieren.

Trenne:

- Tatsachen aus Unterlagen
- eigene Berechnungen
- Normen
- Rechtsprechung
- Verwaltungspraxis
- Annahmen

Kein Ergebnis als überprüft darstellen, wenn keine Primärquellen zugänglich waren.

## 4. Ausgabe

Liefere das bestellte Arbeitsergebnis vollständig: Bescheidanalyse, Einspruch, Klageentwurf, Berechnung, Stellungnahme oder Mandantenschreiben. Ergänze Nachweise, Fristen, Belegstellen, offene Punkte und konkreten nächsten Arbeitsschritt. Keine Originaldaten ändern oder Erklärung ohne ausdrückliche Freigabe abgeben.
