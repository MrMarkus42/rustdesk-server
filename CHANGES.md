# Änderungen gegenüber dem Original

Basis: rustdesk/rustdesk-server, Server-Anteile für die API aus lejianwen/rustdesk-server. Versionen: `<Original>-<eigener Build>`.

## 1.1.17-8 (in Arbeit)
- Geräte, die über WebSocket oder TCP angemeldet sind, bleiben dauerhaft erreichbar. Der Server schickt ihnen alle 15 Sekunden eine leere Nachricht und wertet die Antwort als Lebenszeichen. Vorher galten sie nach 30 Sekunden als offline, bis der Client nach 90 Sekunden neu verband. Reine TCP-Geräte waren nach den ersten 30 Sekunden gar nicht mehr erreichbar. Die Clients bringen die Antwort schon mit und müssen nicht geändert werden.
- Mehrere Verbindungsversuche hintereinander kommen an. Vorher verlor der Server nach dem ersten den Weg zum Gerät. Auch Relay-Anfragen erreichen diese Geräte jetzt.
- Antwortet ein Gerät 45 Sekunden lang nicht, wird seine Verbindung geschlossen (vorher 120 Sekunden).

## 1.1.17-7
- Merge des Originals bis 2026-12-05 (`691a45e`).
- Sicherheit: Weitergeleitete Relay-Anfragen enthalten keine Rechte-Vorgaben, keinen Protokoll-Bezug und kein Anmelde-Token des Anfragenden mehr. Vorher konnte der Anfragende dem Gerät Rechte vorgeben, die es für Vorgaben des Servers hielt.
- `reqwest` 0.12 statt eines eigenen Forks (nur für die abschaltbare Versionsabfrage). Damit entfallen rustls 0.21, h2 0.3 und weitere alte Pakete.
- Aktualisiert: url 2.5.9, zstd 0.13.6, openssl 0.10.82, rustls-webpki 0.103.17. `serde_json` bleibt bewusst auf 1.0.81: Neuere erlaubte Versionen haben zusätzliche Lücken.
- `scripts/check`, `CHANGES.md` und `SECURITY.md` eingeführt.

## 1.1.17-6
- Verbindungen angemeldeter WebSocket-Geräte werden mit dem Ende der Verbindung freigegeben. Vorher gingen dem Server nach Tagen die Datei-Handles aus.

## 1.1.17-5 (nicht mehr verwenden)
- Merge des Originals bis 2026-11-08: Größen- und Zeitlimits, Prüfung der Relay-Kennungen. Enthält den Fehler, der in 1.1.17-6 behoben ist.

## Dauerhafte Abweichungen
- Login-Pflicht (`MUST_LOGIN`) mit Prüfung des API-Tokens.
- Geräte-Anmeldung auch über TCP und WebSocket, verschlüsseltes TCP zum Client.
- Die Versionsabfrage nach außen ist mit `UPDATE_CHECK=N` abschaltbar.
- Docker-Image mit API und Admin-Oberfläche (s6).
- Unbenutzte Pakete entfernt (axum, headers, tower-http, http).
