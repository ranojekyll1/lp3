# GipfelGlück GmbH · Ticketsystem mit LernWiki (Ticket #2026-1163)

Fiktive Webseite für die Lehrprobe „Zahlendreher in der Kundennummer“ (LF11a, IT12a). Materialnummern: M1 Ticket, M2 LernWiki, M3 Kanban-Boards.
Ticketsystem, Team-Boards und LernWiki liegen in **einem** Ordner, ohne externe Abhängigkeiten. Läuft offline im Browser (Doppelklick auf `index.html`) und auf GitHub Pages.

## Aufbau

```
Webseite/
├─ index.html            Ticket #2026-1163 (Startseite)
├─ kanban.html           Team-Boards (je Gruppe ein Board)
├─ sprachnachricht.mp3   Sprachnachricht von Herrn Berchtold
├─ README.md, .nojekyll
└─ wiki/
   ├─ index.html         LernWiki-Hauptartikel „Prüfziffer“ (Kreditkarte)
   ├─ ean.html, modulo11.html, luhn.html   Verfahrensbeschreibungen
   └─ pruefziffer_kreditkarte.png
```

Alle Links sind relativ. Solange der Ordner so bleibt, funktionieren sie lokal und auf GitHub gleich.

## Ablauf im Unterricht

1. **Ticket** (Startseite): Ticket mit Status **offen**. Klick auf „Sprachnachricht anhören“ oder auf den Audio-Anhang spielt die Sprachnachricht ab und blendet das Transkript ein. Ein zweiter Klick pausiert. Erst mit dem Abspielen erscheinen auch der Wiki-Anhang und die Kanban-Boards; danach bleiben sie sichtbar, bis „Alles zurücksetzen“ sie wieder ausblendet.
2. **Anhang „Verfahrensbeschreibungen (LernWiki)“**: „Was ist eine Prüfziffer?“ führt zum Hauptartikel mit der Kreditkarte, darunter die drei Verfahrensseiten. Alle Wiki-Links öffnen sich in einem neuen Tab.
3. **Kanban-Boards**: sechs Links, je Gruppe einer (siehe unten).
4. **Ticket lösen**: wechselt auf die Lösungsseite (`#loesen`), Status springt auf **in Bearbeitung**. Oben die Ergebnistabelle, darunter der Antworttext mit Lücken (`____`) als Richtext.
5. **Ticket schließen**: Status wird **geschlossen**. Sind noch Lücken offen, kommt zuerst ein Hinweis mit „Trotzdem schließen“.

Alle Eingaben und der Status werden im Browser gespeichert und überstehen ein Neuladen.

## Team-Boards (`kanban.html`)

Links im Ticket: `kanban.html?team=ean1`, `ean2`, `mod1`, `mod2`, `luhn1`, `luhn2`. Ohne Parameter erscheint eine Teamauswahl.

- Zwei Spalten **To do | Done**, vier Karten (TA1 Verstehen, TA2 Umsetzen, TA3 Messen, TA4 Vorstellung vorbereiten).
- Jede Karte hat eine **Definition of Done** (Haken) und Pflichtfelder. „→ Done“ geht erst, wenn alles erfüllt ist. Karten lassen sich auch ziehen (Drag & Drop).
- Karte 1 enthält die Testtabelle (Prüfziffer neu, Prüfziffer von A, Fehler erkannt?), Karte 2 die Spalte „Ist Java“, Karte 3 die Quoten und die Analyse.
- **Review:** Karte 2 kommt erst nach „Done“, wenn die Lehrkraft auf „Review bestanden (Lehrkraft)“ klickt. Karte 3 ist bis dahin gesperrt.
- Tipps öffnen sich auf jeder Karte der Reihe nach. Farben: Grau = noch gesperrt, Blau = jetzt verfügbar, Orange = genutzt. Im Kartenkopf steht „Tipps genutzt: x von y“.
- Karte 2 hat ganz oben den „Werkzeugkasten Java: Ziffern in Zeichenketten“. Er ist jederzeit offen und zählt nicht als Tipp; ebenso die Satzbausteine auf Karte 3 und 4.
- Nur der Code-Lückentext (Karte 2, Tipp 2) braucht ein Passwort (`var LUECKENTEXT_PASSWORT`, für alle Teams gleich).
- Beim Öffnen der Seite sind alle Karten eingeklappt.
- Liegen alle vier Karten in „Done“, erscheint das Pop-up „Gratulation, Sie haben sich die Sprinteraufgaben freigeschaltet“. Danach erscheinen die Sprinteraufgaben gelb hervorgehoben, nacheinander: **Sprint 1** „Warum genau diese Ziffern?“ (nicht bei Modulo 11) → **Sprint 2** Komplexität (erst Big O abschätzen, dann mit `System.nanoTime()` messen; Teil 2 erscheint nach Teil 1) → **Sprint 3** Sprungvertauschungen (in einer Kopie des Projekts). Modulo-11-Gruppen haben nur zwei Sprinteraufgaben.
- Die Lösungen der Sprinteraufgaben öffnen sich mit einem gemeinsamen Passwort (`var LOESUNGS_PASSWORT`).
- Beide Passwörter stehen in `5_Lehrkraft/M9_Passwortliste_TeamBoards.docx`.
- „Ergebnisse kopieren“ (oben rechts) legt alle Eingaben als Text in die Zwischenablage.
- Oben rechts führt „LernWiki: …“ zur Verfahrensseite der Gruppe.

Die Eingaben werden pro Browser gespeichert. Jede Gruppe arbeitet deshalb an einem eigenen Rechner im eigenen Board.

## LernWiki (`wiki/`)

- Hauptartikel „Prüfziffer“ mit Kreditkarten-Bild. Der Hinweis „Prüfverfahren erkennen unter Umständen nicht alle Zahlendreher.“ ist immer sichtbar. Ein Klick auf das Bild öffnet es in voller Größe.
- Verfahrensseiten EAN, Modulo 11, Luhn: Rechenweg mit Beispiel und „Anwendung und Herkunft“. Die Java-Tipps und der Werkzeugkasten stehen auf den Team-Boards.
- Die Beispielnummer `5232 2702 5678 9015` auf dem Bild ist nach dem Luhn-Verfahren gültig (Prüfziffer 5); Bank und Karteninhaber sind frei erfunden.
- Links in Suche, Seitenleiste und Reitern sind nur Dekoration.

## Sprachnachricht

Die Aufnahme liegt als **`sprachnachricht.mp3`** neben `index.html` (`sprachnachricht.m4a` geht auch). Die Dauer auf dem Anhang passt sich automatisch an.
Fehlt die Datei, liest der Browser das Transkript mit seiner eingebauten Sprachausgabe vor (Notlösung).

## Verwaltung (nur Lehrkraft)

Zahnrad unten rechts im Ticket:

| Knopf | Wirkung |
|---|---|
| Musterlösung einblenden | füllt Tabelle und Antworttext mit dem Erwartungshorizont (Reserve) |
| Alles zurücksetzen | Status „offen“, Tabelle leer, Antworttext wieder mit Lücken – vor jeder Durchführung einmal klicken |

Zahnrad unten rechts auf dem Board: dieses Board oder alle sechs Boards im Browser zurücksetzen.

## Auf GitHub Pages veröffentlichen

1. Neues Repository anlegen (z. B. `gipfelglueck`), Sichtbarkeit **Public**.
2. Den **gesamten Inhalt** dieses Ordners hochladen, **einschließlich des Unterordners `wiki`**.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch `main`, Ordner `/ (root)`, **Save**.
4. Nach ein bis zwei Minuten ist die Seite unter `https://<benutzername>.github.io/<repository>/` erreichbar. Das LernWiki liegt dann unter `…/wiki/`.

Hinweis: Die gespeicherten Eingaben gelten pro Browser und Adresse. Lokal geöffnet und auf GitHub sind es zwei getrennte Stände.

Alle Firmen- und Personennamen sind frei erfunden.
