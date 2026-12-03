# Ameli - Exploration des données de l’Assurance maladie

Projet universitaire réalisé en équipe. L’application permet de consulter des données agrégées de l’Assurance maladie à partir d’une base SQLite.

- Filtrer les effectifs de professions de santé par région et profession.
- Rechercher et trier les prescriptions dans un aperçu de 200 lignes au maximum.
- Comparer les montants des prescriptions par région et par année.

**Outils :** Python, Flask, SQLite, pandas et Matplotlib.

[Présentation du projet dans mon portfolio](https://ariles.pages.dev/#fiche-ameli)

## Aperçus du projet

Les vues ci-dessous utilisent la base complète du projet.

### Comparer les prescriptions entre régions

Afficher les montants des prescriptions pour une année. Ici, le graphique présente les totaux régionaux de 2023 pour l’ensemble des médecins, tous postes de prescription confondus. Dans l’application, choisir **2022** ou **2023** permet de comparer les deux années.

![Montants des prescriptions par région en 2023, en millions d’euros.](docs/prescriptions-regions-2023.png)

### Consulter les professions de santé d’une région

Choisir une région sur la carte, puis cocher les professions à afficher. Cet exemple présente les effectifs de trois professions en Île-de-France en 2023, selon leur mode d’exercice libéral.

![Sélection de professions de santé et tableau de leurs effectifs en Île-de-France en 2023.](docs/professions-region.jpg)

### Rechercher dans les prescriptions

Rechercher un mot dans l’aperçu de 200 lignes au maximum et trier les résultats par année. Ici, la recherche **Tarn** conserve les lignes du Tarn et du Tarn-et-Garonne présentes dans cet aperçu.

![Aperçu des prescriptions filtré sur le mot Tarn, avec les montants moyens et les postes de prescription.](docs/recherche-prescriptions.jpg)

## Télécharger et lancer

1. Installe [Python 3.14](https://www.python.org/downloads/) si besoin, en cochant **Add python.exe to PATH**.
2. [Télécharge le projet en ZIP](https://github.com/ArilesD/site-amelie/archive/refs/heads/main.zip), fais **Extraire tout**, puis ouvre le dossier extrait.
3. Double-clique sur **LANCER.cmd**.

Le premier lancement nécessite Internet pour installer les bibliothèques. Garde la fenêtre de lancement ouverte pendant l’utilisation et appuie sur **Entrée** dans cette fenêtre pour arrêter le projet.

La base est décompressée automatiquement au premier lancement. Le site s’ouvre sur le graphique régional : alterne entre **2022** et **2023** pour comparer les montants.

## Comprendre les fichiers

| Fichier ou dossier | Rôle |
| --- | --- |
| `LANCER.cmd` et `lancer.py` | Préparent et démarrent l’application. |
| `app.py` | Pages et filtres de l’application. |
| `model/` | Base de données et requêtes SQL. |
| `utils/graphiques.py` | Création des graphiques. |
| `templates/` et `static/` | Pages HTML et styles. |

Le [rapport universitaire](Rapport.pdf) et le [dépôt de conception de la base](https://github.com/ArilesD/database-amelie) présentent le travail de l’équipe.

Données : [Cnam - Data ameli](https://data.ameli.fr/), sous licence [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
