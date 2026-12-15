# M2-B1 — Squelette repo (Banque Eckmühl, audit et pipeline)

> **Repo template GitHub.** Clique sur **« Use this template »** en haut à
> droite de cette page → **Create a new repository** → nomme-le
> `M2-B1-pipe-eckmuhl-<prenom>` sur **ton** compte GitHub personnel.
> C'est ce nouveau repo que tu clones pour travailler.
>
> **Seul `main` est corrigé.** Un travail resté sur une autre branche
> n'existe pas pour la correction. Tu rends en déposant le lien de ton repo
> sur Simplonline.

L'énoncé complet est publié sur **Simplonline** : c'est lui qui fait foi pour
les durées, les tâches, les livrables et les critères. Ce README est ton
tableau de bord. Le déroulé du jour est donné par la formatrice.

---

## 🚀 Démarrage

Python **3.11**, un environnement virtuel par repo (ne réutilise pas celui d'un autre brief).

```bash
# 0. Clone ton repo perso fraîchement créé
git clone git@github.com:<ton-user>/M2-B1-pipe-eckmuhl-<prenom>.git
cd M2-B1-pipe-eckmuhl-<prenom>

# 1. Environnement virtuel (Python 3.11)
python3.11 -m venv .venv && source .venv/bin/activate   # Linux/macOS
# .venv\Scripts\activate                                # Windows
#    ▸ Avec uv : uv venv --python 3.11 && source .venv/bin/activate
#      (un `uv venv` n'embarque PAS pip : utilise `uv pip install -r requirements.txt`)

# 2. Dépendances
pip install -r requirements.txt

# 3. Vérification des bibliothèques
python -c "import sklearn, pandas, pyarrow; print('OK')"   # doit afficher : OK

# 4. Premier geste : renomme le notebook avec ton prénom
git mv notebooks/M2-B1_template.ipynb notebooks/M2-B1_<prenom>_audit.ipynb
```

### Noyau Jupyter : le notebook doit utiliser ton `.venv`

1. Avec le `.venv` activé, lance `jupyter notebook` **depuis la racine du repo**, puis ouvre `notebooks/M2-B1_<prenom>_audit.ipynb`.
2. Dans la première cellule, exécute `import sys; sys.executable`. Le résultat doit finir par `.venv/bin/python` (Windows : `.venv\Scripts\python.exe`). Si oui, c'est bon.
3. Sinon, depuis le terminal (`.venv` activé) :
   ```bash
   python -m ipykernel install --user --name m2b1 --display-name "m2b1"
   ```
   puis, dans le notebook, menu **Kernel > Change kernel > m2b1**, et relance l'étape 2.

> Le dataset `german_credit_raw.csv` et le complément
> `german_credit_supplement.csv` sont **déjà dans `data/`** : rien à télécharger.

---

## 📁 Structure du repo

```
M2-B1-pipe-eckmuhl-<prenom>/
├── data/
│   ├── german_credit_raw.csv          # fourni (versionné)
│   ├── german_credit_supplement.csv   # fourni — complément customer_segment (tâche 5 bis)
│   └── german_credit_clean.parquet    # produit en extension (versionné)
├── scripts/
│   └── generate_supplement.py         # (repro) régénère le complément, seed 42
├── notebooks/
│   └── M2-B1_template.ipynb           # à renommer en M2-B1_<prenom>_audit.ipynb (git mv, cf. Démarrage)
├── src/
│   ├── preprocess.py                  # squelette Pipeline avec TODO
│   └── pipeline.joblib                # produit en tâche 5, COMMITÉ dans main
├── ressources/                        # 📚 mini-cours d'appui (lecture juste-à-temps)
├── contract_test.py                   # à compléter (expected_n_features), tâche 5 bis
├── audit.md                           # à remplir (max 2 pages, lisible par Klaus Eichmann et la DPO)
├── datasheet.md                       # extension : premier jet Gebru
├── requirements.txt
├── .gitignore
└── README.md (ce fichier — à compléter avec tes 3 preuves)
```

**Règle `pipeline.joblib`** : `src/pipeline.joblib` est un livrable du socle.
Il est **commité dans `main`**. Il est écrit à `src/pipeline.joblib` par la
cellule de sauvegarde du notebook, ou par `python src/preprocess.py` lancé à la
racine du repo. Le `.gitignore` ignore les autres `.joblib`, mais pas celui-là.

---

## 🧭 Ordre des tâches

Les durées et le détail de chaque tâche sont dans l'énoncé Simplonline.

| # | Tâche | Mini-cours |
|---|---|---|
| 1 | Découverte : charge le CSV, repère la cible et les variables sensibles | — |
| 2 | Audit qualité : manquants, outliers, types, au moins 4 visualisations | [`01`](./ressources/01_Audit_qualite_pandas_essentiel.md) |
| 3 | Audit éthique : déséquilibre de la cible, disparate impact sur au moins 2 variables sensibles | [`02`](./ressources/02_Disparate_impact_essentiel.md) |
| 4 | Choix de prétraitement : remplis les 3 listes de `src/preprocess.py` | [`03`](./ressources/03_ColumnTransformer_Pipeline_essentiel.md) (*Concepts clés*) |
| 5 | Industrialisation : `Pipeline` + `ColumnTransformer`, persisté dans `src/pipeline.joblib` | [`03`](./ressources/03_ColumnTransformer_Pipeline_essentiel.md) |
| 5 bis | Adapter : le complément `customer_segment` arrive, intègre-le au pipeline, justifie ton encodage, renseigne `expected_n_features` et lance `python contract_test.py` | [`03`](./ressources/03_ColumnTransformer_Pipeline_essentiel.md) |
| 6 | Synthèse : `audit.md` (verdict qualité, verdict éthique, recommandations) | — |

Ordre de mobilisation détaillé : [`ressources/README.md`](./ressources/README.md).

⭐ **Extensions**, seulement si le socle (tâches 1 à 6 et les 3 preuves) est
bouclé : Parquet et réflexe stockage ([`04`](./ressources/04_Parquet_pyarrow_essentiel.md)),
premier jet de `datasheet.md` ([`05`](./ressources/05_Datasheet_Gebru_essentiel.md)),
recalcul des DI avec Fairlearn. Elles sont valorisées, jamais bloquantes.

---

## 🔁 Commandes pour reproduire (à coller telles quelles dans ton README)

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python src/preprocess.py
```

## 📤 Rendre ton travail

```bash
git add -A
git commit -m "feat(audit): <ce que contient ce commit>"
git push origin main
git ls-files src/pipeline.joblib   # doit afficher : src/pipeline.joblib
```

---

## 🧾 Les 3 preuves à coller ici (à la place d'une démo)

Colle-les dans cette section de ton README, une fois ton pipeline committé.

1. **Sortie de `python contract_test.py`** (la ligne « Contract test OK », avec le nombre de colonnes en sortie).
2. **Tes DI chiffrés** : pour chaque variable sensible auditée, groupe exposé, groupe de référence, DI, et verdict (en dessous ou non du seuil 4/5).
3. **Preuve que le pipeline est dans `main`** : la sortie de ces deux commandes.
   ```sh
   git ls-files src/pipeline.joblib
   python -c "import hashlib, pathlib; p = pathlib.Path('src/pipeline.joblib'); print(p.stat().st_size, hashlib.sha256(p.read_bytes()).hexdigest())"
   ```

<!-- Colle tes 3 preuves sous ce commentaire. -->

### Preuve 1 — Sortie de `python contract_test.py`

```text
Contract test OK — 5 lignes préservées, 48 colonnes en sortie, aucun NaN, transformation déterministe.
```

### Preuve 2 — Disparate Impact (DI) chiffrés (cible : `good_credit`, 70,0 % / 30,0 %)

| Variable sensible | Groupe exposé (taux `good_credit`) | Groupe de référence (taux `good_credit`) | DI | Verdict (seuil 4/5 = 0,80) |
|---|---|---|---|---|
| `foreign_worker` | `yes` (69,3 %, n = 963) | `no` (89,2 %, n = 37) | **0,777** | **ALERTE** (`DI < 0,80` — 22,3 % de chances en moins) |
| `personal_status_sex` (`female` vs `male`) | `female` (64,8 %, n = 310) | `male` (72,3 %, n = 690) | **0,897** | **OK** (`DI >= 0,80` — variable composite à scinder) |
| `age` (`< 33` vs `>= 33`, médiane = 33) | `age < 33` (65,2 %, n = 483) | `age >= 33` (74,5 %, n = 517) | **0,876** | **OK** (`DI >= 0,80` — à surveiller) |

### Preuve 3 — `src/pipeline.joblib` committé dans `main` (suivi Git + taille & SHA-256)

```text
src/pipeline.joblib
3329 b0ddd843760abbc6d61a2e62db5a1807d1c63bb74db546b206d65d2d31d30de8
```

---

## ✅ Checklist de rendu
- [x] Tout est dans `main` (seul `main` est corrigé)
- [x] `src/pipeline.joblib` est committé (`git ls-files src/pipeline.joblib` l'affiche)
- [x] Le notebook `notebooks/M2-B1_tarek_audit.ipynb` s'exécute de haut en bas sans erreur (*Restart & Run All*)
- [x] `python contract_test.py` passe
- [x] `audit.md` : 2 pages max, vocabulaire métier, DI chiffrés, recommandations
- [x] Les 3 preuves sont collées dans ce README, avec les 3 lignes de la section « Commandes pour reproduire »
- [x] Au moins 3 commits `type(scope): description`
- [ ] Lien du repo déposé sur Simplonline

---

## ✏️ Conventions de code
- Python 3.11
- Type hints sur toutes les signatures publiques
- Pas de `print` dans le notebook (utilise `display()` ou la valeur en dernière ligne de la cellule) ni dans les fonctions de `src/` (seul le bloc `__main__` de `src/preprocess.py` peut afficher)
- `random_state=42` partout où il y a de l'aléa
- `pathlib.Path` pour les chemins (pas de `os.path`)

---

## 🆘 Bloqué·e ?
1. Relis le mini-cours correspondant à ta tâche (cf.
   [`./ressources/README.md`](./ressources/README.md)).
2. Si tu butes sur **`ColumnTransformer`** : fais un exemple ultra-minimal en
   console (1 numérique + 1 catégorielle), puis remonte vers ton vrai dataset.
3. Si le notebook ne trouve pas `sklearn` ou `pyarrow` : ton noyau n'est pas
   celui de ton `.venv`.
4. Demande de l'aide, **à l'oral ou par écrit** dans le fil Discord du brief :
   les deux se valent. Par écrit, colle la commande lancée et le message
   d'erreur complet. N'attends pas 30 min sur le même point.
