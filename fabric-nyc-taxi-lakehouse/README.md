---
tags: [dp700, formation, fabric, lab]
---
# Lakehouse médaillon des taxis de New York

> Ingestion, nettoyage et modélisation de millions de courses de taxis jaunes de New York dans une architecture médaillon (bronze, silver, gold) sur Microsoft Fabric, orchestrée par pipeline et déployée de Dev à Prod.

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-0d6b5c) ![DP-700](https://img.shields.io/badge/certification-DP--700-2f6fb5) ![Données](https://img.shields.io/badge/données-publiques-555)

Projet réalisé dans le cadre de ma préparation à la certification **Microsoft Certified : Fabric Data Engineer Associate (DP-700)**.
Les définitions des éléments Fabric de ce dépôt sont synchronisées par l'**intégration Git de Fabric** depuis l'espace de travail `DP700-Taxi`.

## Architecture

```mermaid
flowchart LR
  S["NYC TLC Parquet (HTTP)"] --> P["Pipeline PL_Ingestion_Taxi"]
  P --> B["LH_Bronze"]
  B --> N1["Notebook silver"] --> SV["LH_Silver"]
  SV --> N2["Notebook gold"] --> G["LH_Gold (étoile)"]
  G --> M["Modèle Direct Lake"]
```

## Ce que montre ce projet

| Technologie | |
|---|---|
| Lakehouse et Delta Lake | ✅ |
| PySpark et Spark SQL | ✅ |
| Pipelines (ForEach, Copy, Notebook, If, Fail) | ✅ |
| Structured Streaming | ✅ |
| Bibliothèque de variables | ✅ |
| Git + pipeline de déploiement | ✅ |
| Direct Lake | ✅ |

### Compétences DP-700 démontrées
- Chargements complets et incrémentiels
- Préparer les données pour un modèle dimensionnel
- Transformer avec PySpark et SQL
- Doublons, valeurs manquantes, données en retard
- Optimiser une table de lakehouse et Spark
- Orchestration : pipelines, paramètres, expressions dynamiques
- Contrôle de version et pipelines de déploiement
- Spark structured streaming et fenêtrage

## Contenu du dépôt

| Dossier / fichier | Contenu |
|---|---|
| `fabric/` | Définitions des éléments Fabric (`*.Notebook`, `*.DataPipeline`, `*.Lakehouse`…), synchronisées par l'intégration Git ; jamais les données ni les sorties des notebooks |
| `docs/captures/` | Captures d'écran des résultats (lignage, exécutions, tableaux de bord) |
| `CHECKLIST.md` | Progression étape par étape |

## Reproduire

1. Créer un espace de travail Fabric (capacité d'essai gratuite possible) et le connecter à une copie de ce dépôt : *Workspace settings › Git integration*, branche `main`, dossier Git `fabric`.
2. *Source control › Update all* pour créer les éléments.
3. Suivre l'ordre indiqué dans `CHECKLIST.md` (les données publiques sont rechargées par les notebooks et pipelines).

## Sources de données
Données publiques uniquement : NYC TLC Trip Record Data, Vélib' Métropole (GBFS), Open-Meteo, éCO2mix (RTE), prix des carburants (data.economie.gouv.fr), AdventureWorksLT (échantillon Microsoft).

## Résultats
<!-- Ajoutez ici 2 ou 3 captures de docs/captures/ et un chiffre clé (ex. « 9 millions de courses chargées en 6 minutes ») -->

---
Auteur : *votre nom* · [LinkedIn](https://www.linkedin.com/) · Certification DP-700 : *en cours*
