# KM3-05 – Jetzt Du: Flexbox

## 1. Vorhersage
Mit `margin-left: auto` am Button stehen Logo und Navigation links und der Button rechts. Der automatische Rand verbraucht den freien Platz, bevor `justify-content` ihn verteilen kann. Ohne diesen Rand verteilt `space-between` den freien Platz gleichmäßig zwischen den drei Elementen.

## 2. Berechnung
- 600 - 2 × 15 = 570 px
- 570 - 3 × 90 = 300 px freier Platz
- Bei grow 1/1/1: 90 + 300 / 3 = 190 px pro Karte.
- Bei grow 1/2/1: 300 / 4 = 75 px pro Anteil. Die Karten werden 165 px, 240 px und 165 px breit.

## 3. Merch-Stand
`index.html` über Live Server öffnen. Bei 400 px in den DevTools prüfen, ob alle Karten untereinander stehen und kein horizontaler Überlauf entsteht.

Die Navigation wird mit `margin-left: auto` nach rechts geschoben. Der automatische Rand nimmt den freien Platz ein.

| Anforderung | Eigenschaft |
|---|---|
| Kinder bilden eine Leiste | `display: flex` |
| Gleiche Abstände, nichts außen | `gap` |
| Gleiche Höhe der Karten | `align-items: stretch` (Standard) |
| Karten wachsen gleichmäßig | `flex: 1 1 14rem` |
| Preis klebt unten | `flex-direction: column` und `margin-top: auto` am Preis |
| Badge steht rechts | `justify-content: space-between` |
| Navigation rutscht nach rechts | `margin-left: auto` |
| Unter 700 px untereinander | Media Query mit `flex-direction: column` für Hero und `flex-wrap: wrap` für Kopfleiste |

Die letzte Karte bekommt mit `.karte:last-child` einen anderen Rahmen, ohne zusätzliche HTML-Klasse.
