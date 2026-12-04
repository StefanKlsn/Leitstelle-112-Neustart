# Leitstelle 112 – Neustart Alpha

## Installation auf GitHub Pages
1. Neues öffentliches Repository anlegen, z. B. `Leitstelle-112-Neustart`.
2. Alle sieben Dateien direkt in das Stammverzeichnis hochladen.
3. Unter Settings → Pages `Deploy from a branch`, Branch `main`, Ordner `/ (root)` auswählen.
4. Die veröffentlichte Pages-Adresse öffnen.

## In dieser Alpha tatsächlich enthalten
- Responsive Oberfläche für PC und Smartphone.
- Interaktive OpenStreetMap-Karte mit Wachen- und Einsatzmarkern.
- Wachenbau per Kartenklick oder Verwaltungsbereich; Organisation wird ausgewählt.
- Beim Wachenbau wird ein frei wählbares Startfahrzeug zum regulären Preis zusätzlich gekauft.
- Fahrzeugkauf, Personal einstellen, Personal einer Wache zuordnen und Besatzung für Fahrzeuge setzen.
- Einsätze erzeugen, auswählen und Fahrzeuge alarmieren.
- Vereinfachter Einsatzablauf mit simulierten Funkstatuswechseln 3 → 4 → 1.
- ELOS, EP, Aufgabenübersicht und lokaler Spielstand im Browser.

## Ehrliche Grenzen dieser Version
- Das ist eine spielbare technische Alpha, kein vollständiger Ersatz für Leitstellenspiel.
- Der Spielstand liegt nur lokal im jeweiligen Browser. Noch kein Benutzerkonto oder Cloud-Synchronisation.
- Die Fahrzeugbewegung und Ankunftszeiten sind derzeit vereinfacht simuliert; es gibt noch keine echte OSRM-/GraphHopper-Routenberechnung.
- AAO ist noch nicht konfigurierbar; die Kurzwahl nutzt derzeit einen einfachen Fahrzeugtyp-Abgleich.
- FMS ist noch nicht vollständig regional konfigurierbar und die Besatzungslogik ist vereinfacht.
- Echte BOS-Sprachaufnahmen und die originalen ELO-/Sirenen-Bilddateien sind noch nicht eingebunden. Die Symbole werden nicht durch erfundene Ersatzgrafiken als Original ausgegeben.
- Kartenkacheln kommen von OpenStreetMap; für den Betrieb gelten deren Nutzungsrichtlinien. Die Seite benötigt Internet für Karte, Leaflet und Schrift.
- Noch nicht browserübergreifend oder auf allen Mobilgeräten vollständig getestet.

## Testhinweis
Nach dem Hochladen die Seite einmal neu laden. Wenn eine ältere Version aus dem Cache erscheint, Website-Daten/Cache für die Pages-Seite löschen oder den Service Worker neu laden. Diese Alpha enthält absichtlich keinen Service Worker, damit Aktualisierungen beim Testen nicht unnötig festhängen.
