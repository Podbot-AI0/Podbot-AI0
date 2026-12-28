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
