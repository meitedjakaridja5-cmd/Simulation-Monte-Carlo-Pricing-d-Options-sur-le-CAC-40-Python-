# Simulation Monte Carlo & Pricing d'Options : Analyse du CAC 40

## Présentation du Projet
Ce projet implémente un cadre d'analyse financière quantitative pour simuler les trajectoires de l'indice **CAC 40** et évaluer le prix d'**options d'achat européennes (Call)** via le modèle du **Mouvement Brownien Géométrique (MBG)**.

L'objectif est de fournir une analyse statistique robuste des risques de marché et des rendements potentiels sur un horizon d'un an, en utilisant des données de marché réelles.

## Stack Technique
* **Langage :** Python
* **Acquisition de Données :** API `yfinance` pour les données en temps réel du CAC 40.
* **Bibliothèques :** * `NumPy` : Opérations vectorisées pour les simulations stochastiques.
    * `Pandas` : Manipulation de données et calcul des rendements logarithmiques.
    * `Matplotlib` : Visualisation financière avancée.

## Méthodologie et Fonctionnalités Clés
1. **Traitement des Données :** Récupération des données récentes du CAC 40 (2024-2026).
2. **Estimation des Paramètres :** Calcul de la volatilité annualisée et du drift à partir des rendements historiques.
3. **Modélisation Stochastique :** Génération de **10 000 trajectoires** de prix via la discrétisation d'Euler-Maruyama.
4. **Analyse des Risques :** Calcul de la moyenne, de la médiane et détermination de l'**intervalle de confiance à 90%**.
5. **Pricing d'Options :** Évaluation d'une option Call européenne par intégration de Monte Carlo.

## Résultats Clés
* **Prix Initial ($S_0$) :** 8 032,09.
* **Prix Moyen Espéré :** ~8 322,97 (+3,62%).
* **Risque de Baisse (P5) :** Probabilité de 5% que l'indice tombe sous 6 509,50.
* **Distribution :** Confirmation d'une distribution **log-normale** des prix.

---

## À propos de l'auteur
**Djakaridja MEITE**
* **Étudiant Ingénieur à CY Tech** | Mathématiques Appliquées (Finance & Data Science).
* **Parcours :** CPGE PT* (Mathématiques et Physique intensives).
* **Objectif :** Recherche une **alternance de 24 mois** en **Finance de Marché / Gestion des Risques** à partir de septembre 2026.
