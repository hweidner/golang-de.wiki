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

09.05.2024 - [go-libyear](https://github.com/nieomylnieja/go-libyear) ist ein Tool,
das den [Alterungszustand](https://libyear.com/) eines Go-Moduls berechnet.
Es ermittelt bei den direkten Abhängigkeiten, wie weit die aktuelle von der in der 
`go.mod` referenzierten Version auseinanderliegen, und summiert die Differenzen
(in Jahren) auf.

02.05.2024 - Am kommenden Dienstag (7. Mai) werden Go 1.22.3 und 1.21.10 veröffentlicht
und damit das (offenbar seit Ende Januar bekannte) Sicherheitsproblem
[CVE-2024-24787](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-24787)
behoben.

30.04.2024 - [hash](https://github.com/hrishiksh/hash) ist ein Go geschriebener
Passwort-Manager für die Kommandozeile.

26.04.2024 - Docker-Container gelten als eine schlanke und leichtgewichtige Lösung
für die Kapselung von Workloads unter Linux, aber die bekannten Implementierungen
wie Docker und Podman sind groß und ihr Quelltext schwer durchschaubar.
[Gocker](https://github.com/shuveb/containers-the-hard-way) ist eine minimale
Container-Engine mit dem Ziel, die Konzepte und ihre Implementierung verständlich
zu machen.

24.04.2024 - [Microsoft startet ein Blog über
Go](https://devblogs.microsoft.com/go/welcome-to-the-microsoft-for-go-developers-blog/).

24.04.2024 - Spiele waren bisher noch nicht eine Domäne von Go. Immerhin
gibt es mit [fyne-mines](https://github.com/mevdschee/fyne-mines) einen
[Minesweeper in Go](https://tqdev.com/2024-minesweeper-in-go-using-fyne) auf
Basis der [Fyne GUI Library](https://fyne.io/).

23.04.2024 - Ein [Performancevergleich von Go 1.0 bis
1.22](https://benhoyt.com/writings/go-version-performance-2024/)
zeigt anschaulich die Entwicklung bei zwei ausgewählten Benchmarks.
Die deutlichsten Verbesserungen brachten Go 1.3, 1.5, 1.7 und 1.12
für diesen Workload.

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
