# Schneeballschlacht

Ein winterliches Browserspiel für Kinder bis ca. 7 Jahre.

1. **Bauen** – Schneeblöcke aus der Leiste ziehen und im eigenen Bereich fallen lassen. Die Schwerkraft zählt: wackelige Türme kippen um. Einen Block antippen und wegziehen verschiebt ihn, zurück in die Leiste gezogen gibt es den Schnee zurück.
2. **Werfen** – abwechselnd mit der Steinschleuder-Geste (ziehen und loslassen) Schneebälle werfen. Getroffene Blöcke bekommen Risse und zerfallen.
3. **Treffen** – wer dem Gegner einen Schneeball ins Gesicht wirft, gewinnt die Runde.

Jeder startet mit 100 Schnee. Was beim Bauen übrig bleibt, reicht für größere Schneebälle (mittel 5, groß 10). Kleine Schneebälle sind immer gratis.

**Neuen Schnee sammeln:** Über der Mitte schweben Schneesterne (+10, goldene +20). Wer sie mit einem Schneeball trifft, bekommt den Schnee. Oder man schaufelt statt zu werfen (Schaufel-Knopf, +8) – dann ist der andere dran.

## Modi

- **1 Spieler** – gegen den Schneemann (wird mit jedem Wurf etwas genauer).
- **2 Spieler** – Rot gegen Blau an einem Gerät.
- **Team** – Rot und Grün zusammen gegen Schneemann und Schneefrau. Jede Seite baut eine gemeinsame Burg mit 130 Schnee, abwechselnd wirft immer eine Figur. Wer im Gesicht getroffen wird, scheidet aus. Gewonnen hat, wer **beide** Gegner getroffen hat.
  - **Superschneeball (100 Schnee, nur fürs Team):** Trifft er die Burg der Schneeleute, ist die ganze Burg sofort kaputt – und sie können danach keine neue mehr bauen. Ins Gesicht platscht er nicht, er fliegt einfach durch.

Der Computer repariert sonst ab und zu kaputte Teile seiner Burg, statt zu werfen.

Ansagen per Sprachausgabe, Ton abschaltbar.

## Tastatur (Computer)

| Taste | Wirkung |
|---|---|
| ← → ↑ ↓ | Wurfbahn verschieben (weiter/kürzer, höher/flacher) |
| Leertaste | werfen |
| 1 2 3 | Schneeballgröße |
| 4 | Superschneeball (Team-Modus) |
| Esc | Zielen abbrechen |
| Enter | Bauen fertig |
| Z / Rücktaste | letzten Block zurücknehmen |

Die Wurfbahn jeder Figur wird gemerkt, so kann man beim nächsten Wurf genau nachjustieren.

## Starten

`index.html` im Browser öffnen – keine Installation nötig. Die Physik-Engine [Matter.js](https://brm.io/matter-js/) 0.20.0 (MIT) liegt in `lib/`.

## Online spielen (GitHub Pages)

Einmalig einschalten: im Repository unter **Settings → Pages** bei *Source* „Deploy from a branch“ wählen, den Branch `claude/ecstatic-maxwell-4ip2rb` und den Ordner `/ (root)` auswählen und speichern. Nach ein bis zwei Minuten läuft das Spiel unter

https://chriss-top.github.io/Schneeballschlacht/

## Auf dem Tablet wie eine App

- **iPad (Safari):** Seite öffnen → Teilen-Symbol → „Zum Home-Bildschirm“.
- **Android (Chrome):** Seite öffnen → Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

Danach startet das Spiel vom Home-Bildschirm im Vollbild ohne Browserleiste. Am besten quer halten. Beim ersten Start muss das Tablet online sein, auch damit die Schrift geladen wird.
