# Von Hand und mit dem Agenten – Terminplaner für die THM

## Aufgabe 1 – Use-Case-Diagramm

- Beide Diagramme enthalten dieselben vier Akteure.
- Meine Handzeichnung enthält acht Use-Cases, das Diagramm des Agenten elf.
- Der Agent hat die Benachrichtigungen getrennt dargestellt.
- Das Erzeugen der 15-Minuten-Zeitfenster ist beim Agenten ein eigener Use-Case, obwohl es ein interner Verarbeitungsschritt ist.
- Der Agent benachrichtigt die Lehrperson auch bei einer Buchung. Dies steht nicht in Beschreibung 1.
- Die include- und extend-Pfeile zeigen beim Agenten in die richtige Richtung.
- Beim Agenten fehlt der ausdrückliche Erweiterungspunkt für die Warteliste.
- Der Anmeldedienst ist in beiden Diagrammen ein externer Akteur. Der Agent hat zusätzlich die Prüfung der Anmeldung als eigenen Use-Case dargestellt.

**Meine Korrektur in `usecase.puml`:** Ich habe die include-Beziehung zwischen „Zeitfenster buchen“ und „Lehrperson benachrichtigen“ entfernt, da Beschreibung 1 diese Benachrichtigung nur beim Stornieren einer Buchung verlangt.

## Aufgabe 2 — Aktivitätsdiagramm
- Beide Diagramme enthalten die Bahnen Studentin und Terminplaner.
- Der Agent hat die Anmeldung und die Zusammenführungen richtig dargestellt.
- Wenn das Zeitfenster bereits vergeben ist, führt der Rückpfeil wieder zur Anzeige der freien Zeitfenster.
- Die drei parallelen Aktionen wurden mit Fork und Join richtig dargestellt.
- Der Agent hat am Ende die zusätzliche Aktion „Buchung abgeschlossen“ eingefügt.
- Ich habe diese Aktion entfernt, da der Endpunkt bereits das Ende der Buchung darstellt.



**Die Änderung um die Warteliste:** 
Der Agent hat die Warteliste ergänzt und den bisherigen Ablauf unverändert gelassen. Wenn die Studentin die Warteliste annimmt, wird sie auf die Warteliste gesetzt und der Ablauf endet. Bei einer Ablehnung lief der Ablauf jedoch weiter, obwohl kein Zeitfenster frei war. Deshalb habe ich auch dort einen Endpunkt ergänzt.


## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Das erste Klassendiagramm enthielt bereits keine eindeutigen Verstöße. Auch das zweite Diagramm hält die Regeln ein. Die Klassen, Attribute, Datentypen und Multiplizitäten sind gleich geblieben. Lediglich eine Beziehungsbezeichnung wurde geändert. Die Regeln haben daher keine wesentliche Verbesserung gebracht.

### Meine Regeln für Datenmodelle

|- Keine künstlichen Schlüssel oder IDs hinzufügen.
- Nur fachliche Datentypen wie Kennung, Datum, Uhrzeit und Raum verwenden.
- Keine zusätzlichen Klassen, Attribute oder Operationen erfinden.
- Multiplizitäten an beiden Enden jeder Assoziation angeben.
- Komposition verwenden, wenn ein Teil ohne das Ganze nicht existieren kann.
- Generalisierung bei gemeinsamen Eigenschaften verwenden.
- Die Begriffe aus der Aufgabenbeschreibung beibehalten.
- Keine Operationen modellieren.



## Aufgabe 4 — Zustandsdiagramm

Der Agent hat das Zustandsdiagramm anhand von Beschreibung 4 und der UML-Notation überprüft. Dabei wurden keine Abweichungen festgestellt.

Ich stimme dem Ergebnis zu, da alle beschriebenen Zustände, Übergänge und Bedingungen berücksichtigt wurden.

Es waren daher keine Korrekturen am Zustandsdiagramm notwendig.

Die Vorschau in VS Code blieb leer. Das Diagramm konnte jedoch im Mermaid Live Editor erfolgreich dargestellt werden.

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Keine Abweichungen | Zustimmung | Alle beschriebenen Zustände, Übergänge und Bedingungen wurden berücksichtigt. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | Zeitfenster buchen und erzeugen (Use-Cases) | Zeitfenster auswählen und prüfen (Aktionen) | Klasse Zeitfenster | frei, gebucht, gesperrt, abgesagt, wahrgenommen, verfallen |
| Sprechstunde | Sprechstunde anlegen und absagen (Use-Cases) | Sprechstunde auswählen (Aktion) | Klasse Sprechstunde | Sprechstunde absagen (Ereignis) |
| Lehrperson | Akteur Lehrperson | Lehrperson benachrichtigen (Aktion) | Klasse Lehrperson | – |
| Studierende | Akteur Studierende | Partition Studentin | Klasse Studierende | – |
| Buchung | Buchung stornieren und herunterladen (Use-Cases) | Buchung eintragen (Aktion) | Klasse Buchung | buchen und stornieren (Ereignisse) |
| Hochschulkonto | Mit Hochschulkonto anmelden (Use-Case) | Mit Hochschulkonto anmelden (Aktion) | Klasse Hochschulkonto | – |
| Sekretariat | Akteur Sekretariat | – | Klasse Sekretariat | – |
| Warteliste | Auf Warteliste setzen (Use-Case) | Warteliste anbieten und Studentin auf Warteliste setzen (Aktionen) | – | – |
| Benachrichtigung | Lehrperson und gebuchte Personen benachrichtigen (Use-Cases) | Lehrperson benachrichtigen (Aktion) | – | – |
| iCal-Datei | Buchung als iCal-Datei herunterladen (Use-Case) | Bestätigung mit iCal-Datei senden (Aktion) | – | – |
| Terminplaner | Systemgrenze | Partition Terminplaner | – | – |

### Wo passt es nicht zusammen?

- Im Use-Case-Diagramm wird die Lehrperson beim Stornieren benachrichtigt. Im Aktivitätsdiagramm wird sie auch beim Buchen benachrichtigt.
- Im Use-Case-Diagramm können Studierende die iCal-Datei herunterladen. Im Aktivitätsdiagramm wird sie automatisch zugesendet.
- Die Warteliste kommt im Use-Case- und Aktivitätsdiagramm vor, fehlt aber im Klassendiagramm.
- Das Sperren und Freigeben eines Zeitfensters wird im Zustandsdiagramm dargestellt, fehlt aber im Use-Case-Diagramm.
- Im Klassendiagramm besitzt das Zeitfenster keine eigenen Attribute für Beginn, Ende oder Zustand. Diese Informationen spielen jedoch in anderen Diagrammen eine Rolle.
- Im Use-Case- und Klassendiagramm wird die Bezeichnung „Studierende“ verwendet. Im Aktivitätsdiagramm heißt die Partition „Studentin“.
- Die Beziehung zwischen Buchung und Studierenden heißt im ersten Klassendiagramm „stammt von“ und im zweiten „nennt“.

Nicht alle Unterschiede sind direkte Widersprüche. Die Diagramme betrachten dasselbe System aus verschiedenen Perspektiven und zeigen unterschiedliche Details.

### Aus „Zeitfenster“ wird „Termin“

| Datei | Anzahl der Vorkommen |
|---|---:|
| usecase.puml | 4 |
| aktivitaet.puml | 8 |
| klassen.md | 3 |
| klassen-regeln.md | 3 |
| zustand.md | 0 |
| Gesamt | 18 |

Bei einer Umbenennung von „Zeitfenster“ in „Termin“ müssten insgesamt 18 Stellen in vier digitalen Diagrammdateien angepasst werden.

Dabei müssten auch zusammengesetzte Begriffe, Pluralformen und interne Bezeichner berücksichtigt werden. Die Handzeichnungen müssten ebenfalls auf die neue Bezeichnung überprüft werden.

Die Untersuchung zeigt, dass eine Änderung eines Begriffs Auswirkungen auf mehrere Modelle desselben Systems haben kann.