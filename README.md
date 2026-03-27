# Analyse-des-ventes-de-pizzas
# Pizza Sales Report Dashboard

## Overview
Ce projet consiste à concevoir un tableau de bord interactif sous **Power BI** pour analyser les ventes d’une chaîne de pizzerias.  
L’objectif est de transformer des données brutes en indicateurs visuels clairs afin d’aider à la prise de décision commerciale et opérationnelle.

Le dashboard permet notamment de :
- suivre le chiffre d’affaires global,
- analyser les commandes et les quantités vendues,
- identifier les périodes de forte activité,
- comparer les catégories, tailles et produits,
- repérer les meilleures et les moins bonnes pizzas.

---

## Business Context
Une chaîne de pizzerias souhaite mieux comprendre ses performances de vente afin d’optimiser ses opérations, suivre les tendances clients et améliorer sa stratégie commerciale.

Dans ce contexte, le département des ventes a besoin d’un outil visuel permettant de répondre rapidement à des questions clés comme :
- Quel est le chiffre d’affaires total ?
- Quelles pizzas performent le mieux ?
- Quels jours et quels mois sont les plus rentables ?
- Quelles catégories et tailles contribuent le plus aux ventes ?
- Quels produits sont les moins performants ?

---

## User Story
En tant que **data analyste** rattaché au département des ventes, je souhaite créer un **tableau de bord interactif des ventes de pizzas** afin de suivre les indicateurs de performance, analyser les tendances, comparer les produits et faciliter la prise de décision.

---

## Objectives
Les principaux objectifs du projet sont les suivants :

- Nettoyer et transformer les données avec **Power Query**
- Construire un modèle de données adapté à l’analyse
- Créer des mesures **DAX** pour les KPI principaux
- Développer un dashboard interactif, lisible et orienté métier
- Identifier les meilleures et les moins bonnes performances produit
- Analyser les jours, mois, catégories et tailles les plus importants

---

## Dataset
Le projet s’appuie sur le dataset **Pizza Sales**.

### Dataset characteristics
- **Nombre de lignes** : 48 620
- **Nombre de colonnes** : 12

### Main fields
Le dataset contient notamment les colonnes suivantes :
- `order_id`
- `order_date`
- `order_time`
- `pizza_name`
- `pizza_category`
- `pizza_size`
- `quantity`
- `unit_price`
- `total_price`

---

## Data Preparation
Le nettoyage et la transformation des données ont été réalisés dans **Power Query**.

### Étapes réalisées
- Vérification et correction des types de données
- Contrôle des valeurs nulles
- Vérification de la cohérence des colonnes
- Création de variables temporelles utiles à l’analyse :
  - jour,
  - mois,
  - année,
  - nom du jour,
  - nom du mois
- Préparation des données pour les mesures DAX et les visuels

---

## Data Modeling
Le modèle a été conçu pour faciliter l’analyse des ventes selon plusieurs dimensions :
- temps,
- produit,
- catégorie,
- taille,
- commandes.

Une logique analytique simple a été utilisée pour permettre :
- l’analyse globale des ventes,
- l’analyse par catégorie,
- l’analyse par taille,
- l’analyse par produit,
- l’analyse temporelle.

---

## Key KPIs
Le dashboard met en avant les indicateurs suivants :

- **Total Revenue** : 817.86K
- **Average Order Value** : 38.31
- **Total Pizzas Sold** : 49.57K
- **Total Orders** : 21.35K
- **Average Pizzas per Order** : 2.32

---

## Dashboard Pages

### 1. Sales Overview
Cette page offre une vue d’ensemble de la performance commerciale.

Elle permet de visualiser :
- les KPI globaux,
- le meilleur jour,
- le meilleur mois,
- la meilleure catégorie,
- la taille la plus performante,
- le nombre de commandes par jour,
- le nombre de commandes par mois,
- la répartition des ventes par catégorie,
- la répartition des ventes par taille,
- le volume vendu par catégorie.

### 2. Best & Worst Sellers
Cette page est dédiée à l’analyse détaillée des produits.

Elle permet d’identifier :
- les **Top 5 pizzas** par chiffre d’affaires,
- les **Top 5 pizzas** par quantité vendue,
- les **Top 5 pizzas** par nombre de commandes,
- les **Bottom 5 pizzas** selon ces mêmes indicateurs.

---

## Key Insights
L’analyse met en évidence plusieurs résultats importants :

- **Vendredi** est le jour le plus performant
- **Juillet** est le mois le plus performant
- La catégorie **Classic** est la meilleure catégorie
- La taille **L** est la plus performante
- **The Thai Chicken Pizza** génère le plus de revenus
- **The Classic Deluxe Pizza** domine en quantité et en nombre de commandes
- **The Brie Carre Pizza** fait partie des produits les moins performants

---

## Tools Used
- **Power BI**
- **Power Query**
- **DAX**

---

## Project Outcome
Ce projet a permis de construire un tableau de bord interactif capable de :
- centraliser les KPI essentiels,
- améliorer la lecture des performances commerciales,
- identifier rapidement les produits à forte et faible contribution,
- fournir une base solide pour des décisions orientées données.

---

## Limitations
Certaines limites doivent être prises en compte :

- le dataset couvre une période limitée,
- il ne contient pas d’identifiant client,
- il ne permet donc pas de calculer précisément :
  - le taux d’attrition client,
  - la rétention client,
  - une vraie croissance annuelle sur plusieurs années.

---

## Recommendations
À partir des résultats obtenus, plusieurs recommandations peuvent être formulées :

- renforcer les opérations sur les périodes les plus chargées, notamment le vendredi,
- capitaliser sur les produits les plus performants dans les actions marketing,
- revoir le positionnement ou la mise en avant des pizzas les moins performantes,
- approfondir l’analyse avec des données clients si l’objectif est de mesurer la fidélisation ou l’attrition.

---

## Conclusion
Le **Pizza Sales Report Dashboard** constitue une solution de pilotage efficace pour suivre les ventes, comparer les performances produits et détecter les tendances clés.  
Il illustre l’utilisation de **Power BI** pour transformer un dataset transactionnel en un outil de reporting clair, visuel et orienté décision.

