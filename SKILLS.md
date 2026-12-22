# Skills – Übersicht

Alle Skills in diesem Setup, nach Bereich sortiert.

**Spalte „Laden“:**

- **auto** – Claude sieht die Beschreibung und lädt den Skill selbst, wenn er passt. Kostet in jeder Session Kontext.
- **/name** – nur per Aufruf, zum Beispiel `/hyperframes`. Kostet nichts, bis du ihn aufrufst.

Umstellen: in `settings.json` unter `skillOverrides` den Skill mit `"user-invocable-only"` eintragen (nur `/name`) oder den Eintrag entfernen (auto). Skills mit `disable-model-invocation: true` in ihrer `SKILL.md` sind immer nur per Aufruf erreichbar. Wirkt ab der nächsten Session, prüfen mit `/context`.

Regel: Skills, die das Playbook nennt, bleiben auf auto. Neue Skills kommen standardmäßig auf `/name` (siehe `~/.playbook/dev/topics/stack.md`).

## Entwicklung

| Skill | Laden | Wofür |
|---|---|---|
| `context7-cli` | auto | Aktuelle Doku zu Libraries und Frameworks über `ctx7` |
| `dotnet-webapi` | auto | ASP.NET Core Web API: Endpoints, OpenAPI, Fehlerbehandlung |
| `ext-angular-webapp-conventions` | auto | Konventionen für das Angular-Template-Projekt |
| `ext-astro-webapp-conventions` | auto | Konventionen für Astro-Projekte mit Feature-Slices |
| `ext-web-tech-conventions` | auto | ESLint, Prettier, TypeScript, CSS-Namen, Projektstruktur |
| `ext-cloudflare-workers-deploy` | auto | Deployment als Cloudflare Worker über Workers Builds |
| `ext-dor-dod-check` | auto | Story, PR oder Release gegen DoR und DoD prüfen |
| `investigate-first` | auto | Unklare Fehler erst untersuchen, dann ändern |
| `lean-build` | auto | Features bauen ohne Überbau |
| `surgical-patch` | auto | Bugfix an der engsten Stelle, mit Regressionstest |
| `safe-refactor` | auto | Umbau ohne Verhaltensänderung |
| `migration` | /name | Umkehrbare Migrationen von Schema, Daten, API oder Dependencies |
| `security-audit-cloudflare` | auto | Security-Audit einer Codebase |
| `playwright-cli` | auto | Browser automatisieren, Webseiten testen |
| `grilling` | auto | Plan oder Idee hart hinterfragen |

## Design und Diagramme

| Skill | Laden | Wofür |
|---|---|---|
| `impeccable` | auto | Frontend entwerfen, überarbeiten, prüfen, animieren |
| `hallmark` | auto | Neue Seiten und Redesigns: Aufbau, Design-System, Linter `sloplint` |
| `ui-ux-pro-max` | auto | UI/UX-Wissen: Stile, Paletten, Fonts, Review eines Designs |
| `excalidraw-diagram` | auto | Diagramme als Excalidraw-Datei |

## Texte

| Skill | Laden | Wofür |
|---|---|---|
| `vermenschlichen` | auto | Deutsche Texte ohne typische KI-Muster |
| `prompt-master` | /name | Prompts für andere KI-Tools schreiben oder verbessern |

## Caveman (knappe Antworten, Token sparen)

| Skill | Laden | Wofür |
|---|---|---|
| `caveman` | auto | Knapper Antwortstil, standardmäßig an |
| `caveman-help` | /name | Kurzübersicht der Caveman-Befehle |
| `caveman-commit` | /name | Knappe Commit-Message |
| `caveman-review` | /name | Code-Review, eine Zeile je Fund |
| `caveman-compress` | /name | Datei wie `CLAUDE.md` in Caveman-Form verdichten |
| `caveman-stats` | /name | Token-Verbrauch der Session anzeigen |
| `caveman-explore` | /name | Repo durchsuchen, nur Fundstellen zurück |
| `cavecrew` | /name | Kleine Agents für Suche, Mini-Edits, Review |
| `caveman-learn` | /name | Token-Fresser finden und Config verschlanken |
| `caveman-setup` | /name | Repo an das Caveman-Cloud-Gateway anbinden |
| `caveman-discover` | /name | LLM-Workflows im Repo finden und benennen |
| `caveman-evidence-review` | /name | Caveman-Cloud-Auswertung lesen |
| `caveman-optimize` | /name | Optimierung aus Caveman-Report ableiten |
| `caveman-manage` | /name | Caveman-Experimente prüfen |

## Web-Recherche (Firecrawl)

| Skill | Laden | Wofür |
|---|---|---|
| `firecrawl` | auto | Einstieg für alles im Web: suchen, lesen, extrahieren |
| `firecrawl-search` | /name | Websuche mit Auszügen |
| `firecrawl-scrape` | /name | Eine bekannte Seite lesen |
| `firecrawl-map` | /name | URLs einer Website auflisten |
| `firecrawl-crawl` | /name | Viele Seiten einer Website auslesen |
| `firecrawl-download` | /name | Website lokal speichern |
| `firecrawl-interact` | /name | Im Browser klicken, Formulare, Login, Paging |
| `firecrawl-agent` | /name | Selbstständig navigieren und Daten sammeln |
| `firecrawl-parse` | /name | Lokale Datei (PDF, DOCX …) in Markdown umwandeln |
| `firecrawl-monitor` | /name | Webseiten auf Änderungen überwachen |
| `firecrawl-developer-index` | /name | Doku, Release Notes, Issues zu Libraries durchsuchen |
| `firecrawl-research-index` | /name | Wissenschaftliche Paper finden |

## Video (HyperFrames)

| Skill | Laden | Wofür |
|---|---|---|
| `hyperframes` | /name | Einstieg: Video aus HTML bauen und rendern |
| `hyperframes-core` | /name | Aufbau einer Komposition |
| `hyperframes-animation` | /name | Animation und Übergänge |
| `hyperframes-keyframes` | /name | Zoom, Kamerafahrt, Ken Burns |
| `hyperframes-audio` | /name | Ton mischen |
| `hyperframes-creative` | /name | Gestaltung, Farben, Typo, Sprechertext |
| `hyperframes-registry` | /name | Fertige Bausteine einbinden |
| `hyperframes-cli` | /name | CLI: anlegen, prüfen, rendern |
| `hyperframes-studio` | /name | Gemeinsam im Studio arbeiten |
| `general-video` | /name | Freie Videos ohne festen Ablauf |
| `style-sampling` | /name | Video in einem bewährten Stil |
| `reverse-any-video` | /name | Bestehendes Video als HyperFrames-Projekt nachbauen |
| `media-use` | /name | Musik, Sounds, Bilder, Stimme für ein Video |

## Marketing

| Skill | Laden | Wofür |
|---|---|---|
| `copywriting` | /name | Texte für Webseiten schreiben |
| `copy-editing` | /name | Bestehende Texte überarbeiten |
| `content-strategy` | /name | Themen und Content planen |
| `marketing-ideas` | /name | Marketing-Ideen sammeln |
| `social` | /name | Social-Media-Posts |
| `emails` | /name | E-Mail-Sequenzen, Newsletter-Abläufe |
| `cold-email` | /name | Kaltakquise per E-Mail |
| `community-marketing` | /name | Community aufbauen |
| `pricing` | /name | Preise und Pakete |
| `image` | /name | Bilder für Marketing erstellen |

## Sonstiges

| Skill | Laden | Wofür |
|---|---|---|
| `find-skills` | /name | Neue Skills finden und installieren |
| `handoff` | /name | Session als Übergabe-Dokument zusammenfassen |
| `teach` | /name | Thema im Workspace erklären lassen |
| `plannotator-annotate` | /name | Datei oder URL in Plannotator kommentieren |
| `plannotator-last` | /name | Letzte Antwort in Plannotator kommentieren |
| `plannotator-review` | /name | Code-Review in Plannotator |

## Aus Plugins

Diese kommen mit den Plugins in `settings.json` und laden standardmäßig auf auto.

- **superpowers:** `brainstorming`, `writing-plans`, `executing-plans`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `requesting-code-review`, `receiving-code-review`, `subagent-driven-development`, `dispatching-parallel-agents`, `using-git-worktrees`, `finishing-a-development-branch`, `writing-skills`, `diagnosing-superpowers`, `using-superpowers`
- **claude-md-management:** `claude-md-improver`, `revise-claude-md`
- **anthropic-skills (claude.ai):** `skill-creator`, `docx`, `pdf`, `pptx`, `xlsx` und weitere

Dazu kommen die eingebauten Befehle von Claude Code wie `/code-review`, `/simplify` oder `/init`. Die vollständige Liste zeigt `/skills`.
