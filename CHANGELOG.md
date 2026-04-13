# Changelog

All notable changes to this project will be documented in this file.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
Versioning: [Semantic Versioning](https://semver.org/)

## [0.1.2] - 2026-04-07 10:00

### Changed
- GitHub-Repository-URL: markheinsohn-ctrl → makririch

## [0.1.1] - 2026-03-19 12:00

### Changed
- README: Installation, Konfiguration und Beispiele ergänzt

## [0.1.0] - 2026-03-18 10:00

### Added
- sevDesk Node: Kontakte, Rechnungen und Belege verwalten (Create, Get, GetMany, Update, Delete)
- sevDesk Trigger Node: Polling-Trigger fuer neue Kontakte, Rechnungen und Belege
- Lexoffice Node: Kontakte, Rechnungen, Belege und Angebote verwalten (CRUD)
- Lexoffice Trigger Node: Webhook-Trigger mit RSA-SHA512 Signaturverifizierung
- sevDesk API Credential mit Token-Authentifizierung
- Lexoffice API Credential mit API-Key-Authentifizierung
- Eingebauter Rate-Limiter fuer Lexoffice (max 2 Req/s)
- TypeScript Build-Setup mit Jest-Tests
- MIT Lizenz
