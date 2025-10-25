# 🏗️ Synthèse visuelle - Chapitre 4 : Architecture interne

## Architecture complète d'un agent

```mermaid
graph TB
    subgraph "CAPTEURS & PERCEPTION"
        A[Données externes<br/>APIs, emails, fichiers] --> B[Pipeline de traitement]
        C[Interface utilisateur<br/>Commandes, interactions] --> B
        D[Système<br/>CPU, mémoire, logs] --> B

        B --> E[Filtrage & nettoyage]
        E --> F[Normalisation]
        F --> G[Validation]
        G --> H[Enrichissement]
        H --> I[Mémoire court-terme]
    end

    subgraph "MOTEURS DE RAISONNEMENT"
        I --> J[Moteur de règles]
        I --> K[Moteur LLM]
        I --> L[Moteur hybride]

        J --> M[Arbitre de décision]
        K --> M
        L --> M

        M --> N[Planificateur]
        N --> O[Prise de décision]
    end

    subgraph "ACTIONNEURS & EXÉCUTION"
        O --> P[Sélection d'outils]
        P --> Q[API externes]
        P --> R[Système local]
        P --> S[Interface utilisateur]

        Q --> T[Résultats externes]
        R --> U[Résultats système]
        S --> V[Résultats UI]
    end

    subgraph "APPRENTISSAGE & MÉMOIRE"
        T --> W[Évaluation]
        U --> W
        V --> W

        W --> X[Calcul récompense]
        X --> Y[Mise à jour modèles]
        Y --> Z[Mémoire long-terme]

        Z --> K
        Z --> J
    end

    style I fill:#e1f5fe
    style O fill:#fff3e0
    style W fill:#e8f5e8
    style Z fill:#f3e5f5
```

## Classification des capteurs

| Type | Source | Format | Fréquence | Complexité | Exemple |
|------|--------|--------|-----------|------------|---------|
| **Temps réel** | Capteurs IoT | Flux continu | Continue | Élevée | Température, position GPS |
| **Événementiel** | Webhooks | JSON | Irrégulier | Moyenne | Notifications push |
| **Planifié** | APIs REST | Structuré | Périodique | Faible | Données météo |
| **Demande** | Interface | Libre | À la demande | Variable | Requêtes utilisateur |

```mermaid
pie title Répartition des types de capteurs
    "Temps réel" : 20
    "Événementiel" : 35
    "Planifié" : 30
    "À la demande" : 15
```

## Moteurs de raisonnement comparés

### Règles vs LLM vs Hybride

```mermaid
radar
    title Comparaison des moteurs de raisonnement
    section Règles
        Rapidité 95
        Prédictibilité 90
        Flexibilité 20
        Complexité 30
    section LLM
        Rapidité 40
        Prédictibilité 50
        Flexibilité 95
        Complexité 90
    section Hybride
        Rapidité 75
        Prédictibilité 85
        Flexibilité 80
        Complexité 70
```

### Exemples d'utilisation

```
┌─────────────────────────────────────────────────────────────┐
│                  MOTEUR DE RÈGLES                           │
├─────────────────────────────────────────────────────────────┤
│  Règles métier simples et prévisibles                       │
│  ✅ Emails urgents → notification immédiate                 │
│  ✅ Performance CPU > 80% → alerte système                  │
│  ✅ Réunion dans 15min → préparer documents                 │
│  ❌ Situations complexes avec exceptions                    │
│  ❌ Contexte nuancé nécessitant compréhension              │
└─────────────────────────────────────────────────────────────┘
```

```
┌─────────────────────────────────────────────────────────────┐
│                   MOTEUR LLM                                │
├─────────────────────────────────────────────────────────────┤
│  Traitement du langage naturel et raisonnement contextuel   │
│  ✅ Analyse de sentiments dans les emails                   │
│  ✅ Génération de réponses personnalisées                   │
│  ✅ Compréhension de demandes complexes                     │
│  ❌ Coût élevé pour traitement                              │
│  ❌ Latence imprévisible                                    │
└─────────────────────────────────────────────────────────────┘
```

## Pipeline de traitement des données

```mermaid
flowchart TD
    A[Données brutes] --> B[Filtrage]
    B --> C[Validation]
    C --> D[Transformation]
    D --> E[Normalisation]
    E --> F[Enrichissement]
    F --> G[Stockage]

    B -.->|Rejet| H[Logs d'erreurs]
    C -.->|Invalide| H
    D -.->|Échec| H

    style A fill:#ffebee
    style G fill:#e8f5e8
    style H fill:#ffcdd2
```

### Étapes détaillées

| Étape | Fonction | Outils | Métriques |
|-------|----------|---------|-----------|
| **Filtrage** | Suppression du bruit | Regex, seuils | Taux de rejet |
| **Validation** | Vérification format | Schémas JSON | Taux de validité |
| **Transformation** | Conversion types | Parseurs | Taux de succès |
| **Normalisation** | Standardisation | Échelles, unités | Consistance |
| **Enrichissement** | Ajout contexte | APIs externes | Complétude |

## Système d'actions modulaire

```
┌─────────────────────────────────────────────────────────────┐
│                   ACTIONNEURS                               │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐        │
│  │    APIs     │ │   SYSTÈME   │ │   INTERFACE     │        │
│  │             │ │             │ │                 │        │
│  │ • REST      │ │ • Fichiers  │ │ • Clic souris   │        │
│  │ • GraphQL   │ │ • Processus │ │ • Saisie texte  │        │
│  │ • WebSocket │ │ • Base DD   │ │ • Navigation    │        │
│  │ • gRPC      │ │ • Réseau    │ │ • Raccourcis    │        │
│  └─────────────┘ └─────────────┘ └─────────────────┘        │
│         │              │                 │                  │
│         └──────────────┼─────────────────┴──────────────────┘
│                        │
│         ┌──────────────▼──────────────┐
│         │    VALIDATION & SÉCURITÉ   │
│         │                             │
│         │ • Permissions utilisateur   │
│         │ • Validation paramètres     │
│         │ • Gestion des erreurs       │
│         │ • Logging et audit          │
│         └─────────────────────────────┘
└─────────────────────────────────────────────────────────────┘
```

## Métriques d'architecture

### Performance par composant

```mermaid
graph TD
    A[Capteurs<br/>Temps: 15ms<br/>CPU: 10%] --> B[Perception<br/>Temps: 50ms<br/>CPU: 20%]
    B --> C[Raisonnement<br/>Temps: 200ms<br/>CPU: 60%]
    C --> D[Actions<br/>Temps: 100ms<br/>CPU: 30%]
    D --> E[Apprentissage<br/>Temps: 80ms<br/>CPU: 25%]

    style A fill:#e1f5fe
    style C fill:#fff3e0
    style D fill:#f3e5f5
```

### Consommation de ressources

| Composant | CPU moyen | Mémoire | Latence | Fiabilité |
|-----------|-----------|---------|---------|-----------|
| **Capteurs** | 15% | 50MB | 10ms | 99.9% |
| **Perception** | 25% | 100MB | 30ms | 99.5% |
| **Raisonnement** | 60% | 500MB | 200ms | 98% |
| **Actions** | 30% | 75MB | 50ms | 99.7% |
| **Apprentissage** | 40% | 200MB | 100ms | 99% |

## Patterns d'architecture

### Pattern observateur pour événements

```mermaid
sequenceDiagram
    participant S as Subject
    participant O1 as Observer 1
    participant O2 as Observer 2
    participant O3 as Observer 3

    S->>O1: notify(event)
    S->>O2: notify(event)
    S->>O3: notify(event)

    O1->>S: update(state)
    O2->>S: update(state)
    O3->>S: update(state)
```

### Pattern stratégie pour moteurs

```mermaid
classDiagram
    class ContexteAgent {
        +donnees: Dict
        +priorite: str
        +complexite: float
    }

    class MoteurRaisonnement {
        <<interface>>
        +raisonner(contexte): Decision
    }

    class MoteurRegles {
        +raisonner(contexte): Decision
    }

    class MoteurLLM {
        +raisonner(contexte): Decision
    }

    class MoteurHybride {
        +raisonner(contexte): Decision
    }

    MoteurRaisonnement <|.. MoteurRegles
    MoteurRaisonnement <|.. MoteurLLM
    MoteurRaisonnement <|.. MoteurHybride

    ContexteAgent --> MoteurRaisonnement
```

## Points clés à retenir

```
🏗️ ARCHITECTURE MODULAIRE
   Capteurs → Perception → Raisonnement → Actions
   Chaque composant spécialisé et remplaçable

📊 CLASSIFICATION CAPTEURS
   4 types : Temps réel, Événementiel, Planifié, Demande
   Choisir selon la nature des données

🧠 MOTEURS DE RAISONNEMENT
   3 approches : Règles, LLM, Hybride
   Sélection selon complexité et contraintes

⚙️ SYSTÈME D'ACTIONS
   3 catégories : APIs, Système, Interface
   Validation et sécurité obligatoires

📈 MÉTRIQUES CLÉS
   Performance, latence, fiabilité par composant
   Optimisation continue nécessaire
```

---

*📚 Continuer vers [Chapitre 5](../syntheses-chapitres/05-communication.md)*
