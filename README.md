# Segmentation Clients E-commerce Olist - K-Means Clustering

## Contexte
Projet d'analyse de données sur le dataset public **Olist**,  
plateforme e-commerce brésilienne.  
Réalisé dans le cadre d'un exercice d'alternance à Bakeli School of Technology.

---

## Objectif
- Catégoriser les clients en segments homogènes
- Proposer une stratégie de ciblage pour augmenter les ventes

---

## Dataset
- **Source :** [Olist Brazilian E-Commerce — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Volume :** 95 823 commandes — 92 746 clients uniques
- **Tables utilisées :** orders, customers, payments, reviews

---

## Méthodologie

### 1. Nettoyage
- Jointure de 4 tables CSV en un seul dataframe
- Traitement des valeurs manquantes
- Capping des outliers au 99ème percentile

### 2. Feature Engineering — RFM
| Feature | Définition |
|--------|------------|
| Recency | Jours depuis le dernier achat |
| Frequency | Nombre de commandes |
| Monetary | Montant total dépensé |
| avg_review | Note moyenne client |

### 3. Normalisation
StandardScaler — mean=0, std=1

### 4. Clustering
- Méthode du coude (K=2 à 10) → **K=4 retenu**
- Algorithme : K-Means (init=k-means++, random_state=42)

---

## Résultats — 4 segments identifiés

| Segment | Recency | Monetary | Taille |
|---------|---------|----------|--------|
| Client fidèle VVIP | 220j | 294R$ | 3% |
| Gros acheteur dormant | 231j | 740R$ | 5% |
| Client ordinaire | 128j | 123R$ | 53% |
| Client perdu | 387j | 124R$ | 39% |

---

## Stratégie de ciblage

| Segment | Priorité | Action |
|---------|----------|--------|
| Client fidèle VVIP | 🔴 Maximum | Programme fidélité exclusif |
| Gros acheteur dormant | 🔴 Maximum | Réactivation campagne premium |
| Client ordinaire | 🟡 Moyenne | Relance email sous 30 jours |
| Client perdu | 🟢 Faible | Campagne légère ou archiver |

---

## Stack technique
![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0-lightgrey)
![Scikit-learn](https://img.shields.io/badge/ScikitLearn-1.3-orange)
![Colab](https://img.shields.io/badge/Google-Colab-yellow)

---

## Auteur
**[Aminata Diabaté]**  
En reconversion Data Analyse — orientée impact social et ONG  
[LinkedIn](https://www.linkedin.com/in/aminata-diabat%C3%A9-2a756b19a/])
