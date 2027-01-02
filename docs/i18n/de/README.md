# README (Deutsch)

🌐 **Languages:** 🇺🇸 [English](../../../README.md) · 🇮🇷 [fa](../fa/README.md) · 🇹🇷 [tr](../tr/README.md)

---

<div align="center">

<img src="../../diagrams/readme-compass-hero.svg" width="100%" alt="Pusula. Ein Endpunkt. Jeder Anbieter. Eine Nadel wählt die Route. Start mit npx pusula; API und Dashboard teilen sich Port 20128."/>

# 🧭 Pusula

**Ein Endpunkt für jeden KI-Anbieter und ein Kompass, der die Route wählt.**

[![npm version](https://img.shields.io/npm/v/pusula?color=cb3837&logo=npm)](https://www.npmjs.com/package/pusula)
[![GHCR](https://img.shields.io/badge/GHCR-ghcr.io%2Fferhat--yasinoglu%2Fpusula-2496ED?logo=docker&logoColor=white)](https://github.com/Ferhat-Yasinoglu/pusula/pkgs/container/pusula)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](../../../LICENSE)
[![Stars](https://img.shields.io/github/stars/Ferhat-Yasinoglu/pusula?style=social)](https://github.com/Ferhat-Yasinoglu/pusula)

[Website](https://pusula.afghancode.com/landing) · [Dokumentation](https://pusula.afghancode.com/docs) · [Schnellstart](#quick-start) · [Roadmap](../../../ROADMAP.md) · [Issues](https://github.com/Ferhat-Yasinoglu/pusula/issues)

</div>

Lassen Sie Claude Code, Codex, Cursor und Ihre anderen Werkzeuge genau so, wie sie sind. Richten Sie deren Basis-URL auf Pusula, und jede Anfrage wird über 375 Anbieter geleitet (157 mit kostenlosem Kontingent oder ohne Schlüssel), mit automatischem Ausweichen, wenn einer ausfällt oder ein Limit erreicht.

```bash
npx pusula
```

API und Dashboard starten auf einem Port: `http://localhost:20128`.

|    375 Anbieter    | 157 kostenlos oder ohne Schlüssel | 20 Routing-Strategien |         16 Faktoren          | 37 CLIs und Agenten |   MCP-Server mit 110 Tools    |
| :----------------: | :-------------------------------: | :-------------------: | :--------------------------: | :-----------------: | :---------------------------: |
| hinter einem `/v1` |         im selben Katalog         |   oder eigene bauen   | bewerten jede `auto`-Anfrage | fertig konfiguriert | stdio · SSE · streamable HTTP |

<div align="center">
  <b>🌐 In 4 Sprachen</b>
  <br/><br/>
  <a href="../../../README.md"><img src="../../assets/flags/us.svg" width="30" alt="English (en)" title="English (en)"></a>
  <a href="../tr/README.md"><img src="../../assets/flags/tr.svg" width="30" alt="Türkçe (tr)" title="Türkçe (tr)"></a>
  <a href="README.md"><img src="../../assets/flags/de.svg" width="30" alt="Deutsch (de)" title="Deutsch (de)"></a>
  <a href="../fa/README.md"><img src="../../assets/flags/ir.svg" width="30" alt="فارسی (fa)" title="فارسی (fa)"></a>
</div>

<br/>

## 045° · Netz — jede Anfrage mit eigener Route

Pusula liest die Karte, bevor es sich bewegt: Jede Anfrage wird bewertet, über die beste Route geschickt und weicht von selbst aus, wenn ein Weg schließt.

<img src="../../diagrams/tier-cascade.svg" width="100%" alt="Anfragefluss: Ihre IDE oder Ihr CLI ruft einen lokalen Endpunkt auf, http://localhost:20128/v1. Der Pusula-Router kann über vier Anbieterstufen ausweichen, solange ein gesundes Ziel bleibt: Abonnement, API-Schlüssel, günstig und kostenlos."/>

<br/>

## 090° · Katalog — 375 Anbieter, ein Katalog

Von den großen Laboren bis zu kostenlosen Kontingenten, für Chat und Programmieren, Websuche, Web-Abruf, Embeddings und Video. 157 haben ein kostenloses Kontingent oder brauchen keinen Schlüssel; 4 sind lokale CLI-Brücken.

Die kostenlosen Kontingente summieren sich auf **~1,62 Mrd. kostenlose Tokens pro Monat**. Pusula katalogisiert **467 Einträge zu kostenlosen Kontingenten über 34 wiederkehrende Pool-Schlüssel** und zählt jeden gemeinsamen Pool einmal; Kontingente, die sich erst nach einer regionalen Identitätsprüfung öffnen, werden getrennt ausgewiesen (+~6M hinter regionaler Identitätsprüfung) und nie in die Hauptzahl eingerechnet. Die Live-Zahl steht im Dashboard unter `/dashboard/free-tiers`, die Methode in [FREE_TIERS.md](docs/reference/FREE_TIERS.md).

<img src="../../diagrams/free-tier-budget.svg" width="100%" alt="Karte zum kostenlosen Kontingent: rund 1,62 Mrd. kostenlose Tokens pro Monat, jeder gemeinsame Pool einmal gezählt; verbrauchte und verbleibende Mengen stehen live im Dashboard."/>

Jeder Anbieter mit Modellen und Authentifizierungsart: [PROVIDER_REFERENCE.md](docs/reference/PROVIDER_REFERENCE.md).

<br/>

## 135° · Routing — Routing, das man lesen kann

Eine Combo ist eine Modellliste plus eine Strategie. Setzen Sie das Modell auf `auto`, und Pusula bewertet jeden Kandidaten für die aktuelle Anfrage; wählen Sie eine andere Strategie, bestimmen Sie die Reihenfolge selbst.

- **20 Routing-Strategien.** Jede beantwortet eine andere Frage: am günstigsten, am schnellsten, am meisten Restkontingent, am meisten Kontext oder ein Gremium, das die Antwort ausdiskutiert.
- **So bewertet `auto` einen Kandidaten: 16 Faktoren.** Jeder Faktor wird pro Anfrage aus Live-Daten gemessen; die Gewichte bestimmen, wie stark jeder mitentscheidet, und lassen sich pro Combo neu einstellen.

<img src="../../diagrams/strategies-grid.svg" width="100%" alt="Raster der Routing-Strategien: priority, fill-first, weighted, round-robin und die übrigen, jede als Weg einer Anfrage über ihre Ziele gezeichnet."/>

Strategietabelle und Bewertungsgewichte: [AUTO-COMBO.md](docs/routing/AUTO-COMBO.md).

<br/>

## 180° · Resilienz — ein defekter Schlüssel darf keinen Anbieter lahmlegen

Fehler werden im kleinsten Bereich isoliert, der sie erklärt. Ein Modell am Limit sperrt nur dieses Modell, ein defekter Schlüssel lässt nur diese Verbindung abkühlen, und der ganze Anbieter wird erst nach wiederholten Upstream-Fehlern umgangen.

| Verbindungsprofil | Breaker öffnet nach | Neuer Versuch nach |
| ----------------- | ------------------: | -----------------: |
| OAuth             |           8 Fehlern |               60 s |
| API-Schlüssel     |          12 Fehlern |               30 s |
| Lokal             |           2 Fehlern |               15 s |

Jeder Standardwert lässt sich über Umgebungsvariablen ändern: [RESILIENCE_GUIDE.md](docs/architecture/RESILIENCE_GUIDE.md).

<img src="../../diagrams/resilience-layers.svg" width="100%" alt="Drei Resilienz-Schichten: ein Circuit Breaker pro Anbieter, eine Abkühlzeit pro Verbindung und eine Sperre pro Modell, jede mit eigenem Geltungsbereich."/>

<br/>

## 225° · Werkzeuge — behalten Sie Ihre Werkzeuge

37 CLIs, Editoren und Agenten sind fertig konfiguriert, darunter Claude Code, Codex CLI und Cursor. Eine Basis-URL ändern, der Arbeitsablauf bleibt.

```txt
Base URL: http://localhost:20128/v1
API key:  aus Dashboard → Endpoints kopieren
Model:    auto        (oder ein beliebiges Anbieter/Modell oder der Name einer eigenen Combo)
```

Anfragen in den Formaten von OpenAI, Anthropic, Gemini und der Responses API werden alle angenommen. Einrichtung pro Werkzeug: [CLI-TOOLS.md](docs/reference/CLI-TOOLS.md).

<img src="../../diagrams/cli-terminal.svg" width="100%" alt="Die pusula-Kommandozeile listet verbundene Anbieter in einem Terminal auf."/>

<br/>

## 270° · Komprimierung und MCP — mehr aus den kostenlosen Kontingenten holen

Prompts werden vor dem Versand komprimiert, wiederkehrende Antworten zwischengespeichert. Jeder Antwort-Header sagt, was passiert ist. Die Pipeline ist ein Stapel aus 12 Engines, jede als verlustfrei oder verlustbehaftet gekennzeichnet; die gemessene Ersparnis bei geeigneten Arbeitslasten liegt zwischen 15 % und 95 %.

<img src="../../diagrams/compression-pipeline.svg" width="100%" alt="Komprimierungspipeline: Ein Prompt durchläuft den Engine-Stapel, bevor er an den Anbieter geht."/>

Dasselbe Gateway ist auch ein Tool-Server und ein Agent, sodass Routing, Kontingent und Zustand etwas werden, wonach ein Agent fragen kann:

- **MCP-Server mit 110 Tools**, 33 Scopes und drei Transporten (stdio, SSE, streamable HTTP): [MCP-SERVER.md](docs/frameworks/MCP-SERVER.md)
- **A2A-Agent** über JSON-RPC 2.0: [A2A-SERVER.md](docs/frameworks/A2A-SERVER.md)

Wie die Engines arbeiten und wie man sie einstellt: [COMPRESSION_GUIDE.md](docs/compression/COMPRESSION_GUIDE.md).

<br/>

## 315° · Dashboard — ein Dashboard, keine YAML-Datei

Anbieter, Combos, Schlüssel, Nutzung, Kosten und Zustand auf einer lokalen Seite. Alles bleibt auf der Maschine, auf der Pusula läuft.

<img src="../../screenshots/MainPusula.png" alt="Pusula-Dashboard" width="820"/>

- **Verschlüsselt gespeichert.** Zugangsdaten liegen mit AES-256-GCM in einer lokalen SQLite-Datei.
- **Ein Port.** API und Dashboard teilen sich `20128`.
- **Kein Konto.** Keine Registrierung; der erste Start legt das Datenverzeichnis und den Verschlüsselungsschlüssel an.

<img src="../../diagrams/privacy-local.svg" width="100%" alt="Privat und lokal zuerst: Ihre Schlüssel, Ihre Maschine, Ihre Daten."/>

<br/>

<a id="quick-start"></a>

## ⚡ Schnellstart

**In drei Schritten startklar.** Kein Build, keine Konfigurationsdatei.

**1) Starten**

```bash
npx pusula
```

Benötigt Node 22.22.2 oder neuer (22.x oder 24.x bis 26.x). Für eine dauerhafte Installation `npm install -g pusula` verwenden und danach `pusula` ausführen.

**2) Anbieter verbinden**

Öffnen Sie `http://localhost:20128`, gehen Sie zu **Providers** und melden Sie sich per OAuth an, fügen Sie einen API-Schlüssel ein oder wählen Sie ein kostenloses Kontingent. Erstellen Sie unter **Endpoints** einen API-Schlüssel für jeden Ihrer Clients.

**3) Werkzeuge darauf richten**

Setzen Sie die Basis-URL auf `http://localhost:20128/v1` und verwenden Sie den Modellnamen `auto` oder den Namen einer eigenen Combo.

```bash
# Nachdem mindestens ein Anbieter verbunden ist, routet `auto` darüber:
curl http://localhost:20128/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Hello!"}]}'

# Modelle auflisten, die Ihr Schlüssel erreicht:
curl http://localhost:20128/v1/models -H "Authorization: Bearer YOUR_KEY"
```

Ausführliche Anleitung: [QUICK-START.md](docs/getting-started/QUICK-START.md) · Probleme bei der Installation: [TROUBLESHOOTING.md](docs/guides/TROUBLESHOOTING.md)

<br/>

## 📦 Weitere Installationsmethoden — Docker, Quellcode, pnpm, Arch

**🐳 Docker**

```bash
docker run -d --name pusula --restart unless-stopped --stop-timeout 40 \
  -p 127.0.0.1:20128:20128 -v pusula-data:/app/data ferhat-yasinoglu/pusula:latest
```

`:latest` folgt der höchsten **veröffentlichten** stabilen SemVer-Version. Es folgt nicht dem Git-Branch `main`. Verwenden Sie für GitOps eine feste Version mit `:X.Y.Z`. Siehe [Docker-Veröffentlichungskanäle](docs/guides/DOCKER_GUIDE.md#release-channels). Das Image setzt **`PUSULA_MEMORY_MB=1024`** fest. Das reicht für das Dashboard und einen einfachen Chat. **Coding-Agenten** (`POST /v1/responses` von Claude Code, Codex, Grok, …) benötigen einen wesentlich größeren V8-Heap, andernfalls kommt es bei zwei sich überschneidenden langen Kontexten bei etwa 12 GiB zu einem `FATAL ERROR`. Dimensionieren Sie den Container größer als den Heap (native Puffer befinden sich außerhalb von V8):

| Arbeitslast                              | Heap (`-e PUSULA_MEMORY_MB`) | Container (`--memory`) |
| ---------------------------------------- | ---------------------------- | ---------------------- |
| Dashboard / einfacher Chat               | `1024` (Image-Standardwert)  | ≥2 g                   |
| Ein Coding-Agent                         | `8192`                       | ≥10 g                  |
| Zwei gleichzeitige lange `/v1/responses` | `10240`–`12288`              | ≥12–16 g               |

```bash
docker run -d --name pusula --restart unless-stopped --stop-timeout 40 \
  -e PUSULA_MEMORY_MB=8192 --memory=10g \
  -p 127.0.0.1:20128:20128 -v pusula-data:/app/data ferhat-yasinoglu/pusula:latest
```

Vollständige Tabelle: [Docker-Leitfaden — Laufzeit-RAM](docs/guides/DOCKER_GUIDE.md#runtime-ram-for-coding-agents).

> **Docker-Kanal für Vorabversionen:** `ferhat-yasinoglu/pusula:next` und
> `ferhat-yasinoglu/pusula:next-web` folgen dem aktuellen standardmäßigen `release/v*`-
> Branch. Diese veränderlichen Tags sind ausschließlich zum Testen unveröffentlichter Korrekturen vorgesehen und
> werden **für den Produktionseinsatz nicht unterstützt**. Siehe
> [Docker-Veröffentlichungskanäle](docs/guides/DOCKER_GUIDE.md#release-channels).

**🥟 Bun**

Die standardmäßige Installation mit `bun install` sowie die globale Installation (`bun install -g pusula`) werden über die Bun-Laufzeiterkennung unterstützt:

- **Integriertes `bun:sqlite`**: Pusula verwendet bei der Ausführung unter Bun dessen integrierten `bun:sqlite`-Treiber und greift unter Node.js auf `better-sqlite3` oder `sql.js` zurück.
- **Automatische Auswahl des Webpack-Bundlers in der Entwicklungsumgebung**: Die Entwicklungsumgebung (`bun run dev`) erkennt Bun automatisch und deaktiviert Turbopack zugunsten von Webpack, um Inkompatibilitäten mit nativen V8-Bindings zu vermeiden. Produktions-Builds (`bun run build`) folgen `PUSULA_USE_TURBOPACK` genau wie unter Node: standardmäßig Turbopack, mit `PUSULA_USE_TURBOPACK=0` wird mit Webpack gebaut (`Dockerfile.bun` stellt dies als `--build-arg` bereit).
- **Dediziertes Bun-Dockerfile**: Mehrstufiges `Dockerfile.bun` für native Bun-Produktionsbereitstellungen (`docker build -f Dockerfile.bun -t pusula:bun .`).

```bash
# Mit Bun installieren und ausführen
bun install
bun run dev
```

**🛠️ Aus dem Quellcode**

```bash
cp .env.example .env && npm install
PORT=20128 npm run dev
```

**📦 pnpm**

```bash
pnpm add -g pusula@latest --allow-build=better-sqlite3 --allow-build=@swc/core && pusula
```

**🐧 Arch Linux (AUR)**

```bash
yay -S pusula-bin && systemctl --user enable --now pusula.service
```

**🔧 Nix (Flake)**

```bash
# Mit Nix-Flakes
nix develop
npm run dev

# Oder mit devbox
devbox run npm run dev
```

📖 [Docker-Leitfaden](docs/guides/DOCKER_GUIDE.md) — Compose-Profile, Caddy HTTPS, Cloudflare-Tunnel.

**🦭 Podman**

```bash
# 1. Das per Bind-Mount eingebundene Datenverzeichnis vorbereiten
mkdir -p data

# 2. Nur unter Linux + lokalem Rootless-Podman (niemals mit einem entfernten Podman-Machine-Client):
podman unshare chown 1000:1000 ./data

# 3. Den Laufzeithinweis festlegen, das lokale Compose-Image erstellen und starten
echo "CONTAINER_HOST=podman" >> .env
podman compose --profile base up -d --build
```

Unter macOS oder Windows verwendet Podman eine entfernte Podman Machine: Überspringen Sie `podman unshare` und
befolgen Sie die [topologiespezifischen Hinweise zum Datenverzeichnis](../../../contrib/podman/README.md#data-directory-permissions-by-topology).

📖 [Podman-Leitfaden](../../../contrib/podman/README.md) — Compose-Builds, Podman Machine und
Linux/systemd-Quadlet-Einrichtung.

**⚡ Schnellere / schlankere Installation (nativen Build überspringen)**

Die native SQLite-Engine (`better-sqlite3`) ist eine **optionale** Abhängigkeit, daher wird eine globale
Installation niemals durch die Kompilierung aus dem Quellcode blockiert: Sie verwendet ein vorkompiliertes Binärprogramm, wenn eines zu
Ihrer Plattform/Node-Version passt, und greift andernfalls transparent auf eine reine JS-Engine zurück
(`node:sqlite` unter Node 22+, andernfalls das mitgelieferte `sql.js`-WASM) — keine Build-Werkzeuge erforderlich.

So überspringen Sie die native Aufwärmphase nach der Installation vollständig (CI, Headless-Systeme oder langsame Rechner):

```bash
PUSULA_SKIP_POSTINSTALL=1 npm install -g pusula   # CI=1 überspringt sie ebenfalls
```

Für die schnellsten Installationen empfiehlt sich **pnpm** (inhaltsadressierter Speicher + Hardlinks — siehe oben).
Für eine Headless-Laufzeitumgebung ohne Dashboard verwenden Sie das Docker-Profil `base` (siehe oben) oder den
[Termux-Leitfaden](docs/guides/TERMUX_GUIDE.md). Die CLI und das Web-Dashboard werden vom
gleichen Prozess über einen einzigen Port bereitgestellt, daher gibt es derzeit kein separates reines CLI-Paket.

<br/>

<div align="center">

## 📧 Community & Hilfe

> Fragen, Fehlerberichte und Ideen laufen direkt über GitHub — ein Issue oder eine Diskussion genügt.

| Kanal                    | Wo / wie                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| 🐛 **Fehler melden**     | [GitHub Issues](https://github.com/Ferhat-Yasinoglu/pusula/issues) — Ausgabe von `npm run system-info` anhängen                      |
| 💬 **Fragen & Ideen**    | [GitHub Discussions](https://github.com/Ferhat-Yasinoglu/pusula/discussions)                                                         |
| 🔒 **Sicherheitslücken** | [Security Advisory erstellen](https://github.com/Ferhat-Yasinoglu/pusula/security/advisories/new) — siehe [SECURITY.md](SECURITY.md) |
| 📦 **Quellcode**         | [github.com/Ferhat-Yasinoglu/pusula](https://github.com/Ferhat-Yasinoglu/pusula)                                                     |
| 🤝 **Mitwirken**         | [CONTRIBUTING.md](CONTRIBUTING.md) · [Branching- & Release-Modell](docs/ops/BRANCHING_MODEL.md) · ein `good first issue` auswählen   |

</div>

---

<br/>
<div align="center">

## 🛠️ Tech Stack

</div>

<table>
  <tr><th align="left">Schicht</th><th align="left">Technologie</th></tr>
  <tr><td nowrap><b>Laufzeit</b></td><td>Node.js 22.x / 24.x LTS — <code>&gt;=22.22.2 &lt;23 || &gt;=24.0.0 &lt;27</code></td></tr>
  <tr><td nowrap><b>Sprache</b></td><td>TypeScript 6.0 — <b>100% TypeScript</b> in <code>src/</code> und <code>open-sse/</code> (kein <code>any</code> im Kern seit v2.0)</td></tr>
  <tr><td nowrap><b>Framework</b></td><td>Next.js 16 + React 19 + Tailwind CSS 4</td></tr>
  <tr><td nowrap><b>Datenbank</b></td><td>better-sqlite3 (SQLite, WAL Journaling) + LowDB (JSON Legacy) — 122 Domänenmodule, 210 Migrationen</td></tr>
  <tr><td nowrap><b>Speicher</b></td><td>SQLite FTS5 Volltext + int8-quantisierte Vektor-Embeddings, typisierter Zerfall</td></tr>
  <tr><td nowrap><b>Schemata</b></td><td>Zod 4 — MCP Tool I/O-Validierung + API-Verträge</td></tr>
  <tr><td nowrap><b>Protokolle</b></td><td>MCP (stdio / HTTP / SSE) + A2A v0.3 (JSON-RPC 2.0 + SSE)</td></tr>
  <tr><td nowrap><b>Streaming</b></td><td>Server-Sent Events (SSE) + WebSocket-Brücke (<code>/v1/ws</code>)</td></tr>
  <tr><td nowrap><b>Kompression</b></td><td>12-Engine-Pipeline — RTK, Caveman, LLMLingua-2 (MobileBERT ONNX), GCF, OmniGlyph</td></tr>
  <tr><td nowrap><b>Authentifizierung &amp; Sicherheit</b></td><td>OAuth 2.0 (PKCE) + JWT + API-Schlüssel + MCP-bereichsbezogene Authentifizierung · AES-256-GCM im Ruhezustand · DOMPurify</td></tr>
  <tr><td nowrap><b>Stealth</b></td><td>wreq-js — JA3 / JA4 TLS-Fingerprint-Impersonation, 3-stufiger Proxy</td></tr>
  <tr><td nowrap><b>Resilienz</b></td><td>Leistungsschalter, exponentieller Backoff, Anti-Thundering-Herd, Auto-Combo-Selbstheilung</td></tr>
  <tr><td nowrap><b>Protokollierung</b></td><td>pino — strukturierte JSON-Logs mit Anfragekontext</td></tr>
  <tr><td nowrap><b>Testen</b></td><td>Node.js Test-Runner + Vitest — <b>über 39.000 statische Testdeklarationen</b> in über 5.100 verfolgten Testdateien (Unit, Integration, E2E, Sicherheit, Ökosystem)</td></tr>
  <tr><td nowrap><b>Plattformen</b></td><td>Desktop (Electron) · Android (Termux) · PWA (jeder Browser)</td></tr>
  <tr><td nowrap><b>CI/CD</b></td><td>GitHub Actions — automatische npm-Veröffentlichung + GHCR bei Release</td></tr>
  <tr><td nowrap><b>Links</b></td><td><a href="https://github.com/Ferhat-Yasinoglu/pusula">GitHub</a> · <a href="https://www.npmjs.com/package/pusula">npm</a> · <a href="https://github.com/Ferhat-Yasinoglu/pusula/pkgs/container/pusula">GHCR</a></td></tr>
</table>

<div align="center">

<br/>

## 📖 Dokumentation

</div>

### 📘 Erste Schritte

<table>
  <tr><th align="left">Dokument</th><th align="left">Beschreibung</th></tr>
  <tr><td nowrap><b><a href="docs/guides/USER_GUIDE.md">Benutzerhandbuch</a></b></td><td>Anbieter, Kombinationen, CLI-Integration, Bereitstellung</td></tr>
  <tr><td nowrap><b><a href="docs/guides/SETUP_GUIDE.md">Einrichtungsanleitung</a></b></td><td>Alle Installationsmethoden, Konfigurationen für CLI-Tools, Protokolleinrichtung, Zeitüberschreitungsoptimierung</td></tr>
  <tr><td nowrap><b><a href="docs/reference/CLI-TOOLS.md">Leitfaden für CLI-Tools</a></b></td><td>Toolspezifische Einrichtung für Claude Code, Codex, Cursor, Cline, OpenClaw, Kilo und Copilot</td></tr>
  <tr><td nowrap><b><a href="docs/guides/REMOTE-MODE.md">Remote-Modus</a></b></td><td>Eine entfernte Pusula-Instanz (VPS) über die Laptop-CLI mithilfe von Zugriffstokens mit begrenztem Gültigkeitsbereich steuern</td></tr>
  <tr><td nowrap><b><a href="docs/guides/CLAUDE-CODE-CONFIGURATION.md">Claude-Code-Konfiguration</a></b></td><td>Claude Code über <code>launch</code> und modellspezifische Profile mit Pusula (lokal/remote) verbinden</td></tr>
  <tr><td nowrap><b><a href="README.md#-quick-start">Schnellstart</a></b></td><td>Installation in 3 Schritten → verbinden → konfigurieren</td></tr>
</table>

### 🔧 Betrieb & Bereitstellung

<table>
  <tr><th align="left">Dokument</th><th align="left">Beschreibung</th></tr>
  <tr><td nowrap><b><a href="docs/guides/DOCKER_GUIDE.md">Docker-Leitfaden</a></b></td><td>Docker-Ausführung, Compose-Profile, Caddy-HTTPS, Tunnel, Image-Tags</td></tr>
  <tr><td nowrap><b><a href="../../../contrib/podman/README.md">Podman-Leitfaden</a></b></td><td>Quadlet-systemd-Integration, podman-compose, SELinux</td></tr>
  <tr><td nowrap><b><a href="docs/ops/VM_DEPLOYMENT_GUIDE.md">VM-Bereitstellung</a></b></td><td>Vollständiger Leitfaden: Einrichtung von VM + nginx + Cloudflare</td></tr>
  <tr><td nowrap><b><a href="docs/ops/FLY_IO_DEPLOYMENT_GUIDE.md">Fly.io-Bereitstellung</a></b></td><td>Bereitstellung auf Fly.io mit persistentem Speicher</td></tr>
  <tr><td nowrap><b><a href="docs/guides/TERMUX_GUIDE.md">Termux-Leitfaden</a></b></td><td>Pusula über Termux unter Android ausführen</td></tr>
  <tr><td nowrap><b><a href="docs/guides/PWA_GUIDE.md">PWA-Leitfaden</a></b></td><td>Installation, Caching und Architektur der Progressive Web App</td></tr>
  <tr><td nowrap><b><a href="docs/guides/UNINSTALL.md">Deinstallationsanleitung</a></b></td><td>Saubere Entfernung für alle Installationsmethoden</td></tr>
  <tr><td nowrap><b><a href="docs/reference/ENVIRONMENT.md">Umgebungskonfiguration</a></b></td><td>Vollständige <code>.env</code>-Variablen und Referenzen</td></tr>
</table>

### 🧠 Funktionen & Architektur

<table>
  <tr><th align="left">Dokument</th><th align="left">Beschreibung</th></tr>
  <tr><td nowrap><b><a href="docs/architecture/ARCHITECTURE.md">Architektur</a></b></td><td>Systemarchitektur, Datenfluss und interne Abläufe</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_GUIDE.md">Komprimierungsleitfaden</a></b></td><td>Pipeline mit 7 Optionen: aus / leicht / Standard / aggressiv / ultra / RTK / gestapelt</td></tr>
  <tr><td nowrap><b><a href="docs/compression/RTK_COMPRESSION.md">RTK-Komprimierung</a></b></td><td>Komprimierung von Befehlsausgaben, Filter, Vertrauen, Verifizierung, Wiederherstellung der Rohausgabe</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_ENGINES.md">Komprimierungs-Engines</a></b></td><td>Caveman, RTK, gestapelte Pipelines, Dashboard-/API-/MCP-Oberflächen</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_RULES_FORMAT.md">Format der Komprimierungsregeln</a></b></td><td>JSON-Schemata für Regelpakete von Caveman- und RTK-Filtern</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_LANGUAGE_PACKS.md">Komprimierungs-Sprachpakete</a></b></td><td>Spracherkennung und Erstellung von Caveman-Regelpaketen</td></tr>
  <tr><td nowrap><b><a href="docs/architecture/RESILIENCE_GUIDE.md">Resilienzleitfaden</a></b></td><td>Leistungsschalter, Abkühlzeiten, Warteschlange, Schutz vor Anfragestürmen, TLS-Spoofing</td></tr>
  <tr><td nowrap><b><a href="docs/routing/AUTO-COMBO.md">Auto-Combo-Engine</a></b></td><td>Bewertung anhand von 16 Faktoren, Moduspakete, Selbstheilung</td></tr>
  <tr><td nowrap><b><a href="docs/ops/PROXY_GUIDE.md">Proxy-Leitfaden</a></b></td><td>3-stufiges Proxy-System, 1proxy-Marktplatz, CRUD für die Registry</td></tr>
  <tr><td nowrap><b><a href="docs/reference/FREE_TIERS.md">Kostenlose Tarife</a></b></td><td>Konsolidiertes Verzeichnis: 35 dokumentierte wiederkehrende Pools / 489 katalogisierte Gratis-Tarif-Einträge</td></tr>
  <tr><td nowrap><b><a href="docs/guides/FEATURES.md">Funktionsgalerie</a></b></td><td>Visuelle Dashboard-Tour mit Screenshots</td></tr>
  <tr><td nowrap><b><a href="docs/architecture/CODEBASE_DOCUMENTATION.md">Codebasis-Dokumentation</a></b></td><td>Einsteigerfreundliche Einführung in die Codebasis</td></tr>
</table>

### 🤖 Protokolle & APIs

<table>
  <tr><th align="left">Dokument</th><th align="left">Beschreibung</th></tr>
  <tr><td nowrap><b><a href="docs/reference/API_REFERENCE.md">API-Referenz</a></b></td><td>Alle Endpunkte mit Beispielen</td></tr>
  <tr><td nowrap><b><a href="../../openapi.yaml">OpenAPI-Spezifikation</a></b></td><td>OpenAPI-3.0-Spezifikation</td></tr>
  <tr><td nowrap><b><a href="../../../open-sse/mcp-server/README.md">MCP-Server</a></b></td><td>110 MCP-Tools, IDE-Konfigurationen, Python-/TS-/Go-Clients</td></tr>
  <tr><td nowrap><b><a href="docs/frameworks/MCP-SERVER.md">MCP-Server-Leitfaden</a></b></td><td>MCP-Installation, Übertragungsarten und Tool-Referenz</td></tr>
  <tr><td nowrap><b><a href="../../../src/lib/a2a/README.md">A2A-Server</a></b></td><td>JSON-RPC-2.0-Protokoll, Fähigkeiten, Streaming, Aufgabenverwaltung</td></tr>
  <tr><td nowrap><b><a href="docs/frameworks/A2A-SERVER.md">A2A-Server-Leitfaden</a></b></td><td>A2A-Agentenkarte, Aufgaben, Fähigkeiten und Streaming</td></tr>
</table>

### 📋 Projekt & Qualität

<table>
  <tr><th align="left">Dokument</th><th align="left">Beschreibung</th></tr>
  <tr><td nowrap><b><a href="CONTRIBUTING.md">Mitwirken</a></b></td><td>Einrichtung der Entwicklungsumgebung und Richtlinien</td></tr>
  <tr><td nowrap><b><a href="docs/ops/BRANCHING_MODEL.md">Branching- und Release-Modell</a></b></td><td>Auf welche Branches PRs abzielen (<code>release/*</code>) und welche Bedeutung <code>main</code> und Tags haben</td></tr>
  <tr><td nowrap><b><a href="CHANGELOG.md">Änderungsprotokoll</a></b></td><td>Vollständiger Release-Verlauf nach Version</td></tr>
  <tr><td nowrap><b><a href="SECURITY.md">Sicherheitsrichtlinie</a></b></td><td>Meldung von Schwachstellen und Sicherheitspraktiken</td></tr>
  <tr><td nowrap><b><a href="docs/guides/I18N.md">i18n-Leitfaden</a></b></td><td>Unterstützung für 42 Sprachen, Übersetzungsworkflow, RTL</td></tr>
  <tr><td nowrap><b><a href="docs/ops/RELEASE_CHECKLIST.md">Release-Checkliste</a></b></td><td>Validierungsschritte vor dem Release</td></tr>
  <tr><td nowrap><b><a href="docs/ops/COVERAGE_PLAN.md">Testabdeckungsplan</a></b></td><td>Testabdeckungsstrategie für mehr als 39.000 statische Testdeklarationen in mehr als 5.100 erfassten Testdateien</td></tr>
</table>

<br/>

<div align="center">

## 👥 Mitwirken

</div>

### So können Sie beitragen

1. Forken Sie das Repository
2. Erstellen Sie Ihren Branch von der Spitze des **aktiven** `release/vX.Y.Z`-Branches (nicht von `main`) — siehe [Branching- und Release-Modell](docs/ops/BRANCHING_MODEL.md)
3. Erstellen Sie Ihren Feature-Branch (`git checkout -b feat/amazing-feature`)
4. Committen Sie Ihre Änderungen (`git commit -m 'feat: add amazing feature'`)
5. Pushen Sie in den Branch (`git push origin feat/amazing-feature`)
6. Öffnen Sie einen Pull Request mit **base = diesem `release/vX.Y.Z`-Branch**

Ausführliche Richtlinien finden Sie in [CONTRIBUTING.md](CONTRIBUTING.md).

### Veröffentlichung einer neuen Version

```bash
# Release erstellen — npm publish erfolgt automatisch
VERSION=x.y.z
gh release create "v${VERSION}" --title "v${VERSION}" --generate-notes
```

<br/>

<div align="center">

## 🙏 Danksagungen

</div>

Pusula steht auf den Schultern von Giganten. Es begann als Fork von **[9router](https://github.com/decolua/9router)** und als TypeScript-Portierung des Go-Projekts **[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)** — und von da an wurde jedes der unten aufgeführten Subsysteme von einem Open-Source-Projekt inspiriert, das diesen Weg bereits zuvor beschritten hatte. Jedes davon hat einen konkreten Teil von Pusula geprägt. Dies ist unser Dank an sie alle. 🙏

> ⭐ Die Anzahl der Sterne wurde am 24. August 2026 über die REST API von GitHub verifiziert — gebt diesen Projekten einen Stern. Die Angaben sind eine exakte, datierte Momentaufnahme und werden sich selbstverständlich ändern.

### 🧬 Abstammung & Gateway

<table>
  <tr><th align="left">Projekt</th><th align="center">⭐</th><th align="left">Wie es Pusula inspiriert hat</th></tr>
  <tr><td nowrap><b><a href="https://github.com/decolua/9router">9router</a></b></td><td align="center">26,161</td><td>Das ursprüngliche Projekt, auf dem dieser Fork basiert — hier um multimodale APIs erweitert und vollständig in TypeScript neu geschrieben.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/router-for-me/CLIProxyAPI">CLIProxyAPI</a></b></td><td align="center">48,497</td><td>Die Go-Implementierung, die als Inspiration für diese JavaScript-/TypeScript-Portierung diente.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/BerriAI/litellm">LiteLLM</a></b></td><td align="center">57,100</td><td>Das KI-Gateway, dessen öffentlicher Preisdatenbestand unsere Synchronisierung zur Kostenverfolgung speist und dessen Modell zur Anbieter-Normalisierung unser Routing geprägt hat.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/miuuyy/codex-chatgpt-web">codex-chatgpt-web</a></b></td><td align="center">1,410</td><td>MIT-lizenzierter Quellcode, der für die integrierte Brücke von ChatGPT Web zu Codex Responses angepasst wurde, einschließlich Adaptern für Browsersitzungen, Antwortformatierung, Nutzung und Websuche.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/Alishahryar1/free-claude-code">free-claude-code</a></b></td><td align="center">48,112</td><td>Muster, die in die Stream-Wiederherstellung, Aliasse ohne Denkmodus, die ersatzweise Websuche, Sliding-Window-Limits, die Schwärzung von Protokolldaten und gehärtete Startabläufe portiert wurden.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/standardagents/composer-api">composer-api</a></b></td><td align="center">322</td><td>Muster von Cursor Composer für Werkzeugauswahl, Ausgabebeschränkungen und Werkzeugübermittlung, die für den nativen Cursor-Executor angepasst wurden.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ndycode/codex-multi-auth">codex-multi-auth</a></b></td><td align="center">457</td><td>Muster für Neuanmeldung und Refresh-Token-Rotation, die in die erneute Codex-OAuth-Authentifizierung portiert wurden.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ex-machina-co/opencode-anthropic-auth">opencode-anthropic-auth</a></b></td><td align="center">510</td><td>Claude-Code-kompatible Transformationsvorgaben und das Verhalten von Abrechnungs-Headern, die in Pusulas konfigurationsgesteuerter Brücke verallgemeinert wurden.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/520mmxx/grok2api-merged">grok2api-merged</a></b></td><td align="center">2</td><td>Seine Grok-Modellzuordnungen, der Fake-TypeError-Statsig-Generator, Anfrage- und Gerätevorgaben sowie der NDJSON-Antwortprozessor wurden in wesentlichem Umfang für Pusulas Grok-Web-Executor angepasst.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/TQZHR/grok2api">TQZHR/grok2api</a></b></td><td align="center">705</td><td>Die wichtigste transitive Codequelle hinter grok2api-merged; ihre Implementierungen für Modelle, Header, Nutzlasten, Statsig und Prozessoren bleiben in der Entwicklungslinie von Grok Web erhalten.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/chenyme/grok2api">chenyme/grok2api</a></b></td><td align="center">7,520</td><td>Der zugrunde liegende MIT-lizenzierte Quellcode für Grok-Nutzlast- und Gerätevorgaben, den Statsig-Generator und den über TQZHR und grok2api-merged übernommenen <code>result.response</code>-Prozessor.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/miuzhaii/grok2api-pro">grok2api-pro</a></b></td><td align="center">27</td><td>Eine transitive Quelle, die von grok2api-merged für dessen Proxy-Pool-Schicht genannt wird; Pusula bewahrt diesen Herkunftshinweis, beansprucht jedoch keine Portierung des Proxy-Pools in seinem klar abgegrenzten Grok-Web-Executor.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/CNFlyCat/GrokProxy">GrokProxy</a></b></td><td align="center">50</td><td>Sein Cookie-authentifizierter Grok-Proxy und sein Streaming-Muster mit <code>result.response.token</code> dienten als Grundlage für Pusulas Grok-Web-Transport.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lianying1716/GrokBridge">GrokBridge</a></b></td><td align="center">5</td><td>Bei der ursprünglichen Grok-Web-Implementierung wurde dessen HTTP-/Browser-Upstream-Design herangezogen; da sein direkter HTTP-Pfad von GrokProxy abgeleitet ist, wird keine eigenständige Codeportierung beansprucht.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/imjustprism/grok-web-api">grok-web-api</a></b></td><td align="center">14</td><td>Seine Rust-Schemas für <code>ChatOptions</code> und Antwortumschläge dienten als Grundlage für Pusulas TypeScript-Typen für Grok-Anfragen und Streaming-Antworten.</td></tr>
</table>

### 🗜️ Kontext- und Token-Komprimierung — Engines

<table>
  <tr><th align="left">Projekt</th><th align="center">⭐</th><th align="left">Wie es Pusula inspiriert hat</th></tr>
  <tr><td nowrap><b><a href="https://github.com/JuliusBrussee/caveman">Caveman</a></b></td><td align="center">100,538</td><td>Das virale „warum viele Token verwenden, wenn wenige Token reichen“-Projekt — seine Höhlenmenschen-Sprech-Philosophie bildet die Grundlage unseres Standardkomprimierungsmodus und von mehr als 30 Regeln zur Entfernung von Füllwörtern und zur Verdichtung.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/rtk-ai/rtk">RTK – Rust Token Killer</a></b></td><td align="center">77,185</td><td>Hochleistungsfähige Komprimierung von Befehlsausgaben — inspirierte unsere RTK-Engine, die JSON-Filter-DSL, die Wiederherstellung von Rohausgaben und die gestapelte RTK-→-Caveman-Pipeline.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/headroomlabs-ai/headroom">headroom</a></b></td><td align="center">67,310</td><td>Reversible Kontextkomprimierung (SmartCrusher) — inspirierte unsere <code>headroom</code>-Engine und das <code>ccr</code>-Abrufmarkermuster.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/microsoft/LLMLingua">LLMLingua</a></b></td><td align="center">6,598</td><td>Forschung zur Prompt-Komprimierung (LLMLingua / LLMLingua-2) — inspirierte unsere asynchrone, codesichere und nach dem Fail-open-Prinzip arbeitende <code>llmlingua</code>-Engine.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/atjsh/llmlingua-2-js">llmlingua-2-js</a></b></td><td align="center">31</td><td>Der JS/ONNX-Port (MobileBERT / XLM-RoBERTa), der als Worker-Thread-Backend für unsere LLMLingua-Engine verwendet wird.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/leninejunior/troglodita">Troglodita</a></b></td><td align="center">40</td><td>PT-BR-Tokenkomprimierung — bildet die Grundlage unseres pt-BR-Sprachpakets: Reduzierung von Pleonasmen und Entfernung von Füllwörtern, abgestimmt auf die brasilianisch-portugiesische Grammatik.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/DietrichGebert/ponytail">ponytail</a></b></td><td align="center">108,957</td><td>Der virale „faule Senior-Entwickler“-YAGNI-Coder-Skill — inspirierte unseren <b>less-code</b>-Ausgabestil: Ausrichtung auf die kleinstmögliche funktionierende Änderung, die den _generierten_ Code reduziert (das Pendant auf der Ausgabeachse zu Cavemans knapper Prosa).</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ayghri/i-have-adhd">i-have-adhd</a></b></td><td align="center">23,526</td><td>Sein handlungsorientierter, ADHS-freundlicher Antwortstil wurde für Pusulas prägnanten Ausgabestil in fünf Sprachen adaptiert.</td></tr>
</table>

### 🧩 Kompakte Formate, Token-Forschung & codebewusste Werkzeuge

<table>
  <tr><th align="left">Projekt</th><th align="center">⭐</th><th align="left">Wie es Pusula inspiriert hat</th></tr>
  <tr><td nowrap><b><a href="https://github.com/toon-format/toon">TOON</a></b></td><td align="center">25,233</td><td>Token-Oriented Object Notation — sein spaltenorientiertes Modell aus Kopfzeile und Zeilen prägte unsere tabellarische Komprimierungsstufe.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/blackwell-systems/gcf">GCF – Graph Compact Format</a></b></td><td align="center">41</td><td>Sein kompaktes Graphformat und das generische Profildesign flossen in Pusulas tabellarische Komprimierung und das Headroom-Codec-Format ein.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/blackwell-systems/gcf-typescript">gcf-typescript</a></b></td><td align="center">4</td><td>Die MIT-TypeScript-Implementierung, die direkt eingebunden und als generischer Headroom-Profil-Codec erweitert wurde.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ooples/token-optimizer-mcp">token-optimizer-mcp</a></b></td><td align="center">494</td><td>Brotli/SQLite-Cache + sitzungsbezogene Kontextdeltas — inspirierte unsere <code>session-dedup</code>-Engine.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/Mibayy/token-savior">token-savior</a></b></td><td align="center">1,122</td><td>Komprimierung von Bash-Ausgaben + MCP-Profile — inspirierte unsere disziplinierte Abbruchstrategie bei der Komprimierung und die Reduzierung von MCP-Werkzeugmanifesten.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ppgranger/token-saver">token-saver</a></b></td><td align="center">138</td><td>Inhaltsabhängige Ausgabekomprimierung pro Dateityp mit fehlertoleranter Abbruchstrategie — bestätigte unsere typabhängige Weiterleitung und das Überspringen bei zu geringem Gewinn.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/alexgreensh/token-optimizer">token-optimizer</a></b></td><td align="center">1,951</td><td>„Finde die Geister-Token“ — sein Muster aus Auslagerung und wiederherstellbarem Handle prägte unsere Überlegungen zur CCR-Auslagerung.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/Shweta-Mishra-ai/tokenmizer">TokenMizer</a></b></td><td align="center">28</td><td>Eine Blaupause aus Sitzungsgraph und rundenübergreifender Zeilendeduplizierung, die unser session-dedup-Design prägte.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/jessefreitas/OmniCompress">OmniCompress</a></b></td><td align="center">3</td><td>Spaltenorientiertes JSON in Rust + inhaltsadressierter Abruf + nachrichtenübergreifende Deduplizierung — bestätigte das Design unserer <code>headroom</code>/<code>ccr</code>/<code>session-dedup</code>-Engines und die cache-stabile Invariante „die komprimierte Form ist positionsunabhängig“.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/atlassian-labs/mcp-compressor">mcp-compressor</a></b></td><td align="center">113</td><td>Komprimierung von MCP-Werkzeugschemata und -beschreibungen — floss in unsere Kardinalitätsreduktion von MCP-Werkzeugmanifesten ein.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/pdavis68/RepoMapper">RepoMapper</a></b></td><td align="center">197</td><td>Repository-Karten-Rangfolge im Aider-Stil — floss in unsere Erkundung von Repository-Karten und Abrufrangfolgen ein.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/mrsimpson/quiet-shell-mcp">quiet-shell-mcp</a></b></td><td align="center">4</td><td>Deklarative Reduzierung von Shell-Ausgaben über MCP — bestätigte unsere deklarative Komprimierung von Bash-Ausgaben.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/dsherret/ts-morph">ts-morph</a></b></td><td align="center">6,162</td><td>Toolkit für die TypeScript Compiler API — inspirierte unsere parserbasierte Entfernung von Kommentaren, bei der String-, Template- und Regex-Literale erhalten bleiben.</td></tr>
</table>

### 🧠 Speicher & RAG

<table>
  <tr><th align="left">Projekt</th><th align="center">⭐</th><th align="left">Wie es Pusula inspiriert hat</th></tr>
  <tr><td nowrap><b><a href="https://github.com/mem0ai/mem0">Mem0</a></b></td><td align="center">63,902</td><td>Universelle Speicherschicht — ihr Proxy-Modell als Schreib-/Lesegrenze prägte unsere Speicherarchitektur.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/letta-ai/letta">Letta (MemGPT)</a></b></td><td align="center">24,382</td><td>Zustandsbehaftete Agenten mit mehrstufigem Speicher — inspirierten unser mehrstufiges Modell für Context Control & Recovery (CCR).</td></tr>
  <tr><td nowrap><b><a href="https://github.com/onestardao/WFGY">WFGY</a></b></td><td align="center">1,781</td><td>Die ProblemMap-Taxonomie von 16 wiederkehrenden RAG-/LLM-Fehlermodi — das gemeinsame Vokabular in unserem Leitfaden zur Fehlerbehebung.</td></tr>
</table>

### 🛰️ Datenverkehrsanalyse, MITM & transparenter Proxy

<table>
  <tr><th align="left">Projekt</th><th align="center">⭐</th><th align="left">Wie es Pusula inspiriert hat</th></tr>
  <tr><td nowrap><b><a href="https://github.com/chouzz/llm-interceptor">llm-interceptor</a></b></td><td align="center">66</td><td>Die MITM-Überwachung/-Analyse des Datenverkehrs zwischen Programmierassistenten und LLMs floss in die frühen Anforderungen an den Traffic Inspector ein. Vier zuvor abgeleitete Module — SSE-Zusammenführung, Konversationsnormalisierung, Maskierung geheimer Daten und Header-Bereinigung — wurden durch unabhängige Clean-Room-Implementierungen ersetzt, die auf öffentlichen Protokollstandards basieren. Die beiden Oberflächen für Host-Passthrough (<code>passthrough.ts</code> und <code>_internal/bypass.cjs</code>) bleiben interne Pusula-Implementierungen, die unabhängig klassifiziert sind; sie wurden im Rahmen dieser Ersetzung nicht neu geschrieben.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/InterceptSuite/ProxyBridge">ProxyBridge</a></b></td><td align="center">5,995</td><td>Transparente, prozessbezogene Proxy-Weiterleitung — inspirierte unseren absturzsicheren MITM-Abbau, Socket-Leerlaufzeitüberschreitungen, die Prozesszuordnung über <code>/proc</code> und die TPROXY-Erfassung.</td></tr>
</table>

### 📚 Modelldaten, Observability & Benutzeroberfläche

<table>
  <tr><th align="left">Projekt</th><th align="center">⭐</th><th align="left">Wie es Pusula inspiriert hat</th></tr>
  <tr><td nowrap><b><a href="https://github.com/anomalyco/models.dev">models.dev</a></b></td><td align="center">6,555</td><td>Offene Datenbank mit Spezifikationen, Preisen und Fähigkeiten von KI-Modellen — wird nativ mit unserem Modellkatalog synchronisiert.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/xyflow/xyflow">React Flow / xyflow</a></b></td><td align="center">38,108</td><td>Die knotenbasierte Graphbibliothek, auf der unser Compression Studio und Combo/Routing Studio in Echtzeit basieren.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/langchain-ai/langgraph">LangGraph</a></b></td><td align="center">40,314</td><td>Die Live-Visualisierung von Workflow-Graphen in LangGraph Studio inspirierte die Echtzeit-Kaskadenansicht unserer Studios.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/langfuse/langfuse">Langfuse</a></b></td><td align="center">33,592</td><td>Sein Observability-Modell „Trace → Span → Generation“ prägte die Wasserfallansicht unseres Compression Studio.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/kiali/kiali">Kiali</a></b></td><td align="center">3,631</td><td>Observability für Istio-Service-Meshes — inspirierte unsere Circuit-Breaker-Badges und die visuelle Darstellung von Fehlerkanten im Routing/Combo Studio.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lobehub/lobe-icons">lobe-icons</a></b></td><td align="center">2,428</td><td>KI-/LLM-Markenlogos, die zur Darstellung der Anbieter-Symbole in unserem Dashboard dienen.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lipis/flag-icons">flag-icons</a></b></td><td align="center">12,354</td><td>Stellt die MIT-lizenzierten SVG-Flaggen bereit, die von der Sprachauswahl in der README verwendet werden.</td></tr>
</table>

### 🛡️ Sicherheit

<table>
  <tr><th align="left">Projekt</th><th align="center">⭐</th><th align="left">Wie es Pusula inspiriert hat</th></tr>
  <tr><td nowrap><b><a href="https://github.com/tldrsec/awesome-secure-defaults">awesome-secure-defaults</a></b></td><td align="center">721</td><td>Eine kuratierte Liste standardmäßig sicherer Bibliotheken, die unsere Sicherheitsentscheidungen leitet (Helmet.js, DOMPurify, ssrf-req-filter, safe-regex, Google Tink).</td></tr>
</table>

### 🧭 Ergänzende Werkzeuge

<table>
  <tr><th align="left">Projekt</th><th align="center">⭐</th><th align="left">Wie es Pusula inspiriert hat</th></tr>
  <tr><td nowrap><b><a href="https://github.com/BlockRunAI/ClawRouter">ClawRouter</a></b></td><td align="center">6,564</td><td>Inspirierte die Deduplizierung von Anfragen, einen kostenlosen Notfall-Fallback, austauschbare Auto-Combo-Strategien und die mehrsprachige Absichtsklassifizierung.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lbjlaq/Antigravity-Manager">Antigravity-Manager</a></b></td><td align="center">30,652</td><td>Seine kontobasierte Modellneuzuordnung, die Validierung ausführbarer Pfade und das Verhalten von Tarifbezeichnungen flossen in die Antigravity-Laufzeitumgebung von Pusula ein.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/jlcodes99/vscode-antigravity-cockpit">vscode-antigravity-cockpit</a></b></td><td align="center">4,817</td><td>Sein kompaktes Countdown-Format für das Zurücksetzen von Kontingenten inspirierte die entsprechende Anzeige von Anbieterlimits in Pusula.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/iOfficeAI/AionUi">AionUi</a></b></td><td align="center">32,230</td><td>Seine ACP-Integrationen inspirierten die automatische Erkennung installierter CLI-Agenten durch Pusula.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/steipete/CodexBar">CodexBar</a></b></td><td align="center">20,507</td><td>Identifizierte die Grok-Build-Kontingentschnittstelle; Pusula überprüfte und korrigierte anschließend das aktuelle Übertragungsformat unabhängig.</td></tr>
</table>

## 📄 Lizenz

MIT-Lizenz – Details finden Sie unter [LICENSE](../../../LICENSE).

---

<div align="center">

**[⬆ Zurück nach oben](#-pusula)** · Mit ❤️ für die Open-Source-KI-Community entwickelt.

<sub>Pusula · Node ≥22.22.2 · MIT-Lizenz · <a href="https://github.com/Ferhat-Yasinoglu/pusula">github.com/Ferhat-Yasinoglu/pusula</a></sub>

</div>
<!-- GitHub Discussions für Fragen und Antworten der Community aktiviert -->
