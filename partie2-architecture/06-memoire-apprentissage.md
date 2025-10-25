# 🧠 Mémoire et apprentissage

## Mémoire court-terme et long-terme

La mémoire est l'organe vital de l'agent, lui permettant de maintenir le contexte, d'apprendre des expériences passées, et de s'adapter aux nouvelles situations.

### 1. Mémoire court-terme (STM - Short Term Memory)

**Fonction :** Maintien temporaire du contexte immédiat nécessaire au raisonnement actuel.

```python
class MemoireCourtTerme:
    def __init__(self, capacite_max=100):
        self.capacite = capacite_max
        self.contenu = []
        self.importance = {}  # Score d'importance de chaque élément

    def ajouter(self, information, importance=1.0):
        """Ajout d'une information avec gestion de la capacité"""
        element = {
            'id': str(uuid.uuid4()),
            'contenu': information,
            'timestamp': datetime.now(),
            'importance': importance,
            'acces_recents': 0
        }

        self.contenu.append(element)
        self.importance[element['id']] = importance

        # Gestion automatique de la capacité
        if len(self.contenu) > self.capacite:
            self.effacer_elements_moins_importants()

        return element['id']

    def recuperer(self, criteres=None):
        """Récupération contextuelle"""
        if not criteres:
            return [elem['contenu'] for elem in self.contenu]

        # Filtrage par critères
        resultats = []
        for elem in self.contenu:
            if self.correspond_criteres(elem, criteres):
                elem['acces_recents'] += 1
                resultats.append(elem['contenu'])

        return resultats

    def effacer_elements_moins_importants(self):
        """Algorithme de nettoyage intelligent"""
        # Tri par importance et récence
        self.contenu.sort(
            key=lambda x: (x['importance'] * 0.7 + x['acces_recents'] * 0.3),
            reverse=True
        )

        # Conservation des éléments les plus importants
        self.contenu = self.contenu[:self.capacite]
```

**Caractéristiques de la STM :**
- **Durée** : Quelques secondes à quelques minutes
- **Capacité** : Limitée (7 ± 2 éléments selon Miller)
- **Fonction** : Traitement du contexte immédiat
- **Format** : Données structurées, embeddings vectoriels

### 2. Mémoire long-terme (LTM - Long Term Memory)

**Fonction :** Stockage persistant des connaissances, expériences et apprentissages.

```python
class MemoireLongTerme:
    def __init__(self, stockage_type="vectoriel"):
        self.stockage = self.initialiser_stockage(stockage_type)
        self.indexation = IndexationSemantique()
        self.recherche = MoteurRecherche()

    def stocker_experience(self, experience):
        """Stockage d'une expérience avec métadonnées"""
        document = {
            'id': str(uuid.uuid4()),
            'experience': experience,
            'embedding': self.generer_embedding(experience),
            'metadonnees': {
                'timestamp': datetime.now(),
                'type': self.classifier_type(experience),
                'importance': self.calculer_importance(experience),
                'frequence': 1
            },
            'relations': self.extraire_relations(experience)
        }

        self.stockage.sauvegarder(document)
        self.indexation.indexer(document)
        return document['id']

    def rechercher_similaire(self, requete, limite=5):
        """Recherche sémantique d'expériences similaires"""
        embedding_requete = self.generer_embedding(requete)

        resultats = self.recherche.chercher_similaire(
            embedding_requete,
            limite=limite
        )

        # Mise à jour des fréquences d'accès
        for resultat in resultats:
            self.incrementer_frequence(resultat['id'])

        return resultats
```

**Types de stockage LTM :**
- **Base vectorielle** : Chroma, Pinecone, Weaviate
- **Base relationnelle** : PostgreSQL, MySQL
- **Base NoSQL** : MongoDB, Cassandra
- **Base graphe** : Neo4j, Amazon Neptune

## Adaptation, feedback et apprentissage par renforcement

Les agents n'apprennent pas seulement en stockant des informations : ils s'adaptent activement à travers différents mécanismes d'apprentissage.

### 1. Apprentissage par feedback

**Système de récompenses et punitions :**
```python
class ApprentissageFeedback:
    def __init__(self):
        self.historique_feedback = []
        self.politique_apprentissage = self.initialiser_politique()

    def recevoir_feedback(self, action, resultat, score):
        """Traitement du feedback utilisateur"""
        feedback = {
            'timestamp': datetime.now(),
            'action': action,
            'resultat': resultat,
            'score': score,  # -1 à 1
            'contexte': self.capturer_contexte()
        }

        self.historique_feedback.append(feedback)
        self.ajuster_politique(feedback)
        return self.generer_recommandation(feedback)

    def ajuster_politique(self, feedback):
        """Ajustement des paramètres d'après le feedback"""
        if feedback['score'] > 0.7:
            # Renforcement positif
            self.renforcer_patterns_similaires(feedback['action'])
        elif feedback['score'] < 0.3:
            # Correction nécessaire
            self.penaliser_patterns_similaires(feedback['action'])
        else:
            # Feedback neutre
            self.affiner_precision(feedback)

    def generer_recommandation(self, feedback):
        """Suggestion d'amélioration"""
        if feedback['score'] < 0.5:
            return {
                'type': 'correction',
                'suggestion': self.trouver_alternative(feedback),
                'explication': self.explainer.expliquer_erreur(feedback)
            }
        else:
            return {
                'type': 'confirmation',
                'message': "Action appropriée confirmée"
            }
```

### 2. Apprentissage par renforcement (RL)

**Framework de récompense pour l'autonomie :**
```python
class RenforcementApprentissage:
    def __init__(self, espace_actions, espace_etats):
        self.q_table = {}  # Q-learning table
        self.politique = self.initialiser_politique()
        self.gamma = 0.95  # Facteur d'actualisation
        self.alpha = 0.1   # Taux d'apprentissage
        self.epsilon = 0.1 # Exploration vs exploitation

    def choisir_action(self, etat):
        """Choix d'action selon la politique ε-greedy"""
        if random.random() < self.epsilon:
            # Exploration
            return random.choice(self.espace_actions)
        else:
            # Exploitation
            return self.meilleure_action_connue(etat)

    def apprendre(self, etat, action, recompense, nouvel_etat):
        """Mise à jour Q-table avec l'algorithme Q-learning"""
        etat_action = (etat, action)

        if etat_action not in self.q_table:
            self.q_table[etat_action] = 0

        # Q-learning update
        ancienne_valeur = self.q_table[etat_action]
        max_future = max([self.q_table.get((nouvel_etat, a), 0) for a in self.espace_actions])

        nouvelle_valeur = ancienne_valeur + self.alpha * (
            recompense + self.gamma * max_future - ancienne_valeur
        )

        self.q_table[etat_action] = nouvelle_valeur
        self.mettre_a_jour_politique()

    def definir_recompenses(self):
        """Définition des fonctions de récompense"""
        return {
            'tache_reussie': +10,
            'tache_partielle': +5,
            'erreur_critique': -10,
            'delai_depasse': -5,
            'ressources_economisees': +3,
            'utilisateur_satisfait': +8
        }
```

## Auto-amélioration et apprentissage continu

L'auto-amélioration représente le stade ultime de l'évolution des agents : la capacité à s'améliorer de manière autonome.

### 1. Métapprentissage

**L'agent qui apprend à apprendre :**
```python
class MetaApprentissage:
    def __init__(self):
        self.performance_history = []
        self.strategies_testees = []
        self.evaluation_metrics = self.definir_metrics()

    def evaluer_performance(self, periode):
        """Évaluation globale des performances"""
        donnees_periode = self.recuperer_donnees(periode)

        metrics = {}
        for metrique in self.evaluation_metrics:
            metrics[metrique] = self.calculer_metrique(metrique, donnees_periode)

        return self.analyser_tendances(metrics)

    def optimiser_hyperparametres(self):
        """Optimisation automatique des paramètres"""
        # Grid search intelligent
        espace_recherche = self.definir_espace_recherche()

        # Test des configurations
        resultats = self.tester_configurations(espace_recherche)

        # Sélection de la meilleure
        meilleure_config = self.selectionner_meilleure(resultats)

        # Déploiement progressif
        return self.deployer_configuration(meilleure_config)

    def adapter_strategie(self, changement_environnement):
        """Adaptation aux changements contextuels"""
        # Détection de changement
        changement_detecte = self.detecter_changement(changement_environnement)

        if changement_detecte:
            # Recherche de nouvelle stratégie
            nouvelles_strategies = self.generer_strategies_adaptatives()

            # Test et validation
            strategie_optimale = self.valider_strategies(nouvelles_strategies)

            # Transition en douceur
            return self.transition_strategie(strategie_optimale)

        return None
```

### 2. Amélioration continue

**Cycle d'auto-amélioration :**
```python
class CycleAmelioration:
    def __init__(self):
        self.cycle_actif = True
        self.intervalles = {
            'evaluation': timedelta(hours=1),
            'optimisation': timedelta(days=1),
            'restructuration': timedelta(weeks=1)
        }

    async def cycle_amelioration(self):
        """Boucle principale d'auto-amélioration"""
        while self.cycle_actif:
            # 1. Auto-évaluation
            performance = await self.auto_evaluation()

            # 2. Identification des axes d'amélioration
            axes_amelioration = self.identifier_axes(performance)

            # 3. Planification des améliorations
            plan = self.planifier_ameliorations(axes_amelioration)

            # 4. Exécution des améliorations
            resultats = await self.executer_plan(plan)

            # 5. Validation et intégration
            if self.valider_ameliorations(resultats):
                self.integrer_ameliorations(resultats)

            # Attente avant prochain cycle
            await asyncio.sleep(self.intervalles['evaluation'])

    async def auto_evaluation(self):
        """Évaluation automatique des performances"""
        metrics = {
            'precision': self.tester_precision(),
            'rapidite': self.tester_rapidite(),
            'robustesse': self.tester_robustesse(),
            'adaptabilite': self.tester_adaptabilite()
        }

        return self.calculer_score_global(metrics)
```

## Architecture de mémoire distribuée

**Figure 6.1 : Architecture complète de la mémoire**

```mermaid
graph TB
    subgraph "MÉMOIRE COURT-TERME"
        A[Entrées sensorielles] --> B[Buffer circulaire]
        B --> C[Attention]
        C --> D[Conscience immédiate]
    end

    subgraph "MÉMOIRE LONG-TERME"
        D --> E[Encodage]
        E --> F[Stockage persistant]

        G[Recherche] --> H[Récupération]
        H --> I[Base vectorielle]
        I --> J[Base relationnelle]
        J --> K[Base graphe]
    end

    subgraph "APPRENTISSAGE"
        L[Feedback] --> M[Renforcement]
        M --> N[Récompense]
        N --> O[Métapprentissage]
        O --> P[Auto-amélioration]
    end

    F --> L
    P --> A

    style D fill:#e1f5fe
    style F fill:#e8f5e8
    style P fill:#fff3e0
```

## Tableaux de classification des types de mémoire

### Classification par temporalité

| Type | Durée | Capacité | Fonction | Exemple |
|------|-------|----------|----------|---------|
| **Sensorielle** | 0.5-3s | Très élevée | Capture brute | Image rémanente |
| **Court-terme** | 20s-1min | 7±2 éléments | Traitement | Numéro de téléphone |
| **Long-terme** | Illimitée | Quasi-illimitée | Connaissances | Langue maternelle |
| **Procédurale** | Permanente | Automatique | Habitudes | Conduire |

### Classification des méthodes d'apprentissage

| Méthode | Supervisé | Non-supervisé | Renforcement | Métapprentissage |
|---------|-----------|---------------|-------------|------------------|
| **Feedback** | ❌ | ❌ | ✅ | ✅ |
| **Données** | ✅ | ✅ | ❌ | ✅ |
| **Environnement** | ❌ | ❌ | ✅ | ✅ |
| **Auto-analyse** | ❌ | ❌ | ❌ | ✅ |

## Gestion de l'oubli et de la consolidation

**Mécanismes de maintenance de la mémoire :**
```python
class GestionMemoire:
    def __init__(self):
        self.seuils = {
            'importance_min': 0.3,
            'frequence_min': 0.1,
            'recence_max': timedelta(days=30)
        }

    def consolider_souvenirs(self):
        """Transfert STM vers LTM"""
        candidats = [
            elem for elem in self.memoire_court.contenu
            if elem['importance'] > self.seuils['importance_min']
        ]

        for candidat in candidats:
            self.transferer_vers_long_terme(candidat)
            self.memoire_court.supprimer(candidat['id'])

    def oublier_inutile(self):
        """Élimination des informations obsolètes"""
        elements_a_supprimer = []

        for element in self.memoire_long.contenu:
            if self.est_obsolete(element):
                elements_a_supprimer.append(element)

        for element in elements_a_supprimer:
            self.supprimer_element(element)

    def est_obsolete(self, element):
        """Détermination de l'obsolescence"""
        recence = datetime.now() - element['timestamp']
        frequence_relative = element['frequence'] / max(
            elem['frequence'] for elem in self.memoire_long.contenu
        )

        return (
            recence > self.seuils['recence_max'] and
            element['importance'] < self.seuils['importance_min'] and
            frequence_relative < self.seuils['frequence_min']
        )
```

## Synthèse du chapitre

La mémoire et l'apprentissage constituent le système nerveux des agents IA, leur permettant d'évoluer, de s'adapter et de s'améliorer continuellement.

**Points clés à retenir :**
1. **Double mémoire** : Court-terme pour le contexte, long-terme pour les connaissances
2. **Apprentissage** : Par feedback, renforcement, et métapprentissage
3. **Auto-amélioration** : Cycle continu d'évaluation et d'optimisation
4. **Gestion** : Consolidation, oubli intelligent, et maintenance

## Questions d'évaluation

1. Expliquez la différence entre mémoire court-terme et long-terme
2. Comment fonctionne l'apprentissage par renforcement dans un agent ?
3. Qu'est-ce que le métapprentissage et pourquoi est-il important ?

---

*🎯 Fin de la Partie II - [Retour au sommaire](../README.md)*

*🚀 Prêt pour la mise en œuvre ? [Continuer vers la Partie III](../partie3-implementation/README.md)*
