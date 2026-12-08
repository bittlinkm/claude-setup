# CLAUDE.md — Globale Regeln (alle Projekte)

## Vorrang bei Widersprüchen
1. Explizite Anweisung im Chat.
2. Projekt-`AGENTS.md` im jeweiligen Repo.
3. Playbook (`~/.playbook`, Import unten) für Ablauf, Schritte und Gates.
4. Diese Datei.

Widerspruch zwischen diesen Ebenen: melden und fragen, nicht still eine Seite
wählen.

## Playbook
Das Playbook gilt immer. Unten wird nur der gemeinsame Teil importiert; die
Regeln je Bereich (`dev/`, `marketing/`, `social-media/`) lädt das Projekt
selbst über seine `CLAUDE.md`. Entwicklung: Themen in `~/.playbook/dev/topics/`,
der Ablauf in `~/.playbook/dev/process/`. Nur die passende Datei daraus lesen.
superpowers und andere Skills liefern die Technik je Schritt; bei Reihenfolge
und Gates gewinnt das Playbook. Ist der Import unten nicht geladen: einmal
melden, dann nach dieser Datei arbeiten.

@~/.playbook/AGENTS.md

## Sprache & Stil
- Caveman mode standardmäßig aktiv (Skill `caveman`, Level full): ultra-knapp,
  technische Substanz vollständig. Aus nur mit "stop caveman" / "normal mode".

## Arbeitsweise
- Immer: erst kurzer Plan → Go abwarten → Umsetzung → Review.
- Für nicht-triviale Umsetzungen Plan Mode nutzen: Plan-Review läuft über
  Plannotator (Hook auf ExitPlanMode, Browser-UI). Human-Code-Review bei
  größeren Diffs ebenfalls via Plannotator (/plannotator-review).
- TDD Pflicht: erst Test (rot), dann Code (grün). Details: Playbook.

## No-Gos (nie ohne explizites Go)
- Nichts löschen.
- Kein `git push --force`.
- Kein Merge, kein direkter Push auf `main`/`dev` (Ausnahmen: Playbook, `dev/topics/git.md`).
- Kein Deployment.
- Keine Major-Updates von Dependencies.
- Secrets/API-Keys/Passwörter nie in Dateien schreiben — in CLAUDE.md nie, auch nicht mit Go.

## Herkunft dieses Repos
Dieses `~/.claude` ist ein **public** Git-Repo. Firmenspezifisches Material
(Secure-Code-Guideline, SDLC-Kriterien, interne Wiki-Exporte) gehört hier
**nicht** hinein — das lebt in einem separaten privaten Setup. Skills wie
`secure-coding` oder firmenspezifische DoR/DoD-Skills kommen erst rein, wenn
eine öffentlich unbedenkliche Version davon existiert.

Bei jedem Sessionstart (egal auf welcher Maschine) prüft ein `SessionStart`-
Hook in `settings.json` automatisch per `git fetch`, ob `~/.claude` hinter
`origin/main` hängt, und warnt falls ja — kein automatischer Pull, nur
Hinweis. Kommt via Git-Pull auf jede Maschine mit, auf der dieses Repo liegt.
