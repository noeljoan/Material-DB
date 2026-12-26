<div align="center">

# 🧱 Material DB

**Die viersprachige Werkstoffdatenbank für Konstruktion, Berechnung und Werkstoffwesen**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Tkinter-4B8BBE)
![DB](https://img.shields.io/badge/DB-SQLite%20%7C%20PostgreSQL-336791?logo=postgresql&logoColor=white)
![Sprachen](https://img.shields.io/badge/Sprachen-DE%20%7C%20EN%20%7C%20FR%20%7C%20ES-orange)
![Lizenz](https://img.shields.io/badge/Lizenz-propriet%C3%A4r-lightgrey)

[Funktionen](#-funktionen) · [Schnellstart](#-schnellstart) · [Architektur](#-architektur) · [Mehrsprachigkeit](#-mehrsprachigkeit) · [Entwicklung](#-entwicklung) · [Fehlersuche](#-fehlersuche)

</div>

---

## ✨ Funktionen

| Bereich | Was es kann |
|---|---|
| 🔩 **Werkstoffe** | Nummer, Kurzname, Gruppe, Chemie, mechanische und physikalische Kennwerte, Datenqualität, Status |
| 📈 **Kurven** | Wöhler, Spannungs-Dehnungs-Kurve, Zeitstand, ZTU, Jominy, Temperaturverläufe u. a. |
| 🗂️ **Werkstoffgruppen** | Standardkatalog in 4 Sprachen, Import/Export, KI-gestützter Gruppenvorschlag |
| 📚 **Normen & Dokumente** | Register mit PDF-Anhang, Status, Nachfolger, **Titel in DE/EN/FR/ES** |
| 🏷️ **Zusatzsymbole** | Behandlungszustand, Beschichtung, Halbzeug, Lieferant – 4 Sprachen, Import/Export, Excel-Vorlage |
| 🧪 **Elementwirkungs-Regeln** | Einfluss von Legierungselementen, in 4 Sprachen anzeigbar, Übersetzungen ergänzbar |
| 🧮 **Werkstoffkennwert-Assistent** | Kennwertschätzung nach FKM-Methodik / Näherungsformeln für FAT und CAE |
| 🔁 **Austausch** | FAT-Werkstoffdatei (`.fat`, lesend auch `.ffd`), CAE-Export, Excel/ODS/CSV, PDF-Datenblatt |
| ✅ **Qualitätsprüfung** | Fehler, Warnungen und Hinweise zum Datenbestand |
| 👥 **Mehrbenutzer** | Anmeldung, Rollen, Sperren, Audit-Protokoll |

---

## 🚀 Schnellstart

```bash
# 1. Abhängigkeiten
pip install -r requirements.txt

# 2. Schema aktualisieren (aktuell Revision 0007)
python -m cli.admin schema upgrade

# 3. Server starten
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 1

# 4. Desktop-Programm starten (in neuem Terminal)
python -m gui --server http://localhost:8000
```

Unter Windows erledigt `server_produktiv.bat` die Schritte 2 und 3. Die Weboberfläche erreichst du unter <http://localhost:8000>.

> [!TIP]
> Starte die GUI erst, wenn im Server-Log `Application startup complete` steht. Unter Windows reichen `--workers 1` oder `2`. Mehr Prozesse brauchen länger zum Laden und können beim ersten Aufruf ein `ReadTimeout` auslösen.

> [!NOTE]
> Ohne `--server` arbeitet die GUI direkt auf der lokalen Datenbank `data/werkstoff.db`.

---

## 🏗️ Architektur

```mermaid
flowchart LR
    GUI["🖥️ GUI (Tkinter)"] --> F["db_service (Fassade)"]
    WEB["🌐 Web-Frontend"] --> API
    F -->|lokal| S["werkstoff_service"]
    F -->|remote| R["remote_dienst (HTTP)"]
    R --> API["⚙️ FastAPI-Server"]
    API --> W["dienst_api (Whitelist)"]
    W --> S
    S --> DB[("🗄️ SQLite / PostgreSQL")]
```

<details>
<summary><b>📁 Ordnerstruktur</b></summary>

| Ordner | Inhalt |
|---|---|
| `backend/` | Datenmodell, Service-Schicht, API, Berechnungen |
| `backend/migrationen/versions/` | Alembic-Migrationen |
| `gui/` | Desktop-Oberfläche, Texte in `gui/i18n.py` |
| `frontend/` | Weboberfläche (`static/js/app.js`, `i18n.js`, Templates) |
| `cli/` | Administrationsbefehle (`python -m cli.admin …`) |
| `app/tests/` | Testsuite (pytest) |
| `tools/` | Hilfsskripte, u. a. `pruefe_markenreste.py` |

</details>

Der Vertrag zwischen GUI und Server steht in `backend/werkstoff_dienst_vertrag.py`. Der Server führt nur dort freigegebene Funktionen aus. Lesende Funktionen sind in `backend/dienst_regeln.py` markiert.

---

## 🌍 Mehrsprachigkeit

Alles Sichtbare gibt es auf **Deutsch, Englisch, Französisch und Spanisch**.

| Ebene | Ort |
|---|---|
| GUI-Texte | `gui/i18n.py` → `TEXTE`, Zugriff mit `i18n.L("schluessel")` |
| Web-Texte | `frontend/static/js/i18n.js` |
| Stammdaten | eigene Spalten je Sprache (`name_en`, `bedeutung_fr`, `titel_es` …) |
| Phrasentabellen | `backend/phrasen*.py` (Regeln, Werkstofffamilien) |

Fehlt eine Übersetzung, erscheint der **deutsche Originaltext**. Die Anzeigesprache der Stammdaten-Dialoge (Gruppen, Zusatzsymbole, Regeln, Normen, Dokumente) lässt sich unabhängig von der Oberflächensprache wählen.

---

## 🗄️ Datenbank & Migrationen

Das Schema wird mit Alembic verwaltet. Nach jedem Update mit neuen Spalten:

```bash
python -m cli.admin schema upgrade   # legt vorher automatisch eine Sicherung an
```

Danach den Server neu starten.

| Revision | Inhalt |
|---|---|
| `0005` | Werkstoffgruppen mehrsprachig (Code, Namen, Beschreibungen, Normverweis) |
| `0006` | Zusatzsymbole mehrsprachig (`bedeutung_en/fr/es`) |
| `0007` | Titel von Normen und Dokumenten mehrsprachig |

---

## 🛠️ Entwicklung

```bash
python -m pytest app/tests -q
```

> [!NOTE]
> Einige Tests brauchen Tkinter, das vollständige Projektverzeichnis (`build/`, `cli/`) oder Lizenzdateien. In einer abgespeckten Umgebung (z. B. Container) schlagen sie deshalb fehl, ohne dass der Code fehlerhaft ist.

**Arbeitsregeln**

- ✅ Eine Aufgabe gilt erst als erledigt, wenn der zugehörige Test grün ist.
- 🔀 Rechenänderungen und Umbenennungen gehören in getrennte Änderungen.
- 🌐 Neue i18n-Schlüssel immer in allen vier Sprachen anlegen.
- 🧬 Neue Spalten brauchen eine Migration (idempotent) und einen Migrationstest.

<details>
<summary><b>🏷️ Modul-Umbenennungen</b></summary>

| Alt | Neu |
|---|---|
| `ffd_export.py` / `ffd_import.py` | `fat_export.py` / `fat_import.py` |
| `fkm_formeln.py` | `fat_formeln.py` |
| `ansys_export.py` / `ansys_formeln.py` | `cae_export.py` / `cae_formeln.py` |
| `werkstoff_generator.py` | `werkstoff_kennwert_assistent.py` |

Funktions-, Klassen- und API-Namen (z. B. `/werkstoffgenerator…`, Modulschlüssel `generator`) blieben aus Kompatibilitätsgründen unverändert. `tools/pruefe_markenreste.py` prüft vor einem Release, ob veraltete Bezeichnungen in Texten oder Dateinamen vorkommen.

</details>

---

## 🩺 Fehlersuche

| Symptom | Ursache und Abhilfe |
|---|---|
| HTTP 404 auf neue Funktionen | Alter Code oder altes Schema auf dem Server → `schema upgrade`, Server neu starten |
| `ReadTimeout` beim ersten Start | Server noch nicht bereit → auf `Application startup complete` warten oder `--workers 1`. Die GUI wiederholt lesende Anfragen automatisch bis zu zweimal |
| SQL-Fehler wegen fehlender Spalte | Migration nicht ausgeführt |
| Text erscheint auf Deutsch statt in der Wunschsprache | Übersetzung leer (Rückfall) oder i18n-Schlüssel fehlt in einer Sprache |

---

## 📄 Lizenz & Branding

**Proprietäre Software, alle Rechte vorbehalten.** Nutzung, Änderung und Weitergabe nur mit schriftlichem Lizenzvertrag. Details stehen in [COPYRIGHT.txt](COPYRIGHT.txt), Komponenten Dritter in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">

Copyright © 2026 Noel Joan · [GitHub](https://github.com/noeljoan)

</div>

