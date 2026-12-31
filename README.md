<div align="center">

# 🧱 Material DB

**The four-language materials database for design, analysis and materials engineering**

**English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md)

![Languages](https://img.shields.io/badge/Languages-DE%20%7C%20EN%20%7C%20FR%20%7C%20ES-orange)
![License](https://img.shields.io/badge/License-proprietary-lightgrey)

### 🌐 [Website: material-data-management.netlify.app](https://material-data-management.netlify.app)

</div>

---

## 💡 About

Material property data is often scattered across data sheets, spreadsheets and simulation files. Material DB brings it together in **one place**, with source, revision and approval status.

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
| 🔁 **Data exchange** | FAT material file (`.fat`, `.ffd` read-only), CAE export (ANSYS, Creo, SolidWorks, Abaqus, Nastran, LS-DYNA), SAP exchange package (CSV, add-on), Excel/ODS/CSV, PDF data sheet |
| ✅ **Quality check** | Errors, warnings and notes on the data set |
| 👥 **Multi-user** | Login, roles, record locks, audit log |

## 🎯 Highlights

- Desktop application and web interface
- Local use (SQLite) or server operation (PostgreSQL)
- Complete user interface in German, English, French and Spanish (English, French and Spanish from the Professional package)
- Approval workflow with revisions and audit log
- Four packages (Standard, Professional, Engineering, Enterprise) plus add-ons: not every function is part of every package, see [packages](https://material-data-management.netlify.app/#packages)

> [!IMPORTANT]
> **Note:** Estimated values do not replace measurements, standards or manufacturer data. Have them checked by an expert before using them in calculations.

## 🖼️ Screenshots

*All images show invented demo values. They are not standard values and not suitable for calculations. The screenshots show the German interface.*

### Material list and curves
![Main window with material list and stress-strain curve](docs/img/uebersicht.png)
*The stress-strain curve is an approximation from key values, not a measured curve.*

### Material comparison
![Bar chart of tensile and yield strength of four materials](docs/img/vergleich.png)

### Web interface
![Web interface with search and chemical composition of a material](docs/img/web.png)

### Review and release
![Release history with submission, review and approval](docs/img/freigabe.png)

### Material property assistant
<img src="docs/img/assistent.png" width="480" alt="Material property assistant with estimated values and notes">

---

## 👤 Background

Material DB is developed by **Noel Joan** and builds on more than 35 years of industrial experience, including over 15 years in engineering, materials data and SAP-related development. The application was designed and built in about 7 months.

## 📬 Availability

This repository presents the product and **contains no source code**. **Product presentations and live demos are available on request.** To arrange one, or for licensing enquiries, please get in touch by email or via the website.

✉️ Email: [materialdb@outlook.com](mailto:materialdb@outlook.com)

➡️ **[Request a demo on the website](https://material-data-management.netlify.app/#contact)**

## 📄 License

**Proprietary software, all rights reserved.** Use, modification and distribution only under a written licence agreement. See [COPYRIGHT.txt](COPYRIGHT.txt); third-party components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">

Copyright © 2026 Noel Joan

</div>
