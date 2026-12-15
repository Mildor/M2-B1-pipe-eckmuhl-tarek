# Ressources M2-B1 — Audit + industrialisation pipe scoring crédit

> Brief associé : **M2-B1**.
> Mode : individuel, en une séance.
> Le brief lui-même est diffusé sur **Simplonline** (énoncé, durées et liens utiles).

Ce dossier `ressources/` est livré dans le **repo template GitHub**
[`Formation-SIMPLON-IA/ia-g2-parcours-m2-b1`](https://github.com/Formation-SIMPLON-IA/ia-g2-parcours-m2-b1).
Si tu lis ce fichier, c'est que tu as déjà cliqué sur **« Use this template »**
et cloné ton repo perso `M2-B1-pipe-eckmuhl-<prénom>`. Pour l'installation
et le démarrage, cf. le [`README.md`](../README.md) à la racine.

---

## 📚 Ordre de mobilisation
Les durées de chaque tâche sont dans l'énoncé Simplonline (une seule source).

| Tâche du brief | Mini-cours associé |
| --- | --- |
| 1. Découverte du dataset | (lecture du `german_credit_raw.csv` directement) |
| 2. Audit qualité | [`01_Audit_qualite_pandas_essentiel.md`](./01_Audit_qualite_pandas_essentiel.md) |
| 3. Audit éthique | [`02_Disparate_impact_essentiel.md`](./02_Disparate_impact_essentiel.md) |
| 4. Choix de prétraitement | [`03_ColumnTransformer_Pipeline_essentiel.md`](./03_ColumnTransformer_Pipeline_essentiel.md) (partie *Concepts clés*) |
| 5. Industrialisation Pipeline, puis 5 bis (adapter) | [`03_ColumnTransformer_Pipeline_essentiel.md`](./03_ColumnTransformer_Pipeline_essentiel.md) (intégral) |
| 6. Synthèse `audit.md` | — |
| ⭐ Extension : Parquet | [`04_Parquet_pyarrow_essentiel.md`](./04_Parquet_pyarrow_essentiel.md) |
| ⭐ Extension : datasheet | [`05_Datasheet_Gebru_essentiel.md`](./05_Datasheet_Gebru_essentiel.md) |

> 💡 **Tu n'es pas obligé·e de lire les mini-cours en amont.** Chacun est conçu
> pour être consulté **au moment où tu en as besoin**, pendant la tâche
> correspondante.

---

## 🎯 Ce qu'on cherche à atteindre

À la fin de M2-B1, tu dois avoir :

- Un **notebook d'audit** propre, de haut en bas, sections claires
  (qualité / éthique / prétraitement)
- Un **Pipeline scikit-learn persisté** (`src/pipeline.joblib`, committé dans
  `main`) rechargeable, validé par `python contract_test.py`
- Un **`audit.md`** lisible par Klaus Eichmann et la DPO (2 pages max, vocabulaire métier)
- Un repo GitHub `M2-B1-pipe-eckmuhl-<prénom>` avec ≥ 3 commits propres et les
  3 preuves dans le README
- ⭐ En extension seulement : un Parquet propre, une datasheet Gebru (premier jet)

→ Compétences visées : **C2 — imiter** + **C3 — imiter puis adapter**.

---

## 🔗 Liens externes

Toutes les URLs externes utilisées dans les mini-cours sont consolidées dans
[`liens_officiels.md`](./liens_officiels.md), vérifiées avant chaque envoi
de brief par l'outillage formateur.

---

## 🆘 Bloqué·e ?

1. **Relis le mini-cours** correspondant à ta tâche actuelle.
2. **Vérifie ton dataset** : le `german_credit_raw.csv` doit avoir 1 000
   lignes et 21 colonnes (20 features + la cible).
3. **Sur `ColumnTransformer`** : commence par un exemple minimal (1 num +
   1 cat) avant d'attaquer Eckmühl.
4. **Demande de l'aide, à l'oral ou par écrit** dans le fil Discord du brief :
   les deux se valent. N'attends pas d'être bloqué·e 30 min sur le même point.

**Garde-fou** : le brief est calibré pour tenir dans la séance. Si tu finis le
socle avant, les extensions sont là ; sinon, rien d'autre à faire.
