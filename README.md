# Jemrix – nur für Remlingers

Das Block-Puzzle der Familie Remlinger als Web-App fürs iPhone (ab iPhone 15, Hochformat).
Nach dem Intro wählt man **JJE_blocks** (Block-Puzzle, früher Jemrix), **JJE_mahjong** (Mahjong mit dem Original-Satz von 144 Steinen, früher jenMah) **JJE_tetris** (Tetris mit drei Schwierigkeiten), **JJE_arki** (Arkanoid mit drei Schwierigkeiten) **JJE_snake** (Snake mit drei Schwierigkeiten) **JJE_maze** (Labyrinth: Jemmi sammelt Steinchen, Funken jagen ihn; drei Schwierigkeiten), **JJE_solitaire** (Klondike-Solitaire: Leicht = immer lösbar, Mittel = 3 Durchgänge, Schwer = 3 Karten ziehen) oder **JJE_chess** (Schach gegen den Computer, kindgerecht: Hilfe bei falschen Zügen, Warnung vor Fehlern, drei Schwierigkeiten).

## Spielen
1. Link in **Safari** öffnen: `https://jremlinger-sv.github.io/rix/`
2. Teilen-Symbol → **Zum Home-Bildschirm** → Hinzufügen
3. Jemrix startet ab jetzt wie eine App: Vollbild, eigenes Icon, funktioniert auch offline.

## Gemeinsame Highscore-Liste (Supabase, einmalig einrichten)
1. Auf <https://supabase.com> kostenlos registrieren → **New project**, Region **London (eu-west-2)** (für das Projekt „jemrix“ so angelegt; Frankfurt eu-central-1 wäre ebenso möglich).
2. Im Projekt: **SQL Editor → New query**, den Inhalt von `supabase-setup.sql` einfügen → **Run**.
3. **Project Settings → API**: „Project URL“ und den **anon public** Key kopieren.
4. Beides in `config.js` eintragen (`supabaseUrl`, `supabaseKey`) und speichern/committen.

Ohne diese Angaben läuft das Spiel trotzdem – dann führt jedes iPhone seine eigene Liste.

**Aktueller Datenbank-Stand** (in dieser Reihenfolge ausgeführt): `supabase-setup.sql` → `supabase-jenmah.sql` → `supabase-spielzeit.sql` → `supabase-haertung.sql` → `supabase-tetris.sql` → `supabase-monatsreset.sql` → `supabase-arki.sql` → `supabase-snake.sql` → `supabase-maze.sql` → `supabase-solitaire.sql` → `supabase-chess.sql` → `supabase-wochenreset.sql` → `supabase-jump.sql` → `supabase-starts.sql`. Ältere Dateien (`supabase-update-2.sql`, `supabase-multiplayer.sql`) nicht mehr ausführen – sie würden neuere Funktionen überschreiben.

**Wochen-Reset (seit 19.11.2026):** `supabase-wochenreset.sql` setzt alle Highscore-Listen **jeden Freitag um 0:00 Uhr** (deutsche Zeit) zurück und ersetzt den früheren Monats-Reset am 1. Der Mahjong-Level-Fortschritt bleibt. Alles sofort zurücksetzen: `select public.jje_reset_all();`. **Bei einem neuen Spiel** dessen `reset_scores_xxx()` zusätzlich in `jje_reset_all()` aufnehmen – die Hinweise „Monats-Reset“ in den älteren Spiel-Dateien gelten nicht mehr.

**jenMah-Liste:** einmalig `supabase-jenmah.sql` im SQL Editor ausführen (eigene Liste, gleicher Familien-Code). Zurücksetzen mit `select reset_scores_mah();`.

**JJE_tetris-Liste:** einmalig `supabase-tetris.sql` ausführen (eigene Liste, je Schwierigkeit Leicht/Mittel/Schwer getrennt). Zurücksetzen mit `select reset_scores_tet();`.

**JJE_arki-Liste:** einmalig `supabase-arki.sql` ausführen (eigene Liste je Schwierigkeit, nimmt die Liste auch in den Monats-Reset auf). Zurücksetzen mit `select reset_scores_ark();`.

**JJE_snake-Liste:** einmalig `supabase-snake.sql` ausführen (eigene Liste je Schwierigkeit, nimmt die Liste auch in den Monats-Reset auf). Zurücksetzen mit `select reset_scores_snk();`.

**JJE_maze-Liste:** einmalig `supabase-maze.sql` ausführen (eigene Liste je Schwierigkeit, nimmt die Liste auch in den Monats-Reset auf). Zurücksetzen mit `select reset_scores_maz();`.

**JJE_solitaire-Liste:** einmalig `supabase-solitaire.sql` ausführen (eigene Liste je Schwierigkeit, nimmt die Liste auch in den Monats-Reset auf). Zurücksetzen mit `select reset_scores_sol();`.
**JJE_chess-Liste:** einmalig `supabase-chess.sql` ausführen (eigene Liste je Schwierigkeit, nimmt die Liste auch in den Monats-Reset auf). Zurücksetzen mit `select reset_scores_sch();`.

**JJE_jump-Liste:** einmalig `supabase-jump.sql` ausführen (eigene Liste, nimmt die Liste auch in den Wochen-Reset `jje_reset_all()` auf). Zurücksetzen mit `select reset_scores_jmp();`.

**JJE_words-Liste:** einmalig `supabase-words.sql` ausführen (eigene Liste, Wochen-Reset `jje_reset_all()` und Spielstarts um JJE_words erweitert). Zurücksetzen mit `select reset_scores_wrd();`.

**Liste zurücksetzen:** Im Supabase SQL Editor `select reset_scores();` ausführen. Die Geräte leeren ihre lokalen Listen beim nächsten Start automatisch mit.

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Jemrix mit Intro und Spielauswahl (wird aus `jemrix-source.html` erzeugt) |
| `jenmah.html` | jenMah – Mahjong (wird aus `jenmah-source.html` erzeugt) |
| `tetris.html` | JJE_tetris (wird aus `tetris-source.html` erzeugt) |
| `arki.html` | JJE_arki – Arkanoid (wird aus `arki-source.html` erzeugt) |
| `snake.html` | JJE_snake – Snake (wird aus `snake-source.html` erzeugt) |
| `maze.html` | JJE_maze – Labyrinth (wird aus `maze-source.html` erzeugt) |
| `solitaire.html` | JJE_solitaire – Klondike (wird aus `solitaire-source.html` erzeugt) |
| `chess.html` | JJE_chess – Schach gegen den Computer, kindgerecht mit Korrekturhilfe (wird aus `chess-source.html` erzeugt) |
| `jump.html` | JJE_jump – Sprungspiel nach Vorbild Doodle Jump (Neigen, Schießen, Höhen-Welten; wird aus `jump-source.html` erzeugt) |
| `words.html` | JJE_words – Wörtersuche nach Vorbild Words of Wonders: Search (Themen, Geheimwort, Bonusrunde; wird aus `words-source.html` erzeugt) |
| `config.js` | Supabase-Zugang und Familien-Code |
| `sw.js` | Offline-Speicher |
| `manifest.webmanifest`, `icons/` | App-Name, Icon, Startbild |
| `fonts/` | Schriften lokal (keine Google-Fonts-Abfrage, DSGVO-freundlich) |
| `supabase-setup.sql` | Datenbank für die Highscores |
| `supabase-jenmah.sql` | eigene Highscore-Liste für jenMah |
| `supabase-tetris.sql` | eigene Highscore-Liste für JJE_tetris |
| `supabase-arki.sql` | eigene Highscore-Liste für JJE_arki (plus Monats-Reset) |
| `supabase-snake.sql` | eigene Highscore-Liste für JJE_snake (plus Monats-Reset) |
| `supabase-maze.sql` | eigene Highscore-Liste für JJE_maze (plus Monats-Reset) |
| `supabase-solitaire.sql` | eigene Highscore-Liste für JJE_solitaire (plus Monats-Reset) |
| `supabase-chess.sql` | eigene Highscore-Liste für JJE_chess (plus Monats-Reset) |
| `supabase-wochenreset.sql` | Reset aller Listen jeden Freitag 0:00 Uhr (ersetzt den Monats-Reset), `jje_reset_all()` |
| `supabase-jump.sql` | eigene Highscore-Liste für JJE_jump (plus Wochen-Reset) |
| `supabase-words.sql` | eigene Highscore-Liste für JJE_words (plus Wochen-Reset und Spielstarts) |
| `supabase-starts.sql` | Spielstarts aller Spieler zusammen je Spiel (Anzeige auf der Spielauswahl), `get_plays()` / `add_plays()` |
| `build.py`, `sw.template.js` | Werkzeuge zum Neu-Erzeugen von `index.html` und `sw.js` |

## Vorschau-Links
Looks und Geburtstage lassen sich mit einem Zusatz am Link ansehen, z. B. `…/rix/#weihnachten`, `#halloween`, `#ostern`, `#fruehling`, `#sommer`, `#herbst`, `#winter`, `#geburtstag-emma`, `#geburtstag-jenny`, `#geburtstag-jens`.

jenMah: `…/rix/jenmah.html#stufe-5` springt zum Ansehen direkt in eine Stufe (nur nach dem Intro).

JJE_tetris: Looks per Link ansehen, z. B. `…/rix/tetris.html#neon`, `#halloween`, `#weihnachten` (nur nach dem Intro). Bedienung wie im offiziellen Tetris: tippen = drehen, wischen = verschieben, langsam nach unten ziehen = schneller fallen, schnell nach unten wischen = sofort ablegen, Halten-Feld antippen oder nach oben wischen = Stein beiseitelegen.
