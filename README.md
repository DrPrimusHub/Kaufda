# Angebote Berlin

Kleine Übersichtsseite für Angebote aus Berliner Supermärkten und Drogerien.

- `index.html`: die Seite, wird über GitHub Pages angezeigt
- `data/*.json`: Ergebnisse je Produkt, wöchentlich aktualisiert

`value` ist der Preis pro Liter (ohne Pfand) oder pro Waschladung in Euro, `limit` die Preisgrenze, `runs` der Verlauf der Bestpreise.
Das Repository ist öffentlich: keine Namen, Adressen oder Zugangsdaten ablegen.

`photo.url` ist das Produktbild: ein https-Link direkt auf ein Bild oder eine Datei in `img/` (`img/name.webp`). `author` und `page` ergeben bei Open-Food-Facts-Fotos den Bildnachweis. Lädt ein Bild nicht, erscheint die Zeichnung.

`markets` enthält je Markt den letzten bekannten Preis (`seen`: Herkunft und Datum). Die Seite zeigt ihn nur, wenn der Markt kein gültiges Angebot in `offers` hat.

`app: true` kennzeichnet Preise, die nur mit der App des Händlers gelten. Sie zählen normal mit; der Preis ohne App steht in `note`.

`max` in einem Angebot ist die Höchstmenge laut Prospekt oder Händler. `limits` enthält Erfahrungswerte je Markt und wird angezeigt, wenn `max` fehlt.
