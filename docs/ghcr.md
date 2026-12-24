# FM14-Image über GitHub Container Registry

Der Workflow `Publish FM14 image` führt bei Pushes auf `main` und
`i18n/german` die Projekttests aus. Nach erfolgreichen Tests veröffentlicht er
ein Image für `linux/amd64` und `linux/arm64` unter
`ghcr.io/istefy92/vault:sha-<vollständiger-commit-hash>`.
Der Image-Digest steht in der Zusammenfassung des Workflow-Laufs. Für den
GitOps-Stack wird die Referenz `ghcr.io/istefy92/vault@sha256:…` verwendet.

GitHub stellt dem Workflow den kurzlebigen `GITHUB_TOKEN` mit Schreibrecht für
Pakete bereit. Es ist kein zusätzliches Publish-Secret erforderlich. Ein neu
veröffentlichtes Paket ist standardmäßig privat. Für private Pulls benötigt der
Docker-Host eine Anmeldung bei `ghcr.io` mit einem Token mit `read:packages`.
Die Paket-Sichtbarkeit kann in den GitHub-Paketeinstellungen verwaltet werden.
Tokens gehören in den Credential Store oder eine geschützte Secret-Datei.

Nach dem Merge auf `main` werden weitere Änderungen dort automatisch gebaut.
Den Digest aus dem erfolgreichen Lauf in der FM14-Compose-Datei aktualisieren.
