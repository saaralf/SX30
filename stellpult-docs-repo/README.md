# SX30 Stellpult Dokumentation (Export)

Dieses Verzeichnis enthält die bisherigen Projekt-Dokumente als Markdown-Dateien,
so dass du sie direkt in ein neues GitHub-Repository übernehmen kannst.

## Inhalt
- `ANFAENGERDOKU_SX30.md`
- `PROJECT_SUMMARY.md`

## Hinweis zur Repo-Erstellung
In dieser Umgebung ist kein GitHub-CLI (`gh`) installiert und es ist keine direkte
Repository-Erstellung über die API konfiguriert.

Du kannst dieses Verzeichnis aber in wenigen Schritten selbst nach GitHub pushen:

```bash
cd stellpult-docs-repo
git init
git add .
git commit -m "Initial documentation import"
git branch -M main
git remote add origin <DEIN_GITHUB_REPO_URL>
git push -u origin main
```

Optional kannst du das neue Repository z. B. `sx30-stellpult-docs` nennen.
