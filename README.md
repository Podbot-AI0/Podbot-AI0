# Podbot-AI0

Private und interne Softwareprojekte – einheitlich strukturiert und versioniert.

## Struktur-Konventionen

- **Ein Repository pro Projekt**, Name in `kebab-case` (z. B. `stromnetz-dashboard`)
- Standardmäßig **privat**; öffentlich nur, wenn ausdrücklich gewünscht
- Neue Projekte entstehen aus [`project-template`](https://github.com/Podbot-AI0/project-template)
  (GitHub-Template-Repo) mit einheitlichem Grundgerüst
- Einheitliche Dateien: `README.md`, `CHANGELOG.md`, `LICENSE`, `CONTRIBUTING.md`,
  `SECURITY.md`, `.gitignore`, `.editorconfig`, `.env.example`
- Ordner: `src/`, `tests/`, `docs/`, `scripts/`
- CI über GitHub Actions, Branch-Konvention `feat/*`, `fix/*`, `docs/*`, `chore/*`,
  Commits nach Conventional Commits
- Niemals Secrets im Repository – Konfiguration über `.env` (Vorlage: `.env.example`)

## Projekte

| Projekt | Beschreibung | Sichtbarkeit |
|---------|--------------|--------------|
| [`podbot-launcher`](https://github.com/Podbot-AI0/podbot-launcher) | Desktop-Launcher: GitHub-Updates prüfen, installieren, aktualisieren, starten, deinstallieren (Linux & Windows) | privat |
| [`protonmail-desktop-app`](https://github.com/Podbot-AI0/protonmail-desktop-app) | Inoffizieller Desktop-Wrapper für die Proton-Mail-Web-App (Linux & Windows) | privat |
| [`stromnetz-dashboard`](https://github.com/Podbot-AI0/stromnetz-dashboard) | Live-Dashboard für das deutsche Stromnetz als eigenständige Desktop-App (Linux & Windows) | privat |
| [`project-template`](https://github.com/Podbot-AI0/project-template) | Standardvorlage für neue Repositories | privat |
| [`agent-access-bridge`](https://github.com/Podbot-AI0/agent-access-bridge) | LAN-only Host-App für zeitlich begrenzten, agentlosen Gerätezugriff über ADB (Android-Host, Debloat, Audit) | privat |
| [`agent-access-switch`](https://github.com/Podbot-AI0/agent-access-switch) | Kleiner Schalter für den SSH-Fernzugriff: zeigt Zugriff AN/AUS und schaltet ihn um (Linux & Windows) | privat |

---

# Podbot-AI0

Private and internal software projects – consistently structured and versioned.

## Structure conventions

- **One repository per project**, name in `kebab-case` (e.g. `stromnetz-dashboard`)
- **Private** by default; public only when explicitly desired
- New projects start from [`project-template`](https://github.com/Podbot-AI0/project-template)
  (GitHub template repo) with a uniform skeleton
- Standard files: `README.md`, `CHANGELOG.md`, `LICENSE`, `CONTRIBUTING.md`,
  `SECURITY.md`, `.gitignore`, `.editorconfig`, `.env.example`
- Folders: `src/`, `tests/`, `docs/`, `scripts/`
- CI via GitHub Actions, branch conventions `feat/*`, `fix/*`, `docs/*`, `chore/*`,
  commits following Conventional Commits
- Never store secrets in the repository – configuration via `.env` (template: `.env.example`)

## Projects

| Project | Description | Visibility |
|---------|-------------|------------|
| [`podbot-launcher`](https://github.com/Podbot-AI0/podbot-launcher) | Desktop launcher: check, install, update, launch and uninstall GitHub releases (Linux & Windows) | private |
| [`protonmail-desktop-app`](https://github.com/Podbot-AI0/protonmail-desktop-app) | Unofficial desktop wrapper for the Proton Mail web app (Linux & Windows) | private |
| [`stromnetz-dashboard`](https://github.com/Podbot-AI0/stromnetz-dashboard) | Live dashboard for the German power grid as a standalone desktop app (Linux & Windows) | private |
| [`project-template`](https://github.com/Podbot-AI0/project-template) | Standard template for new repositories | private |
| [`agent-access-bridge`](https://github.com/Podbot-AI0/agent-access-bridge) | LAN-only host app for time-boxed, agentless device access over ADB (Android host, debloat, audit) | private |
| [`agent-access-switch`](https://github.com/Podbot-AI0/agent-access-switch) | Small switch for SSH remote access: shows access ON/OFF and toggles it (Linux & Windows) | private |
