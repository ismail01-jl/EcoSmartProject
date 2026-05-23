# 📋 EcoSmartX — Historique des Prompts

> Projet : **EcoSmartX** — Classification et estimation de la valeur des déchets recyclables  
> Stack : Python · FastAPI · React + Vite · Tailwind CSS · Scikit-learn · XGBoost · NLTK · MLflow  
> Période : 2026

---

## Module 1 & 2 — Analyse du Notebook ML

### Prompt 1
> *"This is my ML file check my work."*

**Résumé de la réponse :**
- Analyse complète du dataset (10 500 lignes, 9 colonnes)
- Résumé des 3 méthodes d'imputation (Médiane, KNN, IterativeImputer)
- IterativeImputer retenu (RMSE = 187.17)
- Traitement des outliers par IQR clipping
- Feature Engineering : StandardScaler + OrdinalEncoder + LabelEncoder
- Split 70/15/15

**Modèles de classification :**
| Modèle | Accuracy |
|---|---|
| Random Forest | 0.9568 ✅ |
| XGBoost | 0.9556 |
| Decision Tree | 0.9556 |
| KNN | 0.9537 |
| SVM | 0.9530 |
| Logistic Regression | 0.9359 |

**Modèles de régression :**
| Modèle | R² |
|---|---|
| XGBoost | 0.6926 ✅ |
| Random Forest | 0.6781 |
| Ridge | 0.5657 |

---

## — Backend FastAPI

### Prompt 2
> *"I'm now working on the backend part with FastAPI. Can you please tell me how to get started with the backend?"*

**Résumé de la réponse :**
- Structure du projet FastAPI
- Chargement des modèles `.pkl` avec joblib
- Schéma `RecyclingLot` avec Pydantic
- 3 endpoints POST : `/predict/categorie`, `/predict/prix`, `/predict/full`
- Fonction `preprocess()` pour normaliser et encoder les inputs

### Prompt 3
> *"What I don't understand is if we have the model ML, why would we need to have a DB and create new data?"*

**Résumé de la réponse :**
- ML model = le **cerveau** (prédit)
- Database = la **mémoire** (historique, timestamps, rapports)
- Flow idéal : prédire + sauvegarder en une seule requête POST

---

### Prompt 4 — Modules 3, 4, 5 Backend
> *"Here is the rest of the work of the model from module 3 to module 5 what you suggest adding besides Visualisation des clusters (PCA) and Assistant Intelligent (NLP)"*

**Résumé de la réponse :**
- Chargement de 5 nouveaux modèles : `kmeans`, `pca`, `tfidf`, `nlp_clf`
- Nouveaux endpoints :
  - `GET /clustering/stats` → métriques K-Means
  - `GET /clustering/pca-data` → 500 points PCA
  - `POST /predict/cluster` → cluster d'un nouveau lot
  - `POST /predict/nlp` → prédiction depuis texte (TF-IDF + Naive Bayes)

---

## — Frontend React + Vite

### Prompt 5
> *"how to manage file .env?"*

**Résumé de la réponse :**
- Création de `api.js` avec toutes les fonctions fetch
- Variable `VITE_API_URL` dans `.env` qui contient la connexion avec le backend

---

### Prompt 6
> *"Fix the FormPage"*
---

### Prompt 7
> *"Do you think I can change my form to be a real-time prediction form ?"*

**Résumé de la réponse :**
- Remplacement du `onSubmit` par un `useEffect` qui écoute tous les états

---

### Prompt 8

> *"Let's work on Dashboard page UI"*

### Prompt 9
> *"Add PCA scatter plot and clustering stats to Dashboard"*

---

## — Déploiement

### Prompt 10
> *"This is my Dockerfile and when I try to deploy it on Render this error shown up: ModuleNotFoundError: No module named 'schemas'"*

**Résumé de la réponse :**
- Le WORKDIR `/app` ne correspond pas à l'emplacement de `schemas/`
- Fix recommandé : `cd /app/app && uvicorn main:app`
- Ajout des fichiers `__init__.py` dans chaque sous-dossier
- Structure correcte confirmée

---

### Prompt 11
> *"/predict/nlp works only in local, crashes with 500 on Render"*

**Résumé de la réponse :**
- Cause : données NLTK absentes sur le serveur Render
- Fix 1 (Dockerfile) : télécharger les données NLTK au build
- Fix 2 (main.py) : télécharger au runtime dans `/tmp/nltk_data`
- Les deux fixes combinés pour maximum de fiabilité

```dockerfile
RUN python -c "import nltk; \
    nltk.download('punkt'); \
    nltk.download('stopwords'); \
    nltk.download('wordnet'); \
    nltk.download('punkt_tab')"
```

```python
NLTK_DATA_PATH = "/tmp/nltk_data"
os.makedirs(NLTK_DATA_PATH, exist_ok=True)
nltk.data.path.append(NLTK_DATA_PATH)
for resource in ['punkt', 'stopwords', 'wordnet', 'punkt_tab']:
    nltk.download(resource, download_dir=NLTK_DATA_PATH, quiet=True)
```