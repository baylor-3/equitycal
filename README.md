# EquityCal

Ein schlankes, vollständig offline lauffähiges Trading-Journal als Kalender –
entwickelt für XAUUSD-Daytrading, inspiriert vom Tradezella-Kalender.

## Inhalt

- **`index.html`** – Öffentliche Landingpage (Produktseite für EquityCal)
- **`trading-journal.html`** – Die eigentliche App (Kalender, Statistiken, Equity-Kurve)

## Features

- Monats-Kalender mit Tages-Kacheln (P&L, Trade-Anzahl, Winrate)
- Statistik-Dashboard (Woche / Monat / Jahr, Winrate, Streaks)
- Kumulative Equity-Kurve (selbst gezeichnetes SVG, ohne externe Bibliotheken)
- Monatsziele mit Fortschrittsbalken
- Flexibler CSV-Import
- JSON-Backup (Export / Import)
- Speicherung lokal im Browser (localStorage) – keine Accounts, keine Cloud

## Technik

Reines HTML / CSS / JavaScript in jeweils einer Datei. Keine externen
Abhängigkeiten, kein Build-Schritt, funktioniert per Doppelklick offline.
