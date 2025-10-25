# 🧠 Synthèse visuelle - Chapitre 6 : Mémoire et apprentissage

## Architecture de la mémoire

```mermaid
graph TB
    subgraph "MÉMOIRE COURT-TERME"
        A[Buffer circulaire<br/>7±2 éléments] --> B[Attention<br/>Filtrage]
        B --> C[Conscience immédiate<br/>Traitement actif]
    end

    subgraph "MÉMOIRE LONG-TERME"
        C --> D[Encodage<br/>Transformation]
        D --> E[Stockage<br/>Persistance]

        F[Recherche] --> G[Récupération<br/>Extraction]
        G --> H[Base vectorielle<br/>Similarité sémantique]
        H --> I[Base relationnelle<br/>Requêtes SQL]
        I --> J[Base graphe<br/>Relations complexes]
    end

    subgraph "APPRENTISSAGE"
        K[Feedback<br/>Récompenses/Punitions] --> L[Renforcement<br/>Ajustement]
        L --> M[Métapprentissage<br/>Amélioration]
        M --> N[Optimisation<br/>Paramètres]
        N --> O[Performance<br/>Croissante]
    end

    E --> K
    O --> A

    style C fill:#e1f5fe
    style E fill:#e8f5e8
    style O fill:#f3e5f5
```

## Types d'apprentissage

| Méthode | Supervisé | Non-supervisé | Renforcement | Métapprentissage |
|---------|-----------|---------------|-------------|------------------|
| **Données** | Étiquetées | Brutes | Environnement | Modèles |
| **Objectif** | Prédiction | Découverte | Optimisation | Amélioration |
| **Exemple** | Classification | Clustering | Jeu | Auto-tuning |

```mermaid
pie title Répartition des méthodes d'apprentissage
    "Supervisé" : 40
    "Non-supervisé" : 25
    "Renforcement" : 20
    "Métapprentissage" : 15
```

## Points clés

```
🧠 DOUBLE MÉMOIRE
   Court-terme: Contexte immédiat (7±2 éléments)
   Long-terme: Connaissances durables (vectorielle/relationnelle)

📈 APPRENTISSAGE CONTINU
   Feedback, Renforcement, Métapprentissage
   Adaptation en temps réel

🔄 CYCLE D'AMÉLIORATION
   Auto-évaluation → Optimisation → Déploiement
   Performance croissante

🗂️ STOCKAGE HYBRIDE
   Vectoriel (similarité), Relationnel (précision), Graphe (relations)
   Optimisation selon les besoins
```

---

*📚 Continuer vers [Chapitre 7](../syntheses-chapitres/07-implementation.md)*
