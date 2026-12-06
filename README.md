# Live-Hintergründe (Aktualisierung)

Update-Quelle der Windows-Live-Hintergründe „Strandtreppe Hörnum“ und „Campingplatz Hörnum“ (privat gebaut von Marcel
Flachmann). Die installierten Programme lesen `latest.json` auf diesem Zweig und laden Szenen-Pakete und Setups aus dem
Zweig `pakete`. Alles ist mit ECDSA P-256 signiert, ab Programm 1.2.0 auch `latest.json` selbst (mit Sequenznummer und
Ablauf); die Programme prüfen Signatur und SHA-256 vor dem Entpacken bzw. Ausführen. Der Zweig `pakete` besteht nach jeder
Veröffentlichung aus einem einzigen Commit.
