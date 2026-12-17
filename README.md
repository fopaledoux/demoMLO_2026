# Atelier DVC — Telco Customer Churn

Pipeline reproductible de prédiction du churn : `prepare` → `train` → `evaluate`, versionné avec DVC et Git.

## 1. Environnement

```bash
uv sync
```

Dépendances déclarées dans `pyproject.toml` : dvc, pandas, scikit-learn, pyyaml, matplotlib (installées avec `uv add`).

Vérifier :

```bash
uv run dvc version
uv run kaggle --version
```

## 2. Dataset

```bash
mkdir -p data/raw
kaggle datasets download -d blastchar/telco-customer-churn -p data/raw --unzip
mv data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv data/raw/telco_churn.csv
```

Vérifier :

```bash
wc -l data/raw/telco_churn.csv
head -n 2 data/raw/telco_churn.csv
```

## 3. Exécution sans DVC

```bash
python src/prepare.py
python src/train.py
python src/evaluate.py
cat metrics.json
```

## 4. Mise sous DVC

### Étape 2 — Initialiser DVC

dvc = 3.67.1

```bash
git init
dvc init
git add .dvc .dvcignore
git commit -m "chore: initialise DVC"
```

### Étape 3 — Configurer le remote

```bash
mkdir -p /tmp/dvc-storage
dvc remote add -d local /tmp/dvc-storage
dvc remote list
```

### Étape 4 — Versionner le dataset

```bash
dvc add data/raw/telco_churn.csv
git add data/raw/telco_churn.csv.dvc data/raw/.gitignore
git commit -m "data: versionne le dataset Telco"
dvc push
```

Vérification :

```bash
dvc status
cat data/raw/telco_churn.csv.dvc
```

### Étape 5 — Versionner le premier modèle

```bash
python src/prepare.py
python src/train.py
dvc add models/model.pkl
git add models/model.pkl.dvc models/.gitignore
git commit -m "model: versionne le premier modèle"
dvc push
```

### Étape 6 — Passer au pipeline

Avant de déclarer `models/model.pkl` comme sortie de l'étape `train`, retirer son suivi par `dvc add` :

```bash
dvc remove models/model.pkl.dvc
```

Puis créer `dvc.yaml` à partir de l'exemple :

```bash
cp dvc.yaml.example dvc.yaml
```

Les trois étapes de `dvc.yaml` :

| Étape | cmd | deps | params | sorties |
|---|---|---|---|---|
| prepare | `python src/prepare.py` | `src/prepare.py`, `data/raw/telco_churn.csv` | `prepare.test_size`, `prepare.random_state` | `data/processed` |
| train | `python src/train.py` | `src/train.py`, `data/processed/train.csv` | `train.n_estimators`, `train.max_depth`, `train.random_state` | `models/model.pkl` |
| evaluate | `python src/evaluate.py` | `src/evaluate.py`, `models/model.pkl`, `data/processed/test.csv` | — | `metrics.json` (metrics), `reports/confusion_matrix.png` (plots) |

Exécuter le pipeline :

```bash
dvc repro
dvc metrics show
git add dvc.yaml dvc.lock metrics.json data/.gitignore models/.gitignore reports/.gitignore
git commit -m "pipeline: premier run DVC"
```

### Étape 7 — Démontrer la reproductibilité

Modifier `train.n_estimators` dans `params.yaml` (200 → 400), puis :

```bash
dvc repro
dvc metrics diff
```

Observation : `train` et `evaluate` sont rejouées, `prepare` ne l'est pas. DVC compare les empreintes (md5) des dépendances et des paramètres déclarés : `n_estimators` n'est utilisé que par `train`, et `evaluate` dépend de `model.pkl`, qui a changé. Les entrées de `prepare` (script, CSV, `test_size`, `random_state`) sont identiques, donc son résultat est réutilisé depuis le cache.

Résultat de `dvc metrics diff` :

| Métrique | 200 arbres | 400 arbres | Écart |
|---|---|---|---|
| accuracy | 0.807 | 0.8048 | -0.0022 |
| f1 | 0.5841 | 0.575 | -0.0091 |
| roc_auc | 0.8415 | 0.8423 | +0.0008 |

## 5. Commandes DVC essentielles

- `dvc init` : initialise DVC dans le dépôt Git (crée `.dvc/` et `.dvcignore`).
- `dvc remote add` : déclare un stockage distant (`-d` pour le définir par défaut).
- `dvc remote list` : affiche les remotes configurés.
- `dvc add` : met un fichier ou dossier sous DVC (crée un `.dvc` avec son md5 et l'ajoute au `.gitignore`).
- `dvc remove` : retire le suivi d'un `.dvc` ou d'une étape, sans supprimer les données.
- `dvc push` : envoie les données du cache local vers le remote.
- `dvc pull` : récupère depuis le remote les données référencées par les `.dvc` et `dvc.lock`.
- `dvc status` : indique si les données ou le pipeline ont changé par rapport aux empreintes enregistrées.
- `dvc repro` : relance uniquement les étapes du pipeline dont les dépendances ou paramètres ont changé.
- `dvc dag` : affiche le graphe des étapes et de leurs dépendances.
- `dvc metrics show` : affiche les métriques de l'espace de travail.
- `dvc metrics diff` : compare les métriques entre deux versions Git (par défaut `HEAD` et l'espace de travail).

## 6. Dépannage

- Erreur : `Failed to build demomlo-2026 ... Expected a Python module at: src\demomlo_2026\__init__.py`
  Contexte : `uv add pandas scikit-learn pyyaml` après `uv init`.
  Cause : `uv init` a créé un projet packagé (`build-system = uv_build`) qui attend un module Python dans `src/`.
  Solution : supprimer `[project.scripts]` et `[build-system]` de `pyproject.toml` et ajouter `[tool.uv]` avec `package = false`.

- Erreur : `uv run kaggle` → `Failed to spawn: kaggle`
  Contexte : vérification du client Kaggle.
  Cause : `kaggle` n'est pas installé dans l'environnement du projet (absent de `pyproject.toml`).
  Solution : `uv add kaggle` si le téléchargement depuis Kaggle est nécessaire. Ici le CSV était déjà fourni.

## 7. Journal de bord

- Version de DVC : 3.67.1
- Version du client Kaggle : non installé (CSV fourni avec l'atelier)
- Date de téléchargement du dataset : 17 décembre 2026 (fichier présent dans le projet)
- Nombre de lignes et de colonnes du CSV : 7 043 lignes de données (7 044 avec l'en-tête), 21 colonnes
- Remote configuré (nom, chemin) : `local`, `/tmp/dvc-storage`
- Hash DVC du dataset : `3b0bfab28a8101b4e4fdd08025a5c235` (md5)
- Hash DVC du modèle, ou étape qui le produit : étape `train` (md5 `ff92dec10b7d3811a7778c47a0d97f1d` pour 400 arbres)
- Commande unique de reproduction du pipeline : `dvc repro`
- Métrique principale retenue : `roc_auc` (0.8423 avec 400 arbres)
- Paramètre modifié pour la démonstration : `train.n_estimators` (200 → 400)
- Étape rejouée après modification : `train` (puis `evaluate`, qui dépend de `model.pkl`)
- Étape non rejouée après modification : `prepare`
