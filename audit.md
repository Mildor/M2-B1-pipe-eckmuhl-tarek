# Audit Banque Eckmühl — Chaîne de préparation du scoring crédit conso

> **Destinataires** : Klaus Eichmann (Lead Risk & Compliance) et la DPO de la Banque Eckmühl.
> **Périmètre** : 1 000 dossiers historiques de crédit à la consommation (20 critères initiaux + complément `customer_segment`).

---

## 1. Verdict qualité

Le fichier principal est techniquement complet (1 000 lignes, 0 doublon, 0 champ vide), mais l'audit met en évidence **5 points de vigilance chiffrés** :

1. **Informations absentes encodées en texte (« faux complets »)** : trois critères masquent l'absence d'information sous forme de libellés — *statut du compte courant* (`no checking account` : **39,4 %**, 394 dossiers), *épargne* (`unknown / no savings` : **18,3 %**, 183 dossiers) et *patrimoine* (`unknown / no property` : **15,4 %**, 154 dossiers).
   - *Traitement appliqué* : conservés comme catégories explicites, car l'absence de compte ou d'épargne constitue une information bancaire réelle.
2. **Valeurs manquantes sur le complément commercial (`customer_segment`)** : **3,7 %** des dossiers (37 sur 1 000) ne disposent pas de segment renseigné.
   - *Traitement appliqué* : intégration du segment selon sa progression commerciale naturelle (`basic` → `plus` → `premium` → `private`), avec remplacement automatique des valeurs manquantes par la catégorie majoritaire (`basic`).
3. **Montants de crédit extrêmes (`credit_amount`)** : **7,2 %** des dossiers (72 crédits) dépassent le seuil statistique haut de **7 882 DM**, jusqu'à **18 424 DM** (pour une médiane à 2 320 DM).
   - *Traitement appliqué* : dossiers conservés après vérification métier (financements légitimes de véhicules ou de projets professionnels sur durées longues) ; tous les critères numériques sont ramenés sur une échelle comparable dans la chaîne de préparation.
4. **Critère combiné asymétrique (`personal_status_sex`)** : la colonne mélange genre et statut marital, en regroupant toutes les femmes dans une seule catégorie (**31,0 %**, 310 dossiers) tandis que les hommes sont répartis en trois statuts distincts (**69,0 %**, 690 dossiers).
   - *Traitement appliqué* : anomalie documentée sans modification manuelle de la source, à corriger côté collecte.
5. **Catégories très rares et déséquilibre de l'historique** : certains motifs de prêt représentent autour de 1 % des dossiers (`retraining` : **0,9 %**, 9 dossiers ; `domestic appliances` et `others` : **1,2 %**, 12 dossiers chacun) et les clients non-étrangers ne représentent que **3,7 %** (37 dossiers). Enfin, la cible historique est déséquilibrée : **70,0 %** de bons crédits (700) contre **30,0 %** de mauvais crédits (300).
   - *Traitement appliqué* : conservés et tracés ; la chaîne de préparation gère automatiquement toute catégorie inédite rencontrée en production.

---

## 2. Verdict éthique

L'audit éthique mesure le **Disparate Impact (DI)** sur les données historiques : ratio entre le taux de bon crédit du groupe le plus défavorisé (groupe exposé) et celui du groupe de référence. Selon la **règle des 4/5**, un **DI inférieur à 0,80** constitue un signal d'alerte de disparité indirecte.

1. **Alerte prioritaire — Travailleurs étrangers (`foreign_worker`) : DI = 0,777 (< 0,80)**
   Les travailleurs étrangers (**69,3 %** de bons crédits sur 963 dossiers) constituent le groupe exposé : ils ont environ **22,3 % de chances en moins** d'être classés bon crédit que les non-étrangers (**89,2 %** sur 37 dossiers). Le seuil des 4/5 est franchi. Bien que le groupe de référence soit restreint (37 dossiers), ce signal doit être examiné par la DPO avant toute mise en production.
2. **Genre et statut marital (`personal_status_sex`) : DI = 0,897 (≥ 0,80)**
   En regroupant la colonne par genre, les femmes (**64,8 %** de bons crédits, 310 dossiers) ont environ **10,3 % de chances en moins** que les hommes (**72,3 %**, 690 dossiers). Le seuil des 4/5 n'est pas franchi, mais la fusion du genre et du statut marital dans une même colonne constitue un défaut de conception : elle empêche d'auditer séparément ces deux critères protégés et peut masquer des écarts plus forts entre sous-groupes.
3. **Âge (`age`, seuil à la médiane de 33 ans) : DI = 0,876 (≥ 0,80)**
   Les emprunteurs de moins de 33 ans (**65,2 %** de bons crédits, 483 dossiers) ont environ **12,4 % de chances en moins** que les 33 ans et plus (**74,5 %**, 517 dossiers). Pas de franchissement du seuil 4/5, mais un écart de près de 9 points à garder sous surveillance.
4. **Risque lié au segment commercial (`customer_segment`)**
   L'ajout du segment client (`basic` à `private`) introduit un critère fortement corrélé au niveau de richesse et de patrimoine. Utiliser ce segment pour scorer un crédit conso comporte un **risque de biais socio-économique indirect** (renforcement d'inégalités d'accès au crédit). Ce point est signalé à la DPO pour arbitrage métier et réglementaire.

---

## 3. Recommandations pour la Banque Eckmühl

- **Séparer genre et statut marital à la source** : scinder `personal_status_sex` en deux champs distincts côté collecte afin de pouvoir contrôler chaque critère protégé indépendamment.
- **Arbitrer l'usage des variables sensibles et de `customer_segment` avec la DPO** : décider formellement, avant l'entraînement du futur modèle, quelles variables protégées ou proxys socio-économiques sont autorisés, exclus ou encadrés.
- **Documenter les libellés « inconnus » et surveiller les manquants** : clarifier avec les équipes métier la différence entre « absence de compte/épargne » et « information non renseignée », et suivre le taux de valeurs manquantes de `customer_segment` (3,7 %).
- **Déployer uniquement via la chaîne de préparation industrialisée** : utiliser systématiquement l'objet de préparation validé et testé (48 variables prêtes, 0 valeur manquante, résultat reproductible) pour garantir la traçabilité demandée par la conformité.

---

## 4. Limites de cet audit

- **Audit des données historiques uniquement** : aucun modèle de scoring n'a été entraîné à ce stade ; les écarts mesurés reflètent l'historique bancaire et ne préjugent pas encore du comportement final d'un futur algorithme.
- **Aucune correction (mitigation) des biais appliquée** : conformément au périmètre de la mission, cet audit identifie et chiffre les risques ; les mesures de remédiation seront étudiées lors de la phase ultérieure de gouvernance IA.
- **Taille d'échantillon limitée** : le jeu de données ne compte que 1 000 dossiers (dont seulement 37 clients non-étrangers), ce qui rend certaines proportions sensibles aux variations statistiques.
- **Indicateur unique** : la règle des 4/5 est un premier filtre de détection ; elle devra être complétée par d'autres métriques d'équité et par une analyse des effets croisés (ex. âge × genre) lors de l'évaluation du futur modèle.

---

*Audit produit par Tarek, 15/12/2026, dans le cadre de la mission FastIA — Banque Eckmühl (brief M2-B1).*
