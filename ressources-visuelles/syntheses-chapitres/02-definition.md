# 🔍 Synthèse visuelle - Chapitre 2 : Définition des agents

## Architecture fonctionnelle d'un agent

```mermaid
graph TB
    subgraph "COMPOSANTS FONDAMENTAUX"
        A[Environnement] --> B[CAPTEURS]
        C[Humain] --> D[Interface]

        B --> E[Perception]
        D --> E
        E --> F[Prétraitement]
        F --> G[Mémoire Court-terme]
    end

    subgraph "TRAITEMENT INTELLIGENT"
        G --> H[Moteur Raisonnement]
        I[Règles Métier] --> H
        J[Modèle LLM] --> H
        K[Historique] --> H

        H --> L[Planification]
        L --> M[Prise de Décision]
    end

    subgraph "EXÉCUTION"
        M --> N[ACTIONNEURS]
        N --> O[APIs Externes]
        N --> P[Système Local]
        N --> Q[Interface Utilisateur]

        O --> R[Résultats]
        P --> R
        Q --> R
    end

    subgraph "APPRENTISSAGE"
        R --> S[Évaluation]
        S --> T[Feedback]
        T --> U[Mémoire Long-terme]
        U --> J
        U --> I
    end

    style G fill:#e1f5fe
    style M fill:#fff3e0
    style R fill:#e8f5e8
    style U fill:#f3e5f5
```

## Comparaison LLM vs Agent IA

| Dimension | Modèle de Langage (LLM) | Agent IA Complet |
|-----------|------------------------|------------------|
| **Fonction** | Génération de texte | Résolution de tâches |
| **Autonomie** | Aucune | Élevée |
| **Mémoire** | Contextuelle (session) | Persistante |
| **Actions** | Aucune | Multiples |
| **Apprentissage** | Statique | Continu |
| **Complexité** | Inférence | Système complet |

```mermaid
flowchart TD
    A[LLM] --> B[Génération de texte]
    A --> C[Compréhension contextuelle]
    A --> D[Réponses créatives]

    E[Agent IA] --> F[Perception continue]
    E --> G[Raisonnement]
    E --> H[Actions réelles]
    E --> I[Apprentissage]
    E --> J[Mémoire persistante]

    style A fill:#ffebee
    style E fill:#e8f5e8
```

## Les trois piliers fondamentaux

### 1. PERCEPTION

```
┌─────────────────────────────────────────┐
│              PERCEPTION                 │
├─────────────────────────────────────────┤
│  Sources de données :                   │
│  • Emails, messages, notifications      │
│  • Calendrier, tâches, rappels          │
│  • APIs externes (météo, actualités)    │
│  • Capteurs système (CPU, mémoire)      │
│  • Interface utilisateur                │
│                                         │
│  Traitement :                           │
│  • Filtrage et nettoyage                │
│  • Normalisation                        │
│  • Enrichissement contextuel            │
│  • Validation et vérification           │
└─────────────────────────────────────────┘
```

### 2. RAISONNEMENT

```
┌─────────────────────────────────────────┐
│             RAISONNEMENT                │
├─────────────────────────────────────────┤
│  Moteurs disponibles :                  │
│  • Règles métier prédéfinies             │
│  • Modèles de langage (LLM)              │
│  • Algorithmes spécialisés              │
│  • Raisonnement hybride                 │
│                                         │
│  Processus :                            │
│  • Analyse de situation                 │
│  • Évaluation des options               │
│  • Planification d'actions              │
│  • Prise de décision                    │
│  • Justification des choix              │
└─────────────────────────────────────────┘
```

### 3. ACTION

```
┌─────────────────────────────────────────┐
│                ACTION                   │
├─────────────────────────────────────────┤
│  Types d'actions :                      │
│  • Communication (emails, messages)      │
│  • Manipulation de fichiers             │
│  • Appels d'APIs                        │
│  • Contrôle d'interfaces                │
│  • Automatisation de workflows          │
│                                         │
│  Exécution :                            │
│  • Validation des permissions           │
│  • Gestion des erreurs                  │
│  • Logging et traçabilité               │
│  • Récupération d'échec                 │
└─────────────────────────────────────────┘
```

## Classification des agents par complexité

```mermaid
graph TD
    A[Niveau 1<br/>Agent Réactif Simple] --> B[Niveau 2<br/>Agent Réactif Avancé]
    B --> C[Niveau 3<br/>Agent Cognitif]
    C --> D[Niveau 4<br/>Agent Autonome]
    D --> E[Niveau 5<br/>Agent Collaboratif]

    A --> F[Chatbot basique<br/>Réponses fixes]
    B --> G[Assistant vocal<br/>Compréhension contextuelle]
    C --> H[Agent de recherche<br/>Planification basique]
    D --> I[Agent de gestion<br/>Prise de décision]
    E --> J[Système multi-agents<br/>Coordination complexe]

    style A fill:#ffebee
    style B fill:#fff3e0
    style C fill:#e1f5fe
    style D fill:#f3e5f5
    style E fill:#e8f5e8
```

## Flux de données complet

```mermaid
flowchart LR
    A[Données brutes] --> B[Capteurs]
    B --> C[Filtrage]
    C --> D[Transformation]
    D --> E[Validation]
    E --> F[Enrichissement]
    F --> G[Stockage temporaire]

    G --> H[Raisonnement]
    H --> I[Planification]
    I --> J[Prise de décision]
    J --> K[Exécution d'actions]
    K --> L[Résultats]

    L --> M[Évaluation]
    M --> N[Feedback]
    N --> O[Apprentissage]
    O --> P[Mémoire long-terme]

    P --> H

    style G fill:#e1f5fe
    style J fill:#fff3e0
    style L fill:#e8f5e8
```

## Matrice de classification par domaine

| Domaine | Complexité | Autonomie | Interaction | Exemple |
|---------|------------|-----------|-------------|---------|
| **Personnel** | Faible | Moyenne | Interface simple | Assistant agenda |
| **Professionnel** | Moyenne | Élevée | APIs multiples | Gestion CRM |
| **Recherche** | Élevée | Moyenne | Bases de données | Exploration web |
| **Créatif** | Moyenne | Élevée | Outils spécialisés | Génération contenu |
| **Analyse** | Élevée | Faible | Données massives | Business Intelligence |

```mermaid
radar
    title Capacités des agents par domaine
    section Personnel
        Autonomie 60
        Complexité 30
        Interaction 80
        Adaptabilité 70
    section Professionnel
        Autonomie 90
        Complexité 60
        Interaction 70
        Adaptabilité 80
    section Recherche
        Autonomie 50
        Complexité 90
        Interaction 60
        Adaptabilité 85
    section Créatif
        Autonomie 80
        Complexité 50
        Interaction 90
        Adaptabilité 75
    section Analyse
        Autonomie 40
        Complexité 95
        Interaction 50
        Adaptabilité 90
```

## Points clés à retenir

```
🎯 DÉFINITION
   Un agent IA = Système autonome avec
   perception + raisonnement + action

🔄 CYCLE FONDAMENTAL
   Perception → Raisonnement → Action
   (avec apprentissage continu)

📊 CLASSIFICATION
   5 niveaux : Réactif → Collaboratif
   5 domaines : Personnel → Analyse

🧠 DIFFÉRENCE LLM
   LLM = Composant de raisonnement
   Agent = Système complet autonome
```

---

*📚 Continuer vers [Chapitre 3](../syntheses-chapitres/03-boucle.md)*
