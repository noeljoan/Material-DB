# Third-Party Notices / Hinweise zu Drittsoftware

Diese Software enthält bzw. nutzt die folgenden Komponenten Dritter. Sie unterliegen jeweils ihren eigenen Lizenzen,
deren Volltexte im Ordner `THIRD_PARTY_LICENSES/` liegen. Die Lizenzen der Komponenten gelten nur für diese
Komponenten und nicht für die Werkstoffdatenbank selbst.

> Versionsstand laut Paketmetadaten der installierten Versionen. Reine Entwicklungswerkzeuge (`pytest`, `pluggy`, `iniconfig`, `pygments`, `pip`)
> sind nicht aufgeführt.

## 1. Direkte Abhängigkeiten (`requirements.txt`)

| Komponente | Version | Lizenz |
|---|---|---|
| FastAPI | 0.168.3 | MIT |
| Starlette | 1.10.0 | BSD-3-Clause |
| Uvicorn | 0.58.0 | BSD-3-Clause |
| Pydantic / pydantic-core | 2.14.4 / 2.50.5 | MIT |
| SQLAlchemy | 2.1.10 | MIT |
| Alembic | 1.20.1 | MIT |
| psycopg / psycopg-binary | 3.3.10 | **LGPL-3.0-only** (siehe Abschnitt 3) |
| ReportLab | 5.1.3 | BSD |
| pypdf | 7.4.1 | BSD-3-Clause |
| pdfplumber | 0.11.11 | MIT |
| PyJWT | 2.15.1 | MIT |
| requests | 2.34.2 | Apache-2.0 |
| matplotlib | 3.11.2 | Matplotlib-Lizenz (PSF-basiert) |
| NumPy | 2.5.5 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| SciPy | 1.18.1 | BSD |
| tksheet | 7.6.0 | MIT |
| tkinterdnd2 | 0.7.0 | MIT |
| cryptography | 51.0.1 | Apache-2.0 OR BSD-3-Clause |

## 2. Transitive Abhängigkeiten

| Komponente | Version | Lizenz |
|---|---|---|
| annotated-doc | 0.0.7 | MIT |
| annotated-types | 0.8.0 | MIT |
| anyio | 4.16.0 | MIT |
| **certifi** | 2026.11.20 | **MPL-2.0** (siehe Abschnitt 3) |
| cffi | 2.1.1 | MIT-0 |
| charset-normalizer | 3.5.3 | MIT |
| click | 8.5.1 | BSD-3-Clause |
| contourpy | 1.4.0 | BSD-3-Clause |
| cycler | 0.12.1 | BSD |
| fonttools | 4.69.1 | MIT |
| h11 | 0.16.0 | MIT |
| httptools | 0.9.0 | MIT |
| idna | 3.22 | BSD-3-Clause |
| kiwisolver | 1.5.1 | BSD |
| Mako | 1.4.3 | MIT |
| MarkupSafe | 3.0.4 | BSD-3-Clause |
| opentelemetry-api | 1.46.2 | Apache-2.0 |
| packaging | 26.4 | Apache-2.0 OR BSD-2-Clause |
| pdfminer.six | 20260107 | MIT |
| Pillow | 13.0.0 | MIT-CMU |
| pycparser | 3.12 | BSD-3-Clause |
| pyparsing | 3.3.4 | MIT |
| pypdfium2 | 5.15.2 | BSD-3-Clause, Apache-2.0 und Lizenzen enthaltener Bibliotheken (siehe `pypdfium2-…__LICENSES`, `…__BUILD_LICENSES`) |
| python-dateutil | 4.0.0 | BSD-3-Clause |
| python-dotenv | 1.2.4 | BSD-3-Clause |
| PyYAML | 6.0.5 | MIT |
| typing-inspection | 0.4.5 | MIT |
| typing_extensions | 4.16.0 | PSF-2.0 |
| tzdata | 2026.6 | Apache-2.0 |
| urllib3 | 2.8.1 | MIT |
| uvloop | 0.24.0 | MIT / Apache-2.0 |
| watchfiles | 1.3.0 | MIT |
| websockets | 17.4 | BSD-3-Clause |

## 3. Komponenten mit besonderen Hinweisen

**psycopg (LGPL-3.0).** Die Bibliothek wird unverändert als separates Paket per `pip` eingebunden und kann vom Kunden
durch eine andere Version ersetzt werden. Lizenztext und Quellcode-Hinweis: <https://www.psycopg.org>. Der Lizenztext
muss beiliegen; werden die Pakete in einem Installer/einer EXE zusammengepackt, sind die LGPL-Pflichten (Austauschbarkeit,
Quellcode-Angebot) gesondert zu prüfen.

**certifi (MPL-2.0).** Unverändert verwendet; Lizenztext liegt bei, Quellcode: <https://github.com/certifi/python-certifi>.

**pypdfium2.** Enthält PDFium und weitere Bibliotheken mit eigenen Lizenzen (Ordner `pypdfium2-…`).

## 4. Schriftarten

**DejaVu Sans** (Regular, Bold, Oblique), eingesetzt in `backend/fonts/` für die PDF-Datenblätter.
© Bitstream, Inc. (Bitstream Vera); Änderungen von DejaVu gemeinfrei; Glyphen aus Arev © Tavmjong Bah.
Vollständiger Lizenztext: `THIRD_PARTY_LICENSES/DejaVu-Fonts__LICENSE.txt`.

## 5. Marken

Alle genannten Produkt- und Firmennamen (z. B. ANSYS, Abaqus, SAP, Creo, SolidWorks, FKM, PostgreSQL) sind Marken
oder eingetragene Marken ihrer jeweiligen Inhaber. Die Nennung dient ausschließlich der Beschreibung von
Schnittstellen und Austauschformaten und bedeutet keine Zertifizierung, Freigabe oder Partnerschaft.
