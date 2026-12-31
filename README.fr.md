<div align="center">

# 🧱 Material DB

**La base de données matériaux en quatre langues pour la conception, le calcul et la science des matériaux**

[English](README.md) · [Deutsch](README.de.md) · **Français** · [Español](README.es.md)

![Langues](https://img.shields.io/badge/Langues-DE%20%7C%20EN%20%7C%20FR%20%7C%20ES-orange)
![Licence](https://img.shields.io/badge/Licence-propriétaire-lightgrey)

### 🌐 [Site web: material-data-management.netlify.app](https://material-data-management.netlify.app)

</div>

---

## 💡 Présentation

Les propriétés des matériaux sont souvent dispersées entre fiches techniques, tableurs et fichiers de simulation. Material DB les réunit en **un seul endroit**, avec leur origine, leur révision et leur statut de validation.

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
| 🔁 **Échange de données** | Fichier matériau FAT (`.fat`, `.ffd` en lecture), export CAE (ANSYS, Creo, SolidWorks, Abaqus, Nastran, LS-DYNA), pack d’échange SAP (CSV, en option), Excel/ODS/CSV, fiche technique PDF |
| ✅ **Contrôle qualité** | Erreurs, avertissements et remarques sur les données |
| 👥 **Multi-utilisateur** | Connexion, rôles, verrouillage, journal d'audit |

## 🎯 En bref

- Application de bureau et interface web
- Utilisation locale (SQLite) ou en serveur (PostgreSQL)
- Interface complète en allemand, anglais, français et espagnol (anglais, français et espagnol à partir du pack Professional)
- Circuit de validation avec révisions et journal d'audit
- Quatre packs (Standard, Professional, Engineering, Enterprise) et modules en option : toutes les fonctions ne sont pas incluses dans chaque pack, voir les [packs](https://material-data-management.netlify.app/#packages)

> [!IMPORTANT]
> **Remarque:** Les valeurs estimées ne remplacent ni les mesures, ni les normes, ni les données des fabricants. Faites-les vérifier par un spécialiste avant de les utiliser dans des calculs.

## 🖼️ Aperçu

*Toutes les images montrent des valeurs de démonstration inventées. Ce ne sont pas des valeurs normatives et elles ne conviennent pas aux calculs. Les captures montrent l’interface allemande.*

### Liste des matériaux et courbes
![Fenêtre principale avec liste des matériaux et courbe contrainte-déformation](docs/img/uebersicht.png)
*La courbe contrainte-déformation est une approximation à partir de valeurs caractéristiques, et non une courbe mesurée.*

### Comparaison de matériaux
![Diagramme de la résistance à la traction et de la limite d’élasticité de quatre matériaux](docs/img/vergleich.png)

### Interface web
![Interface web avec recherche et composition chimique d’un matériau](docs/img/web.png)

### Vérification et validation
![Historique de validation avec soumission, vérification et approbation](docs/img/freigabe.png)

### Assistant de propriétés matériaux
<img src="docs/img/assistent.png" width="480" alt="Assistant de propriétés matériaux avec valeurs estimées et remarques">

---

## 👤 Contexte

Material DB est développé par **Noel Joan** et s'appuie sur plus de 35 ans d'expérience industrielle, dont plus de 15 ans dans l'ingénierie, les données matériaux et le développement lié à SAP. L'application a été conçue et réalisée en environ 7 mois.

## 📬 Disponibilité

Ce dépôt présente le produit et **ne contient aucun code source**. **Présentations et démonstrations en direct sont proposées sur demande.** Pour en convenir ou pour toute question de licence, veuillez nous contacter par e-mail ou via le site web.

✉️ E-mail: [materialdb@outlook.com](mailto:materialdb@outlook.com)

➡️ **[Demander une démonstration sur le site](https://material-data-management.netlify.app/#contact)**

## 📄 Licence

**Logiciel propriétaire, tous droits réservés.** Utilisation, modification et diffusion uniquement avec un contrat de licence écrit. Voir [COPYRIGHT.txt](COPYRIGHT.txt) ; les composants tiers figurent dans [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">

Copyright © 2026 Noel Joan

</div>
