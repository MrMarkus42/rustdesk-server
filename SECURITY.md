# Sicherheit

## Sicherheitsproblem melden

Bitte keine Einzelheiten in ein öffentliches Issue schreiben. Ein kurzes Issue "Sicherheitsfrage, bitte um Kontakt" im betroffenen Repository genügt. Betrifft das Problem das Original, bitte auch dort melden.

## Was geschützt ist
- Nachrichten und Verbindungsaufbau haben Größen- und Zeitlimits (`MAX_MESSAGE_KB`).
- Sitzungen sind zwischen den Geräten Ende-zu-Ende verschlüsselt, der Server leitet nur weiter.
- Die WebSocket-Ports 21118 und 21119 vertrauen den Kopfzeilen des Reverse Proxys. Sie dürfen nicht direkt aus dem Internet erreichbar sein.

## Prüfprotokoll

### 1.1.17-8 (2026-12-28)
`scripts/check` bestanden, keine neuen Schwachstellen-Meldungen gegenüber der Bewertung unter 1.1.17-7. Dazu Erreichbarkeitstest über 100 Sekunden (WebSocket und verschlüsseltes TCP: durchgehend online, alle Verbindungs- und Relay-Anfragen zugestellt, stumme Geräte und kaputte Daten werden getrennt, keine offenen Verbindungen übrig) und der Test auf nicht freigegebene WebSocket-Verbindungen. Die Vorversion fällt beim Erreichbarkeitstest durch.

Web-Client im Browser geprüft (Bild, Maus, Tasten, Chat). Am 2026-12-28 vor der Freigabe erneut: Secret-Scan ohne Funde, `cargo audit` ohne unbewertete Meldungen. Der Server aus dem fertigen amd64-Image besteht den Erreichbarkeitstest und den Test auf nicht freigegebene Verbindungen. Freigegeben wurde derselbe Commit wie im Test-Image `1.1.17-8-rc1`.

### 1.1.17-7 (2026-12-15)
`scripts/check`: Secret-Scan, Build, Tests, `cargo audit`, clippy (Korrektheit). Dazu Test auf nicht freigegebene WebSocket-Verbindungen, Proben mit kaputten Anfragen, Browser-Test des Web-Clients, Durchsicht aller übernommenen Änderungen.

Bewertete offene Meldungen von `cargo audit` (15, vorher 27):

| Paket | Bewertung |
|---|---|
| libsqlite3-sys, sqlx | Die Datenbank wird nur mit eigenen, festen Abfragen benutzt. Korrektur braucht sqlx 0.8. |
| rustls 0.20, webpki, webpki-roots 0.22 | Kommen über sqlx. Mit SQLite wird darüber nie eine Verbindung aufgebaut. |
| ring 0.16 | Die Meldung betrifft AES. Genutzt wird ring hier über sqlx (siehe oben) und für die HMAC-Signatur der Token, nicht für AES. |
| serde_json 1.0.81 | Verarbeitet nur eigene Datenbank-Einträge, die Versionsabfrage und feste Strukturen im Token. Korrektur (1.0.157) ist noch keine 14 Tage alt. |
| quick-xml | Nur beim Bauen. |
| remove_dir_all, users | Nicht über das Netz erreichbar. |
| crypto-bigint, curve25519-dalek | Nur im Lockfile, nicht im gebauten Server. |
