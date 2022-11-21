# Die Programmiersprache Go

Go (golang) ist eine relativ junge Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird.
Seit März 2012 steht Go in Version 1 als freie Software mit einem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat) zur Verfügung.

Go ist eine imperative und modulare Programmiersprache
mit Anleihen aus der Objektorientierung und funktionalen Sprachen.
Ein starker Fokus liegt auf den eingebauten Sprachmitteln für
nebenläufige Programmierung.
In die Entwicklung flossen Erfahrungen mit zahlreichen Sprachen ein,
darunter C, C++, Java, Perl, Python und Algol.

Die Sprache, Standardbibliothek und Toolchain sind erstklassig dokumentiert.
Daneben gibt es eine Reihe von Newsseiten, Diskussionsforen und Blogs, die sich ganz
oder teilweise der Go-Programmierung widmen. Diese Dokumente sind jedoch fast
ausschließlich in englischer Sprache verfasst. Deutschsprachige Informationen über
Go sind dagegen vergleichsweise rar.

Auf diesen Seiten entsteht nach und nach eine deutschsprachige Informationssammlung über
Go mit Anleitungen, Codebeispielen, Programmiertipps und Links auf interessante
Informationquellen. Wenn ihr Vorschläge oder Informationen habt, die hier publiziert werden
sollten, schreibt mir an hweidner (at) gmx (dot) net oder per [Telegram](http://t.me/hweidner).

## News

21.11.2022 - Der Google [Go Style Guide](https://google.github.io/styleguide/go/)
für interne Entwicklungen ist nun öffentlich verfügbar.

21.11.2022 - Die Konferenz [FOSDEM](https://fosdem.org/) findet nach zwei
Online-Veranstaltungen 2023 wieder in Brüssel statt. Es soll wieder einen
[Go Developer Room](https://github.com/go-devroom/cfp) geben.

01.11.2022 - Go 1.19.3 und 1.18.8 wurden wie geplant freigegeben. Das
[Sicherheitsproblem](https://go.dev/issue/56284) betrifft das Parsen von
Environment-Variablen unter Windows.

26.10.2022 - Zu den erfolgreichsten in Go geschriebenen Softwareprojekten gehört
zweifellos [Gitea](https://gitea.io/), eine webbasierte Sourcecodeverwaltung mit
Git. Deren Macher haben nun
[angekündigt](https://blog.gitea.io/2022/10/open-source-sustainment-and-the-future-of-gitea/),
eine Firma zu gründen, um kommerziellen Support und Dienstleistungen zu Gitea
anzubieten. Die Software an sich bleibt frei.

25.10.2022 - Google startet mit [GUAC](https://github.com/guacsec/guac) eine in
Go geschriebene freie Software zur Visualisierung von Abhängigkeiten und Schwachstellen
in Softwareprojekten. Heise [stellt das Tool kurz vor](https://heise.de/-7320125).

[Alle Nachrichten](News)

## Infrastruktur

- [Compiler für Go](Compiler)
- [Laufzeitumgebung](Runtime)
- [Anbindung an Apache Webserver mit FastCGI](Apache)
- [Tipps und Tricks](Tipps)

## Sprache

- [Spracheigenschaften](Eigenschaften)
- [Die Syntax von Go in Beispielen](Syntax)
- [Referenzsemantik](Referenz) - wann wird *call by value*, wann *call by reference* verwendet?
- [Objektorientierung in Go](Objektorientierung)
- [Unicode, UTF-8, Strings und Byte Slices](UTF8)

## Externe Links

- [Artikel, Vorträge, Community](LinksDE)
- [Bücher und eBooks](Books)

## Internationale Links

- Links in englischer Sprache (wird noch überarbeitet)
- [Go und andere Sprachen (größtenteils englisch)](Other)
