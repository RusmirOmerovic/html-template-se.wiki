# HTML-TEMPLATE-SE 🚀

Ein modernes HTML/CSS/JS Projekt-Template, das Entwicklern hilft, effiziente und wartbare Webanwendungen zu erstellen. Es bietet eine umfassende CI/CD-Pipeline, die Linting, Formatierung und Dokumentation automatisiert. Mit der Integration von Docker ermöglicht es eine einfache lokale Entwicklungsumgebung und eine nahtlose Bereitstellung.

Das Ziel dieses Projekts ist es, die Entwicklungszeit zu verkürzen und die Codequalität zu erhöhen. Durch die Verwendung von Tools wie ESLint, Stylelint und Prettier wird sichergestellt, dass der Code konsistent und fehlerfrei bleibt. Die automatische Generierung von Dokumentation mit OpenAI erleichtert es, die Projektinformationen aktuell zu halten.

## 📦 Features

- **Lint & Format**
  - HTML: `htmlhint`
  - CSS: `stylelint`
  - JS: `eslint`
  - Autoformat mit `prettier`
- **CI/CD**
  - Linting, Tests, Format-Checks
  - Automatische Doku-Generierung (README + Wiki)
- **Docker & Compose**
  - Lokaler Dev-Server
- **OpenAI Integration**
  - Automatische Dokumentation aus Code-Kommentaren

## ⚙️ Schnellstart

### Mit npm

1. Repository klonen:

   ```bash
   git clone https://github.com/<username>/html-template-se.git
   cd html-template-se
   ```

2. Abhängigkeiten installieren:

   ```bash
   npm install
   ```

3. Secrets setzen (siehe Installation).

### Mit Docker (optional)

1. Docker-Container starten:
   ```bash
   docker compose up --build
   ```

## 📥 Installation (macOS/Linux)

1. Repository klonen:

   ```bash
   git clone https://github.com/<username>/html-template-se.git
   cd html-template-se
   ```

2. Abhängigkeiten installieren:

   ```bash
   npm install
   ```

3. Secrets setzen:
   - `OPENAI_API_KEY` → Dein OpenAI API Key
   - `GITHUB_TOKEN` (Standard vorhanden)

Optional für Cross-Repo:

- `GH_PAT` → Personal Access Token mit `repo`-Rechten

## 📖 Nutzung

### npm Scripts

| Script              | Beschreibung                     |
| ------------------- | -------------------------------- |
| `npm run lint`      | Führt alle Lint-Checks aus.      |
| `npm run fmt`       | Formatiert den Code automatisch. |
| `npm run fmt:check` | Überprüft die Formatierung.      |

### Doku-Generierung manuell starten

```bash
gh workflow run docs.yml -f force_refresh=true
```

## 🔄 CI/CD

### Workflows

- **`ci.yml`**
  - Lint-Checks
  - Format-Checks
  - Optional Tests

- **`docs.yml`**
  - Trigger: Push auf `main` oder manuell
  - Generiert README via OpenAI
  - Baut Wiki aus Code-Kommentaren
  - Formatiert und pusht Änderungen
  - Erstellt PR bei README-Änderungen
  - Hard-Overwrite der Wiki-Seiten

- **`preview.yml`** (optional)
  - Preview-Doku für Feature-Branches

## 📂 Ordnerstruktur

| Verzeichnis          | Beschreibung                         |
| -------------------- | ------------------------------------ |
| `docs/`              | Wiki-Seiten                          |
| `scripts/`           | Skripte zur Dokumentationserstellung |
| `.github/workflows/` | CI/CD-Pipelines                      |
| `package.json`       | Projektabhängigkeiten                |
| `Dockerfile`         | Docker-Setup                         |
| `docker-compose.yml` | Docker-Compose Konfiguration         |

## 🛠️ Troubleshooting

1. **Fehler bei npm install**
   - **Lösung:** Stelle sicher, dass Node.js und npm korrekt installiert sind.

2. **Docker-Container startet nicht**
   - **Lösung:** Überprüfe die Docker-Installation und führe `docker-compose up --build` erneut aus.

3. **Linting-Fehler**
   - **Lösung:** Führe `npm run lint` aus und behebe die angegebenen Probleme.

4. **Dokumentation wird nicht generiert**
   - **Lösung:** Stelle sicher, dass der `OPENAI_API_KEY` korrekt gesetzt ist.

5. **CI/CD-Pipeline schlägt fehl**
   - **Lösung:** Überprüfe die Logs in GitHub Actions für spezifische Fehlermeldungen.

## 🤝 Contribution

Beiträge sind willkommen! Bitte erstelle einen Fork des Repositories, nimm deine Änderungen vor und reiche einen Pull-Request ein. Achte darauf, die Code-Qualität und die Dokumentation zu berücksichtigen.

## 📄 Lizenz

TODO: Lizenz ergänzen
