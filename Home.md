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

11.07.2026 - Der Artikel [Socket-Activation for a Go HTTP service. Part 1: On Linux with
systemd.](https://poweruser.blog/socket-activation-for-a-go-http-service-part-1-on-linux-with-systemd-0e530ed463a3)
erklärt, wie man einen Go Service implementiert, der nur bei Bedarf läuft
und Speicher verbraucht. Die Aktivierung geschieht über Systemd, die Terminierung
bei Nichtnutzung programmatisch im Service selber.

11.07.2026 - [Gickup](https://github.com/cooperspencer/gickup) ist ein
Backup-Tool für Git Repositories.

02.07.2026 - Am kommenden Dienstag (7.7.) gibt es wieder ein Security Update
in Form von Go 1.26.5 und 1.25.12. Darin wird die Sicherheitslücke
[CVE-2026-39822](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-39822)
adressiert.

28.06.2026 - Beim Compilieren für die AMD64 Architektur erzeugt der Go Compiler
standardmäßig Code für die älteste x86_64 Microarchitektur v1, was sich aber
mit der Environment-Variablen GOAMD64 steuern lässt. Ein
[Artikel](https://lemire.me/blog/2026/06/06/how-much-do-amd64-microarchitecture-levels-help-in-go/)
beleuchtet den möglichen Performancegewinn bei verschiedenen CPU-intensiven
Aufgaben.

16.06.2026 - Fast alle Frameworks zu GUI Programmierung in Go nutzen CGO
zum Aufruf nativer Grafikprimitive der jeweiligen Plattform,
was plattformübergreifende Entwicklung und Cross Compiling erschwert.
[GoGPU](https://github.com/gogpu) bietet GUI und GPU Computing und kommt
vollständig ohne CGO aus.

14.06.2026 - In etwa zwei Monaten soll Go 1.27 freigegeben werden. Die
[vorläufigen Release Notes](https://tip.golang.org/doc/go1.27) geben eine
Einstimmung auf die zu erwartenden Changes, unter denen sich auch drei
kleinere Sprachänderungen befinden.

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
