# Die Programmiersprache Go

Go (golang) ist eine relativ junge Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird.
Seit März 2012 steht Go in Version 1 als freie Software mit einem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat) zur Verfügung.

Go tst eine imperative und modulare Programmiersprache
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

24.06.2022 - StackOverflow hat die Ergebnisse der
[Entwicklerbefragung 2022](https://survey.stackoverflow.co/2022/) publiziert.
Demnach liegt Go bei den am häufigsten eingesetzten Sprachen auf Platz 13, bei der
Beliebtheit auf 8.
Bei der Frage nach der Sprache, die man gerne im nächsten Jahr einsetzen möchte,
belegt Go Platz 4 mit nur minimalem Abstand zu Rust, Python und Typescript auf den
vorderen Plätzen.
Die drei beliebtesten Tools sind Docker, Kubernetes und Terraform, alle drei in Go
geschrieben.

17.06.2022 - Zu den 2016 veröffentlichten [Go Fonts](https://go.dev/blog/go-fonts) gibt es nach
fünfeinhalb Jahren eine [neue Version](https://nigeltao.github.io/blog/2022/go-fonts-v2010.html).

15.06.2022 - Wieder einmal wird Go für Malware missbraucht. Die
[Meldung zum "Panchan" Botnet](https://www.phoronix.com/scan.php?page=news_item&px=Akamai-Security-Panchan)
stellt ausdrücklich die Nebenläufigkeit von Go als Erfolgsfaktor für die
Effektivität der Schadsoftware heraus.

11.06.2022 - Pünktlich zwei Monate vor dem geplanten Release gibt es die erste Betaversion
von Go 1.19. Die [vorläufigen Release Notes](https://tip.golang.org/doc/go1.19) beschreiben
die (geplanten) Änderungen.

04.06.2022 - Go Entwickler können (und sollen) zwischen dem 1. bis 21. Juni an der
[Go-Entwicklerbefragung 2022](https://go.dev/blog/survey2022-q2) teilnehmen. Die
Ergebnisse werden im Anschluss veröffentlicht.

03.06.2022 - In dem Artikel "How Your Bundle Size Affects the Climate" im kürzlich veröffentlichten Magazin
[We Are Developers](https://www.heise.de/ix/downloads/05/3/5/5/2/8/2/9/We_Are_Developers_E-Magazine_II_2022_Links.pdf)
(ab Seite 34) wird die Energieeffizienz verschiedener Programmiersprachen verglichen.
Go belegt beim Energieverbrauch nur den 14. Platz, kommt aber bei der Ausführungszeit auf den 7. und
beim Speicherverbrauch auf den 2. Platz. Spitzenreiter bei Energie und Zeit ist C, beim Speicher Pascal.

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
