# 💻 Annexe C - Exemples de code complets

## Exemple 1 : Agent Email Followup complet

### Structure du projet

```
agent-email-followup/
├── main.py                    # Point d'entrée
├── requirements.txt          # Dépendances
├── .env                      # Variables d'environnement
├── config/
│   └── config.py            # Configuration
├── agent/
│   ├── __init__.py
│   ├── core.py              # Cœur de l'agent
│   ├── perception.py        # Module de perception
│   ├── raisonnement.py      # Module de raisonnement
│   └── action.py            # Module d'actions
└── tests/
    └── test_agent.py        # Tests unitaires
```

### requirements.txt

```txt
openai>=1.0.0
python-dotenv>=1.0.0
requests>=2.31.0
schedule>=1.2.0
sqlalchemy>=2.0.0
pandas>=2.0.0
pytest>=7.4.0
black>=23.0.0
flake8>=6.0.0
```

### .env

```env
# Configuration API
OPENAI_API_KEY=sk-your-api-key-here
MODEL_NAME=gpt-4
MAX_TOKENS=2000
TEMPERATURE=0.7

# Configuration application
LOG_LEVEL=INFO
SAVE_CONVERSATIONS=true
DATABASE_URL=sqlite:///agent_memory.db

# Configuration email (optionnel)
EMAIL_SERVER=imap.gmail.com
EMAIL_PORT=993
```

### config/config.py

```python
# config/config.py
import os
from dotenv import load_dotenv

load_dotenv()

class Config:
    """Configuration centralisée de l'agent"""
    # OpenAI
    OPENAI_API_KEY = os.getenv('OPENAI_API_KEY')
    MODEL_NAME = os.getenv('MODEL_NAME', 'gpt-4')
    MAX_TOKENS = int(os.getenv('MAX_TOKENS', '2000'))
    TEMPERATURE = float(os.getenv('TEMPERATURE', '0.7'))

    # Application
    LOG_LEVEL = os.getenv('LOG_LEVEL', 'INFO')
    SAVE_CONVERSATIONS = os.getenv('SAVE_CONVERSATIONS', 'true').lower() == 'true'
    DATABASE_URL = os.getenv('DATABASE_URL', 'sqlite:///agent_memory.db')

    # Email (optionnel)
    EMAIL_SERVER = os.getenv('EMAIL_SERVER', 'imap.gmail.com')
    EMAIL_PORT = int(os.getenv('EMAIL_PORT', '993'))

    @classmethod
    def validate(cls):
        """Validation de la configuration"""
        if not cls.OPENAI_API_KEY:
            raise ValueError("OPENAI_API_KEY est requise")

        required_models = ['gpt-4', 'gpt-3.5-turbo']
        if cls.MODEL_NAME not in required_models:
            print(f"Warning: Modèle {cls.MODEL_NAME} non testé. Modèles recommandés: {required_models}")

        return True
```

### agent/__init__.py

```python
# agent/__init__.py
from .core import AgentEmailFollowup
from .perception import PerceptionModule
from .raisonnement import RaisonnementModule
from .action import ActionModule

__version__ = "1.0.0"
__all__ = ['AgentEmailFollowup', 'PerceptionModule', 'RaisonnementModule', 'ActionModule']
```

### agent/core.py

```python
# agent/core.py
import openai
import logging
from typing import Dict, List, Optional
from datetime import datetime
import json

class AgentEmailFollowup:
    """Agent IA complet pour la gestion d'emails de suivi"""

    def __init__(self, config):
        self.config = config
        self.client = openai.OpenAI(api_key=config.OPENAI_API_KEY)

        # Initialisation des composants
        self.perception = PerceptionModule()
        self.raisonnement = RaisonnementModule(self.client, config)
        self.action = ActionModule(config)

        # État de l'agent
        self.memoire = {
            'total_cycles': 0,
            'decisions_prises': [],
            'performances': []
        }

        logging.info("Agent Email Followup initialisé")

    def cycle_complet(self) -> Dict:
        """Exécution d'un cycle complet de l'agent"""
        try:
            logging.info("=== Début cycle agent ===")

            # Phase 1: PERCEPTION
            contexte = self.perception.collecter_contexte()
            logging.info(f"Contexte collecté: {len(contexte)} éléments")

            # Phase 2: RAISONNEMENT
            decision = self.raisonnement.analyser_contexte(contexte)
            logging.info(f"Décision prise: {decision.get('decision', {}).get('type', 'inconnue')}")

            # Phase 3: ACTION
            resultat = self.action.executer_plan(decision.get('plan', []))
            logging.info(f"Résultat: {resultat.get('actions_executees', 0)} actions exécutées")

            # Phase 4: APPRENTISSAGE
            performance = self.evaluer_performance(resultat)
            self.mettre_a_jour_memoire(contexte, decision, resultat, performance)

            return {
                'succes': True,
                'timestamp': datetime.now(),
                'contexte': contexte,
                'decision': decision,
                'resultat': resultat,
                'performance': performance
            }

        except Exception as e:
            logging.error(f"Erreur dans le cycle: {str(e)}")
            return {
                'succes': False,
                'erreur': str(e),
                'timestamp': datetime.now()
            }

    def evaluer_performance(self, resultat: Dict) -> float:
        """Évaluation de la performance du cycle"""
        if not resultat.get('succes', False):
            return 0.0

        # Score basé sur les actions exécutées vs planifiées
        actions_executees = resultat.get('actions_executees', 0)
        total_actions = resultat.get('total_actions', actions_executees)

        if total_actions == 0:
            return 0.5  # Performance neutre

        score = actions_executees / total_actions

        # Bonus pour l'absence d'erreurs
        if resultat.get('erreurs', 0) == 0:
            score += 0.1

        return min(score, 1.0)

    def mettre_a_jour_memoire(self, contexte, decision, resultat, performance):
        """Mise à jour de la mémoire de l'agent"""
        experience = {
            'timestamp': datetime.now(),
            'contexte': contexte,
            'decision': decision,
            'resultat': resultat,
            'performance': performance
        }

        self.memoire['total_cycles'] += 1
        self.memoire['decisions_prises'].append(experience)
        self.memoire['performances'].append(performance)

        # Conservation des 1000 dernières expériences
        if len(self.memoire['decisions_prises']) > 1000:
            self.memoire['decisions_prises'] = self.memoire['decisions_prises'][-1000:]

        if len(self.memoire['performances']) > 1000:
            self.memoire['performances'] = self.memoire['performances'][-1000:]

    def get_statistiques(self) -> Dict:
        """Obtention des statistiques de performance"""
        if not self.memoire['performances']:
            return {'message': 'Aucune donnée disponible'}

        import statistics

        return {
            'total_cycles': self.memoire['total_cycles'],
            'performance_moyenne': statistics.mean(self.memoire['performances']),
            'performance_min': min(self.memoire['performances']),
            'performance_max': max(self.memoire['performances']),
            'derniere_performance': self.memoire['performances'][-1] if self.memoire['performances'] else None
        }
```

### agent/perception.py

```python
# agent/perception.py
import logging
from typing import Dict, List
from datetime import datetime, timedelta

class PerceptionModule:
    """Module de perception de l'agent"""

    def __init__(self):
        self.sources_donnees = {
            'emails': EmailSource(),
            'calendrier': CalendarSource(),
            'taches': TaskSource(),
            'systeme': SystemSource()
        }

    def collecter_contexte(self) -> Dict:
        """Collecte complète du contexte"""
        contexte = {
            'timestamp': datetime.now(),
            'sources': {}
        }

        for nom_source, source in self.sources_donnees.items():
            try:
                donnees = source.recuperer()
                contexte['sources'][nom_source] = donnees
                logging.debug(f"Source {nom_source}: {len(donnees)} éléments")
            except Exception as e:
                logging.warning(f"Erreur source {nom_source}: {e}")
                contexte['sources'][nom_source] = []

        # Enrichissement du contexte
        contexte.update(self.enrichir_contexte(contexte))
        return contexte

    def enrichir_contexte(self, contexte: Dict) -> Dict:
        """Enrichissement du contexte brut"""
        sources = contexte.get('sources', {})

        return {
            'emails_non_lus': len(sources.get('emails', [])),
            'reunions_aujourdhui': len([
                evt for evt in sources.get('calendrier', [])
                if evt.get('date', datetime.now()).date() == datetime.now().date()
            ]),
            'taches_urgentes': len([
                tache for tache in sources.get('taches', [])
                if tache.get('priorite') == 'urgent'
            ]),
            'charge_systeme': sources.get('systeme', {}).get('cpu_percent', 0),
            'heure_jour': datetime.now().hour,
            'jour_semaine': datetime.now().weekday()
        }

class EmailSource:
    """Source de données pour les emails"""

    def recuperer(self) -> List[Dict]:
        """Récupération des emails (simulation)"""
        # Simulation d'emails pour l'exemple
        return [
            {
                'id': 'email_1',
                'expediteur': 'client@exemple.com',
                'sujet': 'Demande de devis urgent',
                'date': datetime.now() - timedelta(hours=2),
                'priorite': 'haute',
                'lu': False,
                'reponse_necessaire': True
            },
            {
                'id': 'email_2',
                'expediteur': 'collegue@entreprise.com',
                'sujet': 'Réunion demain 10h',
                'date': datetime.now() - timedelta(hours=1),
                'priorite': 'moyenne',
                'lu': False,
                'reponse_necessaire': False
            }
        ]

class CalendarSource:
    """Source de données pour le calendrier"""

    def recuperer(self) -> List[Dict]:
        """Récupération des événements calendrier"""
        return [
            {
                'id': 'event_1',
                'titre': 'Réunion client',
                'date': datetime.now() + timedelta(hours=2),
                'duree': 60,
                'participants': ['client@exemple.com']
            }
        ]

class TaskSource:
    """Source de données pour les tâches"""

    def recuperer(self) -> List[Dict]:
        """Récupération des tâches"""
        return [
            {
                'id': 'task_1',
                'titre': 'Envoyer devis client',
                'priorite': 'urgent',
                'echeance': datetime.now() + timedelta(hours=4),
                'statut': 'en_cours'
            }
        ]

class SystemSource:
    """Source de données système"""

    def recuperer(self) -> Dict:
        """Récupération des métriques système"""
        # Simulation de métriques système
        return {
            'cpu_percent': 45.2,
            'memory_percent': 67.8,
            'disk_usage': 23.1,
            'uptime': 3600  # secondes
        }
```

### agent/raisonnement.py

```python
# agent/raisonnement.py
import json
import logging
from typing import Dict, List
import openai

class RaisonnementModule:
    """Module de raisonnement de l'agent"""

    def __init__(self, client, config):
        self.client = client
        self.config = config
        self.regles_metier = self._charger_regles_metier()

    def analyser_contexte(self, contexte: Dict) -> Dict:
        """Analyse du contexte et prise de décision"""
        logging.info("Analyse du contexte...")

        # Application des règles métier
        decision_regles = self._appliquer_regles_metier(contexte)

        # Raffinement par LLM si nécessaire
        if self._complexite_eleve(contexte):
            decision_regles = self._raffiner_avec_llm(contexte, decision_regles)

        # Construction du plan d'actions
        plan = self._construire_plan_actions(decision_regles)

        return {
            'contexte_analyse': contexte,
            'decision_regles': decision_regles,
            'plan_actions': plan,
            'justification': self._generer_justification(decision_regles, plan),
            'confiance': self._calculer_confiance(decision_regles)
        }

    def _appliquer_regles_metier(self, contexte: Dict) -> Dict:
        """Application des règles métier"""
        regles = {
            'emails_urgents': {
                'condition': lambda c: c.get('emails_non_lus', 0) > 5,
                'action': 'traiter_emails_urgents',
                'priorite': 10
            },
            'reunions_proches': {
                'condition': lambda c: c.get('reunions_aujourdhui', 0) > 0,
                'action': 'preparer_reunion',
                'priorite': 8
            },
            'taches_retard': {
                'condition': lambda c: c.get('taches_urgentes', 0) > 0,
                'action': 'rattraper_retard',
                'priorite': 9
            }
        }

        actions_applicables = []
        for nom_regle, regle in regles.items():
            if regle['condition'](contexte):
                actions_applicables.append({
                    'regle': nom_regle,
                    'action': regle['action'],
                    'priorite': regle['priorite']
                })

        # Tri par priorité
        actions_applicables.sort(key=lambda x: x['priorite'], reverse=True)

        return {
            'actions_applicables': actions_applicables,
            'raisonnement': 'Application des règles métier',
            'priorite_principale': actions_applicables[0]['action'] if actions_applicables else None
        }

    def _raffiner_avec_llm(self, contexte: Dict, decision_regles: Dict) -> Dict:
        """Raffinage de la décision avec un LLM"""
        prompt = f"""
        Contexte: {json.dumps(contexte, indent=2)}
        Décision par règles: {json.dumps(decision_regles, indent=2)}

        En tant qu'assistant IA expert, analysez cette situation et proposez
        la meilleure stratégie. Répondez UNIQUEMENT en JSON:

        {{
            "action_principale": "nom_action",
            "actions_secondaires": ["action1", "action2"],
            "raisonnement": "explication détaillée",
            "priorite": 1-10
        }}
        """

        try:
            response = self.client.chat.completions.create(
                model=self.config.MODEL_NAME,
                messages=[{"role": "user", "content": prompt}],
                max_tokens=self.config.MAX_TOKENS,
                temperature=self.config.TEMPERATURE
            )

            resultat_llm = json.loads(response.choices[0].message.content)

            # Fusion des résultats
            decision_regles['action_llm'] = resultat_llm
            decision_regles['raisonnement'] += f" (raffiné par LLM: {resultat_llm.get('raisonnement', '')})"

            return decision_regles

        except Exception as e:
            logging.error(f"Erreur LLM: {e}")
            return decision_regles

    def _construire_plan_actions(self, decision_regles: Dict) -> List[Dict]:
        """Construction du plan d'actions"""
        plan = []

        if decision_regles.get('priorite_principale'):
            plan.append({
                'id': 'action_1',
                'type': decision_regles['priorite_principale'],
                'priorite': 10,
                'description': f"Action principale: {decision_regles['priorite_principale']}"
            })

        # Actions secondaires
        actions_secondaires = decision_regles.get('actions_secondaires', [])
        for i, action in enumerate(actions_secondaires, 2):
            plan.append({
                'id': f'action_{i}',
                'type': action,
                'priorite': 10 - i,
                'description': f"Action secondaire: {action}"
            })

        return plan

    def _complexite_eleve(self, contexte: Dict) -> bool:
        """Détermination si la situation est complexe"""
        return (
            contexte.get('emails_non_lus', 0) > 10 or
            contexte.get('taches_urgentes', 0) > 3 or
            contexte.get('reunions_aujourdhui', 0) > 3
        )

    def _calculer_confiance(self, decision_regles: Dict) -> float:
        """Calcul du niveau de confiance"""
        if not decision_regles.get('actions_applicables'):
            return 0.3  # Faible confiance

        # Confiance basée sur la clarté de la priorité
        priorite_principale = decision_regles.get('priorite_principale')
        if priorite_principale:
            return 0.8  # Confiance élevée

        return 0.6  # Confiance moyenne
```

### main.py

```python
#!/usr/bin/env python3
# main.py
import logging
import argparse
import schedule
import time
from datetime import datetime
from config.config import Config
from agent.core import AgentEmailFollowup

def setup_logging(level='INFO'):
    """Configuration du logging"""
    logging.basicConfig(
        level=getattr(logging, level.upper(), logging.INFO),
        format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        handlers=[
            logging.FileHandler('agent.log'),
            logging.StreamHandler()
        ]
    )

def mode_test(agent: AgentEmailFollowup):
    """Mode test : exécution d'un cycle unique"""
    print("🧪 Mode test activé")
    print("=" * 50)

    resultat = agent.cycle_complet()

    if resultat['succes']:
        print("✅ Cycle réussi !")
        print(f"Performance: {resultat['performance']:.2f}")
        print(f"Actions exécutées: {resultat['resultat'].get('actions_executees', 0)}")
    else:
        print("❌ Cycle échoué")
        print(f"Erreur: {resultat['erreur']}")

    return resultat

def mode_continu(agent: AgentEmailFollowup):
    """Mode continu : exécution automatique"""
    print("🔄 Mode continu activé")
    print("Appuyez sur Ctrl+C pour arrêter")
    print("=" * 50)

    # Planification des cycles
    schedule.every(30).minutes.do(agent.cycle_complet)

    try:
        while True:
            schedule.run_pending()
            time.sleep(60)  # Vérification chaque minute
    except KeyboardInterrupt:
        print("\n🛑 Arrêt demandé par l'utilisateur")

def mode_statistiques(agent: AgentEmailFollowup):
    """Mode statistiques : affichage des performances"""
    print("📊 Statistiques de l'agent")
    print("=" * 50)

    stats = agent.get_statistiques()

    if 'message' in stats:
        print(stats['message'])
    else:
        print(f"Total cycles: {stats['total_cycles']}")
        print(f"Performance moyenne: {stats['performance_moyenne']:.2f}")
        print(f"Performance min: {stats['performance_min']:.2f}")
        print(f"Performance max: {stats['performance_max']:.2f}")
        print(f"Dernière performance: {stats['derniere_performance']:.2f}")

def main():
    """Point d'entrée principal"""
    parser = argparse.ArgumentParser(description='Agent Email Followup')
    parser.add_argument('--mode', choices=['test', 'continu', 'stats'],
                       default='test', help='Mode de fonctionnement')
    parser.add_argument('--log-level', default='INFO',
                       help='Niveau de logging')

    args = parser.parse_args()

    # Configuration
    setup_logging(args.log_level)

    try:
        # Validation de la configuration
        Config.validate()
        logging.info("Configuration validée")

        # Initialisation de l'agent
        agent = AgentEmailFollowup(Config)
        logging.info("Agent initialisé")

        # Mode de fonctionnement
        if args.mode == 'test':
            mode_test(agent)
        elif args.mode == 'continu':
            mode_continu(agent)
        elif args.mode == 'stats':
            mode_statistiques(agent)

    except Exception as e:
        logging.error(f"Erreur fatale: {e}")
        print(f"Erreur: {e}")
        return 1

    return 0

if __name__ == "__main__":
    exit(main())
```

### tests/test_agent.py

```python
# tests/test_agent.py
import pytest
from unittest.mock import Mock, patch
import json
from datetime import datetime
from config.config import Config
from agent.core import AgentEmailFollowup

class TestAgentEmailFollowup:
    """Tests unitaires pour l'agent"""

    def setup_method(self):
        """Configuration avant chaque test"""
        self.config = Mock()
        self.config.OPENAI_API_KEY = "test-key"
        self.config.MODEL_NAME = "gpt-4"
        self.config.MAX_TOKENS = 2000
        self.config.TEMPERATURE = 0.7

        self.agent = AgentEmailFollowup(self.config)

    def test_initialisation_agent(self):
        """Test de l'initialisation de l'agent"""
        assert self.agent.config == self.config
        assert self.agent.memoire['total_cycles'] == 0
        assert hasattr(self.agent, 'perception')
        assert hasattr(self.agent, 'raisonnement')
        assert hasattr(self.agent, 'action')

    def test_cycle_complet_succes(self):
        """Test d'un cycle complet réussi"""
        with patch.object(self.agent.perception, 'collecter_contexte') as mock_perception, \
             patch.object(self.agent.raisonnement, 'analyser_contexte') as mock_raisonnement, \
             patch.object(self.agent.action, 'executer_plan') as mock_action:

            # Configuration des mocks
            mock_perception.return_value = {
                'emails_non_lus': 3,
                'reunions_aujourdhui': 1,
                'taches_urgentes': 0
            }
            mock_raisonnement.return_value = {
                'plan_actions': [{'type': 'test_action', 'priorite': 10}],
                'justification': 'Test justification'
            }
            mock_action.return_value = {
                'actions_executees': 1,
                'erreurs': 0,
                'succes': True
            }

            # Exécution du test
            resultat = self.agent.cycle_complet()

            # Vérifications
            assert resultat['succes'] == True
            assert 'timestamp' in resultat
            assert 'contexte' in resultat
            assert 'decision' in resultat
            assert 'resultat' in resultat
            assert 'performance' in resultat

            # Vérification de la mise à jour de la mémoire
            assert self.agent.memoire['total_cycles'] == 1
            assert len(self.agent.memoire['performances']) == 1

    def test_cycle_avec_erreur(self):
        """Test de gestion d'erreur"""
        with patch.object(self.agent.perception, 'collecter_contexte') as mock_perception:
            mock_perception.side_effect = Exception("Erreur de connexion")

            resultat = self.agent.cycle_complet()

            assert resultat['succes'] == False
            assert 'erreur' in resultat
            assert resultat['erreur'] == "Erreur de connexion"

    def test_evaluation_performance(self):
        """Test de l'évaluation des performances"""
        # Test performance parfaite
        resultat_parfait = {
            'succes': True,
            'actions_executees': 3,
            'total_actions': 3,
            'erreurs': 0
        }
        assert self.agent.evaluer_performance(resultat_parfait) == 1.0

        # Test performance partielle
        resultat_partiel = {
            'succes': True,
            'actions_executees': 2,
            'total_actions': 3,
            'erreurs': 0
        }
        assert self.agent.evaluer_performance(resultat_partiel) == 0.7

        # Test échec
        resultat_echec = {
            'succes': False,
            'actions_executees': 0,
            'total_actions': 3,
            'erreurs': 1
        }
        assert self.agent.evaluer_performance(resultat_echec) == 0.0

    def test_statistiques_agent(self):
        """Test des statistiques de l'agent"""
        # Configuration de données de test
        self.agent.memoire = {
            'total_cycles': 5,
            'performances': [0.8, 0.9, 0.7, 0.95, 0.85]
        }

        stats = self.agent.get_statistiques()

        assert stats['total_cycles'] == 5
        assert stats['performance_moyenne'] == 0.84  # (0.8+0.9+0.7+0.95+0.85)/5
        assert stats['performance_min'] == 0.7
        assert stats['performance_max'] == 0.95
        assert stats['derniere_performance'] == 0.85
```

### Dockerfile

```dockerfile
# Dockerfile
FROM python:3.9-slim

# Variables d'environnement
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

# Répertoire de travail
WORKDIR /app

# Installation des dépendances système
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copie des fichiers de configuration
COPY requirements.txt .
COPY .env.example .env

# Installation des dépendances Python
RUN pip install --no-cache-dir -r requirements.txt

# Copie du code source
COPY . .

# Permissions
RUN chmod +x main.py

# Commande par défaut
CMD ["python", "main.py", "--mode", "continu"]
```

## Exemple 2 : Agent de gestion de projet collaboratif

### Structure du projet

```
agent-gestion-projet/
├── main.py                    # Coordinateur principal
├── requirements.txt          # Dépendances
├── config/
│   └── config.py            # Configuration
├── agents/
│   ├── __init__.py
│   ├── coordinateur.py      # Agent coordinateur
│   ├── planificateur.py     # Agent planification
│   ├── executeur.py         # Agent exécution
│   └── analyste.py          # Agent analyse
├── database/
│   ├── __init__.py
│   ├── schema.py            # Schéma base de données
│   └── operations.py        # Opérations DB
└── tests/
    ├── test_coordinateur.py
    ├── test_planificateur.py
    └── test_integration.py
```

### requirements.txt (étendu)

```txt
openai>=1.0.0
python-dotenv>=1.0.0
requests>=2.31.0
schedule>=1.2.0
sqlalchemy>=2.0.0
pandas>=2.0.0
pytest>=7.4.0
pytest-asyncio>=0.21.0
black>=23.0.0
flake8>=6.0.0
matplotlib>=3.7.0
seaborn>=0.12.0
networkx>=3.1.0
asyncio-mqtt>=0.13.0
websockets>=11.0.0
```

### agents/coordinateur.py

```python
# agents/coordinateur.py
import asyncio
import logging
from typing import Dict, List, Optional
from datetime import datetime
import json

class AgentCoordinateur:
    """Agent coordinateur principal du système multi-agents"""

    def __init__(self, systeme):
        self.systeme = systeme
        self.id = "coordinateur"
        self.agents_actifs = {}
        self.projets_en_cours = {}
        self.strategies_coordination = self.charger_strategies()

    async def demarrer_coordination(self):
        """Démarrage de la coordination"""
        logging.info(f"Agent {self.id} démarré")

        # Initialisation des agents
        await self.initialiser_agents()

        # Boucle de coordination continue
        while True:
            try:
                await self.cycle_coordination()
                await asyncio.sleep(60)  # Cycle toutes les minutes
            except Exception as e:
                logging.error(f"Erreur coordination: {e}")
                await asyncio.sleep(300)  # Pause plus longue en cas d'erreur

    async def initialiser_agents(self):
        """Initialisation des agents spécialisés"""
        agents_config = {
            'planificateur': {
                'classe': 'AgentPlanificateur',
                'competences': ['analyse_complexite', 'decomposition_taches', 'estimation_temps'],
                'priorite': 1
            },
            'executeur': {
                'classe': 'AgentExecuteur',
                'competences': ['execution_taches', 'suivi_avancement', 'gestion_imprevus'],
                'priorite': 2
            },
            'analyste': {
                'classe': 'AgentAnalyste',
                'competences': ['analyse_risques', 'optimisation_ressources', 'reporting'],
                'priorite': 3
            }
        }

        for nom_agent, config in agents_config.items():
            agent = await self.creer_agent(config)
            self.agents_actifs[nom_agent] = agent
            logging.info(f"Agent {nom_agent} initialisé")

    async def cycle_coordination(self):
        """Cycle principal de coordination"""
        # 1. Collecte de l'état global
        etat_global = await self.collecter_etat_global()

        # 2. Détection des besoins
        besoins = self.analyser_besoins(etat_global)

        # 3. Attribution des tâches
        attributions = self.optimiser_attributions(besoins)

        # 4. Coordination des actions
        await self.coordonner_actions(attributions)

        # 5. Surveillance et ajustements
        await self.surveiller_execution()

    async def negocier_ressources(self, demandes: List[Dict]) -> Dict:
        """Négociation d'allocation de ressources"""
        logging.info(f"Négociation de {len(demandes)} demandes de ressources")

        # Analyse des besoins
        besoins = self.analyser_besoins_ressources(demandes)

        # Proposition d'allocation
        proposition = self.proposer_allocation(besoins)

        # Tour de négociation avec les agents
        consensus = await self.obtenir_consensus(proposition)

        if consensus['accepte']:
            return consensus['allocation']
        else:
            # Escalade si pas de consensus
            return await self.escalader_negociation(consensus)

    def analyser_besoins_ressources(self, demandes: List[Dict]) -> Dict:
        """Analyse des besoins en ressources"""
        besoins = {
            'cpu': 0,
            'memoire': 0,
            'reseau': 0,
            'stockage': 0,
            'temps': 0
        }

        for demande in demandes:
            for ressource, quantite in demande.get('ressources', {}).items():
                if ressource in besoins:
                    besoins[ressource] += quantite

        # Calcul des contraintes
        contraintes = self.calculer_contraintes_ressources(besoins)

        return {
            'besoins': besoins,
            'contraintes': contraintes,
            'priorites': self.etablir_priorites(demandes)
        }
```

### agents/planificateur.py

```python
# agents/planificateur.py
import asyncio
from typing import Dict, List
import json

class AgentPlanificateur:
    """Agent spécialisé dans la planification de projets"""

    def __init__(self, coordinateur):
        self.coordinateur = coordinateur
        self.id = "planificateur"
        self.modeles_planification = self.charger_modeles()

    async def planifier_projet_complexe(self, projet: Dict) -> Dict:
        """Planification d'un projet complexe"""
        logging.info(f"Planification du projet: {projet['nom']}")

        # Analyse de complexité
        complexite = await self.evaluer_complexite(projet)

        # Décomposition en tâches
        taches = await self.decomposer_taches(projet)

        # Ordonnancement intelligent
        calendrier = self.ordonnancer_taches(taches, projet)

        # Allocation de ressources
        allocation = self.optimiser_ressources(taches)

        # Identification des risques
        risques = await self.analyser_risques(projet, taches)

        # Plan de contingence
        contingence = self.elaborer_contingence(risques)

        return {
            'projet_id': projet['id'],
            'complexite': complexite,
            'taches': taches,
            'calendrier': calendrier,
            'allocation_ressources': allocation,
            'risques': risques,
            'plan_contingence': contingence,
            'date_planification': datetime.now(),
            'confiance_plan': self.calculer_confiance_plan(taches, risques)
        }

    async def evaluer_complexite(self, projet: Dict) -> Dict:
        """Évaluation de la complexité d'un projet"""
        facteurs = {
            'nombre_taches': len(projet.get('taches', [])),
            'diversite_competences': len(set(t.get('competences_requises', []) for t in projet.get('taches', []))),
            'interdependances': self.compter_interdependances(projet),
            'contraintes_temps': self.evaluer_contraintes_temps(projet),
            'incertitudes': self.evaluer_incertitudes(projet)
        }

        # Calcul du score de complexité
        poids = {'nombre_taches': 0.3, 'diversite_competences': 0.25,
                'interdependances': 0.2, 'contraintes_temps': 0.15, 'incertitudes': 0.1}

        score_complexite = sum(facteurs[facteur] * poids[facteur] for facteur in poids.keys())

        return {
            'score': score_complexite,
            'niveau': self.classifier_niveau_complexite(score_complexite),
            'facteurs': facteurs,
            'recommandations': self.generer_recommandations_complexite(facteurs)
        }
```

### database/schema.py

```python
# database/schema.py
from sqlalchemy import create_engine, Column, Integer, String, DateTime, Text, Float, JSON, ForeignKey
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import relationship

Base = declarative_base()

class Projet(Base):
    """Table des projets gérés"""
    __tablename__ = 'projets'

    id = Column(Integer, primary_key=True)
    nom = Column(String(100), nullable=False)
    description = Column(Text)
    date_creation = Column(DateTime, nullable=False)
    date_debut = Column(DateTime)
    date_fin = Column(DateTime)
    statut = Column(String(20), default='planifie')
    budget = Column(Float)
    priorite = Column(Integer, default=5)

    # Relations
    taches = relationship("Tache", back_populates="projet")
    decisions = relationship("Decision", back_populates="projet")

class Tache(Base):
    """Table des tâches"""
    __tablename__ = 'taches'

    id = Column(Integer, primary_key=True)
    nom = Column(String(100), nullable=False)
    description = Column(Text)
    projet_id = Column(Integer, ForeignKey('projets.id'))
    statut = Column(String(20), default='planifiee')
    priorite = Column(Integer, default=5)
    date_debut = Column(DateTime)
    date_fin = Column(DateTime)
    duree_estimee = Column(Float)  # en heures
    ressources_necessaires = Column(JSON)
    dependances = Column(JSON)  # liste IDs tâches dépendantes

    # Relations
    projet = relationship("Projet", back_populates="taches")

class Decision(Base):
    """Table des décisions prises"""
    __tablename__ = 'decisions'

    id = Column(Integer, primary_key=True)
    projet_id = Column(Integer, ForeignKey('projets.id'))
    agent_decideur = Column(String(50))
    type_decision = Column(String(50))
    contexte = Column(JSON)
    decision = Column(JSON)
    resultat = Column(JSON)
    performance = Column(Float)
    timestamp = Column(DateTime, nullable=False)

    # Relations
    projet = relationship("Projet", back_populates="decisions")

class Ressource(Base):
    """Table des ressources système"""
    __tablename__ = 'ressources'

    id = Column(Integer, primary_key=True)
    type_ressource = Column(String(50))  # cpu, memoire, reseau, stockage
    quantite_totale = Column(Float)
    quantite_disponible = Column(Float)
    quantite_reserve = Column(Float, default=0)
    timestamp_maj = Column(DateTime, nullable=False)

class Communication(Base):
    """Table des communications inter-agents"""
    __tablename__ = 'communications'

    id = Column(Integer, primary_key=True)
    expediteur = Column(String(50))
    destinataire = Column(String(50))
    type_message = Column(String(50))
    contenu = Column(JSON)
    timestamp = Column(DateTime, nullable=False)
    statut = Column(String(20), default='envoye')
```

### main.py (Coordinateur principal)

```python
#!/usr/bin/env python3
# main.py
import asyncio
import logging
import argparse
from datetime import datetime
from config.config import Config
from agents.coordinateur import AgentCoordinateur
from database.operations import DatabaseManager

class SystemeGestionProjet:
    """Système principal de gestion de projet"""

    def __init__(self):
        self.config = Config
        self.db = DatabaseManager(self.config.DATABASE_URL)
        self.coordinateur = AgentCoordinateur(self)
        self.agents = {}
        self.projets_actifs = {}

    async def demarrer_systeme(self):
        """Démarrage du système complet"""
        logging.info("Démarrage du système de gestion de projet")

        # Initialisation base de données
        await self.db.initialiser()

        # Démarrage du coordinateur
        await self.coordinateur.demarrer_coordination()

        logging.info("Système démarré avec succès")

    async def ajouter_projet(self, projet_data: Dict):
        """Ajout d'un nouveau projet"""
        projet = await self.db.creer_projet(projet_data)

        # Planification automatique
        plan = await self.coordinateur.agents_actifs['planificateur'].planifier_projet_complexe(projet)

        # Sauvegarde du plan
        await self.db.sauvegarder_plan(projet['id'], plan)

        self.projets_actifs[projet['id']] = {
            'projet': projet,
            'plan': plan,
            'date_creation': datetime.now()
        }

        return projet

    async def surveiller_projets(self):
        """Surveillance continue des projets"""
        while True:
            for projet_id, projet_info in self.projets_actifs.items():
                # Vérification de l'avancement
                avancement = await self.calculer_avancement(projet_id)

                # Détection d'écarts
                ecarts = self.detecter_ecarts(projet_info['plan'], avancement)

                if ecarts:
                    # Réajustement automatique
                    await self.reajuster_projet(projet_id, ecarts)

            await asyncio.sleep(300)  # Vérification toutes les 5 minutes

    async def generer_rapport_global(self) -> Dict:
        """Génération d'un rapport de performance global"""
        rapports_agents = {}

        # Collecte des rapports de chaque agent
        for nom_agent, agent in self.coordinateur.agents_actifs.items():
            rapports_agents[nom_agent] = await agent.generer_rapport()

        # Analyse des projets
        analyse_projets = await self.analyser_projets()

        # Métriques système
        metriques_systeme = await self.collecter_metriques_systeme()

        return {
            'timestamp': datetime.now(),
            'rapports_agents': rapports_agents,
            'analyse_projets': analyse_projets,
            'metriques_systeme': metriques_systeme,
            'recommandations': self.generer_recommandations_globales(rapports_agents, analyse_projets)
        }

async def main():
    """Point d'entrée principal"""
    parser = argparse.ArgumentParser(description='Système de gestion de projet multi-agents')
    parser.add_argument('--mode', choices=['demo', 'production', 'test'],
                       default='demo', help='Mode de fonctionnement')
    parser.add_argument('--projet-demo', action='store_true',
                       help='Créer un projet de démonstration')

    args = parser.parse_args()

    # Configuration logging
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
    )

    # Initialisation système
    systeme = SystemeGestionProjet()

    if args.mode == 'demo':
        print("🚀 Mode démonstration")
        await systeme.demarrer_systeme()

        if args.projet_demo:
            # Création d'un projet de démonstration
            projet_demo = {
                'nom': 'Projet Démonstration IA',
                'description': 'Projet de développement d\'un agent IA pour la gestion documentaire',
                'date_debut': datetime.now(),
                'budget': 150000,
                'priorite': 8
            }

            projet = await systeme.ajouter_projet(projet_demo)
            print(f"✅ Projet créé: {projet['nom']}")

        # Génération de rapport
        rapport = await systeme.generer_rapport_global()
        print(f"📊 Rapport généré avec {len(rapport['rapports_agents'])} agents")

    elif args.mode == 'production':
        print("🏭 Mode production")
        await systeme.demarrer_systeme()
        await systeme.surveiller_projets()

    elif args.mode == 'test':
        print("🧪 Mode test")
        # Exécution des tests
        import pytest
        await pytest.main(['-v', 'tests/'])

if __name__ == "__main__":
    asyncio.run(main())
```

### tests/test_integration.py

```python
# tests/test_integration.py
import pytest
import asyncio
from unittest.mock import Mock, AsyncMock
from agents.coordinateur import AgentCoordinateur
from database.operations import DatabaseManager

class TestIntegrationSysteme:
    """Tests d'intégration du système complet"""

    @pytest.fixture
    async def systeme_test(self):
        """Configuration du système de test"""
        db = DatabaseManager("sqlite:///test.db")
        await db.initialiser()

        coordinateur = AgentCoordinateur(None)  # Mock du système
        coordinateur.db = db

        yield coordinateur

        # Nettoyage
        await db.fermer()

    @pytest.mark.asyncio
    async def test_cycle_coordination_complet(self, systeme_test):
        """Test d'un cycle de coordination complet"""
        # Création d'un projet test
        projet_test = {
            'nom': 'Projet Test Intégration',
            'description': 'Test complet du système',
            'budget': 100000,
            'priorite': 7
        }

        # Simulation du cycle
        resultat = await systeme_test.cycle_coordination()

        # Vérifications
        assert 'etat_global' in resultat
        assert 'besoins' in resultat
        assert 'attributions' in resultat

    @pytest.mark.asyncio
    async def test_negociation_ressources(self, systeme_test):
        """Test de négociation de ressources"""
        demandes_test = [
            {
                'agent': 'planificateur',
                'ressources': {'cpu': 50, 'memoire': 200},
                'priorite': 8
            },
            {
                'agent': 'executeur',
                'ressources': {'cpu': 30, 'memoire': 150},
                'priorite': 6
            }
        ]

        allocation = await systeme_test.negocier_ressources(demandes_test)

        # Vérifications
        assert 'cpu' in allocation
        assert 'memoire' in allocation
        assert allocation['cpu'] <= 100  # Limite système
        assert allocation['memoire'] <= 1000

    @pytest.mark.asyncio
    async def test_performance_sous_charge(self, systeme_test):
        """Test de performance sous charge"""
        import time

        # Simulation de charge
        debut = time.time()

        # 10 cycles de coordination
        for i in range(10):
            await systeme_test.cycle_coordination()

        fin = time.time()
        duree_totale = fin - debut

        # Vérifications de performance
        assert duree_totale < 60  # Moins de 60 secondes pour 10 cycles
        assert (duree_totale / 10) < 10  # Moins de 10 secondes par cycle
```

## Exemple 3 : Framework de test pour agents IA

### Structure des tests

```
tests/
├── framework/
│   ├── __init__.py
│   ├── test_agent_base.py    # Classe de base pour tests
│   ├── test_scenario.py      # Scénarios de test
│   └── test_performance.py   # Tests de performance
├── integration/
│   ├── test_systeme_complet.py
│   ├── test_communication.py
│   └── test_coordination.py
├── unitaires/
│   ├── test_perception.py
│   ├── test_raisonnement.py
│   └── test_action.py
└── performance/
    ├── test_charge.py
    ├── test_latence.py
    └── test_robustesse.py
```

### framework/test_agent_base.py

```python
# framework/test_agent_base.py
import pytest
import asyncio
from unittest.mock import Mock, AsyncMock
from typing import Dict, List
import time

class TestAgentBase:
    """Classe de base pour les tests d'agents IA"""

    def setup_method(self):
        """Configuration avant chaque test"""
        self.agent = None
        self.environnement_mock = self.creer_environnement_mock()
        self.temps_debut = time.time()

    def teardown_method(self):
        """Nettoyage après chaque test"""
        if self.agent:
            asyncio.run(self.agent.arreter())

        duree_test = time.time() - self.temps_debut
        print(f"⏱️ Test exécuté en {duree_test:.2f}s")

    def creer_environnement_mock(self) -> Mock:
        """Création d'un environnement de test mock"""
        env = Mock()
        env.get_emails.return_value = self.generer_emails_test()
        env.get_calendrier.return_value = self.generer_calendrier_test()
        env.get_taches.return_value = self.generer_taches_test()
        return env

    def generer_emails_test(self) -> List[Dict]:
        """Génération d'emails de test"""
        return [
            {
                'id': f'email_{i}',
                'expediteur': f'test{i}@exemple.com',
                'sujet': f'Sujet test {i}',
                'priorite': 'moyenne',
                'lu': False
            } for i in range(5)
        ]

    def generer_calendrier_test(self) -> List[Dict]:
        """Génération d'événements calendrier de test"""
        return [
            {
                'id': 'event_1',
                'titre': 'Réunion test',
                'date': datetime.now(),
                'duree': 60
            }
        ]

    def generer_taches_test(self) -> List[Dict]:
        """Génération de tâches de test"""
        return [
            {
                'id': f'tache_{i}',
                'titre': f'Tâche test {i}',
                'priorite': 'normale',
                'statut': 'en_cours'
            } for i in range(3)
        ]

    async def tester_cycle_complet(self, agent_class, config_test=None):
        """Test d'un cycle complet d'agent"""
        # Configuration
        config = config_test or self.creer_config_test()

        # Création de l'agent
        agent = agent_class(config)
        agent.environnement = self.environnement_mock

        # Test du cycle
        resultat = await agent.cycle_complet()

        # Vérifications
        assert resultat['succes'] == True
        assert 'timestamp' in resultat
        assert 'contexte' in resultat
        assert 'decision' in resultat
        assert 'resultat' in resultat

        return resultat

    def creer_config_test(self) -> Mock:
        """Création d'une configuration de test"""
        config = Mock()
        config.OPENAI_API_KEY = "test-key"
        config.MODEL_NAME = "gpt-3.5-turbo"
        config.MAX_TOKENS = 1000
        config.TEMPERATURE = 0.3
        config.DATABASE_URL = "sqlite:///test.db"
        return config

    async def tester_performance_sous_charge(self, agent_class, nombre_cycles=10):
        """Test de performance sous charge"""
        config = self.creer_config_test()
        agent = agent_class(config)

        temps_total = 0
        resultats = []

        for i in range(nombre_cycles):
            debut_cycle = time.time()

            resultat = await agent.cycle_complet()
            resultats.append(resultat)

            fin_cycle = time.time()
            temps_total += (fin_cycle - debut_cycle)

        # Calcul des métriques
        temps_moyen = temps_total / nombre_cycles
        taux_succes = len([r for r in resultats if r['succes']]) / nombre_cycles

        return {
            'nombre_cycles': nombre_cycles,
            'temps_total': temps_total,
            'temps_moyen': temps_moyen,
            'taux_succes': taux_succes,
            'resultats': resultats
        }

    def valider_schema_resultat(self, resultat: Dict, schema_attendu: Dict):
        """Validation du schéma des résultats"""
        for champ, type_attendu in schema_attendu.items():
            assert champ in resultat, f"Champ manquant: {champ}"
            assert isinstance(resultat[champ], type_attendu), \
                f"Type incorrect pour {champ}: attendu {type_attendu}, obtenu {type(resultat[champ])}"

        return True
```

---

*📚 Consulter les [autres annexes](./)*
