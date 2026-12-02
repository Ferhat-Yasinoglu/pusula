# Changelog (Deutsch)

🌐 **Languages:** 🇺🇸 [English](../../../CHANGELOG.md) · 🇮🇷 [fa](../fa/CHANGELOG.md) · 🇹🇷 [tr](../tr/CHANGELOG.md)

---

# Changelog

Alle wesentlichen Änderungen an Pusula werden in dieser Datei festgehalten. Das Format
folgt [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), die Versionen folgen
[Semantic Versioning](https://semver.org/lang/de/).

## [Unreleased]

## [1.1.0] - 2026-12-02

### ✨ Neue Funktionen

- **feat(access):** Besucher können über das neue Formular „Zugang anfragen“ auf der Startseite (Name, E-Mail, optionaler Grund) Zugang anfragen. Der Betreiber prüft die Anfragen unter API-Verwaltung → Zugangsanfragen; eine Genehmigung erzeugt einen API-Schlüssel mit täglichem und wöchentlichem USD-Limit (Standard $1 / $5) und zeigt ihn einmal zum Weitergeben an. Der öffentliche Endpunkt ist pro Adresse ratenbegrenzt, ignoriert Honeypot-Einsendungen und nimmt ab 200 offenen Anfragen keine neuen mehr an.
- **feat:** Abgleich mit Upstream v3.8.52 (MIT): 17 weitere Anbieter (insgesamt 375), Datenbankmigrationen 190–212 und rund 1.600 Upstream-Korrekturen bei Routing, Anbietern, Authentifizierung, Nutzung und Resilienz; Design, Marke, vier Sprachen und CI von Pusula bleiben unverändert ([#39](https://github.com/Ferhat-Yasinoglu/pusula/pull/39)) — Dank an die Upstream-Mitwirkenden

### 🐛 Fehlerbehebungen

- **fix(cli):** Das von `pusula` ausgegebene Startbanner zeigt jetzt den Namen Pusula ([#92](https://github.com/Ferhat-Yasinoglu/pusula/pull/92)).

### 📝 Wartung

- **docs(readme):** Das README wurde anhand der Landingpage neu geschrieben, mit einem neuen Kompass-Titelbild; die türkische, deutsche und persische Fassung wurden aus demselben Text neu aufgebaut, und die defekten Bilder in der deutschen und persischen Fassung sind behoben ([#88](https://github.com/Ferhat-Yasinoglu/pusula/pull/88), [#91](https://github.com/Ferhat-Yasinoglu/pusula/pull/91)).
- **chore(dashboard):** Die Fußzeile der Landingpage enthält nur noch die Copyright-Zeile ([#89](https://github.com/Ferhat-Yasinoglu/pusula/pull/89)).
- **chore(deps):** Die ungenutzte Abhängigkeit `mermaid` wurde entfernt (nichts in App, CLI, Desktop-App oder Skripten importierte sie; `docs:render-diagrams` nutzt ein separat installiertes `@mermaid-js/mermaid-cli`).

### 🔧 CI / Build

- **ci(fly):** Der Workflow `Deploy to Fly.io` wurde entfernt. Ohne `FLY_API_TOKEN` hat er nie deployt, und die öffentliche Instanz läuft auf unserem eigenen Server; bei jedem Push auf `main` lief er also ins Leere.

## [1.0.0] - 2026-10-20

### ✨ Neue Funktionen

- **feat(core):** Erste öffentliche Version von Pusula: ein OpenAI-kompatibler Endpunkt vor Hunderten von KI-Anbietern, mit automatischem Fallback, kontingentbewussten Routing-Strategien und Combos.
- **feat(compression):** Gestapelte Prompt-Kompression mit RTK + Caveman und adaptivem Kontextbudget-Regler.
- **feat(apps):** Dashboard, CLI, MCP/A2A-Server, Desktop-App (Electron) und PWA.
- **feat(i18n):** Oberfläche und Dokumentation auf Englisch, Türkisch, Deutsch und Persisch.
