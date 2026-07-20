# 📊 Dashboard de Pilotage Académique & Performance Éducative

## 📖 Présentation du projet

Ce projet consiste à concevoir un tableau de bord interactif avec Power BI permettant de suivre et d'analyser la performance d'un établissement scolaire. Il s'adresse aux responsables pédagogiques, aux enseignants et à la direction. Le tableau de bord centralise les données des élèves, des enseignants et des cours afin de faciliter le suivi des indicateurs clés et d'améliorer la prise de décision.

L'objectif principal est de transformer des données brutes en informations exploitables grâce à des visualisations interactives et des indicateurs de performance (KPI).

---

# 🎯 Problématique

Les établissements scolaires disposent souvent de nombreuses données réparties dans plusieurs fichiers, ce qui rend leur exploitation difficile et limite la qualité du suivi pédagogique.

La solution proposée consiste à nettoyer, structurer et analyser ces données dans Power BI afin de fournir un tableau de bord interactif permettant d'identifier rapidement les performances, les difficultés et les axes d'amélioration.

---

# 🚀 Fonctionnalités principales

- Nettoyer et transformer les données avec Power Query.
- Construire un modèle de données en étoile.
- Calculer les KPI avec DAX.
- Suivre les performances des élèves.
- Analyser la charge de travail des enseignants.
- Visualiser les résultats des cours.
- Filtrer les données par année scolaire, niveau, matière, contrat et semestre.
- Identifier les élèves à risque.
- Générer des indicateurs de réussite et d'absentéisme.

---

# 🛠️ Technologies utilisées

| Technologie  | Utilisation                              |
| ------------ | ---------------------------------------- |
| Power BI     | Création du tableau de bord interactif  |
| Power Query  | Nettoyage et transformation des données |
| DAX          | Calcul des KPI et mesures                |
| Excel / CSV  | Source des données                      |
| Git & GitHub | Gestion des versions du projet           |

---

# 📂 Structure du projet

```
EduData_PBI/
│
├── Data/
│   ├── students.csv
│   ├── teachers.csv
│   └── courses.csv
│
├── Dashboard/
│   └── EduData.pbix
│
├── Images/
│   ├── dashboard1.png
│   ├── dashboard2.png
│   └── dashboard3.png
│
└── README.md
```

---

# ⚙️ Installation

## Prérequis

- Power BI Desktop
- Git
- Windows 10 ou supérieur

---

## Cloner le dépôt

```bash
git clone https://github.com/Ilham-Errady/EduData_PBI.git
```

---

## Accéder au dossier

```bash
cd EduData_PBI
```

---

## Ouvrir le projet

Ouvrir le fichier **EduData.pbix** avec **Power BI Desktop**.

Aucune installation supplémentaire n'est nécessaire.

---

# 📊 Tableau de bord

Le rapport est composé de trois pages principales.

## 📚 Vue Élèves

Cette page permet de suivre :

- Nombre total d'élèves
- Moyenne générale
- Taux de réussite
- Nombre total d'absences
- Élèves à risque
- Répartition par niveau scolaire

---

## 👨‍🏫 Vue Enseignants

Cette page permet de visualiser :

- Nombre d'enseignants
- Ancienneté moyenne
- Charge horaire
- Évaluation moyenne
- Répartition par matière
- Top 5 et Flop 5 enseignants

---

## 📖 Vue Cours

Cette page présente :

- Nombre total de cours
- Taux de réalisation
- Taux de réussite
- Évolution des notes
- Matières les plus performantes

---

# 📈 KPI utilisés

- Nombre total d'élèves
- Nombre d'enseignants
- Nombre de cours
- Moyenne générale
- Taux de réussite
- Nombre d'absences
- Ancienneté moyenne
- Charge horaire moyenne
- Taux de réalisation du programme

---

# 📷 Captures d'écran

## Accueil

```md
![Accueil](Images/dashboard1.png)
```

Cette vue présente les principaux indicateurs de performance.

---

## Analyse des élèves

```md
![Elèves](Images/dashboard2.png)
```

Cette page montre les performances des élèves ainsi que leur taux d'absentéisme.

---

## Analyse des enseignants

```md
![Enseignants](Images/dashboard3.png)
```

Cette vue permet d'analyser la charge de travail et les performances des enseignants.

---

# 👩‍💻 Contribution personnelle

J'ai réalisé l'intégralité du projet.

Mes principales contributions sont :

- Nettoyage et préparation des données avec Power Query.
- Conception du modèle en étoile.
- Création des relations entre les tables.
- Développement des mesures DAX.
- Création des tableaux de bord interactifs.
- Développement des filtres dynamiques.
- Analyse des résultats.
- Formulation des recommandations.

---

# ⚠️ Difficultés rencontrées

## Gestion des données manquantes

Certaines colonnes contenaient des valeurs nulles ou incohérentes.

J'ai utilisé Power Query pour nettoyer les données avant leur intégration dans Power BI.

Cette étape m'a permis de mieux comprendre l'importance de la qualité des données.

---

## Optimisation du modèle

Le modèle initial ralentissait certains calculs DAX.

J'ai adopté une modélisation en étoile afin d'améliorer les performances du rapport.

Cette expérience m'a permis de mieux comprendre les bonnes pratiques de modélisation dans Power BI.

---

# 💡 Améliorations possibles

Dans une prochaine version, je pourrais :

- Connecter le tableau de bord à une base SQL.
- Automatiser l'actualisation des données.
- Ajouter des prévisions à l'aide du Machine Learning.
- Publier le tableau de bord sur Power BI Service.
- Ajouter un système d'alertes automatiques.

Ces améliorations permettraient de rendre le tableau de bord encore plus performant et adapté à une utilisation en temps réel.
