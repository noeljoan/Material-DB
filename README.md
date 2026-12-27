<div align="center">

# 🧱 Material DB

**The four-language materials database for design, analysis and materials engineering**

**English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md)

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Tkinter-4B8BBE)
![DB](https://img.shields.io/badge/DB-SQLite%20%7C%20PostgreSQL-336791?logo=postgresql&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-DE%20%7C%20EN%20%7C%20FR%20%7C%20ES-orange)
![License](https://img.shields.io/badge/License-proprietary-lightgrey)

[Features](#features) · [Quick start](#quickstart) · [Architecture](#architecture) · [Languages](#languages) · [Development](#development) · [Troubleshooting](#troubleshooting) · [License](#license)

</div>

---

<a id="features"></a>

## ✨ Features

| Area | What it does |
|---|---|
| 🔩 **Materials** | Number, short name, group, chemistry, mechanical and physical properties, data quality, status |
| 📈 **Curves** | S-N (Wöhler), stress-strain, creep rupture, TTT/CCT, Jominy, temperature-dependent curves and more |
| 🗂️ **Material groups** | Standard catalogue in 4 languages, import/export, AI-assisted group suggestion |
| 📚 **Standards & documents** | Register with PDF attachment, status, successor, **titles in DE/EN/FR/ES** |
| 🏷️ **Code lists** | Treatment condition, coating, semi-finished product, supplier: 4 languages, import/export, Excel template |
| 🧪 **Element effect rules** | Influence of alloying elements, shown in 4 languages, translations can be added |
| 🧮 **Property assistant** | Property estimates from approximation formulas for FAT and CAE |
| 🔁 **Data exchange** | FAT material file (`.fat`, `.ffd` read-only), CAE export, Excel/ODS/CSV, PDF data sheet |
| ✅ **Quality check** | Errors, warnings and notes on the data set |
| 👥 **Multi-user** | Login, roles, record locks, audit log |

---

<a id="quickstart"></a>

## 🚀 Quick start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Update the database schema
python -m cli.admin schema upgrade

# 3. Start the server
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 1

# 4. Start the desktop client (new terminal)
python -m gui --server http://localhost:8000
```

On Windows, `server_produktiv.bat` runs steps 2 and 3. The web interface is available at <http://localhost:8000>.

> [!TIP]
> Start the desktop client only once the server log shows `Application startup complete`. On Windows, `--workers 1` or `2` is enough. More processes take longer to load and can cause a `ReadTimeout` on the first request.

> [!NOTE]
> Without `--server`, the desktop client works directly on the local database `data/werkstoff.db`.

---

<a id="architecture"></a>

## 🏗️ Architecture

```mermaid
flowchart LR
    GUI["🖥️ GUI (Tkinter)"] --> F["db_service (facade)"]
    WEB["🌐 Web"] --> API
    F -->|local| S["werkstoff_service"]
    F -->|remote| R["remote_dienst (HTTP)"]
    R --> API["⚙️ FastAPI"]
    API --> W["dienst_api (Whitelist)"]
    W --> S
    S --> DB[("🗄️ SQLite / PostgreSQL")]
```

<details>
<summary><b>📁 Folder structure</b></summary>

| Folder | Content |
|---|---|
| `backend/` | Data model, service layer, API, calculations |
| `backend/migrationen/versions/` | Alembic migrations |
| `gui/` | Desktop interface, texts in `gui/i18n.py` |
| `frontend/` | Web interface (`static/js/app.js`, `i18n.js`, templates) |
| `cli/` | Administration commands (`python -m cli.admin …`) |
| `app/tests/` | Test suite (pytest) |
| `tools/` | Helper scripts, e.g. `pruefe_markenreste.py` |

</details>

The contract between desktop client and server is defined in `backend/werkstoff_dienst_vertrag.py`. The server only executes functions released there. Read-only functions are marked in `backend/dienst_regeln.py`.

---

<a id="languages"></a>

## 🌍 Languages

Everything visible is available in **German, English, French and Spanish**.

| Layer | Location |
|---|---|
| Desktop texts | `gui/i18n.py` → `TEXTE`, accessed with `i18n.L("key")` |
| Web texts | `frontend/static/js/i18n.js` |
| Master data | separate columns per language (`name_en`, `bedeutung_fr`, `titel_es` …) |
| Phrase tables | `backend/phrasen*.py` (rules, material families) |

If a translation is missing, the **German original text** is shown. The display language of the master data dialogs (groups, code lists, rules, standards, documents) can be chosen independently of the interface language.

---

## 🗄️ Database & migrations

The schema is managed with Alembic. After every update that adds columns:

```bash
python -m cli.admin schema upgrade   # creates a backup automatically first
```

Then restart the server.

| Revision | Content |
|---|---|
| `0005` | Multilingual material groups (code, names, descriptions, standard reference) |
| `0006` | Multilingual code lists (`bedeutung_en/fr/es`) |
| `0007` | Multilingual titles of standards and documents |

---

<a id="development"></a>

## 🛠️ Development

```bash
python -m pytest app/tests -q
```

> [!NOTE]
> Some tests need Tkinter, the complete project directory (`build/`, `cli/`) or licence files. In a reduced environment (e.g. a container) they therefore fail even though the code is correct.

**Working rules**

- ✅ A task is done only when its test passes.
- 🔀 Calculation changes and renamings go into separate changes.
- 🌐 Always add new i18n keys in all four languages.
- 🧬 New columns need an idempotent migration and a migration test.

---

<a id="troubleshooting"></a>

## 🩺 Troubleshooting

| Symptom | Cause and remedy |
|---|---|
| HTTP 404 on new features | Old code or old schema on the server → `schema upgrade`, restart the server |
| `ReadTimeout` on first start | Server not ready yet → wait for `Application startup complete` or use `--workers 1`. The client retries read requests automatically up to twice |
| SQL error about a missing column | Migration has not been run |
| Text appears in German instead of the chosen language | Translation empty (fallback) or i18n key missing in one language |

---

<a id="license"></a>

## 📄 License & branding

Licence checking and customer branding (colours, logo, texts) are handled by `backend/lizenz*.py` and `backend/branding.py`. Without a licence or configuration, the default branding applies.

**Proprietary software, all rights reserved.** Use, modification and distribution only under a written licence agreement. See [COPYRIGHT.txt](COPYRIGHT.txt); third-party components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">

Copyright © 2026 Noel Joan · [GitHub](https://github.com/noeljoan)

</div>
