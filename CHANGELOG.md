# Changelog

Alle nennenswerten Änderungen an diesem Bundle. Format nach
[Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionierung nach
[Semantic Versioning](https://semver.org/lang/de/).

## [1.0.1] – 2026-12-11

### Behoben
- Registrieren des Push-Clients schlug mit der Standardkonfiguration fehl (HTTP 422 „author_mail muss eine gültige email
  sein“): leere Werte aus `client_info` werden nicht mehr an eRecht24 geschickt.

## [1.0.0] – 2026-12-11

Erste öffentliche Version.

### Hinzugefügt
- Push-Endpunkt `/erecht24/push/{connectionId}` (Secret-Prüfung, `ping`, Rechtstexte, Hinweise)
- Pull über die eRecht24-API (`Synchronizer`, `erecht24:sync`)
- Push-Client-Verwaltung (`ClientRegistrar`, `erecht24:client:register|unregister|list|test-push`)
- Single-Modus mit Cache-Store und Twig-Funktionen `erecht24_document()` / `erecht24_legal_document()`
- Multi-Tenant-Modus über `ConnectionProviderInterface` und `LegalDocumentHandlerInterface`
- Events `LegalDocumentUpdated` und `MessageReceived`, optional `MessageHandlerInterface`
- Eigener eRecht24-Developer-Key des Bundles (`ERecht24Bundle::PLUGIN_KEY`)
- Hinweise für KI-Agenten (`AGENTS.md`, `llms.txt`, Agent-Skill)

[1.0.1]: https://github.com/teris-dev/rechtstexte-bundle-for-erecht24/releases/tag/v1.0.1
[1.0.0]: https://github.com/teris-dev/rechtstexte-bundle-for-erecht24/releases/tag/v1.0.0
