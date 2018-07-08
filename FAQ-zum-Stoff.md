<details>
<summary><strong>Stoffeingrenzung</strong></summary>

1.  Einführung
    - Wissensfragen
2.  ~~Programmiermodelle für verteilten Speicher~~
    - nicht klausurrelevant
3.  ~~RMI~~
    - nicht klausurrelevant
4.  Actors & Akka
    - Wissensfragen
    - Code verstehen und erklären
5.  Parallelisierung
    - Wissensfragen
    - Rechnung mit konkretem Beispiel
6.  Verteilte Algorithmen
    - Wissensfragen
    - Algorithmen mit konkretem Beispiel
</details>

<details>
<summary><strong>Gibt es außerdem Beispielklausuren oder Aufgaben zur Vorbereitung?</strong></summary>

Beispielklausuren und Aufgaben habe ich leider noch keine.

</details>

<details>
<summary><strong>Wie gut müssen wir uns für die Prüfung mit Go bzw den programmierbare spielen in Scala in den Folien auskennen?</strong></summary>

Sie müssen auf keinen Fall selbst Code **schreiben**. Lesen können, sollte aber kein Problem sein. Viel wichtiger sind die Konzepte.

</details>

<details>
<summary><strong>Overhead ist zweimal (verschieden?) definiert</strong></summary>

Ich habe bezüglich des Overheads bei der Laufzeit eine Frage.
Im Script Laufzeiten steht auf Seite 5 als Definition der Laufzeit:
Tcws=Tcom+Twait+Tsyn.

Dieser Overhead bezieht sich auf die tatsächlichen Zeiten die es dauert zwischen Start und Ende des verteilten Algorithmus. Wenn die Zeiten alle überhaupt ermittelbar wären, könnte man sagen, ich addiere einfach Kommunikations-, Warte- und Synchronisationszeit und bekomme den Overhead, also die Zeiten die durch die Parallelisierung entstehen und ohne nicht da wären bzw. uns an sich ja gar nichts bringen, sondern nur stören.

Auf Seite 9 wird ebenfalls der Overhead definiert, jedoch mit Hp(n)=Cp(n)-T'(n).

Hier geht es um die Kosten, also die Gesamtbetrachtung und nicht nur, das es z.B. doppelt so schnell ist, sondern auch, dass es x-mal soviele Prozessoren braucht. Auch hier kann man natürlich einen anderen Overheadbegriff anschauen, in dem man schaut wie lange der seq. Alg. braucht und das vergleicht.

Z.B. braucht der seq Alg. 10 Sekunden. Der verteilte braucht mit 10 Prozessoren aber nur 1,1 Sekunden. Dann kann man berechnen, wie lange die 10 Prozessoren insgesamt gebraucht haben: 10 * 1,1 Sekunden = 11 Sekunden.

Damit ist der Overhead hier 11 - 10 = 1 Sekunde.

</details>