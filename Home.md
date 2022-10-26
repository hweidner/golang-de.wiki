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

26.10.2022 - Zu den erfolgreichsten in Go geschriebenen Softwareprojekten gehört
zweifellos [Gitea](https://gitea.io/), eine webbasierte Sourcecodeverwaltung mit
Git. Deren Macher haben nun
[angekündigt](https://blog.gitea.io/2022/10/open-source-sustainment-and-the-future-of-gitea/),
eine Firma zu gründen, um kommerziellen Support und Dienstleistungen zu Gitea
anzubieten. Die Software an sich bleibt frei.

25.10.2022 - Google startet mit [GUAC](https://github.com/guacsec/guac) eine in
Go geschriebene freie Software zur Visualisierung von Abhängigkeiten und Schwachstellen
in Softwareprojekten. Heise [stellt das Tool kurz vor](https://heise.de/-7320125).

12.10.2022 - Das Go-Team diskutiert über eine potenzielle
[Sprachänderung bei der Semantik von for-Schleifen](https://github.com/golang/go/discussions/56010).
Die Änderung ist strenggenommen ein Verstoß gegen das
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat). Allerdings
ist Code, der sich auf die alte Semantik verlässt, in der überwiegenden Zahl
der Fälle ohnehin fehlerhaft; durch die Änderung würde
[diese Fehlerklasse](https://go.dev/doc/faq#closures_and_goroutines)
vermieden.

12.10.2022 - Der angekündigte Security Fix für das Package
`golang.org/x/text/language` wurde veröffentlicht. Er
[limitiert die maximale Komplexität](https://github.com/golang/go/issues/56152)
eines zu parsenden Strings in der Funktion `ParseAcceptLanguage()`,
um einen Denial-of-Service Angriff zu vermeiden.

11.10.2022 - [Grafana Mimir](https://github.com/grafana/mimir)
und [Victoria Metrics](https://github.com/VictoriaMetrics/VictoriaMetrics)
sind zwei freie, hochskalierbare Zeitreihendatenbanksysteme in Go.
Der [Performacetest](https://victoriametrics.com/blog/mimir-benchmark/)
ist zwar vermutlich nicht ganz objektiv, zeigt aber Gemeinsamkeiten und
Unterschiede auf und erklärt anschaulich die Architektur und Arbeitsweise
der Systeme.

06.10.2022 - Die [Go Security Policy](https://go.dev/security/policy) gilt nicht nur für den
offiziellen Go Lieferumfang (Compiler, Runtime, Toolchain und Standard-Library),
sondern auch für die experimentellen Packages unterhalb von
[golang.org/x](https://pkg.go.dev/golang.org/x),
die nicht dem halbjährlichen Releasezyklus und dem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat) unterliegen.
Am kommenden Dienstag soll ein Fix für ein Sicherheitsproblem im Package
[golang.org/x/text/language](https://pkg.go.dev/golang.org/x/text/language)
veröffentlicht werden.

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
