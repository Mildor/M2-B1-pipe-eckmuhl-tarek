# Audit Banque Eckmühl — Pipeline scoring crédit conso

> Document à rendre à Klaus Eichmann, qui le transmettra à la DPO de la banque. **Max 2 pages.**
> Public cible : non-technicien — vocabulaire métier, pas de jargon
> scikit-learn.

## 1. Verdict qualité

> 3 à 5 problèmes principaux **chiffrés** + ce que tu as fait pour les
> traiter dans le pipeline.

Exemple de format attendu :

> 1. **<X> % de valeurs « inconnues » sur `<colonne>`** — traitées par
>    <ton choix>. Recommandation : remonter la cause auprès de l'équipe
>    collecte.
> 2. ...

## 2. Verdict éthique

> 2 à 3 alertes principales — variables sensibles, disparate impact
> chiffré, intersectionnalités si pertinentes.

Exemple :

> 1. **`personal_status_sex` est une variable composite** (genre + statut
>    civil dans la même colonne). Anti-pattern : impossible de surveiller
>    séparément le biais par genre vs par statut. Recommandation : **split
>    en 2 colonnes** côté collecte de données.
> 2. **Disparate impact sur `<variable>`** : DI = <ta valeur calculée>
>    (<au-dessus / en dessous> du seuil 4/5). Dis en langage métier quel
>    groupe est moins souvent classé `good_credit`, et de combien.
>    Recommandation : <ton action pour Eckmühl>.
> 3. ...

## 3. Recommandations

> Liste courte d'actions concrètes pour Eckmühl (3-5 items).

- ...
- ...
- ...

## 4. Limites de cet audit

> Ce que tu n'as **pas** fait, et qu'il faudrait faire plus tard.

- Pas de mitigation des biais à ce stade (cf. modules M7-M8 du parcours).
- <une autre limite que tu constates>
- ...

---

*Audit produit par <prénom>, <date>, dans le cadre du brief M2-B1.*