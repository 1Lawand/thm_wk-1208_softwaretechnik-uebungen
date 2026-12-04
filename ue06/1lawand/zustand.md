```mermaid
stateDiagram-v2
    [*] --> Angeboten

    state Angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [mindestens 2 Stunden vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }

    Angeboten --> abgesagt : Sprechstunde absagen
    gebucht --> wahrgenommen : Beginn erreicht
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht
```