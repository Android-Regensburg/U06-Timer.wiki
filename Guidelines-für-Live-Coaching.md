*Diese Karte dient als Vorlage für die Abläufpläne/Notizen/Guides für die Coaching-Sitzungen zu den einzelnen Übungsaufgaben*

# Material zur Aufgabe

- [Übungsaufgabe (Starterpaket und Handout)]https://github.com/Android-Regensburg/U07-Eieruhr)
- [Lösungsvorschlag](https://github.com/Android-Regensburg/U07-Eieruhr/tree/solution)

**Geplante Dauer der einzelnen Sitzungen (pro Lerngruppe): `20-25 Minuten`**


**Achtung:** Wir gehen davon aus, dass wenige Studierende eine eigene Lösung implementiert haben werden. Daher ist es wahrscheinlich, dass wir unseren eigenen Lösungsvorschlag demonstrieren werden.

# Ziele

- Verständnis für den Einsatz nebenläufiger Operationen, z.B. in Form von *Threads* schaffen und *Services* als Möglichkeit aufzeigen, solche Threads auch unabhängig von einer Activity zu erstellen (*Wichtig*: Service != neuer Thread)
- Java-Grundlagen für nebenläufige Operationen zeigen: *Threads*, *Runnables* und  *Executors*. 
- Einführung in den grundlegenden Aufbau von *Services* und die Kommunikation zwischen *Activity* und *Service* über **Broadcasts** geben.

# Vorbereitung und Ablauf

## Vorbereitung

- Eigenen Rechner für Sitzung vorbereiten: *Android Studio* und ggf. auch Emulator starten, ILIAS-Kurs im Browser aufrufen, Foliensatz und Handout öffnen
- Projekt mit eigener Lösung oder Lösungsvorschlag öffnen
- Eigenen Rechner *anonymisieren*: *Notifications* abstellen, andere Browser-Tabs und Programme schließen, Skype, etc. abstellen, Desktop-Wallpaper ändern (?), Desktop aufräumen (?)
- Setup testen: Kamera und Mikrofon ausprobieren

## Ablauf

### Vor Beginn

- min. 10 Minuten vor Beginn der eigenen Übungen in allen Lerngruppen posten: *Hallo. Wir beginnen um 13:37 Uhr mit unserem Video-Chat. Den Anruf starte ich. Startet vorher schon mal Android-Studio und öffnet eure Lösung zur aktuellen Aufgabe. Bis gleich!*
- Video-Anruf (*Jitsi*) ca. 5 Minuten vor Beginn im RocketChat starten

### Intro (~ `5 Minuten`)

- Kurze Begrüßungsrunde (`1 Minute`)
- Ziele der Sitzung vorstellen (`1 Minute`)
- Hintergründe und Ziele der Aufgabe motivieren: Warum nebenläufig oder außerhalb einer Acitivty arbeiten? (ca. `2 Minuten`)

- Auf Lösungsvorschlag verweisen und fragen ob, jemand seine Lösung präsentierten möchte (Screen-Sharing verwenden)

### Eigene oder studentische Lösung besprechen (~ `20 Minuten`) 

**Eigene oder studentische Lösung besprechen und dabei eine klare Reihenfolge einhalten.** Auch wenn Studierende ihre Lösung vorstellen, moderieren wir dieses Vorgehen und bitten sie, der Gruppe bestimmte Bereiche der App vorzustellen. Sollten wir unsere eigene Lösung vorstellen müssen, gehen wir ähnlich vor und weisen stets auf den aktuellen Aufgabenteil hin, dessen Umsetzung aktuell vorgestellt wird. Stelle Studierende Ihren Code vor, passen wir uns anderen Modus an und kommentieren unbedingt die präsentierte Lösung.

- Aufbaue  der Anwendung (`2 Minuten`) 
- Eigener *Thread* im `EggTimer`, bzw. periodische Aufruf der `run`-Methode über `Executors.newSingleThreadScheduledExecutor` (`5 Minuten`) 
- Kommunikation zwischen `EggTimer` und anderen Stellen der Anwendung über `EggTimerListener`  (`2 Minuten`) 
- Grundprinzip von Services (Dinge ohne Activity tun) erklären und Kommunikation zwischen App-Bestandteilen über Broacast beschreiben  (`5 Minuten`) 
- Aufbau des Services so weit wie mögich erklären  (`5 Minuten`) 

### Ende ( `soweit noch Zeit übrig`)

- Nach Problemen fragen und diese besprechen
- Am Ende: Auf nächste Vorlesung und Übung hinweisen, Termin für nächstes Coaching nennen und Anmerken, dass auch außerhalb der Videokonferenzen im Chat Fragen gestellt und über die Inhalte diskutiert werden kann. **Zusammenarbeit in der Lerngruppe anregen.**

