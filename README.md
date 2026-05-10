# DSWVI Exit-Game: Code der digitalen Stadt

Dieses Verzeichnis enthält ein kurzes Exit-Game für interessierte Schüler:innen zum dualen Studiengang Wirtschafts- und Verwaltungsinformatik B.A. an der Hochschule Bremen.

## Dateien

- `index.html`: spielbare, lokal ausführbare Version. Öffnen im Browser genügt.
- `mobile.html`: mobile-first Webversion zum Hosten und Selbstspielen auf Smartphones.
- `abgabe-zettel.html`: druckbares DIN-A4-Blatt mit acht Tombola-Abgabezetteln.
- `story.twee`: Twine/Twee-Quelle mit Passage-Struktur, Texten und Rätsellogik als Import- und Bearbeitungsgrundlage.
- `assets/`: KI-generierte Bildressourcen für Hub, Theorie-Praxis-Station, Curriculum und Tresor sowie eine lokale HSB-Wortmarke.
- `sources.md`: verwendete Quellen und Bildprompts.

## Spieldaten

- Zielgruppe: Studieninteressierte Schüler:innen.
- Dauer: ca. 7 bis 10 Minuten.
- Rätselstationen: 7.
- Lösungswort: `GOVTECH`.
- Tombola-Code: xxx.
- Die Antwortoptionen in der HTML-Version werden bei jedem Neustart zufällig gemischt.

## Durchführungsidee

Das Spiel kann auf einem Laptop, Tablet oder Messestand-Screen laufen. Am Ende tragen Teilnehmende den Code `xxx` auf eine Tombola-Karte ein. Persönliche Daten sollten getrennt vom Spiel und mit passendem Datenschutzhinweis erhoben werden.

## Technischer Hinweis

Die Webversion speichert den aktuellen Spielstand im `sessionStorage` des Browsers. Dadurch bleibt der Fortschritt bei einem versehentlichen Seiten-Refresh erhalten. Es werden keine Namen, Kontaktdaten oder sonstigen personenbezogenen Daten gespeichert; beim Schließen des Tabs wird der Spielstand verworfen.

## Anpassen

Die sichtbaren Spieltexte und Antworten liegen in `index.html` im JavaScript-Array `rooms`. Für Twine-Weiterarbeit kann `story.twee` in Twine oder Tweego importiert und anschließend an das gewünschte Storyformat angepasst werden.
