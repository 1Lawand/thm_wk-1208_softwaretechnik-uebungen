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

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| … | … | … | … | … |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- …

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
