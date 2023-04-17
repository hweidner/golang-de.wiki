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

18.04.2023 - [lazydocker](https://github.com/jesseduffield/lazydocker)
ist ein terminalbasiertes Verwaltungstool für Docker Container. In einer
übersichtlicen TUI lassen sich Container, Images und Volumes auswählen,
ihre Logsfiles und Statusinformationen anzeigen und einfache Kommandos wie
Neustarts ausführen.

16.04.2023 - Zu den bekanntesten Anwendungen in Go gehört der Static Webseite
Generator [Hugo](https://gohugo.io/). Mit [BearClaw](https://www.bearclaw.blog/)
gibt es eine schlankere und weniger komplexe Alternative.

14.04.2023 - Mit [FerretDB](https://github.com/FerretDB/FerretDB) steht eine weitere
freie Alternative zu dem mittlerweile proprietären MongoDB bereit. FerretDB bietet
ein zu MongoDB API-kompatibles Frontend, speichert die Daten aber in einem Backend
wie PostgreSQL, Tigris, SAP HANA und SQLite.

30.03.2023 - Das Go Team kündigt die Verfügbarkeit von Go 1.20.3 und 1.19.8 am kommenden
Dienstag an. Darin werden Sicherheitsprobleme im Zusammenhang mit den Advisories
[CVE-2023-24534](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-24534),
[CVE-2023-24536](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-24536),
[CVE-2023-24537](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-24537), und
[CVE-2023-24538](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-24538)
(deren Inhalt noch nicht publiziert ist) behoben.

14.03.2023 - Die NoSQL Datenbank MongoDB ist durch die Abkehr von ihrer Open Source
Lizenz in Ungnade gefallen. Mit [PolygonDB](https://github.com/JewishLewish/PolygonDB)
gibt es einen schlanken und ressourcensparenden Ersatz.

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
