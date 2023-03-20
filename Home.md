# Willkommen im jungschar.github.io-Wiki!
[Hier](https://jungschar.github.io/) findest Du alle dokumentierten Jungschar Spiele und kannst ganz einfach danach suchen.

## Wie man ein Spiel hinzufügt
1. Eintrag in `docs/spiele/index.json` hinzufügen. Folgende Felder müssen eingetragen werden:
 - `name`: Anzeigename des Spiels (Leerzeichen und sonstige Sonderzeichen erlaubt, aber kein `"`)
 - `url`: Dieser Text darf nur als kleinen Buchstaben, Zahlen und Bindestrichen bestehen ohne sonstige Sonderzeichen
 - `kurzbeschreibung`: Eine sehr kurze Beschreibung, zur Wiedererkennung des Spiels (ca. 3 Sätze)
 - `wetter`: Mögliche Werte: `draussen`, `drinnen`, `egal`
 - `helligkeit`: Mögliche Werte: `hell`, `dunkel`, `egal`
 - `anz_ma`: Anzahl Mitarbeiter; Mögliche Werte: `wenig`, `normal`, `viele`
 - `anz_kinder`: Anzahl Kinder; Mögliche Werte: `wenig`, `normal`, `viele`
 - `suchbegriffe`: Dieses Feld ist ein JSON-Array aus Strings und sollte ähnliche Begriffe zu vereinfachten Suche enthalten
2. Ordner in `docs/spiele/` erstellen mit dem gleichen Namen wie das `url`-Feld in der `docs/spiele/index.json`
3. Die Datei `index.md` in `docs/spiele/<url>/` erstellen und alle Infos über das Spiel in [Markdown](https://docs.github.com/de/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) verfassen. [Hier](https://github.com/adamvleggett/drawdown) stehen alle unterstützen funktionen von Markown.
4. Das Python-Skript `docs/copy_game_index_to_all_games.py` ausführen
5. In dieser `README.md` unter "Dokumentierte Spiele" das Spiel hinzufügen (sortiert)
6. Commit und Push 😀

## Lizenz
MIT Lizenz

Copyright (c) 2023 jungschar

Jedem, der eine Kopie dieser Software und der zugehörigen Dokumentationsdateien
(die „Software“) erhält, wird hiermit kostenlos die Erlaubnis erteilt,
ohne Einschränkung mit der Software zu handeln, einschließlich und ohne
Einschränkung der Rechte zur Nutzung, zum Kopieren, Ändern, Zusammenführen,
Veröffentlichen, Verteilen, Unterlizenzieren und/oder Verkaufen von Kopien der
Software, und Personen, denen die Software zur Verfügung gestellt wird, dies
unter den folgenden Bedingungen zu gestatten:

Der obige Urheberrechtshinweis und dieser Genehmigungshinweis müssen in allen
Kopien oder wesentlichen Teilen der Software enthalten sein.

DIE SOFTWARE WIRD OHNE MÄNGELGEWÄHR UND OHNE JEGLICHE AUSDRÜCKLICHE ODER
STILLSCHWEIGENDE GEWÄHRLEISTUNG, EINSCHLIEẞLICH, ABER NICHT BESCHRÄNKT AUF DIE
GEWÄHRLEISTUNG DER MARKTGÄNGIGKEIT, DER EIGNUNG FÜR EINEN BESTIMMTEN ZWECK UND
DER NICHTVERLETZUNG VON RECHTEN DRITTER, ZUR VERFÜGUNG GESTELLT. DIE AUTOREN
ODER URHEBERRECHTSINHABER SIND IN KEINEM FALL HAFTBAR FÜR ANSPRÜCHE, SCHÄDEN
ODER ANDERE VERPFLICHTUNGEN, OB IN EINER VERTRAGS- ODER HAFTUNGSKLAGE, EINER
UNERLAUBTEN HANDLUNG ODER ANDERWEITIG, DIE SICH AUS ODER IN VERBINDUNG MIT
DER SOFTWARE ODER DER NUTZUNG ODER ANDEREN GESCHÄFTEN MIT DER SOFTWARE ERGEBEN.