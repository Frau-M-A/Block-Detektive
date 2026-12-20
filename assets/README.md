# Die Block-Detektive – Zeitreise in die Silben-Welt

Eine Lern-App für die Grundschule zum Silbenlesen und Textverständnis. Sie ist angelehnt an die Silbenmethode aus *Flex und Flora* (Silben schwingen, Silbenkönige, Silbenbögen) und erzählt eine Zeitreise-Detektivgeschichte im Pixel-Block-Look.

Die App besteht aus `index.html` und dem Ordner `assets/` mit den Bildern (Titelbild, Figuren, zwei Karten, Zeit-Teile und Schätze, Portal, Zeit-Buch, zwei Urkunden, Icon). Sie läuft ohne Installation im Browser, auch auf Tablets und Handys.

## Spielidee
Das Zeit-Portal ist kaputt. Lio, Mila und Roboterhund Bit reisen durch 7 Zeitalter und sammeln 7 Zeit-Teile. Mit allen Teilen wird das Portal repariert und die **Urkunde** freigeschaltet (druckbar).

| Level | Zeitalter | Fähigkeit | Zeit-Teil |
|---|---|---|---|
| 1 | Steinzeit | Silben schwingen & zählen | Feuerstein |
| 2 | Altes Ägypten | Anfangsbuchstaben der Silben hören & Silbenkönige finden | Sonnen-Amulett |
| 3 | Römer | Wörter aus Silben bauen | Goldener Schlüssel |
| 4 | Ritterburg | Richtige Silbentrennung erkennen | Ritterschild |
| 5 | Wikinger | Fehlende Silbe ergänzen | Wikinger-Kompass |
| 6 | Piraten | Sätze lesen (Bild-Satz, Stimmt das?) | Schatzkarte |
| 7 | Zukunft | Kurze Texte lesen & Fragen beantworten | Zeit-Kristall |
| 8 | Zeit-Portal | Alle Teile einsetzen → Urkunde | – |

Die Anfangsbuchstaben-Übung bietet gezielt leicht verwechselbare Buchstaben zur Auswahl an (b/d/p, m/n, f/w, s/z, sch/s …) und kommt in Level 3 und 5 zur Wiederholung erneut vor.

**Staffel 2 – Das Zeit-Buch** (wird freigeschaltet, wenn das Zeit-Portal repariert ist; Umschalter oben auf der Karte):

| Level | Ort | Fähigkeit | Schatz |
|---|---|---|---|
| 1 | Urzeit | Lange und kurze Silbenkönige (offene/geschlossene Silbe), Wortpaare wie Hüte/Hütte | Dino-Ei |
| 2 | Unterwasser-Stadt | ie, ei, au, eu, sch ergänzen | Zauber-Perle |
| 3 | Wilder Westen | Wörter zusammensetzen (Schnee + Mann) | Sheriff-Stern |
| 4 | Mond-Station | Satzende finden, Großschreibung | Mondstein |
| 5 | Zeit-Bibliothek | Längere Texte mit W-Fragen | Goldene Feder |
| Finale | Zeit-Buch | Alle Schätze einlegen → Meister-Urkunde | – |

Die Level bauen aufeinander auf: Jedes Level wiederholt auch Aufgaben aus dem vorigen Level, und ein Level wird erst nach dem vorigen freigeschaltet.

## Minispiele (Spielhalle 🎮)
Werden mit den Leveln freigeschaltet und bringen Diamanten 💎:
- **Bild-Wort-Memory** (ab Level 1): Bild und passendes Wort finden, Wörter werden beim Aufdecken vorgelesen.
- **Lore-Fahrt** (ab Level 3): Silben zählen und die Lore auf das richtige Gleis lenken.
- **Silben-Mine** (ab Level 5): Wort hören und die Silben in der richtigen Reihenfolge abbauen.

Auch hier gibt es keine Zeitlimits. Nach Fehlern helfen Schwingen und Hinweise.

## Lernschleifen
- **3 Versuche pro Aufgabe:** nach dem 2. Fehler kommt automatisch ein Tipp, nach dem 3. wird die Lösung gezeigt und die Aufgabe kommt kurz danach **nochmal**.
- **Fehler-Truhe 🧰:** falsche Aufgaben werden gespeichert, am Anfang neuer Level wiederholt und können gezielt geübt werden. Richtig gelöst → raus aus der Truhe.
- **Trainings-Runde:** unter 60 % richtig beim ersten Versuch → 3 Zusatzaufgaben, bevor es das Zeit-Teil gibt.
- **Sterne (1–3)** je nach Anteil richtiger Antworten beim ersten Versuch, Level können zum Verbessern wiederholt werden.

## Hilfen für Kinder mit Legasthenie / LRS
- Alles kann vorgelesen werden (🔊), Wörter auch Silbe für Silbe („Schwingen").
- Silben farbig (blau/rot) und mit Silbenbögen – beides abschaltbar.
- Gut lesbare Schriften (Andika, Lexend, Verdana), 4 Schriftgrößen, mehr Buchstabenabstand.
- Lese-Lineal, Texte Satz für Satz mit eigenem Vorlese-Knopf.
- Gestufte Tipps 💡: vorlesen → Silbenbögen zeigen → falsche Antwort entfernen; beim Text wird der Satz mit der Antwort markiert.
- Keine Zeitlimits, keine Leben, keine Strafen.

## Echte Stimme mit ElevenLabs (optional)
Statt der Gerätestimme kann die App Aufnahmen von ElevenLabs abspielen, mit zwei Stimmen: eine **🎭 Erzählstimme** (Geschichte, Anleitungen, Tipps, Lob) und eine **📖 Lesestimme** (Silben, Wörter, Sätze, Texte, Fragen, Antworten).

1. `stimmen.html` mit hochladen (liegt neben `index.html`).
2. Im Browser öffnen: `https://DEINNAME.github.io/Block-Detektive/stimmen.html`
3. ElevenLabs-API-Schlüssel eintragen, Erzähl- und Lesestimme wählen, beide Testsätze anhören, **„Fehlende erzeugen“**.
4. Reinhören, falsch klingende Silben über den **Sprechtext** korrigieren und neu erzeugen.
5. **stimmen.json herunterladen** und bei GitHub in den Ordner `audio` hochladen (`…/upload/main/audio`).

Die App lädt `audio/stimmen.json` automatisch. Fehlt ein Text darin, spricht die Gerätestimme. In der App unter ⚙️ lässt sich zwischen „Aufnahmen“ und „Gerätestimme“ wechseln.
Ändern sich später Wörter oder Texte in der App, öffnest du `stimmen.html` erneut: Sie übernimmt die vorhandenen Aufnahmen und erzeugt nur die neuen.
Insgesamt sind es ca. 520 Sprechtexte mit ca. 10.700 Zeichen (Erzählstimme ca. 6.100, Lesestimme ca. 4.600). Wird eine Stimme später geändert, markiert der Generator die betroffenen Aufnahmen mit 🔄 und erneuert sie bei „Fehlende erzeugen“.

## Für Lehrkräfte
In den Einstellungen ⚙️ → „Für Lehrkräfte & Eltern" (mit Rechenaufgabe geschützt): Name für die Urkunde, Übersicht pro Level, Fehler-Truhe leeren, alle Level freischalten, alles zurücksetzen.

Der Fortschritt wird nur im Browser des Geräts gespeichert (localStorage). Es werden keine Daten an einen Server geschickt.

## Auf GitHub hochladen (GitHub Pages)
1. Auf github.com anmelden → oben rechts **+** → **New repository**.
2. Name z. B. `block-detektive`, **Public** wählen, auf **Create repository** klicken.
3. Auf **uploading an existing file** klicken. Die ZIP entpacken und den **gesamten Inhalt** des Ordners hineinziehen: `index.html`, `README.md`, `PROMPTS.md` **und den Ordner `assets`** (am Computer geht das mit Drag & Drop, Ordner werden mit hochgeladen) → **Commit changes**.
4. Im Repository: **Settings** → **Pages** → bei *Source* „Deploy from a branch", Branch **main**, Ordner **/ (root)** → **Save**.
5. Nach 1–2 Minuten ist die App erreichbar unter: `https://DEIN-NAME.github.io/block-detektive/`

Tipp: Auf dem Tablet die Seite öffnen und „Zum Home-Bildschirm hinzufügen" – dann startet sie wie eine App.

## Anpassen
Wörter, Sätze und Texte stehen oben im `<script>`-Teil von `index.html` (`WORDS`, `PIC`, `TRUTH`, `TEXTS`). Silben werden mit `-` getrennt, z. B. `Ba-na-ne 🍌`.

## Hinweis
Ein inoffizielles Lernprojekt. Nicht verbunden mit dem Diesterweg-Verlag (*Flex und Flora*), *Fall X* oder Mojang/Microsoft. Alle Figuren, Texte und Pixel-Grafiken sind eigens für diese App erstellt.
