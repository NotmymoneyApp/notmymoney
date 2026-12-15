# notmymoney

Kleine Web-App fürs Handy: Barcode im Supermarkt scannen und sehen, ob die Unternehmensgruppe Theo Müller daran verdient.

- **Rot – sicher Müller:** Müller-eigene Marke, Müller-Barcode oder Molkereicode BY 718, BY 103 oder SN 016.
- **Orange – möglicherweise Müller:** Handelsmarke, die u. a. von Müller hergestellt wird (z. B. Milbona). Dann das Oval auf der Packung prüfen.
- **Grün – kein Treffer:** nichts Bekanntes gefunden.

Produktdaten kommen live von [Open Food Facts](https://world.openfoodfacts.org).

## Liste erweitern

Die Grundliste steht in [`daten.json`](daten.json): Marken, Molkereicodes, Barcode-Präfixe und einzelne Barcodes. Nach dem Bearbeiten `index.html` neu bauen ist nicht nötig, die App lädt `daten.json` beim Start. Eigene Einträge lassen sich außerdem direkt in der App unter „Liste“ hinzufügen (werden nur auf dem Gerät gespeichert).

## Neue Version veröffentlichen

1. In `index.html` die Zeile `const VERSION = '…'` hochzählen (z. B. `1.1.0` → `1.2.0`).
2. In `version.json` dieselbe Nummer eintragen, bei `notiz` kurz beschreiben, was neu ist.
3. Beide Dateien hochladen. Wer die App öffnet, bekommt dann oben den Hinweis „Neue Version … ist da“ und kann mit einem Tipp aktualisieren.

## Lizenz

Copyright (C) 2026 notmymoney-Team

notmymoney ist freie Software unter der GNU Affero General Public License, Version 3 (siehe [`LICENSE`](LICENSE)). Jede und jeder darf die App nutzen, kopieren, verändern und weitergeben. Wer eine veränderte Fassung anbietet, auch nur als Website, muss deren Quellcode ebenfalls unter der AGPL offenlegen.
