# 🎯 Construire un agent décisionnel autonome

## Interaction avec une base de données

Les agents décisionnels doivent souvent interagir avec des bases de données pour stocker des informations, récupérer des données historiques, et maintenir un état persistant.

### Architecture de base de données pour agent

**Conception de la base de données :**
```python
# schema/base_donnees.py
from sqlalchemy import create_engine, Column, Integer, String, DateTime, Text, Float, JSON
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
import json

Base = declarative_base()

class Decision(Base):
    """Table des décisions prises par l'agent"""
    __tablename__ = 'decisions'

    id = Column(Integer, primary_key=True)
    timestamp = Column(DateTime, nullable=False)
    contexte = Column(JSON)  # Contexte de la décision
    decision = Column(String(100))  # Type de décision
    parametres = Column(JSON)  # Paramètres utilisés
    resultat = Column(JSON)  # Résultat obtenu
    performance = Column(Float)  # Score de performance (0-1)
    feedback_utilisateur = Column(Text)  # Feedback humain

class Experience(Base):
    """Table des expériences d'apprentissage"""
    __tablename__ = 'experiences'

    id = Column(Integer, primary_key=True)
    timestamp = Column(DateTime, nullable=False)
    situation = Column(JSON)  # Situation vécue
    action = Column(String(100))  # Action entreprise
    recompense = Column(Float)  # Récompense obtenue
    q_valeur = Column(Float)  # Valeur Q-learning

class Connaissance(Base):
    """Table des connaissances accumulées"""
    __tablename__ = 'connaissances'

    id = Column(Integer, primary_key=True)
    domaine = Column(String(50))  # Domaine de connaissance
    concept = Column(String(100))  # Concept clé
    information = Column(Text)  # Information stockée
    confiance = Column(Float)  # Niveau de confiance (0-1)
    source = Column(String(100))  # Source de l'information
    date_acquisition = Column(DateTime)

class BaseDeDonneesAgent:
    def __init__(self, database_url="sqlite:///agent_decisionnel.db"):
        self.engine = create_engine(database_url)
        Base.metadata.create_all(self.engine)
        self.Session = sessionmaker(bind=self.engine)

    def sauvegarder_decision(self, decision_data):
        """Sauvegarde d'une décision"""
        session = self.Session()
        try:
            decision = Decision(**decision_data)
            session.add(decision)
            session.commit()
            return decision.id
        except Exception as e:
            session.rollback()
            raise e
        finally:
            session.close()

    def recuperer_historique(self, limite=100):
        """Récupération de l'historique des décisions"""
        session = self.Session()
        try:
            decisions = session.query(Decision)\
                             .order_by(Decision.timestamp.desc())\
                             .limit(limite)\
                             .all()
            return [{
                'id': d.id,
                'timestamp': d.timestamp,
                'contexte': d.contexte,
                'decision': d.decision,
                'performance': d.performance
            } for d in decisions]
        finally:
            session.close()

    def rechercher_decisions_similaires(self, contexte, limite=10):
        """Recherche de décisions similaires"""
        session = self.Session()
        try:
            # Recherche par similarité du contexte
            decisions = session.query(Decision)\
                             .filter(Decision.contexte['type'].astext == contexte.get('type'))\
                             .order_by(Decision.performance.desc())\
                             .limit(limite)\
                             .all()

            return [d.to_dict() for d in decisions]
        finally:
            session.close()
```

### Connexion et requêtes avancées

**Gestionnaire de base de données intelligent :**
```python
# database/gestionnaire.py
import pandas as pd
from sqlalchemy import text
import json

class GestionnaireBaseDonnees:
    def __init__(self, db_agent):
        self.db = db_agent
        self.cache = {}  # Cache des requêtes fréquentes

    def executer_requete_intelligente(self, requete_naturelle):
        """Exécution de requête en langage naturel"""
        # Conversion de la requête naturelle en SQL
        sql_query = self.traduire_requete(requete_naturelle)

        # Exécution avec cache
        if sql_query in self.cache:
            return self.cache[sql_query]

        resultat = self.db.engine.execute(sql_query).fetchall()
        self.cache[sql_query] = resultat

        return resultat

    def traduire_requete(self, requete_naturelle):
        """Traduction requête naturelle → SQL"""
        # Mots-clés pour la traduction
        mappings = {
            'dernières décisions': 'SELECT * FROM decisions ORDER BY timestamp DESC LIMIT 10',
            'meilleures performances': 'SELECT * FROM decisions WHERE performance > 0.8 ORDER BY performance DESC',
            'décisions similaires': 'SELECT * FROM decisions WHERE contexte LIKE :contexte',
            'statistiques': 'SELECT AVG(performance) as avg_perf, COUNT(*) as total FROM decisions'
        }

        for key, sql in mappings.items():
            if key in requete_naturelle.lower():
                return sql

        # Requête par défaut
        return "SELECT * FROM decisions ORDER BY timestamp DESC LIMIT 5"

    def analyser_tendances(self, periode='7 days'):
        """Analyse des tendances de performance"""
        query = text(f"""
            SELECT
                DATE(timestamp) as date,
                AVG(performance) as performance_moyenne,
                COUNT(*) as nombre_decisions,
                AVG(CASE WHEN performance > 0.8 THEN 1 ELSE 0 END) as taux_succes
            FROM decisions
            WHERE timestamp >= DATE('now', '-{periode}')
            GROUP BY DATE(timestamp)
            ORDER BY date
        """)

        resultat = self.db.engine.execute(query).fetchall()

        # Conversion en DataFrame pour analyse
        df = pd.DataFrame(resultat, columns=['date', 'performance', 'decisions', 'succes'])

        return {
            'tendance_performance': df['performance'].corr(df.index),
            'nombre_decisions_total': df['decisions'].sum(),
            'taux_succes_moyen': df['succes'].mean(),
            'donnees_detaillees': df.to_dict('records')
        }
```

## Raisonnement contextuel

Le raisonnement contextuel permet à l'agent de prendre des décisions adaptées à la situation spécifique, en tenant compte de l'historique, des préférences, et des contraintes.

### Système de contexte enrichi

```python
# contexte/contexte_manager.py
from datetime import datetime, timedelta
import json

class GestionnaireContexte:
    def __init__(self, db):
        self.db = db
        self.contexte_actuel = {}
        self.historique_contextes = []

    def construire_contexte(self, entrees_utilisateur=None):
        """Construction du contexte enrichi"""
        contexte_base = {
            'timestamp': datetime.now(),
            'heure_jour': datetime.now().hour,
            'jour_semaine': datetime.now().weekday(),
            'periode_jour': self.determiner_periode_jour(),
            'historique_recent': self.recuperer_historique_recent(),
            'performances_passees': self.calculer_performances_moyennes()
        }

        # Ajout du contexte utilisateur si fourni
        if entrees_utilisateur:
            contexte_base.update(entrees_utilisateur)

        # Enrichissement par inférence
        contexte_enrichi = self.inferer_contexte(contexte_base)

        # Sauvegarde de l'historique
        self.historique_contextes.append(contexte_enrichi)

        return contexte_enrichi

    def determiner_periode_jour(self):
        """Détermination de la période de la journée"""
        heure = datetime.now().hour

        if 6 <= heure < 12:
            return 'matin'
        elif 12 <= heure < 18:
            return 'apres_midi'
        elif 18 <= heure < 22:
            return 'soir'
        else:
            return 'nuit'

    def inferer_contexte(self, contexte_base):
        """Inférence de contexte additionnel"""
        contexte = contexte_base.copy()

        # Inférence de l'urgence
        contexte['niveau_urgence'] = self.calculer_urgence(contexte)

        # Inférence des préférences utilisateur
        contexte['preferences'] = self.inferer_preferences(contexte)

        # Inférence des contraintes
        contexte['contraintes_actives'] = self.identifier_contraintes(contexte)

        return contexte

    def calculer_urgence(self, contexte):
        """Calcul du niveau d'urgence"""
        score_urgence = 0

        # Emails non lus
        if contexte.get('emails_non_lus', 0) > 10:
            score_urgence += 0.3

        # Tâches urgentes
        if contexte.get('taches_urgentes', 0) > 0:
            score_urgence += 0.4

        # Proximité d'échéances
        echeances_proches = [
            tache for tache in contexte.get('taches', [])
            if tache.get('echeance') and
            tache['echeance'] <= datetime.now() + timedelta(hours=24)
        ]

        if echeances_proches:
            score_urgence += 0.3

        return min(score_urgence, 1.0)
```

### Moteur de raisonnement avancé

```python
# raisonnement/moteur_decisionnel.py
import openai
from typing import Dict, List
import json

class MoteurRaisonnementContextuel:
    def __init__(self, client_openai, db, contexte_manager):
        self.client = client_openai
        self.db = db
        self.contexte_manager = contexte_manager
        self.model_decisionnel = self.charger_model_decisionnel()

    def raisonner(self, situation_actuelle, objectif=None):
        """Raisonnement contextuel complet"""
        # Construction du contexte enrichi
        contexte = self.contexte_manager.construire_contexte(situation_actuelle)

        # Recherche d'expériences similaires
        experiences_similaires = self.trouver_experiences_similaires(contexte)

        # Génération d'options de décision
        options = self.generer_options_decision(contexte, objectif)

        # Évaluation des options
        evaluations = self.evaluer_options(options, contexte, experiences_similaires)

        # Sélection de la meilleure option
        decision = self.selectionner_meilleure_option(evaluations)

        # Justification de la décision
        justification = self.generer_justification(decision, evaluations)

        return {
            'contexte': contexte,
            'options_considerées': options,
            'evaluations': evaluations,
            'decision': decision,
            'justification': justification,
            'confiance': self.calculer_confiance(decision, evaluations)
        }

    def generer_options_decision(self, contexte, objectif):
        """Génération d'options de décision possibles"""
        prompt = f"""
        Contexte actuel: {json.dumps(contexte, indent=2)}
        Objectif: {objectif or 'Optimiser la productivité'}

        Générez 3-5 options de décision réalistes et actionnables.
        Pour chaque option, indiquez:
        - Description claire
        - Ressources nécessaires
        - Risques potentiels
        - Bénéfices attendus

        Réponse au format JSON:
        {{
            "options": [
                {{
                    "id": "opt_1",
                    "description": "Description détaillée",
                    "ressources": ["email", "calendrier"],
                    "risques": ["surcharge", "retard"],
                    "benefices": ["productivité", "organisation"]
                }}
            ]
        }}
        """

        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}],
            temperature=0.3  # Raisonnement conservateur
        )

        return json.loads(response.choices[0].message.content)['options']

    def evaluer_options(self, options, contexte, experiences_similaires):
        """Évaluation des options selon différents critères"""
        evaluations = {}

        for option in options:
            evaluation = {
                'faisabilite': self.evaluer_faisabilite(option, contexte),
                'impact_attendu': self.evaluer_impact(option),
                'risques': self.evaluer_risques(option, contexte),
                'alignement_objectif': self.evaluer_alignement(option, contexte),
                'experience_passee': self.evaluer_experience_passee(option, experiences_similaires)
            }

            # Score composite
            evaluation['score_global'] = self.calculer_score_global(evaluation)
            evaluations[option['id']] = evaluation

        return evaluations

    def calculer_score_global(self, evaluation):
        """Calcul du score composite"""
        poids = {
            'faisabilite': 0.25,
            'impact_attendu': 0.30,
            'risques': 0.20,
            'alignement_objectif': 0.15,
            'experience_passee': 0.10
        }

        score = sum(evaluation[critere] * poids[critere]
                   for critere in poids.keys())

        return min(score, 1.0)
```

## Boucle de décision automatique

La boucle de décision représente le cœur battant de l'agent, orchestrant perception, raisonnement, action, et apprentissage en continu.

### Architecture de boucle de décision

```python
# boucle/boucle_decision.py
import asyncio
from datetime import datetime, timedelta
import logging

class BoucleDecisionAutonome:
    def __init__(self, agent_core):
        self.agent = agent_core
        self.etat = "initialisation"
        self.intervalles = {
            'perception': timedelta(seconds=30),
            'decision': timedelta(minutes=5),
            'action': timedelta(minutes=1),
            'apprentissage': timedelta(hours=1)
        }
        self.derniere_execution = {
            'perception': datetime.now(),
            'decision': datetime.now(),
            'action': datetime.now(),
            'apprentissage': datetime.now()
        }

    async def demarrer_boucle(self):
        """Démarrage de la boucle principale"""
        logging.info("Démarrage de la boucle de décision autonome")

        while self.etat != "arret":
            try:
                await self.iteration_boucle()
                await asyncio.sleep(10)  # Pause entre les itérations
            except Exception as e:
                logging.error(f"Erreur dans la boucle: {e}")
                await self.recuperation_erreur(e)
                await asyncio.sleep(60)  # Pause plus longue en cas d'erreur

    async def iteration_boucle(self):
        """Une itération complète de la boucle"""
        # Vérification des intervalles
        maintenant = datetime.now()

        # Phase de perception
        if maintenant - self.derniere_execution['perception'] >= self.intervalles['perception']:
            await self.phase_perception()
            self.derniere_execution['perception'] = maintenant

        # Phase de décision
        if maintenant - self.derniere_execution['decision'] >= self.intervalles['decision']:
            await self.phase_decision()
            self.derniere_execution['decision'] = maintenant

        # Phase d'action
        if maintenant - self.derniere_execution['action'] >= self.intervalles['action']:
            await self.phase_action()
            self.derniere_execution['action'] = maintenant

        # Phase d'apprentissage
        if maintenant - self.derniere_execution['apprentissage'] >= self.intervalles['apprentissage']:
            await self.phase_apprentissage()
            self.derniere_execution['apprentissage'] = maintenant

    async def phase_perception(self):
        """Phase de perception"""
        logging.debug("Phase de perception")
        perceptions = await self.agent.perception.collecter_donnees()

        # Mise à jour de l'état de l'agent
        self.agent.etat_monde = perceptions

        # Détection de changements significatifs
        if self.detecter_changement_significatif(perceptions):
            logging.info("Changement significatif détecté")
            # Déclenchement d'une décision anticipée
            await self.phase_decision()

    async def phase_decision(self):
        """Phase de raisonnement et décision"""
        logging.debug("Phase de décision")

        # Construction du contexte
        contexte = self.agent.contexte_manager.construire_contexte(
            self.agent.etat_monde
        )

        # Raisonnement
        raisonnement = self.agent.moteur_raisonnement.raisonner(
            contexte,
            objectif=self.agent.objectif_actuel
        )

        # Stockage de la décision
        self.agent.db.sauvegarder_decision({
            'timestamp': datetime.now(),
            'contexte': contexte,
            'decision': raisonnement['decision']['type'],
            'parametres': raisonnement['decision'].get('parametres', {}),
            'justification': raisonnement['justification']
        })

        # Mise à jour de l'état de l'agent
        self.agent.derniere_decision = raisonnement

    async def phase_action(self):
        """Phase d'exécution des actions"""
        logging.debug("Phase d'action")

        if hasattr(self.agent, 'derniere_decision'):
            decision = self.agent.derniere_decision['decision']

            # Exécution de l'action
            resultat = await self.agent.actionneur.executer(decision)

            # Mise à jour du résultat
            self.agent.derniere_decision['resultat'] = resultat
            self.agent.derniere_decision['timestamp_execution'] = datetime.now()

    async def phase_apprentissage(self):
        """Phase d'apprentissage et amélioration"""
        logging.debug("Phase d'apprentissage")

        # Récupération des performances récentes
        performances = self.agent.db.recuperer_performances_recentes()

        # Analyse des tendances
        tendances = self.agent.analyser_tendances(performances)

        # Ajustement des paramètres
        ajustements = self.agent.optimiser_parametres(tendances)

        # Mise à jour de la politique
        if ajustements:
            self.agent.appliquer_ajustements(ajustements)
            logging.info(f"Ajustements appliqués: {ajustements}")
```

### Gestion des états et transitions

```python
# etats/gestionnaire_etats.py
from enum import Enum
import logging

class EtatAgent(Enum):
    INITIALISATION = "initialisation"
    PERCEPTION = "perception"
    RAISONNEMENT = "raisonnement"
    DECISION = "decision"
    ACTION = "action"
    APPRENTISSAGE = "apprentissage"
    ATTENTE = "attente"
    ERREUR = "erreur"
    MAINTENANCE = "maintenance"

class GestionnaireEtats:
    def __init__(self, agent):
        self.agent = agent
        self.etat_actuel = EtatAgent.INITIALISATION
        self.transitions_autorisees = self.definir_transitions()
        self.historique_etats = []

    def definir_transitions(self):
        """Définition des transitions autorisées"""
        return {
            EtatAgent.INITIALISATION: [EtatAgent.PERCEPTION, EtatAgent.ERREUR],
            EtatAgent.PERCEPTION: [EtatAgent.RAISONNEMENT, EtatAgent.ATTENTE, EtatAgent.ERREUR],
            EtatAgent.RAISONNEMENT: [EtatAgent.DECISION, EtatAgent.ATTENTE, EtatAgent.ERREUR],
            EtatAgent.DECISION: [EtatAgent.ACTION, EtatAgent.ATTENTE, EtatAgent.ERREUR],
            EtatAgent.ACTION: [EtatAgent.APPRENTISSAGE, EtatAgent.ATTENTE, EtatAgent.ERREUR],
            EtatAgent.APPRENTISSAGE: [EtatAgent.PERCEPTION, EtatAgent.ATTENTE, EtatAgent.ERREUR],
            EtatAgent.ATTENTE: [EtatAgent.PERCEPTION, EtatAgent.MAINTENANCE, EtatAgent.ERREUR],
            EtatAgent.ERREUR: [EtatAgent.MAINTENANCE, EtatAgent.INITIALISATION],
            EtatAgent.MAINTENANCE: [EtatAgent.INITIALISATION, EtatAgent.ERREUR]
        }

    def transition_vers(self, nouvel_etat, raison=""):
        """Transition vers un nouvel état"""
        if nouvel_etat not in self.transitions_autorisees.get(self.etat_actuel, []):
            logging.warning(f"Transition non autorisée: {self.etat_actuel} -> {nouvel_etat}")
            return False

        ancien_etat = self.etat_actuel
        self.etat_actuel = nouvel_etat

        # Enregistrement de la transition
        transition = {
            'timestamp': datetime.now(),
            'ancien_etat': ancien_etat.value,
            'nouvel_etat': nouvel_etat.value,
            'raison': raison
        }

        self.historique_etats.append(transition)
        logging.info(f"Transition d'état: {ancien_etat.value} -> {nouvel_etat.value} ({raison})")

        # Notification des observateurs
        self.notifier_observateurs(transition)

        return True

    def peut_transiter_vers(self, etat_cible):
        """Vérification si une transition est possible"""
        return etat_cible in self.transitions_autorisees.get(self.etat_actuel, [])

    def get_temps_dans_etat(self):
        """Temps passé dans l'état actuel"""
        if not self.historique_etats:
            return timedelta(0)

        derniere_transition = self.historique_etats[-1]
        return datetime.now() - derniere_transition['timestamp']
```

## Exemple d'application : Agent de gestion de projet

Implémentons un agent concret capable de gérer automatiquement un projet de développement.

```python
# applications/agent_projet.py
import asyncio
from datetime import datetime, timedelta

class AgentGestionProjet:
    def __init__(self, db, openai_client):
        self.db = db
        self.client = openai_client
        self.projets_actifs = {}
        self.boucle_decision = BoucleDecisionAutonome(self)

    async def gerer_projet(self, projet_data):
        """Gestion complète d'un projet"""
        # Initialisation du projet
        projet = self.initialiser_projet(projet_data)

        # Boucle de gestion continue
        while not projet['termine']:
            # Évaluation de l'état du projet
            etat_projet = await self.evaluer_etat_projet(projet)

            # Décision d'actions
            decision = await self.decider_actions_projet(etat_projet, projet)

            # Exécution des actions
            resultat = await self.executer_actions_projet(decision, projet)

            # Apprentissage et ajustement
            await self.apprendre_gestion_projet(resultat, projet)

            # Attente avant prochain cycle
            await asyncio.sleep(3600)  # Vérification horaire

    async def evaluer_etat_projet(self, projet):
        """Évaluation complète de l'état d'un projet"""
        contexte = {
            'id_projet': projet['id'],
            'taches_totales': len(projet['taches']),
            'taches_terminees': len([t for t in projet['taches'] if t['statut'] == 'termine']),
            'taches_en_cours': len([t for t in projet['taches'] if t['statut'] == 'en_cours']),
            'taches_en_retard': len([t for t in projet['taches'] if t['statut'] == 'retard']),
            'jours_restants': (projet['date_fin'] - datetime.now()).days,
            'budget_consomme': projet.get('budget_consomme', 0),
            'budget_total': projet.get('budget_total', 100)
        }

        # Calcul des métriques
        contexte['avancement'] = contexte['taches_terminees'] / max(contexte['taches_totales'], 1)
        contexte['respect_delais'] = 1 if contexte['taches_en_retard'] == 0 else 0.5
        contexte['budget_sante'] = 1 - (contexte['budget_consomme'] / max(contexte['budget_total'], 1))

        return contexte

    async def decider_actions_projet(self, etat_projet, projet):
        """Décision des actions à prendre"""
        prompt = f"""
        État du projet: {json.dumps(etat_projet, indent=2)}
        Détails du projet: {json.dumps(projet, indent=2)}

        En tant que chef de projet IA, analysez cette situation et proposez
        des actions concrètes pour optimiser la gestion du projet.

        Considérez:
        - Avancement vs planning
        - Ressources disponibles
        - Risques identifiés
        - Qualité du travail

        Proposez 2-3 actions prioritaires avec justification.
        """

        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}],
            temperature=0.4
        )

        return json.loads(response.choices[0].message.content)
```

## Synthèse du chapitre

L'agent décisionnel autonome représente une avancée significative dans l'automatisation intelligente, capable d'interagir avec des bases de données, de raisonner contextuellement, et d'apprendre de ses expériences.

**Points clés à retenir :**
1. **Base de données** : Stockage persistant et recherche d'expériences
2. **Contexte enrichi** : Prise en compte de multiples facteurs
3. **Boucle continue** : Cycle perception-décision-action-apprentissage
4. **Gestion d'états** : Transitions logiques et récupération d'erreurs

## Questions d'évaluation

1. Expliquez le rôle de la base de données dans un agent décisionnel
2. Comment le système de contexte enrichi améliore-t-il les décisions ?
3. Quels sont les avantages de la boucle de décision asynchrone ?

---

*📚 Continuer vers [Chapitre 9 : Agents collaboratifs](./09-agents-collaboratifs.md)*
