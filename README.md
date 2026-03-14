# 🌱 AgriSmart CI

> **Système de recommandation agricole intelligent pour la Côte d'Ivoire**  
> Aide les agriculteurs à identifier les cultures les plus rentables selon leur profil

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--learn-1.3+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Flask-3.0+-000000?style=for-the-badge&logo=flask&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
</p>

---

## 📌 Contexte

**Institution :** ENSEA Abidjan — ISE3, Semestre 6  
**UE :** Méthodes de la Data Science — Machine Learning Avancé  
**Auteur :** Edoh Yawo Anderson  

La Côte d'Ivoire est l'un des piliers agricoles de l'Afrique subsaharienne. Ce projet développe un **système de scoring et de recommandation** pour aider les agriculteurs à maximiser leur rentabilité en fonction de leur région, capital et profil agronomique.

---

## 🎯 Objectif

Apprendre une fonction de scoring de rentabilité :

```
f : X → ℝ
```

où `X` est l'espace des profils **agriculteur × culture**, et `f(x)` est le **score de rentabilité prédit**.

---

## 🗂️ Structure du projet

```
AgriSmart-CI/
│
├── notebooks/
│   ├── AgriSmart_CI_Semaine1_EDA.ipynb             # EDA & construction du dataset
│   ├── AgriSmart_CI_Semaine2_Regularisation.ipynb  # Feature engineering & régularisation
│   ├── AgriSmart_CI_Semaine3_Recommandation.ipynb  # Système de recommandation KNN
│   └── AgriSmart_CI_Semaine4_Deploiement.ipynb     # API Flask & déploiement
│
├── data/
│   └── agrismart_ci_dataset_S1.csv                 # Dataset simulé 
│
├── api/
│   ├── app_flask.py                                # API REST Flask (5 endpoints)
│   └── templates/
│       └── index.html                              # Interface SPA HTML/CSS/JS
│
├── models/
│   └── agrismart_model/                            # Modèles sérialisés (pickle)
│       ├── ridge.pkl
│       ├── rf.pkl
│       ├── scaler.pkl
│       └── feat_cols.pkl
│
├── requirements.txt                                # Dépendances Python
├── .gitignore
└── README.md
```

---

## 🔬 Pipeline ML — 4 Semaines

### Semaine 1 — EDA & Construction du Dataset
- Dataset simulé de **800 observations** (200 agriculteurs × ~4 cultures)
- Calibré sur le marché ivoirien réel : 5 régions (Sud-Forêt, Centre, Nord, Est, Ouest)
- Variables : région, culture, capital initial, pluviométrie, prix de vente, ROI, score composite
- Audit qualité, analyse des distributions, matrices de corrélation

### Semaine 2 — Feature Engineering & Régularisation
- Transformations logarithmiques (`log_capital`, `log_prix`)
- Création de `marge_brute_ha` (variable économique clé)
- Encodage One-Hot des variables catégorielles
- Comparaison : **OLS → Ridge (L2) → LASSO (L1) → Elastic-Net**
- Sélection du meilleur λ par cross-validation

### Semaine 3 — Système de Recommandation
- **Matrice utilité** agriculteur × culture (sparsité ~66%)
- **Filtrage collaboratif KNN** : similarité cosinus inter-agriculteurs
- **Recommandation basée contenu** : profil agronomique
- **Système hybride** : combinaison pondérée KNN + contenu
- Évaluation : Precision@k, NDCG

### Semaine 4 — Déploiement
- Pipeline complet sérialisé avec `pickle`
- **API REST Flask** avec 5 endpoints
- Interface **SPA** HTML/CSS/JS (thème nature/terre)
- Stratégie **ε-greedy** (exploration vs exploitation)

---

## 🚀 Lancer le projet

### 1. Cloner le repo
```bash
git clone https://github.com/<ton-username>/AgriSmart-CI.git
cd AgriSmart-CI
```

### 2. Créer un environnement virtuel
```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows
```

### 3. Installer les dépendances
```bash
pip install -r requirements.txt
```

### 4. Lancer les notebooks (dans l'ordre)
```bash
jupyter notebook notebooks/
```
> ⚠️ Lancer les notebooks dans l'ordre S1 → S2 → S3 → S4, car chaque semaine dépend de la précédente.

### 5. Lancer l'API Flask
```bash
cd api
python app_flask.py
```
Accéder à l'interface : [http://localhost:5000](http://localhost:5000)

---

## 🌐 API Endpoints

| Endpoint | Méthode | Description |
|---|---|---|
| `/` | GET | Interface UI/UX SPA |
| `/health` | GET | Statut API + métriques modèle |
| `/cultures` | GET | Liste et stats des cultures |
| `/agriculteurs` | GET | Liste des IDs agriculteurs |
| `/agriculteur/<id>/cultures` | GET | Cultures testées par un agriculteur |
| `/recommandation` | POST | Top-5 cultures recommandées |

### Exemple de requête
```bash
# Recommandations pour l'agriculteur A006
curl http://localhost:5000/agriculteur/A006/cultures

# Test santé de l'API
curl http://localhost:5000/health
```

---

## 📊 Résultats

| Modèle | RMSE Train | RMSE Test | Notes |
|---|---|---|---|
| OLS (baseline) | faible | élevé | Overfitting |
| Ridge (L2) | ✅ | ✅ | Meilleur équilibre |
| LASSO (L1) | ✅ | ✅ | Sélection de features |
| Elastic-Net | ✅ | ✅ | Compromis L1+L2 |

---

## 🛠️ Stack technique

| Domaine | Outils |
|---|---|
| Data manipulation | `pandas`, `numpy` |
| Machine Learning | `scikit-learn` |
| Visualisation | `matplotlib`, `seaborn` |
| API | `Flask` |
| Sérialisation | `pickle` |
| Notebooks | `Jupyter` |

---

## 👤 Auteur

**Edoh Yawo Anderson**  
Étudiant ISE3 — ENSEA Abidjan  

---

## 📄 Licence

Ce projet est réalisé dans un cadre académique — ENSEA Abidjan, 2025-2026.
