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

## Vereinbarung über Verhaltenskodex für Mitwirkende
(for English version, please see below)

### Unsere Verpflichtung

Wir als Mitglieder, Teilnehmende und Verantwortliche unserer Gemeinschaft
verpflichten uns, allen Teilnehmenden an dem Projekt und unserer Gemeinschaft
eine belästigungsfreie Beteiligung, unabhängig von Alter, Körpergröße,
Behinderung, ethnischer Zuordnung, Geschlechtermerkmalen, -identität und -ausdruck,
Grad der Erfahrung, Bildung, sozialem Status, Nationalität, persönlicher
Erscheinung, Rasse, Religion oder sexueller Identität und Orientierung
zu ermöglichen.

Wir verpflichten uns, in einer Weise zu handeln und zu interagieren, die zu
einer offenen, einladenden, vielfältigen, inklusiven und gesunden Gemeinschaft
beiträgt.

### Unsere Standards

Beispiele für Verhaltensweisen, die zu einem positiven Umfeld für unsere
Gemeinschaft beitragen, sind:

- Einfühlungsvermögen und Freundlichkeit gegenüber anderen Menschen zeigen
- Unterschiedliche Meinungen, Standpunkte und Erfahrungen respektieren
- Konstruktives Feedback geben und würdevoll annehmen
- Verantwortung übernehmen und uns bei denjenigen entschuldigen, die von unseren
  Fehlern betroffen sind, und aus den Erfahrungen lernen
- Konzentration auf das, was nicht nur für uns als Individuen, sondern für die
  gesamte Gemeinschaft das Beste ist

Beispiele für inakzeptables Verhalten sind:

- Die Verwendung sexualisierter Sprache, Bilder oder Symbolik sowie unerwünschte
  Versuche sexueller Annäherung
- Beleidigende oder abwertende Kommentare, persönliche oder politische Angriffe
  und Trollen
- Öffentliche oder private Belästigungen
- Das Veröffentlichen von privaten Informationen Anderer, wie zum Beispiel
  physische oder elektronische Adressen, ohne deren ausdrückliche Erlaubnis
- Anderes Verhalten, welches in einem professionellen Umfeld begründet als
  unangemessen betrachtet werden kann

### Verantwortlichkeiten bei der Durchsetzung

Die Gemeinschaftsleitung ist verantwortlich dafür, unsere Standards für ein
akzeptables Verhalten klarzustellen und wird angemessen und fair
korrigierende Maßnahmen ergreifen um auf jegliches Verhalten, das sie für
unangemessen, bedrohlich oder beleidigend hält, zu reagieren.

Die Gemeinschaftsleitung hat das Recht und die Verantwortung, Kommentare,
Commits, Code, Wiki-Bearbeitungen, Support-Tickets und andere Beiträge, die
nicht mit diesem Verhaltenskodex vereinbar sind, zu entfernen, zu bearbeiten
oder abzulehnen, und wird die Gründe für eine Mäßigung mitteilen, wenn es
angebracht ist.

### Geltungsbereich

Dieser Verhaltenskodex gilt für alle Gemeinschaftsbereiche und gilt auch, wenn
eine Einzelperson die Gemeinschaft offiziell in öffentlichen Bereichen vertritt.
Beispiele für die Repräsentation unserer Gemeinschaft sind die Verwendung einer
offiziellen E-Mail-Adresse, das Posten über ein offizielles Social-Media-Konto
oder das Auftreten als ernannte Vertretung bei einer Online- oder
Offline-Veranstaltung.

### Durchsetzung

Fälle von missbräuchlichem, belästigendem oder anderweitig inakzeptablem
Verhalten können unter [KONTAKTMETHODE EINFÜGEN] der für die Durchsetzung
zuständigen Gemeinschaftsleitung gemeldet werden. Alle Beschwerden werden
zeitnah und fair geprüft und ermittelt.

Die gesamte Gemeinschaftsleitung ist verpflichtet, die Privatsphäre und die
Sicherheit derjenigen, die einen Vorfall gemeldet haben, zu respektieren.

### Durchsetzungsrichtlinien

Die Gemeinschaftsleitung wird sich bei der Bestimmung der Konsequenzen für
jede Handlung, die ihrer Ansicht nach gegen diesen Verhaltenskodex verstößt, an
diese Richtlinien über die Auswirkungen in der Gemeinschaft halten:

#### 1. Berichtigung

**Auswirkungen in der Gemeinschaft**: Verwendung unangemessener Sprache oder
anderes Verhalten, das in der Gemeinschaft als unprofessionell oder unwillkommen
gilt.

**Folge**: Eine private, schriftliche Verwarnung der Gemeinschaftsleitung,
die Klarheit über die Art des Verstoßes und eine Erklärung dafür bietet, warum
das Verhalten unangemessen war. Eine öffentliche Entschuldigung kann verlangt
werden.

#### 2. Verwarnung

**Auswirkungen in der Gemeinschaft**: Eine Verletzung durch einen einzelnen
Vorfall oder eine Reihe von Handlungen.

**Folge**: Eine Warnung mit Konsequenzen bei wiederholtem Fehlverhalten. Keine
Interaktion mit den beteiligten Personen, einschließlich unaufgeforderter
Interaktion mit denjenigen, die den Verhaltenskodex durchsetzen, für einen
bestimmten Zeitraum. Dazu gehört die Vermeidung von Interaktionen in
Gemeinschaftsräumen sowie in externen Kanälen wie sozialen Medien. Ein Verstoß
gegen diese Bedingungen kann zu einem vorübergehenden oder dauerhaften Verbot
führen.

#### 3. Vorübergehender Ausschluss

**Auswirkungen in der Gemeinschaft**: Eine schwerwiegende Verletzung von
Gemeinschaftsstandards, einschließlich anhaltend unangemessenen Verhaltens.

**Folge**: Ein zeitlich begrenztes Verbot jeglicher Art von Interaktion oder
öffentlicher Kommunikation mit der Gemeinschaft. Während dieses Zeitraums ist
keine öffentliche oder private Interaktion mit den beteiligten Personen erlaubt.
Auch keine unaufgeforderte Interaktion mit denjenigen, die den Verhaltenskodex
durchsetzen. Ein Verstoß gegen diese Bedingungen kann zu einem dauerhaften
Verbot führen.

#### 4. Dauerhafter Ausschluss

**Auswirkungen in der Gemeinschaft**: Aufzeigen eines Musters von Verletzungen
der Gemeinschaftsstandards, einschließlich anhaltend unangemessenen Verhaltens,
Belästigung einer Person oder Aggression gegen oder Herabsetzung von Gruppen von
Personen.

**Folge**: Ein dauerhaftes Verbot jeglicher Art von öffentlicher Interaktion
innerhalb der Gemeinschaft.

### Bezug

Dieser Verhaltenskodex basiert auf dem [Contributor Covenant][homepage],
Version 2.0, verfügbar unter 
<https://www.contributor-covenant.org/de/version/2/0/code_of_conduct>

Community Impact Guidelines wurden von 
[Mozillas Code of Conduct Enforcement Ladder][mozilla] inspiriert.

Antworten auf häufig gestellte Fragen zu diesem Verhaltenskodex finden Sie in 
den häufig gestellten Fragen unter <https://www.contributor-covenant.org/faq>
(in Englisch). Andere Übersetzungen sind verfügbar unter 
<https://www.contributor-covenant.org/translations>.

[homepage]: https://www.contributor-covenant.org
[mozilla]: https://github.com/mozilla/inclusion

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