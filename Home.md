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

02.05.2023 - Wie angekündigt, wurden heute Go 1.20.4 und 1.19.9 freigegeben.
Die behobenen Fehler betreffen alle die Bereinigung von HTML/CSS durch die
Bibliothek [template/html](https://pkg.go.dev/html/template) und wurden bei
der Entwicklung von [Mattermost](https://mattermost.com/) entdeckt.

27.04.2023 - Am kommenden Dienstag (2. Mai) sollen Go 1.20.4 und 1.19.9
freigegeben werden. Die Releases beheben Sicherheitsprobleme zu den
Advisories
[CVE-2023-24539](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-24539),
[CVE-2023-24540](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-24540) und
[CVE-2023-29400](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-29400).

18.04.2023 - [lazydocker](https://github.com/jesseduffield/lazydocker)
ist ein terminalbasiertes Verwaltungstool für Docker Container. In einer
übersichtlichen TUI lassen sich Container, Images und Volumes auswählen,
ihre Logfiles und Statusinformationen anzeigen und einfache Kommandos wie
Neustarts ausführen.

16.04.2023 - Zu den bekanntesten Anwendungen in Go gehört der Static Webseite
Generator [Hugo](https://gohugo.io/). Mit [BearClaw](https://www.bearclaw.blog/)
gibt es eine schlankere und weniger komplexe Alternative.

14.04.2023 - Mit [FerretDB](https://github.com/FerretDB/FerretDB) steht eine weitere
freie Alternative zu dem mittlerweile proprietären MongoDB bereit. FerretDB bietet
ein zu MongoDB API-kompatibles Frontend, speichert die Daten aber in einem Backend
wie PostgreSQL, Tigris, SAP HANA und SQLite.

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
