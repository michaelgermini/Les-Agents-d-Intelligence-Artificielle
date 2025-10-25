# 🏗️ L'architecture interne d'un agent

## Capteurs et sources de données

Les capteurs constituent la "peau" de l'agent, son interface avec le monde extérieur. Ils transforment les données brutes de l'environnement en informations structurées utilisables par le système de raisonnement.

### Types de capteurs

**1. Capteurs de données structurées**
```python
class CapteurStructure:
    def __init__(self, source):
        self.source = source
        self.schema = self.definir_schema()

    def lire(self):
        donnees_brutes = self.source.recuperer()
        return self.valider_et_structurer(donnees_brutes)

    def definir_schema(self):
        return {
            'champs_obligatoires': ['id', 'timestamp', 'valeur'],
            'types_attendus': {'id': 'str', 'timestamp': 'datetime', 'valeur': 'float'},
            'contraintes': {'valeur': 'range(-100, 100)'}
        }
```

**2. Capteurs de texte non structuré**
```python
class CapteurTexte:
    def __init__(self, extracteurs):
        self.extracteurs = extracteurs  # Regex, NLP, etc.

    def analyser_texte(self, texte_brut):
        entites = []
        for extracteur in self.extracteurs:
            entites.extend(extracteur.extraire(texte_brut))
        return self.fusionner_entites(entites)
```

**3. Capteurs multimédias**
```python
class CapteurMultimedia:
    def traiter_image(self, chemin_image):
        # OCR, analyse d'images, reconnaissance d'objets
        return {
            'texte': self.ocr(chemin_image),
            'objets': self.detection_objets(chemin_image),
            'sentiments': self.analyse_sentiment_image(chemin_image)
        }

    def traiter_audio(self, fichier_audio):
        return {
            'transcription': self.speech_to_text(fichier_audio),
            'sentiment': self.analyse_ton(fichier_audio),
            'intention': self.classifier_intention(fichier_audio)
        }
```

### Pipeline de traitement des données

**Figure 4.1 : Pipeline typique de perception**

```
Source brute → Filtrage → Transformation → Validation → Enrichissement → Stockage
     ↓           ↓           ↓             ↓           ↓              ↓
API externe → Nettoyage → Normalisation → Vérification → Ajout contexte → Cache
```

**Exemple d'implémentation :**
```python
class PipelinePerception:
    def __init__(self):
        self.etapes = [
            FiltrageBruit(),
            Normalisation(),
            ValidationSchema(),
            EnrichissementContexte(),
            CacheResultat()
        ]

    def traiter(self, donnees_brutes):
        resultat = donnees_brutes
        for etape in self.etapes:
            resultat = etape.process(resultat)
            if not etape.succes():
                return None  # Arrêt en cas d'erreur
        return resultat
```

## Moteurs de raisonnement (LLM, algorithmes, règles)

Le cerveau de l'agent : c'est ici que les perceptions sont transformées en décisions et plans d'action.

### 1. Raisonnement basé sur les règles

**Systèmes experts traditionnels :**
```python
class MoteurRegles:
    def __init__(self):
        self.regles = self.charger_regles()
        self.faits = {}

    def raisonner(self, nouveaux_faits):
        self.faits.update(nouveaux_faits)
        actions = []

        for regle in self.regles:
            if self.evaluer_condition(regle.condition):
                actions.append(regle.action)

        return self.resoudre_conflits(actions)

    def evaluer_condition(self, condition):
        # Évaluation logique : ET, OU, NON
        return eval(condition, {"__builtins__": {}}, self.faits)
```

**Exemple de règles métier :**
```python
regles_exemple = [
    {
        "condition": "email_non_lu > 50 AND urgence == 'haute'",
        "action": "declencher_alerte_manager"
    },
    {
        "condition": "performance_serveur < 80 AND heure > 22",
        "action": "planifier_maintenance"
    }
]
```

### 2. Raisonnement basé sur les LLM

**Architecture moderne avec modèles de langage :**
```python
class MoteurLLM:
    def __init__(self, model_name="gpt-4"):
        self.llm = self.initialiser_llm(model_name)
        self.templates = self.charger_templates()
        self.historique = []

    def raisonner(self, contexte):
        # Construction du prompt
        prompt = self.construire_prompt(contexte)

        # Génération de raisonnement
        reponse_brute = self.llm.generate(prompt)

        # Parsing et structuration
        return self.parser_reponse(reponse_brute)

    def construire_prompt(self, contexte):
        return f"""
        Vous êtes un agent IA chargé de raisonner sur les situations suivantes.
        Utilisez un raisonnement étape par étape et proposez des actions concrètes.

        CONTEXTE:
        {json.dumps(contexte, indent=2)}

        OBJECTIFS:
        - Prendre des décisions optimales
        - Justifier chaque étape
        - Proposer des actions spécifiques

        RÉPONSE ATTENDUE (format JSON):
        {{
            "raisonnement": "explication étape par étape",
            "decision": "décision principale",
            "actions": [
                {{"type": "nom_action", "parametres": {{}}}}
            ],
            "confiance": 0.95
        }}
        """
```

### 3. Raisonnement hybride

**Combinaison des approches :**
```python
class MoteurHybride:
    def __init__(self):
        self.moteur_regles = MoteurRegles()
        self.moteur_llm = MoteurLLM()
        self.seuils = {
            'complexite_simple': 0.3,
            'complexite_moyenne': 0.7
        }

    def raisonner(self, contexte):
        # Évaluation de la complexité
        complexite = self.evaluer_complexite(contexte)

        if complexite < self.seuils['complexite_simple']:
            return self.moteur_regles.raisonner(contexte)
        elif complexite < self.seuils['complexite_moyenne']:
            return self.raisonnement_hybride(contexte)
        else:
            return self.moteur_llm.raisonner(contexte)

    def raisonnement_hybride(self, contexte):
        # Validation des règles par le LLM
        decision_regles = self.moteur_regles.raisonner(contexte)
        validation_llm = self.moteur_llm.valider_decision(decision_regles, contexte)

        return self.fusionner_decisions(decision_regles, validation_llm)
```

## Mécanismes d'action (API, automatisation, interaction)

Une fois la décision prise, l'agent doit l'exécuter. Les actionneurs transforment les intentions en actions concrètes dans le monde réel.

### 1. Actions par API

**Client API générique :**
```python
class ActionneurAPI:
    def __init__(self):
        self.clients = {
            'rest': RESTClient(),
            'graphql': GraphQLClient(),
            'websocket': WebSocketClient()
        }
        self.authentification = AuthManager()

    def executer(self, specification_action):
        # Parsing de la spécification
        type_api = specification_action['type']
        endpoint = specification_action['endpoint']
        methode = specification_action.get('methode', 'GET')
        donnees = specification_action.get('donnees', {})

        # Sélection du client approprié
        client = self.clients.get(type_api)
        if not client:
            raise ValueError(f"Type d'API non supporté: {type_api}")

        # Exécution avec authentification
        return client.appeler(
            endpoint=endpoint,
            methode=methode,
            donnees=donnees,
            auth=self.authentification.get_token()
        )
```

**Exemple d'action API :**
```python
action_email = {
    "type": "rest",
    "endpoint": "https://api.emailservice.com/send",
    "methode": "POST",
    "donnees": {
        "destinataire": "client@example.com",
        "sujet": "Confirmation de commande",
        "corps": "Votre commande a été expédiée..."
    }
}
```

### 2. Actions système

**Manipulation de fichiers et processus :**
```python
class ActionneurSysteme:
    def __init__(self):
        self.operations_autorisees = {
            'fichier': ['lire', 'ecrire', 'supprimer', 'deplacer'],
            'processus': ['demarrer', 'arreter', 'surveiller'],
            'reseau': ['telecharger', 'uploader', 'ping']
        }

    def executer_action_fichier(self, action):
        operation = action['operation']
        chemin = action['chemin']
        contenu = action.get('contenu')

        if operation == 'ecrire':
            return self.ecrire_fichier(chemin, contenu)
        elif operation == 'lire':
            return self.lire_fichier(chemin)
        elif operation == 'supprimer':
            return self.supprimer_fichier(chemin)

    def executer_action_processus(self, action):
        nom_processus = action['processus']
        operation = action['operation']

        if operation == 'demarrer':
            return subprocess.Popen([nom_processus])
        elif operation == 'arreter':
            return self.arreter_processus(nom_processus)
```

### 3. Actions d'interface utilisateur

**Simulation d'interactions humaines :**
```python
class ActionneurInterface:
    def __init__(self):
        self.automate = pyautogui
        self.selenium = webdriver.Chrome()

    def cliquer_element(self, selecteur):
        """Clique sur un élément web"""
        try:
            element = WebDriverWait(self.selenium, 10).until(
                EC.element_to_be_clickable((By.CSS_SELECTOR, selecteur))
            )
            element.click()
            return {"succes": True, "element": selecteur}
        except Exception as e:
            return {"succes": False, "erreur": str(e)}

    def saisir_texte(self, champ, texte):
        """Saisit du texte dans un champ"""
        try:
            if champ.startswith('web:'):
                # Saisie dans interface web
                element = self.selenium.find_element(By.ID, champ.split(':')[1])
            else:
                # Saisie dans application locale
                self.automate.click(champ)
                self.automate.typewrite(texte)
            return {"succes": True}
        except Exception as e:
            return {"succes": False, "erreur": str(e)}
```

## Architecture modulaire complète

**Figure 4.2 : Architecture complète d'un agent**

```mermaid
graph TB
    subgraph "CAPTEURS"
        A[Données externes] --> B[API]
        C[Interface utilisateur] --> B
        D[Système de fichiers] --> B
        E[Base de données] --> B
        B --> F[Pipeline perception]
    end

    subgraph "TRAITEMENT"
        F --> G[Moteur de règles]
        F --> H[Moteur LLM]
        F --> I[Moteur hybride]

        G --> J[Arbitre]
        H --> J
        I --> J
    end

    subgraph "ACTIONS"
        J --> K[Planificateur]
        K --> L[API externes]
        K --> M[Système]
        K --> N[Interface]
    end

    subgraph "APPRENTISSAGE"
        O[Résultats] --> P[Évaluation]
        P --> Q[Mémoire]
        Q --> H
        Q --> G
    end

    L --> O
    M --> O
    N --> O

    style A fill:#e3f2fd
    style L fill:#f3e5f5
    style Q fill:#e8f5e8
```

## Tableaux de classification des composants

### Classification des capteurs

| Type | Source | Format | Fréquence | Complexité |
|------|--------|--------|-----------|------------|
| **Temps réel** | Capteurs IoT | Flux | Continue | Élevée |
| **Événementiel** | Webhooks | JSON | Irrégulier | Moyenne |
| **Planifié** | APIs | Structuré | Périodique | Faible |
| **Demande** | Interface | Libre | À la demande | Variable |

### Classification des moteurs de raisonnement

| Approche | Avantages | Limites | Cas d'usage |
|----------|-----------|---------|-------------|
| **Règles** | Rapide, Prédictible | Rigide, Maintenance | Automatisation simple |
| **LLM** | Flexible, Contextuel | Coûteux, Variable | Décisions complexes |
| **Hybride** | Adaptatif, Équilibré | Complexe, Latence | Systèmes critiques |

## Synthèse du chapitre

L'architecture interne d'un agent IA est un assemblage sophistiqué de capteurs, moteurs de raisonnement et actionneurs, orchestrés pour créer un système autonome et adaptatif.

**Points clés à retenir :**
1. **Capteurs** : Interface avec le monde, pipeline de traitement
2. **Raisonnement** : De règles simples aux LLM complexes
3. **Actions** : Transformation des décisions en effets concrets
4. **Modularité** : Architecture flexible et extensible

## Questions d'évaluation

1. Quels sont les trois types principaux de capteurs et leurs caractéristiques ?
2. Comparez les approches de raisonnement par règles vs LLM
3. Comment un actionneur transforme-t-il une décision en action concrète ?

---

*📚 Continuer vers [Chapitre 5 : Communication et environnement](./05-communication-environnement.md)*
