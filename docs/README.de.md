<h1 align="center">Awesome Moli</h1>

<p align="center">
  <a href="../README.md">English</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.ja.md">日本語</a> | <strong>Deutsch</strong> | <a href="README.fr.md">Français</a> | <a href="README.es.md">Español</a> | <a href="README.ko.md">한국어</a>
</p>

> [Moli](https://github.com/lexmount/moli) ist ein quelloffener Headless-Browser für KI-Agenten. Diese Liste stellt Projekte vor, die Moli nutzen, erweitern oder verteilen, darunter Werkzeuge zur Browserautomatisierung, Framework-Integrationen, Forks, Deployment-Lösungen und Entwicklungsbeispiele.

## Inhalt

- [Forks und Weiterentwicklungen](#forks-and-derivatives)
- [Test- und QA-Werkzeuge](#testing-and-qa-tools)
- [Browserautomatisierung und Workflows](#browser-automation-and-workflows)
- [MCP-Server](#mcp-servers)
- [Web-Rendering und Datenextraktion](#web-rendering-and-extraction)
- [Agenten-Frameworks und Arbeitsbereiche](#agent-frameworks-and-workspaces)
- [Paketierung und Deployment](#packaging-and-deployment)
- [Entwicklungsbeispiele und Evaluierungen](#development-examples-and-evaluations)

<a id="forks-and-derivatives"></a>

## Forks und Weiterentwicklungen

- **[Limo](https://github.com/Spxg/limo) - Führt JavaScript im Terminal mit allen Browser-Web-APIs von Moli aus.**
- [moli-stealth](https://github.com/Stravia-AI/moli-stealth) - Gibt Moli für HTTP- und WebSocket-Verbindungen ein Netzwerkprofil nach dem Vorbild von Chrome.
- [pilot](https://github.com/WSAdam/pilot) - Zeigt in einem Fenster live, wie ein Agent mit Playwright MCP im Web navigiert.

<a id="testing-and-qa"></a>
<a id="testing-and-qa-tools"></a>

## Test- und QA-Werkzeuge

- [CodeceptJS](https://github.com/codeceptjs/CodeceptJS) - Führt End-to-End-Tests mit einem experimentellen Moli-Backend aus.
- **[e2e](https://github.com/e2e-inc/e2e) - Testet Abläufe wie den Checkout in Moli mit Anweisungen in natürlicher Sprache und wiederholt geprüfte Aktionen ohne erneuten Modellaufruf.**
- [KMJ CodeBridge](https://github.com/kmjtechno/kmj-codebridge) - Kann mit Moli prüfen, ob sich Text aus vorgegebenen öffentlichen Testseiten extrahieren lässt.
- [mtw-e2e-runner](https://github.com/fastslack/mtw-e2e-runner) - Führt in JSON definierte End-to-End-Tests mit dem Treiber `moli` aus, der für Klicks und Screenshots `moli serve --layout` voraussetzt.
- [Taiko](https://docs.taiko.dev/experimental-features/#moli-support) - Zeigt anhand der experimentellen Unterstützung für eine lokale Moli-Instanz, wie sich eine Aufgabe hinzufügen und in der Liste überprüfen lässt.

<a id="browser-tools-and-mcp"></a>
<a id="browser-automation-and-workflows"></a>

## Browserautomatisierung und Workflows

- [Browser Bridge for Muse](https://github.com/rehantheorylab-pixel/browser-bridge-for-muse) - Bietet Muse den lokalen Moli-Browser als Option für die Playwright-Automatisierung.
- [chatctl](https://github.com/ironpark/toolz/tree/main/cli/chatctl) - Nutzt deine Chrome-Anmeldung, um mit Moli Chatverläufe im Terminal zu lesen.
- [chrome-use](https://github.com/leeguooooo/chrome-use/blob/v1.5.297/README.md?plain=1#L326) - Zeigt, wie man über `--cdp` einen separat gestarteten Moli-Server ansteuert, Formulare ausfüllt, Elemente anklickt und Screenshots erstellt.
- [Delta Browser](https://github.com/DevAnimecx/deltabrowser) - Führt MCP-Browsersitzungen unter x86_64-Linux in isolierten Moli-Prozessen aus.
- **[dsh-moli](https://github.com/27painter/dsh-moli) - Bietet Browserwerkzeuge für DeepSeek Harness, Codex und OpenCode auf Basis der separat installierten Moli-Engine.**
- [Huginn](https://github.com/huginn/huginn/wiki/Browser-Emulation-using-Moli) - Zeigt, wie ein lokales Skript das von Moli gerenderte HTML an Huginn übergibt, damit die Fahrplanüberwachung nur bei Änderungen Ereignisse erzeugt.
- [Moli Job Apply](https://github.com/mcaupybugs/claude-job-apply-skill-moli) - Dieser experimentelle Assistent füllt Bewerbungsformulare aus und fragt vor dem Absenden nach.
- [Navigera](https://andrey-usa.github.io/navigera/concepts/obscura-moli.html) - Die experimentelle Option `--engine moli` aktiviert ab Moli 1.1.28 automatisch das Echtzeitlayout.
- [Puppeteer Sharp](https://www.puppeteersharp.com/docs/ConnectToMoli/) - Zeigt, wie eine C#-Anwendung eine lokale Moli-Instanz ansteuert, eine Bestellung bestätigt und den neuen Status prüft.

<a id="mcp-servers"></a>

## MCP-Server

- [sessfork](https://github.com/wasabihu/sessfork) - Überträgt die lokale Chrome-Anmeldung in den Hintergrundbrowser eines Agenten und bindet Moli optional über `sessfork-mcp` an, unter macOS und Linux per Pipe und unter Windows per lokalem WebSocket.

<a id="mcp-servers"></a>

## MCP-Server

MCP-Server, die Moli über das Protokoll bereitstellen, das Agenten bereits sprechen: Der Browser läuft lokal und wird direkt über seine DevTools-Pipe gesteuert, statt über einen Node.js-Wrapper.

- **[sessfork-mcp](https://github.com/wasabihu/sessfork/tree/main/rust/sessfork-mcp) - Der native MCP-Server in Rust aus dem oben genannten sessfork-Projekt: Er startet Moli und spricht direkt mit der remote-debugging-Pipe, ohne Node.js-Laufzeit.**

<a id="web-extraction-and-research"></a>
<a id="web-rendering-and-extraction"></a>

## Web-Rendering und Datenextraktion

- [888-url2md](https://github.com/tbdavid2019/888-url2md#3-docker-compose) - Wandelt URLs in Markdown oder JSON um und nutzt im Docker-Image für die unterstützte browsergestützte Textextraktion zuerst Moli und bei Bedarf Chrome.
- [A3S Search](https://github.com/A3S-Lab/Search) - Liest mit Moli Suchtreffer, deren Inhalte erst durch JavaScript sichtbar werden.
- [Brains](https://github.com/YuniqueUnic/brains) - Kann dynamische Webseiten mit Moli als Markdown-Notizen mit Versionsverlauf speichern.
- [Browser4](https://github.com/platonai/Browser4/blob/main/docs/browser-kernel-support.md) - Kann Moli lokal starten und pro Browserprozess jeweils eine Webseite abrufen und deren Inhalte extrahieren.
- **[CTI Expert](https://github.com/7onez/cti-expert) - Erfasst für die Bedrohungsanalyse mit Moli Webseiteninhalte, die JavaScript nachlädt. [Moli installieren (Abschnitt 4)](https://github.com/7onez/cti-expert/blob/main/scripts/platform-setup.md#4-fastest-path--run-the-bundled-installer-once)**
- [HEIS](https://github.com/u4399com-beep/heis) - Kann mit Moli dynamisch geladene Kapitel von Online-Romanen erfassen.
- [hermes-dev](https://github.com/Sucotasch/hermes-dev#4-deepseek-harness-bridge-agents-own-web-tooling) - `mfetch` liest Webseiten direkt mit Moli als Markdown und `render` nutzt Moli bei Bedarf zum Rendern, wobei beide auf HTTP zurückgreifen können.
- [Lens](https://github.com/bysages/lens) - Bietet eine HTTP-API für Webseiten-Screenshots mit Moli.
- [ModalPrism](https://github.com/MistLoom/ModalPrism) - Archiviert mit Moli gerenderte Webseiten, damit ihr Inhalt zum Erfassungszeitpunkt einsehbar bleibt.
- [Moli Web Research](https://github.com/assistifyai405/moli-webonderzoek) - Ein lokales MCP-Werkzeug in der Betaphase, das gespeicherte Webseiten-Snapshots vergleicht.
- [molisnap](https://github.com/7a6163/molisnap) - Rendert Single-Page-Apps vorab als HTML für Suchmaschinen-Crawler und KI-Bots.
- [PageSift](https://github.com/YOLOW92/pagesift) - Nutzt Moli als Fallback für iframe-Inhalte, die Lightpanda nicht erfasst.
- [Smart Tool](https://github.com/AllanSantos-DV/smart-tool-dist) - Greift für Coding-Agenten unter Windows auf Moli zurück, wenn eine HTTP-Anfrage den Seiteninhalt nicht liefert.
- [stvdy](https://github.com/jettapindika/stvdy) - Importiert Webseiten mit Moli als Lernmaterial, wenn Exa den Text nicht abrufen kann.
- [Vanilla](https://github.com/easylearnfromtw/vanilla) - Nach Isolierung des ausgehenden Netzwerkverkehrs lässt sich Moli für den Import öffentlicher Webseiten aktivieren.

<a id="agents-and-workspaces"></a>
<a id="agent-frameworks-and-workspaces"></a>

## Agenten-Frameworks und Arbeitsbereiche

- [A3S Code](https://github.com/A3S-Lab/Code) - Richtet für die Websuche von Coding-Agenten automatisch einen verifizierten Moli-Browser ein.
- [agent-fabric](https://github.com/BlueTeam-OU/agent-fabric/blob/main/docs/moli.md) - Verwaltet eine Gruppe von Programmieragenten, die Webseiten mit Moli als Markdown lesen.
- [agnostic-router-kit](https://github.com/adelvillar1/agnostic-router-kit) - Nutzt zuerst den lokalen Moli-Browser, wenn ein Workflow eine JavaScript-Seite lesen soll.
- [AION](https://github.com/JayCRL/AION) - Bereitet mit Moli gelesene dynamische Webseiten als Karten im Arbeitsbereich des Agenten auf.
- [dsh-qq-bot](https://github.com/arrow1031-dev/dsh-qq-bot) - Ein QQ-Bot, der verlinkte Seiten bei Bedarf mit lokalem Moli als Markdown liest.
- [Internkim](https://github.com/yeomyeonggeori/internkim) - Ermöglicht dem KI-Assistenten eines Teams, mit lokalem Moli öffentliche Webseiten zu besuchen.
- [Lumen](https://github.com/Andrea17982/Lumen) - Liefert ein gemeinsames Moli-Browserwerkzeug für Desktop-Agenten wie Claude Code und Codex mit.
- [mem0-omp](https://github.com/millianlmx/mem0-omp/blob/main/omp-harness/README.md#avec-portainer) - Ein selbst gehosteter Server für OMP-Programmieragenten, der Moli nur bei der Bereitstellung über Portainer zur Prüfung von Pull-Request-Vorschauen einsetzt.
- [Qianxun](https://github.com/imxood/qianxun) - Erkennt in der Desktop-Oberfläche für DeepSeek Harness die lokale Moli-Installation und ihre Version.
- [Relay](https://github.com/arcwright42/Relay) - Lässt Prompts auch dann absenden, wenn ein Seitenabruf mit Moli zu lange dauert.
- [SandVault](https://github.com/webcoyote/sandvault/blob/main/README-SV2.md#a-browser-in-the-sandbox) - In der Vorabversion der macOS-Sandbox `sv2` nutzen Agenten `moli` für Screenshots oder `moli-lite` zum Lesen von Webseiten ohne Layoutberechnung.
- [Wick](https://github.com/yogasw/wick) - Lässt Go-Agenten Webseiten bei Bedarf mit lokalem Moli als Markdown lesen.

<a id="deployment-and-packaging"></a>
<a id="packaging-and-deployment"></a>

## Paketierung und Deployment

Installationsrezepte und Deployment-Vorlagen aus der Community.

- [1Panel App](https://github.com/skingko/1panel_app/tree/localApps/apps/x-moli) - Ein Community-Paket für die Bereitstellung von Moli über 1Panel.
- [A3S CLI](https://github.com/A3S-Lab/CLI) - Liefert die zur Zielplattform passende Moli-Laufzeitumgebung mit den A3S-Kommandozeilenwerkzeugen aus.
- [Homebrew Moli](https://github.com/hoishing/homebrew-moli) - Ein Homebrew-Tap der Community, der Moli und die passenden offiziellen Agenten-Skills installiert.
- [Lattice](https://github.com/mytecor/lattice/tree/main/profiles/moli) - Hostet Moli auf NixOS und ermöglicht die Ferninspektion von Webseiten mit DevTools.
- [moli-snap](https://snapcraft.io/moli) - Inoffizielles Snap-Paket für Linux, das Moli mit Schriftarten für Screenshots und PDF-Dateien installiert.
- [orbsh/nixos](https://github.com/orbsh/nixos/blob/main/modules/system/units/moli.nix) - Legt Version und Prüfsumme von Moli für reproduzierbare NixOS-Installationen fest.
- [Railway Moli](https://railway.com/deploy/moli?referralCode=sLjDXb) - Stellt Moli auf Railway mit tokenbasiertem Fernzugriff auf den Browser bereit.

<a id="experimental-and-development-examples"></a>
<a id="development-examples-and-evaluations"></a>

## Entwicklungsbeispiele und Evaluierungen

Prototypen, Entwicklungsskripte und Evaluierungsberichte. Die genannten Testergebnisse stammen von den jeweiligen Autoren.

- [Aveli](https://github.com/pkmdev-sec/aveli) - Ein experimenteller Test prüft, ob der Browser-Agent eine Verbindung zum lokalen Moli aufbauen kann.
- [govio-map](https://github.com/chenxinma/govio-map) - Tippt mit Moli Zeichen in ein Einstellungsfeld und prüft, ob der Tastaturfokus erhalten bleibt.
- [Hydra Downloader](https://github.com/juanpimg/hydradownloader) - Prüft mit Moli, ob die Downloadseite bei verschiedenen Smartphone-Breiten über den Bildschirm hinausragt.
- [laravel-domains](https://github.com/yepbro/laravel-domains) - Vergleicht das Verhalten des Webcrawlers mit verschiedenen Moli-Versionen und mit Chromium.
- [llama.rs](https://github.com/yablokolabs/llama.rs) - Prüft mit Moli, ob die lokale WebAssembly-Chatdemo eine Frage beantwortet.
- [Master Maps](https://github.com/0bifthenelse/master-maps) - Führt End-to-End-Tests der 3D-Karte mit Moli aus und nutzt bei Bedarf das lokale Chromium.
- [Molifasi](https://github.com/A3S-Lab/Molifasi) - Ein Agenten-Prototyp, bei dem Apofasi die nächste Aktion auswählt und Moli sie im Browser ausführt.
- [ScopePay AI](https://github.com/yablokolabs/scopepay-ai) - Testet mit Moli, wie Käufer eine Zahlung in der PayPal-Sandbox freigeben.
- [SmartSpecPro](https://github.com/naibarn/SmartSpecPro) - Startet Moli ausschließlich für Linux-Abnahmetests ohne Root-Rechte.

## Mitwirken

Moli-Forks, Weiterentwicklungen und neue Einsatzmöglichkeiten sind willkommen. Wie du ein Projekt vorschlägst oder einen Eintrag verbesserst, steht in den [Beitragsrichtlinien](../CONTRIBUTING.md).

## Anmerkungen

Die erste Prüfung von öffentlichem Quellcode und Projektdokumentation fand am **2026-11-19** statt. Produktiveinsatz, Kundenbeziehungen und die unabhängige Bestätigung von Testergebnissen lagen außerhalb dieser Prüfung. Das [Prüfprotokoll](REVIEW.md) enthält Links zu den geprüften Versionen und den erfassten Belegen sowie Hinweise zu früheren Erwähnungen und nicht erreichbaren Repositories.
