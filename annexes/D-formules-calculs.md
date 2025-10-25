# 🔢 Annexe D - Formules et calculs mathématiques

## Algorithmes de machine learning

### 1. 📈 Régression linéaire

**Fonction d'hypothèse :**
```
h(θ) = θ₀ + θ₁x₁ + θ₂x₂ + ... + θₙxₙ
```

**Fonction de coût (Mean Squared Error) :**
```
J(θ) = (1/2m) Σᵢ₌₁^m (h(θ) - y)²
```

**Gradient descent :**
```
θⱼ := θⱼ - α ∂J(θ)/∂θⱼ
```

**Mise à jour des paramètres :**
```
θⱼ := θⱼ - α (1/m) Σᵢ₌₁^m (h(θ) - y)xⱼ
```

**Où :**
- `θ` : paramètres du modèle (intercept θ₀, coefficients θ₁...θₙ)
- `α` : taux d'apprentissage (learning rate)
- `m` : nombre d'exemples d'entraînement
- `x` : variables d'entrée (features)
- `y` : variable cible (target)

#### 🧮 Exemple concret : Prédiction prix immobilier

```python
import numpy as np

# Données d'exemple
X = np.array([[100, 3, 2],   # [surface, pièces, étages]
              [150, 4, 1],
              [200, 5, 2],
              [120, 3, 1]])
y = np.array([300000, 450000, 600000, 360000])  # prix en €

# Ajout de la colonne de biais (x₀ = 1)
X_biais = np.c_[np.ones((4, 1)), X]

# Initialisation des paramètres
theta = np.random.randn(4, 1)  # θ₀, θ₁, θ₂, θ₃
alpha = 0.01  # learning rate
iterations = 1000

# Gradient descent
for iteration in range(iterations):
    # Calcul des prédictions
    predictions = X_biais.dot(theta)

    # Calcul des erreurs
    errors = predictions - y.reshape(-1, 1)

    # Calcul du gradient
    gradient = (2/m) * X_biais.T.dot(errors)

    # Mise à jour des paramètres
    theta = theta - alpha * gradient

print(f"Paramètres finaux: {theta.ravel()}")
# Résultat: [intercept, coeff_surface, coeff_pièces, coeff_étages]
```

### 2. 🧠 Réseaux de neurones

**Propagation avant (Forward Propagation) :**
```
a₁ = σ(w₁x + b₁)  # Couche 1
a₂ = σ(w₂a₁ + b₂)  # Couche 2
...
aₗ = σ(wₗaₗ₋₁ + bₗ)  # Couche de sortie
```

**Fonction d'activation sigmoïde :**
```
σ(z) = 1 / (1 + e⁻ᶻ)
```

**Dérivée de la sigmoïde :**
```
σ'(z) = σ(z)(1 - σ(z))
```

**Fonction ReLU :**
```
ReLU(z) = max(0, z)
```

**Dérivée ReLU :**
```
ReLU'(z) = { 1 si z > 0, 0 sinon }
```

**Fonction de coût pour classification binaire :**
```
J(θ) = - (1/m) Σᵢ₌₁^m [y log(h(x)) + (1-y) log(1-h(x))]
```

**Backpropagation :**
```
δₗ = ∂J/∂zₗ = (aₗ - y) ⊙ σ'(zₗ)  # Erreur couche sortie
δₗ₋₁ = (wₗᵀδₗ) ⊙ σ'(zₗ₋₁)  # Propagation erreur
...
∂J/∂wₗ = aₗ₋₁δₗᵀ  # Gradient poids
∂J/∂bₗ = δₗ  # Gradient biais
```

#### 🧮 Exemple concret : Réseau de neurones pour classification

```python
import numpy as np

class NeuralNetwork:
    def __init__(self, input_size, hidden_size, output_size):
        # Initialisation des poids
        self.W1 = np.random.randn(input_size, hidden_size)
        self.b1 = np.zeros((1, hidden_size))
        self.W2 = np.random.randn(hidden_size, output_size)
        self.b2 = np.zeros((1, output_size))

    def sigmoid(self, z):
        return 1 / (1 + np.exp(-z))

    def sigmoid_derivative(self, z):
        return z * (1 - z)

    def forward(self, X):
        # Couche cachée
        self.z1 = np.dot(X, self.W1) + self.b1
        self.a1 = self.sigmoid(self.z1)

        # Couche de sortie
        self.z2 = np.dot(self.a1, self.W2) + self.b2
        self.a2 = self.sigmoid(self.z2)

        return self.a2

    def backward(self, X, y, output):
        # Erreur couche de sortie
        error_output = y - output
        delta_output = error_output * self.sigmoid_derivative(output)

        # Erreur couche cachée
        error_hidden = delta_output.dot(self.W2.T)
        delta_hidden = error_hidden * self.sigmoid_derivative(self.a1)

        # Gradients
        self.W2 += self.a1.T.dot(delta_output) * learning_rate
        self.b2 += np.sum(delta_output, axis=0, keepdims=True) * learning_rate
        self.W1 += X.T.dot(delta_hidden) * learning_rate
        self.b1 += np.sum(delta_hidden, axis=0, keepdims=True) * learning_rate

# Utilisation
nn = NeuralNetwork(input_size=2, hidden_size=3, output_size=1)
X = np.array([[0, 0], [0, 1], [1, 0], [1, 1]])
y = np.array([[0], [1], [1], [0]])

# Entraînement
for epoch in range(10000):
    output = nn.forward(X)
    nn.backward(X, y, output)
```

### 3. 🎯 Q-Learning (Reinforcement Learning)

**Mise à jour de la Q-table :**
```
Q(s, a) := Q(s, a) + α [r + γ maxₐ' Q(s', a') - Q(s, a)]
```

**Politique ε-greedy :**
```
π(s) = argmaxₐ Q(s, a) avec probabilité 1-ε
π(s) = action aléatoire avec probabilité ε
```

**Exploration vs Exploitation :**
```
Exploration_rate = ε₀ × exp(-décroissance × épisode)
```

**Où :**
- `Q(s, a)` : valeur Q de l'état s et action a
- `α` : taux d'apprentissage (0 < α ≤ 1)
- `γ` : facteur d'actualisation (0 ≤ γ ≤ 1)
- `r` : récompense immédiate
- `ε` : paramètre d'exploration (ε-greedy)

#### 🧮 Exemple concret : Agent de jeu

```python
import numpy as np
import random

class QLearningAgent:
    def __init__(self, actions, learning_rate=0.1, discount_factor=0.95, exploration_rate=1.0):
        self.actions = actions  # [haut, bas, gauche, droite]
        self.learning_rate = learning_rate
        self.discount_factor = discount_factor
        self.exploration_rate = exploration_rate

        # Q-table : états × actions
        self.q_table = {}

    def get_q_value(self, state, action):
        """Obtenir la valeur Q pour un état-action"""
        return self.q_table.get((state, action), 0.0)

    def choose_action(self, state):
        """Choisir une action selon ε-greedy"""
        if random.random() < self.exploration_rate:
            # Exploration : action aléatoire
            return random.choice(self.actions)
        else:
            # Exploitation : meilleure action
            q_values = [self.get_q_value(state, a) for a in self.actions]
            return self.actions[np.argmax(q_values)]

    def update_q_value(self, state, action, reward, next_state):
        """Mise à jour de la Q-table"""
        # Valeur Q actuelle
        current_q = self.get_q_value(state, action)

        # Meilleure action future
        max_future_q = max([self.get_q_value(next_state, a) for a in self.actions])

        # Calcul de la nouvelle valeur Q
        new_q = current_q + self.learning_rate * (
            reward + self.discount_factor * max_future_q - current_q
        )

        # Mise à jour de la Q-table
        self.q_table[(state, action)] = new_q

        # Décroissement du taux d'exploration
        self.exploration_rate *= 0.99  # décroissance de 1% par épisode

# Exemple d'utilisation
agent = QLearningAgent(actions=['haut', 'bas', 'gauche', 'droite'])

# Simulation d'un épisode
state = (0, 0)  # position initiale
for step in range(100):
    action = agent.choose_action(state)
    # Simulation de l'environnement
    next_state = simulate_environment(state, action)
    reward = calculate_reward(next_state)
    agent.update_q_value(state, action, reward, next_state)
    state = next_state
```

### 4. 🔄 Algorithmes d'optimisation avancés

#### Adam Optimization

**Initialisation :**
```
m₀ = 0 (momentum)
v₀ = 0 (variance)
t = 0 (timestamp)
β₁ = 0.9, β₂ = 0.999 (facteurs de décroissance)
ε = 10⁻⁸ (epsilon)
```

**Mise à jour :**
```
t = t + 1
g = ∇J(θ)  # gradient

mₜ = β₁mₜ₋₁ + (1-β₁)g  # momentum
vₜ = β₂vₜ₋₁ + (1-β₂)g²  # variance

m̂ₜ = mₜ / (1-β₁ᵗ)  # correction biais momentum
v̂ₜ = vₜ / (1-β₂ᵗ)  # correction biais variance

θ = θ - α m̂ₜ / (√v̂ₜ + ε)
```

#### RMSprop

**Mise à jour :**
```
E[g²]ₜ = βE[g²]ₜ₋₁ + (1-β)g²
θ = θ - α g / √(E[g²]ₜ + ε)
```

**Où :**
- `β` : facteur de décroissance (typiquement 0.9)
- `α` : learning rate
- `g` : gradient

#### 🧮 Exemple concret : Optimisation d'un agent

```python
class AdamOptimizer:
    def __init__(self, learning_rate=0.001, beta1=0.9, beta2=0.999, epsilon=1e-8):
        self.learning_rate = learning_rate
        self.beta1 = beta1
        self.beta2 = beta2
        self.epsilon = epsilon

        self.m = {}  # momentum
        self.v = {}  # variance
        self.t = 0   # timestamp

    def update(self, params, gradients):
        """Mise à jour des paramètres avec Adam"""
        self.t += 1

        for param_name in params:
            if param_name not in self.m:
                self.m[param_name] = 0
                self.v[param_name] = 0

            # Momentum
            self.m[param_name] = (self.beta1 * self.m[param_name] +
                                 (1 - self.beta1) * gradients[param_name])

            # Variance
            self.v[param_name] = (self.beta2 * self.v[param_name] +
                                 (1 - self.beta2) * gradients[param_name]**2)

            # Correction biais
            m_hat = self.m[param_name] / (1 - self.beta1**self.t)
            v_hat = self.v[param_name] / (1 - self.beta2**self.t)

            # Mise à jour paramètres
            params[param_name] -= (self.learning_rate * m_hat /
                                  (np.sqrt(v_hat) + self.epsilon))

        return params
```

### 5. 🎭 Attention Mechanism (Transformers)

**Score d'attention :**
```
score(q, k) = qᵀk / √d_k
```

**Poids d'attention (softmax) :**
```
αᵢ = softmax(score(q, kᵢ)) = exp(score(q, kᵢ)) / Σⱼ exp(score(q, kⱼ))
```

**Contexte attentionné :**
```
c = Σᵢ αᵢ vᵢ
```

**Multi-Head Attention :**
```
MultiHead(Q, K, V) = Concat(head₁, ..., headₕ) W^O
headᵢ = Attention(QWᵢ^Q, KWᵢ^K, VWᵢ^V)
```

**Position Encoding :**
```
PE(pos, 2i) = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```

#### 🧮 Exemple concret : Attention pour agent conversationnel

```python
import numpy as np

class AttentionMechanism:
    def __init__(self, d_model=512, n_heads=8):
        self.d_model = d_model
        self.n_heads = n_heads
        self.d_k = d_model // n_heads

        # Matrices de projection
        self.W_q = np.random.randn(d_model, d_model)
        self.W_k = np.random.randn(d_model, d_model)
        self.W_v = np.random.randn(d_model, d_model)
        self.W_o = np.random.randn(d_model, d_model)

    def attention(self, Q, K, V):
        """Calcul de l'attention"""
        # Scores d'attention
        scores = np.dot(Q, K.T) / np.sqrt(self.d_k)

        # Softmax pour obtenir les poids
        attention_weights = self.softmax(scores)

        # Contexte attentionné
        context = np.dot(attention_weights, V)

        return context, attention_weights

    def multi_head_attention(self, Q, K, V):
        """Multi-head attention"""
        heads = []

        for i in range(self.n_heads):
            # Projections pour chaque tête
            Q_i = np.dot(Q, self.W_q[i])
            K_i = np.dot(K, self.W_k[i])
            V_i = np.dot(V, self.W_v[i])

            # Attention pour cette tête
            context_i, _ = self.attention(Q_i, K_i, V_i)
            heads.append(context_i)

        # Concaténation des têtes
        concatenated = np.concatenate(heads, axis=-1)

        # Projection finale
        output = np.dot(concatenated, self.W_o)

        return output

    def softmax(self, x):
        """Softmax avec stabilité numérique"""
        x_max = np.max(x, axis=-1, keepdims=True)
        exp_x = np.exp(x - x_max)
        return exp_x / np.sum(exp_x, axis=-1, keepdims=True)
```

### 6. 📊 Métriques de performance avancées

#### Classification

**Matrice de confusion :**
```
        Prédit positif    Prédit négatif
Réel +     TP (True Pos)     FN (False Neg)
Réel -     FP (False Pos)    TN (True Neg)
```

**Métriques dérivées :**
```
Précision = TP / (TP + FP)
Rappel = TP / (TP + FN)
F1-Score = 2 × (Précision × Rappel) / (Précision + Rappel)
Spécificité = TN / (TN + FP)
```

#### Régression

**Métriques robustes :**
```
MAE = (1/n) Σᵢ |yᵢ - ŷᵢ|  # Mean Absolute Error
RMSE = √[(1/n) Σᵢ (yᵢ - ŷᵢ)²]  # Root Mean Squared Error
R² = 1 - SS_res / SS_tot  # Coefficient de détermination
MAPE = (100/n) Σᵢ |(yᵢ - ŷᵢ)/yᵢ|  # Mean Absolute Percentage Error
```

#### 🧮 Exemple concret : Évaluation d'un agent de prédiction

```python
def evaluer_agent_prediction(y_vrai, y_pred):
    """Évaluation complète d'un agent de prédiction"""
    from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

    # Métriques de base
    mae = mean_absolute_error(y_vrai, y_pred)
    mse = mean_squared_error(y_vrai, y_pred)
    rmse = np.sqrt(mse)
    r2 = r2_score(y_vrai, y_pred)

    # Métriques personnalisées pour agents
    mape = np.mean(np.abs((y_vrai - y_pred) / y_vrai)) * 100

    # Score composite agent
    score_agent = (0.3 * (1 - mae/np.mean(y_vrai)) +  # Normalisé MAE
                   0.3 * r2 +                          # R²
                   0.2 * (1 - mape/100) +              # Normalisé MAPE
                   0.2 * (1 / (1 + rmse/np.std(y_vrai))))  # Normalisé RMSE

    return {
        'MAE': mae,
        'RMSE': rmse,
        'R²': r2,
        'MAPE': mape,
        'Score_agent': max(0, score_agent)  # Entre 0 et 1
    }

# Exemple d'usage
y_vrai = np.array([100, 200, 150, 300, 250])
y_pred = np.array([95, 210, 140, 320, 240])

resultats = evaluer_agent_prediction(y_vrai, y_pred)
print(f"Score agent: {resultats['Score_agent']:.3f}")
# Score agent: 0.87 (87% de performance)
```

## Métriques de performance

### 1. Métriques de classification

**Accuracy (Précision) :**
```
Accuracy = (TP + TN) / (TP + TN + FP + FN)
```

**Precision (Précision) :**
```
Precision = TP / (TP + FP)
```

**Recall (Rappel) :**
```
Recall = TP / (TP + FN)
```

**F1-Score :**
```
F1 = 2 * (Precision * Recall) / (Precision + Recall)
```

**AUC-ROC :**
```
AUC = ∫₀¹ TPR(FPR) dFPR
```

**Où :**
- TP : True Positives (Vrais positifs)
- TN : True Negatives (Vrais négatifs)
- FP : False Positives (Faux positifs)
- FN : False Negatives (Faux négatifs)
- TPR : True Positive Rate = Recall
- FPR : False Positive Rate = FP / (FP + TN)

### 2. Métriques de régression

**Mean Absolute Error (MAE) :**
```
MAE = (1/n) Σᵢ₌₁^n |yᵢ - ŷᵢ|
```

**Mean Squared Error (MSE) :**
```
MSE = (1/n) Σᵢ₌₁^n (yᵢ - ŷᵢ)²
```

**Root Mean Squared Error (RMSE) :**
```
RMSE = √(MSE) = √[(1/n) Σᵢ₌₁^n (yᵢ - ŷᵢ)²]
```

**R² Score (Coefficient de détermination) :**
```
R² = 1 - SS_res / SS_tot
```

**Où :**
- `SS_res = Σ(yᵢ - ŷᵢ)²` (Somme des carrés des résidus)
- `SS_tot = Σ(yᵢ - ȳ)²` (Somme totale des carrés)
- `ȳ` : moyenne de y

### 3. Métriques de similarité

**Similarité cosinus :**
```
cos(θ) = (A · B) / (||A|| ||B||)
     = Σᵢ AᵢBᵢ / (√Σᵢ Aᵢ² √Σᵢ Bᵢ²)
```

**Distance euclidienne :**
```
d(A, B) = √Σᵢ (Aᵢ - Bᵢ)²
```

**Distance de Manhattan :**
```
d(A, B) = Σᵢ |Aᵢ - Bᵢ|
```

**Similarité de Jaccard :**
```
J(A, B) = |A ∩ B| / |A ∪ B|
```

## Algorithmes d'optimisation

### 1. Gradient Descent

**Vanilla Gradient Descent :**
```
θ := θ - α ∇J(θ)
```

**Stochastic Gradient Descent (SGD) :**
```
Pour chaque exemple i :
θ := θ - α ∇J(θ; xⁱ, yⁱ)
```

**Mini-batch Gradient Descent :**
```
Pour chaque batch de k exemples :
θ := θ - α ∇J(θ; xⁱ⁺ᵏ, yⁱ⁺ᵏ)
```

### 2. Adam Optimization

**Initialisation :**
```
m₀ = 0 (momentum)
v₀ = 0 (variance)
t = 0 (timestamp)
```

**Mise à jour :**
```
t = t + 1
g = ∇J(θ)  # gradient

mₜ = β₁mₜ₋₁ + (1-β₁)g  # momentum
vₜ = β₂vₜ₋₁ + (1-β₂)g²  # variance

m̂ₜ = mₜ / (1-β₁ᵗ)  # correction biais momentum
v̂ₜ = vₜ / (1-β₂ᵗ)  # correction biais variance

θ = θ - α m̂ₜ / (√v̂ₜ + ε)
```

**Paramètres par défaut :**
- `α = 0.001` (learning rate)
- `β₁ = 0.9` (momentum)
- `β₂ = 0.999` (variance)
- `ε = 10⁻⁸` (epsilon)

## Probabilités et statistiques

### 1. Distributions de probabilité

**Distribution normale (Gaussienne) :**
```
f(x) = (1/σ√2π) e^(-½((x-μ)/σ)²)
```

**Où :**
- `μ` : moyenne
- `σ` : écart-type
- `σ²` : variance

**Distribution de Bernoulli :**
```
P(X = 1) = p
P(X = 0) = 1-p
```

**Distribution binomiale :**
```
P(X = k) = C(n,k) pᵏ (1-p)^(n-k)
```

**Où :**
- `C(n,k) = n! / (k!(n-k)!)` (coefficient binomial)

### 2. Tests statistiques

**Test t de Student :**
```
t = (x̄ - μ) / (s/√n)
```

**Où :**
- `x̄` : moyenne de l'échantillon
- `μ` : moyenne de la population
- `s` : écart-type de l'échantillon
- `n` : taille de l'échantillon

**Test du χ² (Khi-deux) :**
```
χ² = Σᵢⱼ (Oᵢⱼ - Eᵢⱼ)² / Eᵢⱼ
```

**Où :**
- `Oᵢⱼ` : valeur observée
- `Eᵢⱼ` : valeur attendue

## Traitement du langage naturel

### 1. Modèles de langage

**Perplexité :**
```
PPL = 2^(-1/N Σᵢ log₂ P(wᵢ|w₁...wᵢ₋₁))
```

**Où :**
- `N` : longueur de la séquence
- `P(wᵢ|w₁...wᵢ₋₁)` : probabilité du mot wᵢ sachant les mots précédents

**BLEU Score (pour traduction automatique) :**
```
BLEU = BP × exp(Σᵢ wᵢ log pᵢ)
```

**Où :**
- `BP` : Brevity Penalty
- `wᵢ` : poids de la précision n-gram
- `pᵢ` : précision n-gram

### 2. Embeddings

**Word2Vec - Skip-gram :**
```
Objectif : maximiser Σ (log P(wₒ|w_c) + log P(w_c|wₒ))
```

**CBOW (Continuous Bag of Words) :**
```
Objectif : maximiser Σ log P(w_c|wₒ₁, wₒ₂, ..., wₒₖ)
```

**GloVe (Global Vectors) :**
```
J = Σᵢⱼ f(Xᵢⱼ) (wᵢᵀwⱼ + bᵢ + bⱼ - log Xᵢⱼ)²
```

**Où :**
- `Xᵢⱼ` : nombre de co-occurrences de mots i et j
- `f(x)` : fonction de pondération
- `wᵢ, wⱼ` : embeddings des mots i et j

## Réseaux de neurones avancés

### 1. Attention Mechanism

**Attention score :**
```
score(q, k) = qᵀk / √d_k
```

**Attention weights :**
```
αᵢ = softmax(score(q, kᵢ)) = exp(score(q, kᵢ)) / Σⱼ exp(score(q, kⱼ))
```

**Contexte attentionné :**
```
c = Σᵢ αᵢ vᵢ
```

**Où :**
- `q` : query vector
- `kᵢ` : key vector i
- `vᵢ` : value vector i
- `d_k` : dimension des clés

### 2. Transformers

**Multi-Head Attention :**
```
MultiHead(Q, K, V) = Concat(head₁, ..., headₕ) W^O
```

**Où :**
```
headᵢ = Attention(QWᵢ^Q, KWᵢ^K, VWᵢ^V)
```

**Position Encoding :**
```
PE(pos, 2i) = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```

## Métriques de performance pour agents IA

### 1. Performance globale

**Score composite :**
```
Score = w₁P₁ + w₂P₂ + ... + wₙPₙ
```

**Où :**
- `Pᵢ` : performance de la métrique i
- `wᵢ` : poids de la métrique i
- `Σ wᵢ = 1`

### 2. Métriques de robustesse

**Robustesse face aux perturbations :**
```
Robustesse = (1/N) Σᵢ (1 - |P_original - P_perturbe| / P_original)
```

**Où :**
- `P_original` : performance sur données originales
- `P_perturbe` : performance sur données perturbées
- `N` : nombre de tests de perturbation

### 3. Métriques de généralisation

**Generalization Gap :**
```
Gap = |P_train - P_test|
```

**Où :**
- `P_train` : performance sur données d'entraînement
- `P_test` : performance sur données de test

**Stability Score :**
```
Stability = 1 - σ_P / μ_P
```

**Où :**
- `σ_P` : écart-type des performances
- `μ_P` : moyenne des performances

## Calculs de complexité

### 1. Complexité temporelle

**Notation Big O :**
- `O(1)` : temps constant
- `O(log n)` : temps logarithmique
- `O(n)` : temps linéaire
- `O(n log n)` : temps quasi-linéaire
- `O(n²)` : temps quadratique
- `O(2^n)` : temps exponentiel

### 2. Complexité spatiale

**Backpropagation :**
```
Espace = O(n * m)
```

**Où :**
- `n` : nombre de paramètres
- `m` : taille du batch

**Attention Mechanism :**
```
Espace = O(n²)
```

**Où :**
- `n` : longueur de la séquence

## Métriques éthiques

### 1. Fairness Metrics

**Disparate Impact :**
```
DI = P(Y=1|A=a) / P(Y=1|A=b)
```

**Statistical Parity :**
```
SP = |P(Ŷ=1|A=a) - P(Ŷ=1|A=b)|
```

**Equal Opportunity :**
```
EO = |P(Ŷ=1|Y=1,A=a) - P(Ŷ=1|Y=1,A=b)|
```

### 2. Privacy Metrics

**Differential Privacy :**
```
ε-DP : P(M(D) ∈ S) ≤ e^ε P(M(D') ∈ S)
```

**Où :**
- `M` : mécanisme de randomisation
- `D, D'` : datasets adjacents
- `ε` : paramètre de privacy

### 3. Transparency Metrics

**Explicabilité :**
```
Expl = (1/n) Σᵢ I(explanationᵢ is faithful to model)
```

**Où :**
- `I` : fonction indicatrice
- `n` : nombre d'explications

---

*📚 Retour au [livre principal](../README.md)*
