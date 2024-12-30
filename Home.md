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

30.12.2024 - Zum [Go Devroom](https://fosdem.org/2025/schedule/track/go/)
auf der [FOSDEM 2025](https://fosdem.org/2025/) wurde das Vortragsprogramm
bekannt gegeben.

30.12.2024 - Im Februar soll Go 1.24 veröffentlicht werden. Eine
[Präsentation](https://docs.google.com/presentation/d/1jvc0RzrshOOjkeEnsyea2jwjs_zVOcyETG558pqPOK0/edit#slide=id.g550f852d27_228_0)
gibt eine Übersicht über die neuen Features und Änderungen. Ein
[Blogbeitrag](https://golangnugget.com/p/what-to-expect-from-go-1-24-part-1)
beschreibt die Hintergründe zu Type Aliases und Tool-Abhängigkeiten,
weitere Teile sollen folgen.

28.12.2024 - GNU parallel ist ein nützliches Hilfsmittel zur nebenläufigen
Ausführung von Jobs, gilt aber als komplex und wenig performant. Mit
[concur](https://github.com/ewosborne/concur) gibt es eine in Go geschriebene
Alternative.

27.12.2024 - Letzte Woche wurden die
[Ergebnisse der Go Entwicklerbefragung 2024](https://go.dev/blog/survey2024-h2-results)
veröffentlicht. Die Fragen bezogen sich erstmals stark auf den Einsatz von KI
und LLMs.

13.12.2024 - Für nächsten Mittwoch (18.12.) ist ein Security Update des Package
[golang.org/x/net](https://golang.org/x/net) angekündigt. Die darin behobene
Sicherheitslücke ist
[CVE-2024-45338](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-45338).

13.12.2024 - Seit heute gibt es einen ersten Release Candidate von Go 1.24.
Die [vorläufigen Release Notes](https://tip.golang.org/doc/go1.24) erläutern
die Neuerungen.

06.12.2024 - Am kommenden Mittwoch (11.12.) wird es ein Sicherheitsupdate für
das Package [golang.org/x/crypto/ssh](https://pkg.go.dev/golang.org/x/crypto/ssh)
geben. Darin wird die (wie immer nicht vorab bekannte) Schwachstelle
[CVE-2024-45337](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-45337)
behoben.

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
