# 🤝 Agents collaboratifs et systèmes complexes

## Réseaux d'agents (multi-agents)

Les systèmes multi-agents représentent l'évolution naturelle des agents individuels vers des écosystèmes collaboratifs capables de résoudre des problèmes complexes.

### Architecture multi-agents

**Structure de base d'un système multi-agents :**
```python
# multiagent/systeme.py
import asyncio
from typing import Dict, List, Optional
import logging
from datetime import datetime

class SystemeMultiAgents:
    def __init__(self):
        self.agents = {}  # Registre des agents
        self.communication = ReseauCommunication()
        self.coordination = CoordinateurAgents()
        self.supervision = SuperviseurSysteme()

    async def ajouter_agent(self, agent, role: str):
        """Ajout d'un agent au système"""
        self.agents[role] = agent
        agent.id = role
        agent.systeme = self

        # Connexion au réseau de communication
        await self.communication.connecter_agent(agent)

        logging.info(f"Agent {role} ajouté au système")

    async def demarrer_systeme(self):
        """Démarrage de tous les agents"""
        logging.info("Démarrage du système multi-agents")

        # Initialisation de la communication
        await self.communication.initialiser()

        # Démarrage des agents en parallèle
        taches = []
        for role, agent in self.agents.items():
            tache = asyncio.create_task(agent.demarrer())
            taches.append(tache)

        # Attente de la fin de l'initialisation
        await asyncio.gather(*taches)

        logging.info("Système multi-agents démarré")

    async def diffuser_message(self, message):
        """Diffusion d'un message à tous les agents"""
        await self.communication.diffuser(message)

    async def coordonner_tache(self, tache_complexe: Dict):
        """Coordination d'une tâche complexe"""
        return await self.coordination.organiser_tache(tache_complexe)
```

### Protocoles de communication inter-agents

```python
# communication/protocoles.py
import json
import uuid
from datetime import datetime
from enum import Enum

class TypeMessage(Enum):
    REQUETE = "requete"
    REPONSE = "reponse"
    NOTIFICATION = "notification"
    COORDINATION = "coordination"
    SYNCHRONISATION = "synchronisation"

class ProtocoleCommunication:
    def __init__(self):
        self.messages_en_attente = {}
        self.historique_messages = []

    def creer_message(self, expediteur: str, destinataire: str,
                     type_message: TypeMessage, contenu: Dict) -> Dict:
        """Création d'un message structuré"""
        message = {
            'id': str(uuid.uuid4()),
            'timestamp': datetime.now().isoformat(),
            'expediteur': expediteur,
            'destinataire': destinataire,
            'type': type_message.value,
            'contenu': contenu,
            'priorite': self.calculer_priorite(type_message, contenu),
            'ttl': self.calculer_ttl(type_message),
            'acquittement': False
        }

        self.historique_messages.append(message)
        return message

    def calculer_priorite(self, type_message: TypeMessage, contenu: Dict) -> int:
        """Calcul de la priorité du message"""
        priorites_base = {
            TypeMessage.COORDINATION: 10,
            TypeMessage.REQUETE: 7,
            TypeMessage.REPONSE: 6,
            TypeMessage.SYNCHRONISATION: 5,
            TypeMessage.NOTIFICATION: 3
        }

        priorite = priorites_base.get(type_message, 5)

        # Ajustement selon le contenu
        if contenu.get('urgent', False):
            priorite += 3
        if contenu.get('deadline'):
            priorite += 2

        return min(priorite, 10)

    def valider_message(self, message: Dict) -> bool:
        """Validation de la structure du message"""
        champs_obligatoires = ['id', 'timestamp', 'expediteur', 'destinataire', 'type']

        for champ in champs_obligatoires:
            if champ not in message:
                return False

        # Validation des types
        if message['type'] not in [t.value for t in TypeMessage]:
            return False

        return True
```

## Exemple : coordination entre un agent de planification et un agent d'exécution

Implémentons un système concret avec deux agents spécialisés qui collaborent pour gérer des projets complexes.

### Agent de planification

```python
# agents/agent_planificateur.py
import asyncio
from typing import Dict, List
import json

class AgentPlanificateur:
    def __init__(self, systeme):
        self.systeme = systeme
        self.id = "planificateur"
        self.competences = {
            'analyse_complexite': 0.9,
            'decomposition_taches': 0.85,
            'estimation_temps': 0.8,
            'gestion_risques': 0.75
        }
        self.projets_en_cours = {}

    async def demarrer(self):
        """Démarrage de l'agent planificateur"""
        logging.info("Agent planificateur démarré")
        await self.ecouter_messages()

    async def ecouter_messages(self):
        """Écoute des messages entrants"""
        while True:
            try:
                message = await self.systeme.communication.recevoir_message(self.id)

                if message:
                    await self.traiter_message(message)

                await asyncio.sleep(0.1)  # Éviter la surcharge CPU

            except Exception as e:
                logging.error(f"Erreur écoute messages: {e}")
                await asyncio.sleep(5)

    async def traiter_message(self, message: Dict):
        """Traitement d'un message reçu"""
        if message['type'] == TypeMessage.REQUETE.value:
            await self.traiter_requete(message)
        elif message['type'] == TypeMessage.COORDINATION.value:
            await self.traiter_coordination(message)

    async def traiter_requete(self, message: Dict):
        """Traitement d'une requête de planification"""
        contenu = message['contenu']
        projet = contenu.get('projet')

        if not projet:
            await self.envoyer_erreur(message['expediteur'], "Projet non spécifié")
            return

        logging.info(f"Planification du projet: {projet['nom']}")

        # Analyse et planification
        plan = await self.planifier_projet(projet)

        # Envoi du plan à l'agent d'exécution
        reponse = self.systeme.communication.creer_message(
            expediteur=self.id,
            destinataire="executeur",
            type_message=TypeMessage.COORDINATION,
            contenu={
                'type': 'plan_projet',
                'projet_id': projet['id'],
                'plan': plan,
                'instructions': "Exécuter selon le plan fourni"
            }
        )

        await self.systeme.communication.envoyer_message(reponse)

        # Confirmation au demandeur
        await self.confirmer_planification(message['expediteur'], projet, plan)

    async def planifier_projet(self, projet: Dict) -> Dict:
        """Planification détaillée d'un projet"""
        # Analyse de complexité
        complexite = self.evaluer_complexite(projet)

        # Décomposition en tâches
        taches = self.decomposer_taches(projet)

        # Estimation des ressources
        ressources = self.estimer_ressources(taches)

        # Ordonnancement
        calendrier = self.ordonnancer_taches(taches)

        # Identification des risques
        risques = self.identifier_risques(projet, taches)

        return {
            'projet_id': projet['id'],
            'complexite': complexite,
            'taches': taches,
            'ressources': ressources,
            'calendrier': calendrier,
            'risques': risques,
            'date_creation': datetime.now().isoformat()
        }
```

### Agent d'exécution

```python
# agents/agent_executeur.py
import asyncio
from datetime import datetime, timedelta
import json

class AgentExecuteur:
    def __init__(self, systeme):
        self.systeme = systeme
        self.id = "executeur"
        self.competences = {
            'execution_taches': 0.95,
            'suivi_avancement': 0.9,
            'gestion_imprevus': 0.8,
            'reporting': 0.85
        }
        self.taches_en_cours = {}
        self.ressources_disponibles = self.initialiser_ressources()

    async def demarrer(self):
        """Démarrage de l'agent exécuteur"""
        logging.info("Agent exécuteur démarré")
        await self.ecouter_messages()

    async def traiter_message(self, message: Dict):
        """Traitement des messages"""
        if message['type'] == TypeMessage.COORDINATION.value:
            await self.traiter_coordination(message)
        elif message['type'] == TypeMessage.SYNCHRONISATION.value:
            await self.traiter_synchronisation(message)

    async def traiter_coordination(self, message: Dict):
        """Traitement d'une demande de coordination"""
        contenu = message['contenu']

        if contenu.get('type') == 'plan_projet':
            await self.executer_plan_projet(contenu)
        elif contenu.get('type') == 'ajustement_plan':
            await self.ajuster_execution(contenu)

    async def executer_plan_projet(self, contenu: Dict):
        """Exécution d'un plan de projet"""
        projet_id = contenu['projet_id']
        plan = contenu['plan']

        logging.info(f"Exécution du projet {projet_id}")

        # Initialisation du suivi
        self.taches_en_cours[projet_id] = {
            'plan': plan,
            'avancement': 0.0,
            'taches_terminees': [],
            'problemes_rencontres': [],
            'date_debut': datetime.now()
        }

        # Exécution séquentielle des tâches
        for tache in plan['calendrier']:
            resultat = await self.executer_tache(tache)

            # Mise à jour du suivi
            self.mettre_a_jour_avancement(projet_id, tache, resultat)

            # Notification du planificateur
            await self.notifier_avancement(projet_id, tache, resultat)

        # Finalisation du projet
        await self.finaliser_projet(projet_id)

    async def executer_tache(self, tache: Dict) -> Dict:
        """Exécution d'une tâche individuelle"""
        logging.info(f"Exécution tâche: {tache['nom']}")

        try:
            # Simulation d'exécution (à remplacer par code réel)
            if tache['type'] == 'analyse':
                resultat = await self.executer_analyse(tache)
            elif tache['type'] == 'developpement':
                resultat = await self.executer_developpement(tache)
            elif tache['type'] == 'test':
                resultat = await self.executer_test(tache)
            elif tache['type'] == 'deploiement':
                resultat = await self.executer_deploiement(tache)
            else:
                raise ValueError(f"Type de tâche non supporté: {tache['type']}")

            return {
                'succes': True,
                'tache_id': tache['id'],
                'resultat': resultat,
                'duree_reelle': datetime.now() - tache['date_prevue'],
                'ressources_utilisees': tache.get('ressources', [])
            }

        except Exception as e:
            logging.error(f"Erreur exécution tâche {tache['id']}: {e}")
            return {
                'succes': False,
                'tache_id': tache['id'],
                'erreur': str(e),
                'duree_reelle': datetime.now() - tache['date_prevue']
            }
```

## Synchronisation et communication inter-agents

La synchronisation est cruciale pour maintenir la cohérence et l'efficacité dans un système multi-agents.

### Mécanismes de synchronisation

```python
# coordination/synchronisation.py
import asyncio
from datetime import datetime, timedelta
import json

class GestionnaireSynchronisation:
    def __init__(self, systeme):
        self.systeme = systeme
        self.etat_global = {}
        self.verrous = {}  # Synchronisation des accès
        self.evenements = asyncio.Queue()

    async def synchroniser_etats(self):
        """Synchronisation périodique des états"""
        while True:
            try:
                # Collecte des états de tous les agents
                etats_agents = await self.collecter_etats_agents()

                # Détection des conflits
                conflits = self.detecter_conflits(etats_agents)

                # Résolution des conflits
                if conflits:
                    await self.resoudre_conflits(conflits)

                # Mise à jour de l'état global
                self.etat_global.update(etats_agents)

                # Diffusion de l'état synchronisé
                await self.diffuser_etat_global()

                await asyncio.sleep(30)  # Synchronisation toutes les 30 secondes

            except Exception as e:
                logging.error(f"Erreur synchronisation: {e}")
                await asyncio.sleep(60)

    async def collecter_etats_agents(self) -> Dict:
        """Collecte des états de tous les agents"""
        etats = {}

        for role, agent in self.systeme.agents.items():
            try:
                etat = await agent.fournir_etat()
                etats[role] = etat
            except Exception as e:
                logging.warning(f"Impossible de collecter l'état de {role}: {e}")
                etats[role] = {'erreur': str(e), 'timestamp': datetime.now()}

        return etats

    def detecter_conflits(self, etats: Dict) -> List[Dict]:
        """Détection des conflits entre agents"""
        conflits = []

        # Conflits de ressources
        ressources_utilisees = {}
        for role, etat in etats.items():
            for ressource, statut in etat.get('ressources', {}).items():
                if statut == 'utilisee':
                    if ressource in ressources_utilisees:
                        conflits.append({
                            'type': 'ressource',
                            'ressource': ressource,
                            'agents': [ressources_utilisees[ressource], role]
                        })
                    else:
                        ressources_utilisees[ressource] = role

        # Conflits de données
        donnees_partagees = {}
        for role, etat in etats.items():
            for donnee, valeur in etat.get('donnees', {}).items():
                if donnee in donnees_partagees:
                    if donnees_partagees[donnee] != valeur:
                        conflits.append({
                            'type': 'donnee',
                            'donnee': donnee,
                            'valeurs': [donnees_partagees[donnee], valeur],
                            'agents': [role]
                        })
                else:
                    donnees_partagees[donnee] = valeur

        return conflits

    async def resoudre_conflits(self, conflits: List[Dict]):
        """Résolution des conflits détectés"""
        for conflit in conflits:
            if conflit['type'] == 'ressource':
                await self.resoudre_conflit_ressource(conflit)
            elif conflit['type'] == 'donnee':
                await self.resoudre_conflit_donnee(conflit)

    async def resoudre_conflit_ressource(self, conflit: Dict):
        """Résolution de conflit de ressource"""
        ressource = conflit['ressource']
        agents = conflit['agents']

        # Stratégie: priorité au premier arrivé
        if len(agents) == 2:
            agent_prioritaire = agents[0]  # Le premier qui utilise

            # Notification de libération à l'autre agent
            message = self.systeme.communication.creer_message(
                expediteur="synchronisation",
                destinataire=agents[1],
                type_message=TypeMessage.COORDINATION,
                contenu={
                    'type': 'liberation_ressource',
                    'ressource': ressource,
                    'raison': 'conflit_resolu_priorite'
                }
            )

            await self.systeme.communication.envoyer_message(message)
```

### Protocoles de négociation

```python
# coordination/negociation.py
import asyncio
from typing import Dict, List
import json

class ProtocoleNegociation:
    def __init__(self, systeme):
        self.systeme = systeme
        self.negociations_en_cours = {}

    async def initier_negociation(self, initiateur: str, participants: List[str],
                                 objet: str, contraintes: Dict) -> str:
        """Initiation d'une négociation"""
        negociation_id = str(uuid.uuid4())

        negociation = {
            'id': negociation_id,
            'initiateur': initiateur,
            'participants': participants,
            'objet': objet,
            'contraintes': contraintes,
            'propositions': {},
            'etat': 'en_cours',
            'date_creation': datetime.now(),
            'date_limite': datetime.now() + timedelta(minutes=5)
        }

        self.negociations_en_cours[negociation_id] = negociation

        # Invitation des participants
        for participant in participants:
            await self.inviter_participant(negociation_id, participant)

        return negociation_id

    async def inviter_participant(self, negociation_id: str, participant: str):
        """Invitation d'un agent à une négociation"""
        negociation = self.negociations_en_cours[negociation_id]

        message = self.systeme.communication.creer_message(
            expediteur=negociation['initiateur'],
            destinataire=participant,
            type_message=TypeMessage.COORDINATION,
            contenu={
                'type': 'invitation_negociation',
                'negociation_id': negociation_id,
                'objet': negociation['objet'],
                'contraintes': negociation['contraintes'],
                'participants': negociation['participants']
            }
        )

        await self.systeme.communication.envoyer_message(message)

    async def soumettre_proposition(self, negociation_id: str, agent: str,
                                   proposition: Dict) -> bool:
        """Soumission d'une proposition"""
        if negociation_id not in self.negociations_en_cours:
            return False

        negociation = self.negociations_en_cours[negociation_id]

        # Validation de la proposition
        if not self.valider_proposition(proposition, negociation['contraintes']):
            return False

        # Enregistrement de la proposition
        negociation['propositions'][agent] = {
            'proposition': proposition,
            'timestamp': datetime.now(),
            'score': self.evaluer_proposition(proposition, negociation['contraintes'])
        }

        # Vérification du consensus
        if len(negociation['propositions']) == len(negociation['participants']):
            await self.finaliser_negociation(negociation_id)

        return True

    async def finaliser_negociation(self, negociation_id: str):
        """Finalisation d'une négociation"""
        negociation = self.negociations_en_cours[negociation_id]

        # Sélection de la meilleure proposition
        if negociation['propositions']:
            meilleure_proposition = max(
                negociation['propositions'].values(),
                key=lambda x: x['score']
            )

            negociation['resultat'] = {
                'proposition_selectionnee': meilleure_proposition,
                'consensus': True,
                'date_finalisation': datetime.now()
            }
        else:
            negociation['resultat'] = {
                'consensus': False,
                'raison': 'Aucune proposition valide',
                'date_finalisation': datetime.now()
            }

        negociation['etat'] = 'terminee'

        # Notification des participants
        await self.notifier_resultat(negociation_id)
```

## Exemple d'application : Système de gestion de crise

Implémentons un système multi-agents concret pour la gestion de crise d'entreprise.

```python
# applications/systeme_crise.py
import asyncio
from datetime import datetime

class SystemeGestionCrise:
    def __init__(self, systeme_multi_agents):
        self.systeme = systeme_multi_agents
        self.crises_actives = {}
        self.procedures = self.charger_procedures()

    async def detecter_crise(self, signaux: Dict) -> Optional[str]:
        """Détection automatique de crise"""
        # Analyse des signaux d'alerte
        score_crise = self.calculer_score_crise(signaux)

        if score_crise > 0.8:
            crise_id = await self.declarer_crise(signaux)
            await self.activer_reponse_crise(crise_id)
            return crise_id

        return None

    async def declarer_crise(self, signaux: Dict) -> str:
        """Déclaration d'une crise"""
        crise_id = str(uuid.uuid4())

        crise = {
            'id': crise_id,
            'type': self.classifier_crise(signaux),
            'niveau': self.evaluer_niveau_crise(signaux),
            'signaux': signaux,
            'date_declaration': datetime.now(),
            'etat': 'declaree',
            'equipes_mobilisees': []
        }

        self.crises_actives[crise_id] = crise

        # Notification de tous les agents
        await self.systeme.diffuser_message({
            'type': 'alerte_crise',
            'crise_id': crise_id,
            'details': crise
        })

        return crise_id

    async def activer_reponse_crise(self, crise_id: str):
        """Activation de la réponse à la crise"""
        crise = self.crises_actives[crise_id]

        # Mobilisation des équipes spécialisées
        equipes_requises = self.determiner_equipes_requises(crise)

        # Coordination avec les agents
        await self.coordonner_agents_crise(crise_id, equipes_requises)

        # Suivi en temps réel
        await self.demarrer_suivi_crise(crise_id)

    async def coordonner_agents_crise(self, crise_id: str, equipes: List[str]):
        """Coordination des agents pour la gestion de crise"""
        # Agent communication: gestion de la communication externe
        await self.systeme.agents['communication'].gerer_communication_crise(crise_id)

        # Agent logistique: coordination des ressources
        await self.systeme.agents['logistique'].coordonner_ressources_crise(crise_id)

        # Agent technique: résolution technique
        await self.systeme.agents['technique'].resoudre_problemes_crise(crise_id)

        # Agent RH: support humain
        await self.systeme.agents['rh'].supporter_equipes_crise(crise_id)

        # Négociation pour l'allocation optimale des ressources
        negociation = await self.systeme.coordination.protocole_negociation.initier_negociation(
            initiateur="coordinateur_crise",
            participants=equipes,
            objet=f"gestion_crise_{crise_id}",
            contraintes={
                'priorite': 'critique',
                'delai_reponse': '5_minutes',
                'coordination_requise': True
            }
        )

        logging.info(f"Négociation de crise initiée: {negociation}")
```

## Tableaux de classification des systèmes multi-agents

### Classification par architecture

| Architecture | Avantages | Limites | Cas d'usage |
|--------------|-----------|---------|-------------|
| **Centralisée** | Contrôle simple, Cohérence | Point de défaillance unique | Systèmes critiques |
| **Décentralisée** | Robustesse, Évolutivité | Complexité coordination | Réseaux distribués |
| **Hiérarchique** | Organisation claire | Rigidité | Organisations |
| **Hybride** | Adaptabilité | Complexité | Systèmes complexes |

### Classification par mode de coordination

| Mode | Communication | Décision | Synchronisation | Performance |
|------|---------------|----------|-----------------|-------------|
| **Coopératif** | Élevée | Consensuelle | Forte | Optimale |
| **Compétitif** | Moyenne | Individuelle | Faible | Variable |
| **Hybride** | Adaptative | Négociée | Moyenne | Équilibrée |

## Synthèse du chapitre

Les systèmes multi-agents transforment la manière dont nous abordons les problèmes complexes, en distribuant l'intelligence et en favorisant la collaboration spécialisée.

**Points clés à retenir :**
1. **Architecture** : Systèmes centralisés, décentralisés ou hybrides
2. **Communication** : Protocoles structurés et négociation
3. **Coordination** : Synchronisation et résolution de conflits
4. **Applications** : Gestion de crise, projets complexes, optimisation

## Questions d'évaluation

1. Quels sont les avantages d'un système multi-agents par rapport à un agent unique ?
2. Expliquez le rôle de la négociation dans la coordination inter-agents
3. Comment gérer les conflits dans un système multi-agents ?

---

*🎯 Fin de la Partie III - [Retour au sommaire](../README.md)*

*🚀 Prêt pour l'éthique et l'avenir ? [Continuer vers la Partie IV](../partie4-ethique-avenir/README.md)*
