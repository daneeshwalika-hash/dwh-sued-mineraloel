# DWH Süd-Mineralöl Handel GmbH – Data Warehouse mit Python und PostgreSQL

ETL-Strecke mit pandas, Star-Schema mit SCD Typ 2 und geprüften Kennzahlen auf PostgreSQL 18 · Autor: Daneesh Walika

## Kurzbeschreibung

Die fiktive Süd-Mineralöl Handel GmbH (Großhandel für Kraftstoffe, Heizöl und Schmierstoffe) exportiert ihre Daten
aus dem Warenwirtschaftssystem als CSV und JSON. Die Dateien sind absichtlich fehlerhaft: gemischte Datumsformate,
Dubletten, verlorene führende Nullen in Postleitzahlen, unbekannte Kunden und Artikel, negative Mengen. Das Projekt
lädt diese synthetischen Rohdaten (2 181 Bestellpositionen, 157 Kunden, 25 Artikel, 20 Kundenänderungen) mit
**einem Befehl** (`python main.py`) über Staging, Bereinigung und Prüfungen in ein Star-Schema und stellt für acht
Business Questions (F-01 bis F-08) je eine SQL-View bereit. Ergebnis: 2 081 geladene Positionen, 75 abgewiesene
Zeilen mit Grund, eine aufgehende Zeilenbilanz und bei jedem Lauf dieselben md5-Prüfsummen je Tabelle.

## Ergebnisse

Alle Zahlen stammen aus einem Lauf von `main.py` auf PostgreSQL 18.3 und wurden direkt in der Datenbank
(Schemas `dwh`, `mart`, `protokoll`) nachgeprüft. Ausführliche Tabellen zu F-01 bis F-08:
[docs/ergebnisse/ergebnisse.md](docs/ergebnisse/ergebnisse.md).

**Ladestrecke und Datenqualität**

| Kennzahl | Wert |
|---|---|
| Rohzeilen Bestellungen | 2 181 |
| geladen in `dwh.fact_verkauf` | 2 081 |
| abgewiesen mit Grund (`protokoll.abgewiesene_position`) | 75 (Menge negativ 40, Menge 0 17, Produkt existiert nicht 11, kein Preis 7) |
| entfernte Dubletten | 25 |
| Bilanz roh = geladen + abgewiesen + Dubletten | 2 181 = 2 081 + 75 + 25 ✔ |
| Kontrollabfragen `sql/05b_kontrolle_mart.sql` | 29 von 29 OK |
| Laufzeit `main.py` gesamt (zwei Läufe, Testrechner) | 3,6 s bzw. 3,7 s |
| Tests (`pytest`, ohne Datenbank) | 55 passed |

**Fachliche Ergebnisse** (Umsatz = Auftragsumsatz netto ohne stornierte Positionen, in € ohne MwSt.)

| Frage | Ergebnis |
|---|---|
| F-01 Umsatz je Jahr | 2024: 1 112 492,50 € · 2025: 1 100 342,19 € · Summe 2 212 834,69 € (1 741 Positionen) |
| F-01 Rabattquote | 2,38 % (`SUM(rabatt_betrag) / SUM(umsatz_brutto)`) |
| F-02 Top-Kunde | K0061 mit 54 631,71 € aus 10 Bestellungen |
| F-03 Umsatz je Kategorie | Kraftstoffe 1 189 051,09 € (53,7 %), Heizöl 403 257,87 €, Zubehör 392 277,83 € |
| F-04 Umsatz je Bundesland | Baden-Württemberg 1 807 639,44 € · Sachsen 326 222,03 € · unbekannter Kunde 78 973,22 € |
| F-05 Stornoquote | 340 von 2 081 Positionen (16,3 %) · 34 von 696 Bestellungen vollständig storniert (4,9 %) |
| F-06 häufigste Zahlungsart | Rechnung: 248 Bestellungen, 879 308,63 € |
| F-08 Wiederholungskunden | 136 von 149 Kunden (91,3 %), 97,2 % des Umsatzes bekannter Kunden |

**Nachweis SCD Typ 2:** Mit der heutigen statt der damaligen Kundenadresse würden 3 395,81 € Umsatz fälschlich von
Baden-Württemberg nach Sachsen wandern. `dim_kunde` enthält dafür 14 historische Adressversionen (F-07).

**Reproduzierbarkeit:** Ein zweiter Lauf mit denselben Dateien liefert dieselben Zeilen und md5-Prüfsummen:

| Tabelle | Zeilen | md5 |
|---|---|---|
| `dwh.dim_datum` | 2556 | `d5f0edc2743f54eef6ca57d6f96ade85` |
| `dwh.dim_zahlung` | 4 | `9af3eeecfd05675cb305215de3e3b805` |
| `dwh.dim_status` | 8 | `004c0487f61acbd0415ca6d1cc82bb27` |
| `dwh.dim_produkt` | 24 | `16336422e2a3636cad3355c0c1c06353` |
| `dwh.dim_kunde` | 173 | `b15450167d385370c7af259291e4b121` |
| `dwh.fact_verkauf` | 2081 | `aa087435ebc479d434310f8761da74f0` |
| `protokoll.abgewiesene_position` | 75 | `07bf289f8a75215a1e8a0d6b464fda1b` |

## Abbildungen

**Star-Schema** – Faktentabelle `fact_verkauf` (1 Zeile = 1 Bestellposition) mit fünf Dimensionen
(Quelle: `docs/star_schema.drawio`):

![Star-Schema](docs/star_schema.png)

**D1 – Auftragsumsatz je Monat 2024 und 2025** (aus `mart.v_f01_umsatz_monat`):

![Umsatz je Monat](docs/diagramme/d1_f01_umsatz_monat.png)

**D3 – Abgewiesene Bestellpositionen je Grund** (aus `mart.v_dq_abgewiesene_zeilen_grund`):

![Abgewiesene Zeilen je Grund](docs/diagramme/d3_dq_abgewiesene_zeilen_grund.png)

## Methode

1. **Staging:** Rohdateien 1:1 nach Schema `stg` (alle Spalten `TEXT`), Soll/Ist-Zeilenzahl je Datei.
2. **Bereinigung:** Datumsformate, PLZ mit führender Null, Schreibweisen, Dubletten; jede Regel ist im Decision Log
   (`docs/entscheidungen.md`, E-01 bis E-50) mit Problem, Optionen und Begründung dokumentiert.
3. **Abweisen statt raten:** Ungültige Zeilen landen mit Grund in `protokoll.abgewiesene_position`.
4. **Dimensionen:** `dim_datum` mit Feiertagen Baden-Württemberg; `dim_kunde` als SCD Typ 2 (`gueltig_von`,
   `gueltig_bis`, `ist_aktuell`), `dim_produkt` als SCD Typ 1; Bestellungen unbekannter Kunden zeigen auf die Zeile −1 „Unbekannt“.
5. **Fakten in einer Transaktion:** Gesamttest (u. a. Zeilenbilanz, Mengen, Rabatte, Preise, Protokolltabelle) vor dem COMMIT, bei einer
   Abweichung ROLLBACK.
6. **Auswertung:** eine View je Business Question im Schema `mart`, Diagramme D1–D3 mit matplotlib.
7. **Nachweis:** Laufprotokoll mit Laufzeit, Zeilen und md5 je Tabelle in `logs/`.

## Installation und Ausführung

Voraussetzungen: Python 3.12 und PostgreSQL 18. Die folgenden Befehle wurden unter Linux geprüft
(Python 3.12.15, PostgreSQL 18.3). Unter Windows lautet der Pfad zum Interpreter `.venv\Scripts\python.exe`
statt `.venv/bin/python`.

1. Python-Umgebung anlegen und Pakete installieren (feste Versionen):
   ```bash
   python3.12 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   ```
2. Leere Datenbank anlegen (einmalig; Schemas, Tabellen und Views legt `main.py` selbst an):
   ```bash
   psql -U postgres -c "CREATE DATABASE dwh_sued;"
   ```
   Alternative ohne lokale Installation, mit Docker:
   ```bash
   docker run -d --name dwh-pg -e POSTGRES_PASSWORD=<passwort> -e POSTGRES_DB=dwh_sued -p 5432:5432 postgres:18
   ```
3. Zugangsdaten: `db_config.example.ini` nach `db_config.ini` kopieren und das Passwort eintragen
   (`db_config.ini` steht in `.gitignore`). Optional zeigt die Umgebungsvariable `DWH_DB_CONFIG` auf eine andere
   Konfigurationsdatei.
4. Gesamtlauf starten:
   ```bash
   .venv/bin/python main.py
   ```
   Erwartete letzte Zeile: `Hauptlauf erfolgreich: 4 von 4 Schritten OK`. Danach stehen die Tabellen aus dem
   Abschnitt Ergebnisse in der Datenbank.
5. Tests (ohne Datenbank, erwartet `55 passed`):
   ```bash
   .venv/bin/python -m pytest tests
   ```

Weitere Befehle:

- `.venv/bin/python main.py --abbruch-test` lässt Schritt 5 absichtlich scheitern (ROLLBACK, Exit-Code 1);
  ein normaler Lauf stellt danach den Stand wieder her.
- `.venv/bin/python scripts/generate_data.py` erzeugt die Rohdaten neu nach `data/generated/` (Seed 42,
  byte-gleich mit `data/raw/`).

## Projektstruktur

```
main.py                 ein Befehl für alles: Datenbankobjekte, Gesamtlauf, Nachlauf, Diagramme, Protokoll
requirements.txt        Python-Pakete mit festen Versionen
db_config.example.ini   Vorlage für db_config.ini (Zugangsdaten, nicht in Git)
data/raw/               Rohdaten: bestellungen.csv, kunden.csv, kunden_update_2026-01.csv, produkte.json
scripts/                generate_data.py: erzeugt die synthetischen Rohdaten
etl/                    Ladestrecke 00–05, Diagramme 06, Abbildungsregeln, Hilfsfunktionen
sql/                    DDL, Migrationen, mart-Views, Kontrollabfragen
tests/                  pytest-Tests (ohne Datenbank)
explore/                Datenexploration, erzeugt docs/data_quality_issues.*
docs/                   Projektdokumentation, ERM, Star-Schema, Diagramme D1–D3
```

Beim Lauf entstehen zusätzlich `logs/` und `data/rejected/` (nicht in Git).

| Dokument | Inhalt |
|---|---|
| [Steckbrief](docs/steckbrief.md) | Ziel, Leitfrage, Datenquelle, Datenmodell |
| [Anforderungen](docs/anforderungen.md) | Business Questions F-01 bis F-08, Qualitätsanforderungen Q-01 bis Q-05 |
| [Entscheidungen](docs/entscheidungen.md) | Decision Log E-01 bis E-50 |
| [Protokoll](docs/protokoll.md) | Kontrollzahlen je Prüfung, Zeilenzahlen je Ladeschritt, Löschfristen |
| [Ergebnisse](docs/ergebnisse/ergebnisse.md) | Antworten auf F-01 bis F-08 mit Kontrollsumme |
| [Offene Fragen](docs/offene_fragen.md) | Fachliche Fragen und Annahmen bis zur Antwort |

## Grenzen und Annahmen

- **Synthetische Daten:** Die Rohdaten sind mit einem KI-gestützt erstellten Skript erzeugt (fiktive Firma, Seed 42).
  Namen und E-Mail-Adressen sind erfunden, verwenden aber echte Freemail-Domains. Die Ergebnisse zeigen das Verfahren,
  keine echte Geschäftslage.
- **Fachliche Annahmen:** Offene Fragen an die Fachabteilung (z. B. ob `offen` zum Umsatz zählt oder ob negative
  Mengen Retouren sind) sind mit dokumentierten Annahmen beantwortet (`docs/offene_fragen.md`, O-01 bis O-08).
- **Umzugsdatum unbekannt:** Für SCD Typ 2 gilt das Lieferdatum der Update-Datei (10.01.2026) als Beginn der neuen
  Adresse; das echte Umzugsdatum steht nicht in der Quelle (E-31).
- **Mögliche Dubletten:** K0092 und K0109 haben denselben Namen und dieselbe E-Mail, werden aber nicht automatisch
  zusammengeführt (E-06).
- **Batch und lokal:** Vollständiger Neuaufbau pro Lauf auf einer lokalen Datenbank; keine inkrementelle Ladung, kein
  Scheduler, keine CI-Pipeline. Die Tests prüfen die Python-Logik ohne Datenbank; die Datenbankprüfungen laufen
  innerhalb von `main.py`.
- **Diagramm-Dateien:** `main.py` schreibt `docs/diagramme/*.png` neu. Unter Linux sind die Bilder pixelgleich mit den
  Dateien im Repository, die md5 der PNG-Dateien unterscheiden sich aber; die md5 der Tabellen sind gleich.
- **Wiederkaufquote:** Mit der Schwelle „mindestens 2 Bestellungen“ ist die Quote (91,3 %) hoch und trennt wenig (E-40).

## Lizenz

Lizenz: PolyForm Strict 1.0.0 - Quellcode einsehbar; nur nicht-kommerzielle Nutzung, keine Weitergabe und keine Veränderung. Recruiter und Arbeitgeber dürfen das Projekt ansehen, ausführen und bewerten (zusätzliche Erlaubnis in der Datei LICENSE).
