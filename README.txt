BASTY CRYPTO PORTFOLIO – ANDROID/PWA PROTOTYP

Enthalten:
- Coin-Verteilung als Kreisdiagramm
- Durchschnittlicher Einkaufspreis (mengen-/kosten-gewichtet)
- Aktueller Wert sowie Gewinn/Verlust in Betrag und Prozent
- CHF/EUR-Anzeige mit manuell gepflegtem EUR/CHF-Kurs
- Plattformzuordnung: Tangem, Bitvavo, eToro, BingX, Coinbase
- Lokale Speicherung im Browser sowie CSV- und JSON-Backup

WICHTIG:
Dies ist noch KEINE automatische Börsen-Synchronisierung. Es werden keine Zugangsdaten
oder Seed-Phrases abgefragt. Die Daten bleiben lokal im Browser auf dem Gerät.
Die EUR-Anzeige nutzt den Wechselkurs, den du im Tab „Daten“ selbst einträgst.

AUF ANDROID INSTALLIEREN:
1. Diese Dateien auf einen HTTPS-Webhost hochladen (z.B. einen eigenen Webspace).
2. Die Website in Chrome auf Android öffnen.
3. Chrome-Menü (⋮) > „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.
4. Die App danach über das neue Symbol starten.

Für die automatische Synchronisierung ist ein sicherer Backend-Dienst nötig.
API-Schlüssel dürfen niemals in diese HTML-Datei oder direkt in den Browser-Code.
Bei Börsen-APIs ausschließlich Leserechte verwenden. Tangem-Wallets lassen sich
über öffentliche Wallet-Adressen beobachten; Seed-Phrase/Private Keys sind tabu.
