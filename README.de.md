<div align="center">

# 🧱 Material DB

**Die viersprachige Werkstoffdatenbank für Konstruktion, Berechnung und Werkstoffwesen**

[English](README.md) · **Deutsch** · [Français](README.fr.md) · [Español](README.es.md)

![Sprachen](https://img.shields.io/badge/Sprachen-DE%20%7C%20EN%20%7C%20FR%20%7C%20ES-orange)
![Lizenz](https://img.shields.io/badge/Lizenz-proprietär-lightgrey)

### 🌐 [Webseite: material-data-management.netlify.app](https://material-data-management.netlify.app)

</div>

---

## 💡 Über Material DB

Werkstoffkennwerte liegen oft verstreut in Datenblättern, Excel-Listen und Simulationsdateien. Material DB führt sie an **einer Stelle** zusammen, mit Herkunft, Revision und Freigabestatus.

## ✨ Funktionen

| Bereich | Was es kann |
|---|---|
| 🔩 **Werkstoffe** | Nummer, Kurzname, Gruppe, Chemie, mechanische und physikalische Kennwerte, Datenqualität, Status |
| 📈 **Kurven** | Wöhler, Spannungs-Dehnung, Zeitstand, ZTU, Jominy, Temperaturverläufe u. a. |
| 🗂️ **Werkstoffgruppen** | Standardkatalog in 4 Sprachen, Import/Export, KI-gestützter Gruppenvorschlag |
| 📚 **Normen & Dokumente** | Register mit PDF-Anhang, Status, Nachfolger, **Titel in DE/EN/FR/ES** |
| 🏷️ **Zusatzsymbole** | Behandlungszustand, Beschichtung, Halbzeug, Lieferant: 4 Sprachen, Import/Export, Excel-Vorlage |
| 🧪 **Elementwirkungs-Regeln** | Einfluss von Legierungselementen, in 4 Sprachen anzeigbar, Übersetzungen ergänzbar |
| 🧮 **Werkstoffkennwert-Assistent** | Kennwertschätzung über Näherungsformeln für FAT und CAE |
| 🔁 **Austausch** | FAT-Werkstoffdatei (`.fat`, lesend auch `.ffd`), CAE-Export (ANSYS, Creo, SolidWorks, Abaqus, Nastran, LS-DYNA), SAP-Austauschpaket (CSV, Zusatzmodul), Excel/ODS/CSV, PDF-Datenblatt |
| ✅ **Qualitätsprüfung** | Fehler, Warnungen und Hinweise zum Datenbestand |
| 👥 **Mehrbenutzer** | Anmeldung, Rollen, Sperren, Audit-Protokoll |

## 🎯 Auf einen Blick

- Desktop-Programm und Weboberfläche
- Lokale Nutzung (SQLite) oder Serverbetrieb (PostgreSQL)
- Vollständige Oberfläche in Deutsch, Englisch, Französisch und Spanisch (Englisch, Französisch und Spanisch ab Paket Professional)
- Freigabe-Workflow mit Revisionen und Audit-Protokoll
- Vier Pakete (Standard, Professional, Engineering, Enterprise) und Zusatzmodule: nicht jede Funktion ist in jedem Paket enthalten, siehe [Pakete](https://material-data-management.netlify.app/#packages)

> [!IMPORTANT]
> **Hinweis:** Geschätzte Kennwerte ersetzen keine Messwerte, Normen oder Herstellerangaben. Lass sie vor der Verwendung in Berechnungen fachlich prüfen.

## 🖼️ Einblicke

*Alle Bilder zeigen frei erfundene Demo-Werte. Sie sind keine Normwerte und nicht für Berechnungen geeignet.*

### Werkstoffliste und Kurven
![Hauptfenster mit Werkstoffliste und Spannungs-Dehnungs-Kurve](docs/img/uebersicht.png)
*Die Spannungs-Dehnungs-Kurve ist eine Näherung aus Eckwerten, keine Messkurve.*

### Werkstoffvergleich
![Balkendiagramm mit Zugfestigkeit und Streckgrenze von vier Werkstoffen](docs/img/vergleich.png)

### Web-Oberfläche
![Weboberfläche mit Suche und chemischer Zusammensetzung eines Werkstoffs](docs/img/web.png)

### Prüfung und Freigabe
![Freigabe-Historie mit Einreichen, Prüfung und Freigabe](docs/img/freigabe.png)

### Werkstoffkennwert-Assistent
<img src="docs/img/assistent.png" width="480" alt="Werkstoffkennwert-Assistent mit geschätzten Kennwerten und Hinweisen">

---

## 👤 Hintergrund

Material DB wird von **Noel Joan** entwickelt und baut auf mehr als 35 Jahren Industrieerfahrung auf, davon über 15 Jahre in Engineering, Werkstoffdaten und SAP-naher Entwicklung. Die Anwendung wurde in rund 7 Monaten konzipiert und umgesetzt.

## 📬 Verfügbarkeit

Dieses Repository stellt das Produkt vor und **enthält keinen Programmcode**. **Gerne stelle ich Material DB in einer Präsentation oder Live-Demo vor.** Für Terminanfragen und Fragen zur Lizenzierung bitte per E-Mail oder über die Webseite Kontakt aufnehmen.

✉️ E-Mail: [materialdb@outlook.com](mailto:materialdb@outlook.com)

➡️ **[Demo auf der Webseite anfragen](https://material-data-management.netlify.app/#contact)**

## 📄 Lizenz

**Proprietäre Software, alle Rechte vorbehalten.** Nutzung, Änderung und Weitergabe nur mit schriftlichem Lizenzvertrag. Details stehen in [COPYRIGHT.txt](COPYRIGHT.txt), Komponenten Dritter in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">

Copyright © 2026 Noel Joan

</div>
