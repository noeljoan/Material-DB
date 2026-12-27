<div align="center">

# 🧱 Material DB

**La base de données matériaux en quatre langues pour la conception, le calcul et la science des matériaux**

[English](README.md) · [Deutsch](README.de.md) · **Français** · [Español](README.es.md)

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Tkinter-4B8BBE)
![DB](https://img.shields.io/badge/DB-SQLite%20%7C%20PostgreSQL-336791?logo=postgresql&logoColor=white)
![Langues](https://img.shields.io/badge/Langues-DE%20%7C%20EN%20%7C%20FR%20%7C%20ES-orange)
![Licence](https://img.shields.io/badge/Licence-propriétaire-lightgrey)

[Fonctions](#features) · [Démarrage rapide](#quickstart) · [Architecture](#architecture) · [Multilinguisme](#languages) · [Développement](#development) · [Dépannage](#troubleshooting) · [Licence](#license)

</div>

---

<a id="features"></a>

## ✨ Fonctions

| Domaine | Possibilités |
|---|---|
| 🔩 **Matériaux** | Numéro, désignation, groupe, composition chimique, propriétés mécaniques et physiques, qualité des données, statut |
| 📈 **Courbes** | Wöhler, contrainte-déformation, fluage, TTT/TRC, Jominy, évolution en température, etc. |
| 🗂️ **Groupes de matériaux** | Catalogue standard en 4 langues, import/export, proposition de groupe assistée par IA |
| 📚 **Normes et documents** | Registre avec pièce jointe PDF, statut, successeur, **titres en DE/EN/FR/ES** |
| 🏷️ **Listes de codes** | État de traitement, revêtement, demi-produit, fournisseur : 4 langues, import/export, modèle Excel |
| 🧪 **Règles d'effet des éléments** | Influence des éléments d'alliage, affichage en 4 langues, traductions complétables |
| 🧮 **Assistant de propriétés** | Estimation des propriétés par formules d'approximation pour FAT et CAE |
| 🔁 **Échange de données** | Fichier matériau FAT (`.fat`, `.ffd` en lecture), export CAE, Excel/ODS/CSV, fiche technique PDF |
| ✅ **Contrôle qualité** | Erreurs, avertissements et remarques sur les données |
| 👥 **Multi-utilisateur** | Connexion, rôles, verrouillage, journal d'audit |

---

<a id="quickstart"></a>

## 🚀 Démarrage rapide

```bash
# 1. Installer les dépendances
pip install -r requirements.txt

# 2. Mettre à jour le schéma de la base
python -m cli.admin schema upgrade

# 3. Démarrer le serveur
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 1

# 4. Démarrer l'application de bureau (nouveau terminal)
python -m gui --server http://localhost:8000
```

Sous Windows, `server_produktiv.bat` exécute les étapes 2 et 3. L'interface web est disponible sur <http://localhost:8000>.

> [!TIP]
> Ne lancez l'application de bureau que lorsque le journal du serveur affiche `Application startup complete`. Sous Windows, `--workers 1` ou `2` suffit. Davantage de processus allongent le chargement et peuvent provoquer un `ReadTimeout` au premier appel.

> [!NOTE]
> Sans `--server`, l'application travaille directement sur la base locale `data/werkstoff.db`.

---

<a id="architecture"></a>

## 🏗️ Architecture

```mermaid
flowchart LR
    GUI["🖥️ GUI (Tkinter)"] --> F["db_service (façade)"]
    WEB["🌐 Web"] --> API
    F -->|local| S["werkstoff_service"]
    F -->|remote| R["remote_dienst (HTTP)"]
    R --> API["⚙️ FastAPI"]
    API --> W["dienst_api (Whitelist)"]
    W --> S
    S --> DB[("🗄️ SQLite / PostgreSQL")]
```

<details>
<summary><b>📁 Structure des dossiers</b></summary>

| Dossier | Contenu |
|---|---|
| `backend/` | Modèle de données, couche service, API, calculs |
| `backend/migrationen/versions/` | Migrations Alembic |
| `gui/` | Interface de bureau, textes dans `gui/i18n.py` |
| `frontend/` | Interface web (`static/js/app.js`, `i18n.js`, modèles) |
| `cli/` | Commandes d'administration (`python -m cli.admin …`) |
| `app/tests/` | Tests (pytest) |
| `tools/` | Scripts utilitaires, p. ex. `pruefe_markenreste.py` |

</details>

Le contrat entre l'application de bureau et le serveur est défini dans `backend/werkstoff_dienst_vertrag.py`. Le serveur n'exécute que les fonctions qui y sont autorisées. Les fonctions en lecture seule sont marquées dans `backend/dienst_regeln.py`.

---

<a id="languages"></a>

## 🌍 Multilinguisme

Tout ce qui est visible existe en **allemand, anglais, français et espagnol**.

| Niveau | Emplacement |
|---|---|
| Textes de bureau | `gui/i18n.py` → `TEXTE`, accès avec `i18n.L("cle")` |
| Textes web | `frontend/static/js/i18n.js` |
| Données de base | colonnes distinctes par langue (`name_en`, `bedeutung_fr`, `titel_es` …) |
| Tables de phrases | `backend/phrasen*.py` (règles, familles de matériaux) |

Si une traduction manque, le **texte original allemand** s'affiche. La langue des boîtes de dialogue des données de base (groupes, listes de codes, règles, normes, documents) se choisit indépendamment de la langue de l'interface.

---

## 🗄️ Base de données et migrations

Le schéma est géré avec Alembic. Après chaque mise à jour ajoutant des colonnes :

```bash
python -m cli.admin schema upgrade   # crée d'abord une sauvegarde automatique
```

Redémarrez ensuite le serveur.

| Révision | Contenu |
|---|---|
| `0005` | Groupes de matériaux multilingues (code, noms, descriptions, référence normative) |
| `0006` | Listes de codes multilingues (`bedeutung_en/fr/es`) |
| `0007` | Titres multilingues des normes et documents |

---

<a id="development"></a>

## 🛠️ Développement

```bash
python -m pytest app/tests -q
```

> [!NOTE]
> Certains tests nécessitent Tkinter, le répertoire complet du projet (`build/`, `cli/`) ou des fichiers de licence. Dans un environnement réduit (p. ex. un conteneur), ils échouent donc alors que le code est correct.

**Règles de travail**

- ✅ Une tâche n'est terminée que lorsque son test réussit.
- 🔀 Les modifications de calcul et les renommages font l'objet de changements séparés.
- 🌐 Toujours ajouter les nouvelles clés i18n dans les quatre langues.
- 🧬 Toute nouvelle colonne exige une migration idempotente et un test de migration.

---

<a id="troubleshooting"></a>

## 🩺 Dépannage

| Symptôme | Cause et solution |
|---|---|
| HTTP 404 sur de nouvelles fonctions | Ancien code ou ancien schéma sur le serveur → `schema upgrade`, redémarrer le serveur |
| `ReadTimeout` au premier démarrage | Serveur pas encore prêt → attendre `Application startup complete` ou utiliser `--workers 1`. L'application répète automatiquement les lectures jusqu'à deux fois |
| Erreur SQL : colonne manquante | La migration n'a pas été exécutée |
| Texte en allemand au lieu de la langue choisie | Traduction vide (repli) ou clé i18n absente dans une langue |

---

<a id="license"></a>

## 📄 Licence et personnalisation

La vérification de licence et la personnalisation client (couleurs, logo, textes) sont gérées par `backend/lizenz*.py` et `backend/branding.py`. Sans licence ni configuration, l'apparence standard s'applique.

**Logiciel propriétaire, tous droits réservés.** Utilisation, modification et diffusion uniquement avec un contrat de licence écrit. Voir [COPYRIGHT.txt](COPYRIGHT.txt) ; les composants tiers figurent dans [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">

Copyright © 2026 Noel Joan · [GitHub](https://github.com/noeljoan)

</div>
