# 🐍 Créer un agent IA simple avec Python et OpenAI

## Installation et configuration

Avant de commencer à coder, il est essentiel de configurer correctement l'environnement de développement.

### Prérequis système

**Configuration minimale recommandée :**
- Python 3.8+
- 8GB RAM
- Connexion internet stable
- Accès à l'API OpenAI

### Installation des dépendances

**1. Création de l'environnement virtuel :**
```bash
# Création de l'environnement
python -m venv agent-ia-env

# Activation (Windows)
agent-ia-env\Scripts\activate

# Activation (Linux/Mac)
source agent-ia-env/bin/activate
```

**2. Installation des packages :**
```bash
pip install openai python-dotenv requests schedule
```

**3. Configuration de l'API OpenAI :**
```bash
# Installation de la CLI OpenAI (optionnel)
pip install openai-cli
openai login  # Authentification interactive
```

### Configuration des variables d'environnement

**Création du fichier `.env` :**
```bash
# .env
OPENAI_API_KEY=sk-your-api-key-here
MODEL_NAME=gpt-4
MAX_TOKENS=2000
TEMPERATURE=0.7

# Configuration optionnelle
LOG_LEVEL=INFO
SAVE_CONVERSATIONS=true
DATABASE_URL=sqlite:///agent_memory.db
```

**Chargement des variables :**
```python
# config.py
from dotenv import load_dotenv
import os

load_dotenv()

class Config:
    OPENAI_API_KEY = os.getenv('OPENAI_API_KEY')
    MODEL_NAME = os.getenv('MODEL_NAME', 'gpt-4')
    MAX_TOKENS = int(os.getenv('MAX_TOKENS', '2000'))
    TEMPERATURE = float(os.getenv('TEMPERATURE', '0.7'))

    @classmethod
    def validate(cls):
        if not cls.OPENAI_API_KEY:
            raise ValueError("OPENAI_API_KEY non configurée")
        return True
```

## Pseudocode expliqué

Avant de plonger dans le code complet, comprenons la logique générale de notre agent.

### Structure conceptuelle

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   PERCEPTION    │ -> │  RAISONNEMENT    │ -> │    ACTION       │
│                 │    │                  │    │                 │
│ • Emails reçus  │    │ • Analyser       │    │ • Envoyer       │
│ • Calendrier    │    │ • Prioriser      │    │ • Planifier     │
│ • Tâches        │    │ • Décider        │    │ • Notifier      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### Pseudocode détaillé

```python
AGENT_EMAIL_FOLLOWUP:
    INITIALISER:
        - Configurer OpenAI API
        - Initialiser base de données
        - Charger historique des conversations
        - Définir règles métier

    BOUCLE_PRINCIPALE:
        TANT_QUE (actif):
            # Phase 1: PERCEPTION
            emails = récupérer_emails_non_lus()
            calendrier = lire_calendrier()
            tâches = lister_tâches_en_attente()

            contexte = combiner(emails, calendrier, tâches)

            # Phase 2: RAISONNEMENT
            SI (emails_urgents EXISTE):
                priorité = "traiter_emails_urgents"
            SINON SI (réunions_approchantes EXISTE):
                priorité = "préparer_réunion"
            SINON SI (tâches_en_retard EXISTE):
                priorité = "rattraper_retard"
            SINON:
                priorité = "optimiser_productivité"

            plan = générer_plan_actions(priorité, contexte)

            # Phase 3: ACTION
            POUR_CHAQUE action DANS plan:
                résultat = exécuter_action(action)
                apprendre_de_résultat(résultat)

            # Pause avant prochain cycle
            attendre(intervalle)
```

## Exemple concret : agent d'e-mails de suivi

Implémentons maintenant un agent complet capable de gérer automatiquement les e-mails de suivi.

### Structure du projet

```
agent-email-followup/
├── main.py              # Point d'entrée
├── agent/               # Package principal
│   ├── __init__.py
│   ├── core.py          # Cœur de l'agent
│   ├── perception.py    # Capteurs
│   ├── raisonnement.py  # Moteur de décision
│   ├── action.py        # Actionneurs
│   └── memoire.py       # Système de mémoire
├── config.py            # Configuration
├── requirements.txt     # Dépendances
└── .env                # Variables d'environnement
```

### Implémentation du cœur de l'agent

**agent/core.py :**
```python
# agent/core.py
import openai
from typing import Dict, List, Optional
import json
from datetime import datetime
import logging

class AgentEmailFollowup:
    def __init__(self, config):
        self.config = config
        self.client = openai.OpenAI(api_key=config.OPENAI_API_KEY)
        self.memoire = {}
        self.historique_actions = []

        # Initialisation des composants
        self.perception = PerceptionModule()
        self.raisonnement = RaisonnementModule(self.client, config)
        self.action = ActionModule(config)

        logging.info("Agent Email Followup initialisé")

    def cycle_complet(self) -> Dict:
        """Exécution d'un cycle complet de l'agent"""
        try:
            # 1. PERCEPTION
            logging.info("Phase de perception...")
            contexte = self.perception.collecter_contexte()

            # 2. RAISONNEMENT
            logging.info("Phase de raisonnement...")
            decision = self.raisonnement.analyser_contexte(contexte)

            # 3. ACTION
            logging.info("Phase d'action...")
            resultat = self.action.executer_plan(decision['plan'])

            # 4. APPRENTISSAGE
            self.apprendre_cycle(contexte, decision, resultat)

            return {
                'succes': True,
                'contexte': contexte,
                'decision': decision,
                'resultat': resultat,
                'timestamp': datetime.now()
            }

        except Exception as e:
            logging.error(f"Erreur dans le cycle: {str(e)}")
            return {
                'succes': False,
                'erreur': str(e),
                'timestamp': datetime.now()
            }

    def apprendre_cycle(self, contexte, decision, resultat):
        """Apprentissage à partir du cycle"""
        experience = {
            'contexte': contexte,
            'decision': decision,
            'resultat': resultat,
            'performance': self.evaluer_performance(resultat)
        }

        self.historique_actions.append(experience)

        # Mise à jour de la mémoire
        self.memoire['derniere_experience'] = experience
        self.memoire['total_cycles'] = self.memoire.get('total_cycles', 0) + 1

        # Adaptation des paramètres
        if resultat['performance'] < 0.7:
            self.adapter_strategie()
```

### Module de perception

**agent/perception.py :**
```python
# agent/perception.py
import imaplib
import email
from email.header import decode_header
import json
from datetime import datetime, timedelta

class PerceptionModule:
    def __init__(self):
        self.sources = {
            'emails': EmailSource(),
            'calendrier': CalendarSource(),
            'taches': TaskSource()
        }

    def collecter_contexte(self) -> Dict:
        """Collecte de toutes les sources de données"""
        contexte = {}

        for nom_source, source in self.sources.items():
            try:
                donnees = source.recuperer()
                contexte[nom_source] = donnees
            except Exception as e:
                logging.warning(f"Erreur source {nom_source}: {e}")
                contexte[nom_source] = []

        return self.enrichir_contexte(contexte)

    def enrichir_contexte(self, contexte: Dict) -> Dict:
        """Enrichissement du contexte brut"""
        contexte_enrichi = {
            'timestamp': datetime.now(),
            'emails_non_lus': len(contexte.get('emails', [])),
            'reunions_aujourdhui': len([
                evt for evt in contexte.get('calendrier', [])
                if evt['date'].date() == datetime.now().date()
            ]),
            'taches_urgentes': len([
                tache for tache in contexte.get('taches', [])
                if tache.get('priorite') == 'urgent'
            ])
        }

        contexte_enrichi.update(contexte)
        return contexte_enrichi

class EmailSource:
    def __init__(self):
        # Configuration IMAP (à adapter selon le provider)
        self.imap_config = {
            'server': 'imap.gmail.com',
            'port': 993
        }

    def recuperer(self) -> List[Dict]:
        """Récupération des emails non lus"""
        emails = []

        try:
            mail = imaplib.IMAP4_SSL(self.imap_config['server'])
            # Authentification nécessaire
            # mail.login(username, password)
            # mail.select('inbox')

            # Recherche des emails non lus
            # status, messages = mail.search(None, 'UNSEEN')

            # Pour l'exemple, on simule des emails
            emails = self.simuler_emails()

        except Exception as e:
            logging.error(f"Erreur récupération emails: {e}")

        return emails

    def simuler_emails(self) -> List[Dict]:
        """Simulation d'emails pour les tests"""
        return [
            {
                'id': '1',
                'expediteur': 'client@exemple.com',
                'sujet': 'Demande de devis urgent',
                'date': datetime.now() - timedelta(hours=2),
                'corps': 'Bonjour, j\'aimerais un devis pour...',
                'priorite': 'haute'
            },
            {
                'id': '2',
                'expediteur': 'collegue@entreprise.com',
                'sujet': 'Réunion demain',
                'date': datetime.now() - timedelta(hours=1),
                'corps': 'N\'oublie pas la réunion...',
                'priorite': 'moyenne'
            }
        ]
```

### Module de raisonnement

**agent/raisonnement.py :**
```python
# agent/raisonnement.py
from typing import Dict, List
import json

class RaisonnementModule:
    def __init__(self, client, config):
        self.client = client
        self.config = config
        self.regles_metier = self.charger_regles()

    def analyser_contexte(self, contexte: Dict) -> Dict:
        """Analyse du contexte et prise de décision"""
        # Évaluation de la situation
        situation = self.evaluer_situation(contexte)

        # Application des règles métier
        actions_candidates = self.appliquer_regles(situation)

        # Raffinement par LLM si nécessaire
        if self.complexite_eleve(situation):
            actions_candidates = self.raffiner_avec_llm(
                situation,
                actions_candidates
            )

        # Planification des actions
        plan = self.planifier_actions(actions_candidates)

        return {
            'situation': situation,
            'actions_candidates': actions_candidates,
            'plan': plan,
            'justification': self.generer_justification(situation, plan)
        }

    def evaluer_situation(self, contexte: Dict) -> Dict:
        """Évaluation qualitative de la situation"""
        score_urgence = 0

        # Calcul du score d'urgence
        if contexte.get('emails_non_lus', 0) > 5:
            score_urgence += 0.3
        if contexte.get('taches_urgentes', 0) > 0:
            score_urgence += 0.4
        if contexte.get('reunions_aujourdhui', 0) > 2:
            score_urgence += 0.3

        return {
            'urgence': score_urgence,
            'charge_travail': self.calculer_charge_travail(contexte),
            'priorites': self.extraire_priorites(contexte),
            'contraintes': self.identifier_contraintes(contexte)
        }

    def appliquer_regles(self, situation: Dict) -> List[Dict]:
        """Application des règles métier"""
        actions = []

        # Règle 1: Emails urgents
        if situation['urgence'] > 0.7:
            actions.append({
                'type': 'traiter_emails_urgents',
                'priorite': 10,
                'description': 'Traitement prioritaire des emails'
            })

        # Règle 2: Préparation réunion
        if situation.get('reunions_prochaines', 0) > 0:
            actions.append({
                'type': 'preparer_reunion',
                'priorite': 8,
                'description': 'Préparation des documents de réunion'
            })

        # Règle 3: Tâches en retard
        if situation.get('retards', 0) > 0:
            actions.append({
                'type': 'rattraper_retard',
                'priorite': 9,
                'description': 'Rattrapage des tâches en retard'
            })

        return sorted(actions, key=lambda x: x['priorite'], reverse=True)

    def raffiner_avec_llm(self, situation: Dict, actions: List) -> List:
        """Raffinage des actions avec GPT-4"""
        prompt = f"""
        Situation actuelle: {json.dumps(situation, indent=2)}
        Actions candidates: {json.dumps(actions, indent=2)}

        En tant qu'assistant IA expert, analysez cette situation et proposez
        les meilleures actions à prendre. Répondez UNIQUEMENT en JSON avec ce format:

        {{
            "actions_optimisees": [
                {{
                    "type": "nom_action",
                    "priorite": 1-10,
                    "description": "description détaillée",
                    "parametres": {{}}
                }}
            ],
            "raisonnement": "explication de vos choix"
        }}
        """

        try:
            response = self.client.chat.completions.create(
                model=self.config.MODEL_NAME,
                messages=[{"role": "user", "content": prompt}],
                max_tokens=self.config.MAX_TOKENS,
                temperature=self.config.TEMPERATURE
            )

            resultat = json.loads(response.choices[0].message.content)
            return resultat.get('actions_optimisees', actions)

        except Exception as e:
            logging.error(f"Erreur LLM: {e}")
            return actions
```

### Module d'actions

**agent/action.py :**
```python
# agent/action.py
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
import logging

class ActionModule:
    def __init__(self, config):
        self.config = config
        self.outils = {
            'email': EmailSender(config),
            'calendrier': CalendarManager(),
            'taches': TaskManager()
        }

    def executer_plan(self, plan: List[Dict]) -> Dict:
        """Exécution du plan d'actions"""
        resultats = []

        for action in plan:
            try:
                outil = self.outils.get(action['type'].split('_')[0])
                if outil:
                    resultat = outil.executer(action)
                    resultats.append(resultat)
                else:
                    logging.warning(f"Outil non trouvé pour {action['type']}")
            except Exception as e:
                logging.error(f"Erreur exécution {action['type']}: {e}")
                resultats.append({'erreur': str(e), 'action': action})

        return {
            'actions_executees': len([r for r in resultats if 'erreur' not in r]),
            'erreurs': len([r for r in resultats if 'erreur' in r]),
            'details': resultats
        }

class EmailSender:
    def __init__(self, config):
        self.config = config
        self.smtp_config = {
            'server': 'smtp.gmail.com',
            'port': 587
        }

    def executer(self, action: Dict) -> Dict:
        """Envoi d'email automatique"""
        if action['type'] == 'repondre_email':
            return self.repondre_email(action)
        elif action['type'] == 'envoyer_suivi':
            return self.envoyer_suivi(action)
        elif action['type'] == 'envoyer_notification':
            return self.envoyer_notification(action)

    def envoyer_suivi(self, action: Dict) -> Dict:
        """Envoi d'email de suivi automatique"""
        try:
            # Simulation de l'envoi
            email_data = {
                'destinataire': action['parametres']['destinataire'],
                'sujet': f"Suivi: {action['parametres']['sujet_original']}",
                'corps': self.generer_corps_suivi(action['parametres'])
            }

            # Ici: code réel d'envoi SMTP
            # self.envoyer_smtp(email_data)

            logging.info(f"Email de suivi envoyé à {email_data['destinataire']}")

            return {
                'succes': True,
                'type': 'email_suivi',
                'destinataire': email_data['destinataire']
            }

        except Exception as e:
            return {'succes': False, 'erreur': str(e)}

    def generer_corps_suivi(self, params: Dict) -> str:
        """Génération du corps de l'email de suivi"""
        return f"""
Bonjour {params.get('nom_contact', 'Madame/Monsieur')},

Je fais suite à {params.get('interaction_precedente', 'notre échange')}.

{params.get('message_personnalise', 'N\'hésitez pas à me contacter si vous avez des questions.')}

Cordialement,
Votre Assistant IA
"""
```

### Point d'entrée principal

**main.py :**
```python
# main.py
import logging
import schedule
import time
from agent.core import AgentEmailFollowup
from config import Config

def main():
    """Point d'entrée de l'application"""
    # Configuration du logging
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s - %(levelname)s - %(message)s'
    )

    # Validation de la configuration
    Config.validate()

    # Initialisation de l'agent
    agent = AgentEmailFollowup(Config)

    # Mode de fonctionnement
    mode = input("Mode (continu/test): ").strip().lower()

    if mode == 'test':
        # Exécution d'un cycle unique
        resultat = agent.cycle_complet()
        print(f"Résultat du test: {resultat}")

    elif mode == 'continu':
        # Planification des cycles
        schedule.every(30).minutes.do(agent.cycle_complet)

        print("Agent démarré en mode continu (Ctrl+C pour arrêter)")
        try:
            while True:
                schedule.run_pending()
                time.sleep(60)  # Vérification chaque minute
        except KeyboardInterrupt:
            print("\nArrêt de l'agent...")

    else:
        print("Mode non reconnu. Utilisez 'continu' ou 'test'")

if __name__ == "__main__":
    main()
```

## Tests et validation

**Script de test unitaire :**
```python
# tests/test_agent.py
import pytest
from unittest.mock import Mock, patch
from agent.core import AgentEmailFollowup
from config import Config

class TestAgentEmailFollowup:
    def setup_method(self):
        """Configuration avant chaque test"""
        self.config = Mock()
        self.config.OPENAI_API_KEY = "test-key"
        self.agent = AgentEmailFollowup(self.config)

    def test_cycle_complet_succes(self):
        """Test d'un cycle complet réussi"""
        # Mock des composants
        with patch.object(self.agent.perception, 'collecter_contexte') as mock_perception, \
             patch.object(self.agent.raisonnement, 'analyser_contexte') as mock_raisonnement, \
             patch.object(self.agent.action, 'executer_plan') as mock_action:

            # Configuration des mocks
            mock_perception.return_value = {'emails': [], 'calendrier': []}
            mock_raisonnement.return_value = {'plan': [{'type': 'test'}]}
            mock_action.return_value = {'succes': True}

            # Exécution du test
            resultat = self.agent.cycle_complet()

            # Vérifications
            assert resultat['succes'] == True
            assert 'contexte' in resultat
            assert 'decision' in resultat
            assert 'resultat' in resultat

    def test_cycle_avec_erreur(self):
        """Test de gestion d'erreur"""
        with patch.object(self.agent.perception, 'collecter_contexte') as mock_perception:
            mock_perception.side_effect = Exception("Erreur de connexion")

            resultat = self.agent.cycle_complet()

            assert resultat['succes'] == False
            assert 'erreur' in resultat
```

## Déploiement et surveillance

**Dockerfile pour le déploiement :**
```dockerfile
# Dockerfile
FROM python:3.9-slim

WORKDIR /app

# Installation des dépendances système
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copie et installation des dépendances Python
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copie du code source
COPY . .

# Configuration des variables d'environnement
ENV PYTHONUNBUFFERED=1

# Commande de démarrage
CMD ["python", "main.py"]
```

**Script de surveillance :**
```python
# monitoring/monitor.py
import psutil
import time
from datetime import datetime

class AgentMonitor:
    def __init__(self, agent):
        self.agent = agent
        self.metrics = []

    def collecter_metrics(self):
        """Collecte des métriques système"""
        return {
            'timestamp': datetime.now(),
            'cpu_percent': psutil.cpu_percent(),
            'memory_percent': psutil.virtual_memory().percent,
            'disk_usage': psutil.disk_usage('/').percent,
            'network_io': psutil.net_io_counters().bytes_sent
        }

    def surveiller_performance(self):
        """Surveillance continue"""
        while True:
            metrics = self.collecter_metrics()
            self.metrics.append(metrics)

            # Alerte si seuils dépassés
            if metrics['cpu_percent'] > 80:
                logging.warning(f"CPU élevé: {metrics['cpu_percent']}%")
            if metrics['memory_percent'] > 85:
                logging.warning(f"Mémoire élevée: {metrics['memory_percent']}%")

            time.sleep(60)  # Surveillance chaque minute
```

## Synthèse du chapitre

Ce chapitre a démontré l'implémentation complète d'un agent IA simple mais fonctionnel, capable de gérer automatiquement les emails de suivi.

**Points clés à retenir :**
1. **Structure modulaire** : Séparation claire des responsabilités
2. **Configuration flexible** : Variables d'environnement et fichiers de config
3. **Cycle complet** : Perception, Raisonnement, Action, Apprentissage
4. **Tests et monitoring** : Validation et surveillance de l'agent

## Questions d'évaluation

1. Expliquez l'architecture modulaire de l'agent implémenté
2. Comment le système de perception collecte-t-il les données ?
3. Quelles améliorations pourriez-vous apporter à cet agent ?

---

*📚 Continuer vers [Chapitre 8 : Agent décisionnel autonome](./08-agent-decisionnel.md)*
