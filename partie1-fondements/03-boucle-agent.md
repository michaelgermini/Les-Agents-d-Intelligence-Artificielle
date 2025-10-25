# 🔄 La boucle de l'agent intelligent

## Le cycle « Percevoir → Raisonner → Agir »

Le concept de boucle est au cœur même du fonctionnement des agents IA. Cette architecture cyclique permet à l'agent de fonctionner de manière continue et adaptative, contrairement aux systèmes linéaires traditionnels.

### Analogie avec le comportement humain

💡 **Parallèle humain :** Imaginez-vous dans une cuisine en train de préparer un repas :

1. **Perception** : Vous voyez les ingrédients disponibles, sentez les odeurs, lisez la recette
2. **Raisonnement** : Vous évaluez l'état actuel ("Il manque du sel"), planifiez les prochaines étapes
3. **Action** : Vous ajoutez du sel, remuez, goûtez
4. **Nouveau cycle** : Retour à la perception pour évaluer le résultat

### Le cycle technique des agents

```python
class AgentBoucle:
    def __init__(self):
        self.etat = "initialisation"
        self.historique = []
        self.objectifs = []

    def cycle_principal(self):
        while self.continuer():
            # Phase 1 : PERCEPTION
            perceptions = self.percevoir()

            # Phase 2 : RAISONNEMENT
            decision = self.raisonner(perceptions)

            # Phase 3 : ACTION
            resultat = self.agir(decision)

            # Phase 4 : APPRENTISSAGE
            self.apprendre(resultat)

            # Mise à jour de l'état
            self.mettre_a_jour_etat(resultat)

    def percevoir(self):
        """Collecte des informations de l'environnement"""
        return {
            'heure': datetime.now(),
            'messages': self.lire_messages(),
            'taches': self.lister_taches(),
            'ressources': self.verifier_ressources()
        }

    def raisonner(self, perceptions):
        """Analyse et prend des décisions"""
        if self.a_besoin_d_aide(perceptions):
            return {"action": "demander_assistance", "priorite": "haute"}
        elif self.taches_urgentes(perceptions):
            return {"action": "traiter_tache", "tache_id": self.trouver_tache_urgente()}
        else:
            return {"action": "optimiser", "cible": "productivite"}

    def agir(self, decision):
        """Exécute l'action décidée"""
        if decision["action"] == "demander_assistance":
            return self.envoyer_message_assistance()
        elif decision["action"] == "traiter_tache":
            return self.executer_tache(decision["tache_id"])
        elif decision["action"] == "optimiser":
            return self.optimiser_workflow()

    def apprendre(self, resultat):
        """Améliore les futures décisions"""
        self.historique.append({
            'timestamp': datetime.now(),
            'decision': str(self.derniere_decision),
            'resultat': resultat,
            'performance': self.evaluer_performance(resultat)
        })
```

### Fréquence et temporalité du cycle

La vitesse d'exécution du cycle détermine le comportement de l'agent :

**Tableau 3.1 : Types d'agents selon la fréquence du cycle**

| Fréquence | Type d'agent | Exemple | Cas d'usage |
|-----------|--------------|---------|-------------|
| **Millisecondes** | Réactif instantané | Trading haute fréquence | Marchés financiers |
| **Secondes** | Temps réel | Contrôle industriel | Automatisation |
| **Minutes** | Quasi temps réel | Assistant personnel | Gestion d'agenda |
| **Heures** | Batch planifié | Agent de veille | Surveillance |
| **Jours** | Stratégique | Planification | Business intelligence |

## Exemple humain vs agent artificiel

Comparons le processus de décision d'un humain et d'un agent dans une situation similaire.

### Scénario : Gestion d'une boîte de réception

**Processus humain :**
```
📧 Emails reçus → 👀 Lecture → 🧠 Évaluation → 📝 Actions → ✅ Suivi
```

**Processus agent :**
```python
def gerer_emails(self):
    # PERCEPTION
    emails = self.recuperer_emails_non_lus()

    # RAISONNEMENT
    priorites = self.classer_par_priorite(emails)
    plan_reponse = self.planifier_reponses(priorites)

    # ACTION
    for email in plan_reponse:
        if email['action'] == 'repondre':
            self.rediger_reponse(email)
        elif email['action'] == 'archiver':
            self.archiver_email(email)
        elif email['action'] == 'transmettre':
            self.transmettre_email(email)

    # APPRENTISSAGE
    self.apprendre_des_reponses(plan_reponse)
```

### Avantages de l'approche agent

**Précision constante :** L'agent applique les mêmes critères de classification à chaque email
**Vitesse :** Traitement de centaines d'emails en quelques secondes
**Persistance :** Maintien de l'attention sur de longues périodes
**Évolutivité :** Gestion simultanée de multiples boîtes de réception

## Schéma complet d'un agent autonome

Voici l'architecture détaillée d'un agent IA complet avec tous ses composants interconnectés.

### Architecture fonctionnelle

```mermaid
graph TD
    A[Environnement] --> B[Capteurs]
    B --> C[Perception]
    C --> D[Prétraitement]
    D --> E[Mémoire court-terme]

    E --> F[Raisonnement]
    F --> G[Planification]
    G --> H[Prise de décision]

    H --> I[Actionneurs]
    I --> J[Actions]
    J --> A

    E --> K[Mémoire long-terme]
    K --> F

    L[Objectifs] --> F
    M[Contrainte] --> F
    N[Feedback] --> K

    style A fill:#e1f5fe
    style J fill:#f3e5f5
    style K fill:#e8f5e8
```

### Composants détaillés

**1. Capteurs (Perception)**
```python
class Capteurs:
    def __init__(self):
        self.sources = {
            'email': EmailReader(),
            'api': APIManager(),
            'fichier': FileSystemWatcher(),
            'ui': UserInterfaceMonitor()
        }

    def collecter_donnees(self):
        donnees = {}
        for nom, source in self.sources.items():
            donnees[nom] = source.lire()
        return donnees
```

**2. Moteur de raisonnement**
```python
class MoteurRaisonnement:
    def __init__(self, llm_model):
        self.llm = llm_model
        self.regles_metier = self.charger_regles()
        self.historique_decisions = []

    def analyser(self, contexte):
        # Prompt engineering pour le raisonnement
        prompt = f"""
        Contexte: {contexte}
        Objectifs: {self.objectifs}
        Règles: {self.regles_metier}

        Analysez la situation et proposez la meilleure action.
        Réponse au format JSON avec justification.
        """

        reponse = self.llm.generate(prompt)
        return self.parser_reponse(reponse)
```

**3. Système d'actions**
```python
class SystemeActions:
    def __init__(self):
        self.outils = {
            'email': EmailSender(),
            'api': APIClient(),
            'fichier': FileManager(),
            'notification': NotificationSystem()
        }

    def executer(self, plan_actions):
        resultats = []

        for action in plan_actions:
            outil = self.outils.get(action['type'])
            if outil:
                resultat = outil.executer(action['parametres'])
                resultats.append(resultat)

        return resultats
```

### Flux de données complet

**Figure 3.1 : Flux détaillé des données dans un agent**

```
Données brutes → Filtrage → Enrichissement → Stockage temporaire
     ↓              ↓            ↓                ↓
Capteurs →  Prétraitement →  Contexte →  Mémoire court-terme
     ↓              ↓            ↓                ↓
     └──────────────┼────────────┘                ↓
                    ↓                            ↓
              Raisonnement ←───────────── Objectifs & Contraintes
                    ↓                            ↓
                    └────────────→ Planification → Décision
                                         ↓
                                    Actions → Exécution
                                         ↓
                                    Résultats → Feedback
                                         ↓
                                    Apprentissage → Mémoire long-terme
```

## États et transitions

Un agent passe par différents états au cours de son fonctionnement, avec des transitions logiques entre ces états.

### Machine à états de l'agent

```python
class EtatAgent(Enum):
    INITIALISATION = "initialisation"
    ATTENTE = "attente"
    PERCEPTION = "perception"
    RAISONNEMENT = "raisonnement"
    ACTION = "action"
    APPRENTISSAGE = "apprentissage"
    ERREUR = "erreur"
    MAINTENANCE = "maintenance"

class GestionnaireEtats:
    def __init__(self):
        self.etat_actuel = EtatAgent.INITIALISATION
        self.transitions = {
            EtatAgent.INITIALISATION: [EtatAgent.ATTENTE, EtatAgent.ERREUR],
            EtatAgent.ATTENTE: [EtatAgent.PERCEPTION, EtatAgent.MAINTENANCE],
            EtatAgent.PERCEPTION: [EtatAgent.RAISONNEMENT, EtatAgent.ERREUR],
            EtatAgent.RAISONNEMENT: [EtatAgent.ACTION, EtatAgent.ERREUR],
            EtatAgent.ACTION: [EtatAgent.APPRENTISSAGE, EtatAgent.ERREUR],
            EtatAgent.APPRENTISSAGE: [EtatAgent.ATTENTE, EtatAgent.ERREUR],
            EtatAgent.ERREUR: [EtatAgent.MAINTENANCE, EtatAgent.INITIALISATION],
            EtatAgent.MAINTENANCE: [EtatAgent.INITIALISATION]
        }

    def transition_vers(self, nouvel_etat):
        if nouvel_etat in self.transitions[self.etat_actuel]:
            self.etat_actuel = nouvel_etat
            self.notifier_observateurs(nouvel_etat)
            return True
        return False
```

## Synthèse du chapitre

La boucle Perception → Raisonnement → Action constitue l'architecture fondamentale des agents IA, permettant une interaction continue et adaptative avec leur environnement.

**Points clés à retenir :**
1. **Cycle vertueux** : Perception, Raisonnement, Action en boucle continue
2. **Fréquence variable** : Adaptée au type d'agent et d'application
3. **Architecture modulaire** : Composants spécialisés et interconnectés
4. **Gestion d'états** : Transitions logiques entre différents modes de fonctionnement

## Questions d'évaluation

1. Expliquez comment le cycle P → R → A s'applique dans un exemple concret
2. Quels sont les avantages d'un agent par rapport à un système linéaire ?
3. Comment la fréquence du cycle influence-t-elle le type d'agent ?

---

*🎯 Fin de la Partie I - [Retour au sommaire](../README.md)*

*🚀 Prêt pour l'architecture ? [Continuer vers la Partie II](../partie2-architecture/README.md)*
