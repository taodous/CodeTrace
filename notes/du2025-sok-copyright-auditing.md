# Fiche : Du, Zhou, Chen, Zhang, Su, Cheng, Chen, Zhang 2025, SoK: Dataset Copyright Auditing in Machine Learning Systems

Statut : lue le 2026-12-09. Source : **pas le PDF local**. Le fichier
papers/watermarking/du2025-sok-copyright-auditing.pdf (et la copie téléchargée depuis arXiv) est
chiffré et l'outil de lecture le refuse ; aucun outil shell n'était disponible pour le déchiffrer.
La fiche est faite à partir de la version HTML arXiv v2 (https://arxiv.org/html/2410.16618v2,
révisée le 2025-05-25, CC BY 4.0), lue section par section via un outil de récupération qui
paraphrase. Conséquences :
- **pas de numéros de page** : les renvois sont faits par section, tableau et figure ; les pages
  sont « à revérifier » sur le PDF ;
- les colonnes à symboles du Tableau I (Access, Dataset Modification, Auxiliary Dataset, Code) sont
  perdues dans le HTML extrait : « à revérifier » ;
- tous les chiffres ci-dessous ont été lus dans le HTML ; les incohérences texte / tableaux relevées
  sont signalées au point 5 et doivent être confirmées sur le rendu PDF avant citation dans le rapport.

## 1. Référence

```bibtex
@inproceedings{du2025sok,
  author    = {Du, Linkang and Zhou, Xuanru and Chen, Min and Zhang, Chusong and Su, Zhou and
               Cheng, Peng and Chen, Jiming and Zhang, Zhikun},
  title     = {{SoK}: Dataset Copyright Auditing in Machine Learning Systems},
  booktitle = {2025 IEEE Symposium on Security and Privacy (SP)},
  year      = {2025},
  publisher = {IEEE},
  doi       = {10.1109/SP61157.2025.00025},
  eprint    = {2410.16618},
  archivePrefix = {arXiv}
}
```

## 2. Problème et hypothèse (3 phrases)

Un propriétaire de dataset (l'auditeur) soupçonne qu'un modèle a été entraîné sans autorisation
sur ses données et veut le vérifier ; les méthodes existantes reposent sur des hypothèses (accès,
données auxiliaires, modification du dataset) différentes et ne testent la robustesse que sur une
partie du pipeline ML, ce qui les rend incomparables (Abstract, Sec. I). Le SoK systématise 27
papiers (Tableau I, Sec. II) en deux paradigmes, intrusif (le dataset est modifié avant
publication) et non intrusif (empreintes tirées du comportement du modèle), puis évalue 11
méthodes sur un même banc d'essai couvrant préparation des données, entraînement et déploiement
(Sec. V). Thèse implicite : les méthodes intrusives auditent mieux mais coûtent en performance et en
discrétion, et aucune n'est encore adaptée aux LLM ni ne fournit de garanties formelles (Sec. V-B, VI).

## 3. Méthode (cadre et taxonomie)

### 3.1 Formalisation (Sec. II-A)

Acteurs : un propriétaire de dataset (auditeur, accès complet à son dataset) et un modèle suspect
(adversaire qui a eu accès aux données, entraîne et monétise des modèles). L'audit est une fonction
de décision binaire (Éq. 1) :

$$\mathcal{A}: \; g\big(x, f(x)\big) \to \{0, 1\}$$

où $x$ est le dataset cible, $f$ le modèle suspect, 1 = violation. Granularité : échantillon,
utilisateur ou dataset. Accès au modèle : boîte noire (entrées / sorties, jugé « the most general
and challenging audit scenario ») ou boîte blanche ; en boîte noire, validation sur probabilités
(posteriors) ou label-only. Adversaire adaptatif évoqué (filtrage des échantillons marqués avant
entraînement), sans modèle formel complet.

### 3.2 Taxonomie (Sec. II-B, III, IV)

Critère racine : la méthode modifie-t-elle le dataset original ? Deux paradigmes, cinq sous-catégories.

**Intrusif** (Sec. III), le dataset est marqué avant diffusion :
1. **Backdoor-based (BA)**, deux axes : ciblé / non ciblé et label empoisonné / label propre.
   T&P : Li et al. [50], étendu au texte et aux graphes [20, 55] ; T&C : Tang et al. [19] ;
   U&P / U&C : Li et al. [40]. Vérification par test d'hypothèse comparant les sorties sur
   échantillons bénins et marqués (pas de formule explicite, Sec. III-B).
2. **Radioactive data (RDA)** : marque isotrope $\alpha u$ ($\lVert u \rVert_2 = 1$) dans l'espace
   des features (Sablayrolles et al. [17]) ; sans marquage, la similarité cosinus entre les poids et
   la direction suit une loi bêta incomplète, et le test détecte une augmentation significative
   (Sec. III-C). Aussi : data isotopes [49], Guo et al. [54], **FunctionMarker [31]** (texte, LLM).
3. **Style transformation (STA)** : Zou et al. [45] (conversion RGB vers YIQ), Li et al. [64]
   (style transfer + méta-classifieur) ; permet l'audit au niveau utilisateur (Sec. III-D).

**Non intrusif** (Sec. IV), aucune modification, mais presque toujours un dataset auxiliaire :
4. **Decision boundary-based (DBA)** : distance à la frontière de décision comme empreinte ; dataset
   inference de Maini et al. [18] (MinGD), label-only MIA de Choo et al. [41], Li et Zhang [24].
   Trois variantes de décision : seuil prédéfini, régresseur de confiance + test d'hypothèse sur la
   moyenne, ou comptage des classes sur N perturbations $x + \Delta_i$ (Sec. IV-B).
5. **Model behavior-based (MBA)** : probabilités de sortie ou représentations cachées ; seuil sur
   la loss (Sablayrolles et al. [43]), discriminateurs entraînés [42, 23, 69, 39, 70], test de
   log-vraisemblance [53] (Dziedzic et al., dataset inference pour modèles auto-supervisés),
   compacité de l'espace latent [71], FACE-AUDITOR [38] au niveau utilisateur (Sec. IV-C).

Les MIA sont incluses dans le SoK parce qu'elles peuvent servir l'audit. Distinction faite en
Sec. VII : l'audit de dataset suppose une connaissance complète du dataset (ce qui autorise le
marquage) et raisonne sur des lots d'échantillons, alors qu'une MIA vise un échantillon individuel.

### 3.3 Critères de comparaison (colonnes du Tableau I, Sec. II)

| Critère | Valeurs |
|---|---|
| Data (niveau protégé) | Sample / User / Dataset |
| Domain | D1 image, D2 texte, D3 tabulaire, D4 audio, D5 graphe |
| Task | C classification, R régression, RL |
| Tech. | MI, DI (dataset inference), B (backdoor), CT (color transformation), SF (spurious features) |
| Access | boîte noire, boîte blanche, ou les deux |
| Dataset Modification | modification de $x$ et/ou de $y$, ou aucune |
| Auxiliary Dataset | nécessaire ou non |
| Stealthiness Testing | discrétion évaluée ou non (méthodes qui modifient le dataset) |
| Robustness Testing | étapes testées : S1 préparation des données, S2 entraînement, S3 déploiement |
| Code | code publié ou non |

Six observations tirées du Tableau I (Sec. II-C) : couverture des trois granularités ; quasi tout
en classification (les méthodes reposent sur posteriors ou labels) ; domaine image dominant ;
la plupart en boîte noire (trois travaux en boîte blanche) ; presque toutes demandent soit un
dataset modifié soit un dataset auxiliaire ; discrétion et robustesse sont centrales mais testées
à des étapes différentes, donc non comparables.

Cinq « takeaways », un par sous-catégorie (Sec. III-B2, III-C2, III-D2, IV-B2, IV-C2) :
- BA : T&P le plus efficace et fonctionne en label-only, mais modifier les vrais labels nuit à la
  discrétion ; U&C plus discret ; non ciblé difficile à prouver si le modèle est peu précis.
- RDA : beaucoup d'échantillons marqués requis pour une preuve statistique ; décalage de
  distribution et perte de performance.
- STA : grand espace de styles, audit par utilisateur ; exige une expertise du transfert de style.
- DBA : réservé à la classification ; choix du seuil difficile ; tests d'hypothèse plus précis mais
  plus coûteux.
- MBA : applicable plus largement (y compris non supervisé) ; dépend d'un dataset auxiliaire qui
  peut ne pas suivre la distribution réelle.

## 4. Setup expérimental (Sec. V-A)

- Méthodes : BA1 (ciblé, BadNets [26]), BA2 (clean label, BadNets), BA3 (ciblé, blended [27]),
  BA4 (clean label, blended), U&P et U&C [40], RDA [17], STA [45] ; non intrusives : DBA (MinGD
  [18]), MBA1 (classifieur binaire sur les sorties), MBA2 (régresseur sur les sorties).
- Données : CIFAR-10 (D1), CIFAR-100 (D2), PubFig (D3). Non intrusives : CIFAR-10 seulement.
- Modèles : ResNet-18 (M1), VGG-19 (M2). 100 epochs, batch 32, SGD lr 1e-3.
- Taux de marquage $\gamma \in \{0.01, 0.05, 0.1\}$.
- Non intrusif : CIFAR-10 coupé en A / B (cible / shadow) ; fingerprint set de 1000 échantillons
  (100 par classe) ; classifieur de l'auditeur à 3 couches linéaires (lr 5e-3), régresseur à 2 couches.
- « Membres » / « non-membres » : modèle entraîné sur le dataset cible (marqué) vs sur le dataset
  shadow ; **pas de biais temporel possible** (même distribution, split aléatoire), mais aussi
  aucune situation réaliste de distribution shift.
- Métriques : B-Acc (précision avant marquage), W-Acc (après marquage), **A-Acc = taux de détection
  correcte** du watermark ou de l'empreinte. Ni AUC, ni TPR à bas FPR, ni intervalles de confiance,
  ni nombre de répétitions (non indiqués dans le HTML).
- Scénarios : Ideal ; Prac. 1 / Prac. 2 = 4 augmentations (flip, crop, cutout, bruit gaussien,
  dataset x5) + DP-SGD (bruit 0.8 / 1.0) ; Adv. 1 = fine-tuning propre 10 epochs ; Adv. 2 =
  Neural Cleanse [78] ; Adv. 3 = bruit gaussien (écart-type 0.01) sur la sortie normalisée.
- Tableaux II et III : décompte des modèles et datasets utilisés dans la littérature (ResNet-18
  dans 13 études, CIFAR-10 dans 19 ; LSTM 4, WordCNN 3, IMDB 6, DBpedia 3 pour le texte).

## 5. Résultats clés

Toutes les valeurs sont des A-Acc (%) ou des variations de W-Acc (points) lues dans le HTML.

| Résultat | Valeur | Source |
|---|---|---|
| A-Acc max, intrusif (BA1, $\gamma$=0.1, CIFAR-10 / ResNet-18) | 96.9 (W-Acc 83.42 vs B-Acc 91.09) | Tab. IV |
| A-Acc RDA / STA ($\gamma$=0.1, même config) | 95.97 / 95.2 | Tab. IV |
| A-Acc backdoors clean label BA2 / BA4 ($\gamma$=0.1) | 84.5 / 87.01 | Tab. IV |
| A-Acc U&P / U&C ($\gamma$=0.1) | 88.43 / 84.23 | Tab. IV |
| A-Acc non intrusif : DBA / MBA1 / MBA2 | 82.39 / 72.27 / 76.44 | Tab. IV (alignement à revérifier) |
| Meilleur BA1 sur toutes configs | 97.40 (D1M2) | Tab. V |
| Coût STA en W-Acc (idéal) | -27.14 (D1M1) à -40.10 (D2M1) | Tab. V |
| Coût U&P en W-Acc | entre -2.09 et +0.44 | Tab. V |
| Robustesse adversariale BA1 / BA3 / RDA | perte max 11.30 (BA3, D1M1, Adv. 2 : 96.20 vers 84.90) | Sec. V-B, Tab. VII |
| Robustesse BA4 | perte max annoncée 40.94 dans le texte ; plus grande perte lue dans le tableau 33.50 (D1M1, Adv. 3 : 87.01 vers 53.51) | Sec. V-B, Tab. VII, **à revérifier** |
| Attaque la plus efficace contre les clean label | perturbation de sortie (Adv. 3) | Sec. V-B |

Conclusions énoncées (Sec. V-B) : en idéal, intrusif > non intrusif (96.9 vs 82.39) car le
watermark crée un lien indépendant des features normales ; les méthodes intrusives dégradent la
tâche ; augmentations et DP-SGD affectent peu l'A-Acc des intrusives ; les backdoors ciblés
restent les plus robustes ; guide de choix en Fig. 8 (intrusif seulement si on peut modifier le
dataset et si le réentraînement est faisable, sinon DBA ou MBA selon la tâche ; BA par défaut).

Incohérences relevées entre texte et tableaux (à vérifier sur le PDF avant citation) :
- le texte donne la plus forte baisse de W-Acc de STA à 32.73 (D3M1), alors que le Tableau V
  contient -40.10 (D2M1) ;
- le texte annonce une baisse d'A-Acc des intrusives « up to 5.6% » en scénario pratique (RDA,
  D2M1) et une baisse de W-Acc de 32.86 ; le Tableau VI contient des baisses d'A-Acc plus
  grandes (RDA D1M1 Prac. 1 : 95.97 vers 90.13 ; STA D2M1 Prac. 1 : 94.88 vers 87.52) et le 32.86
  n'a pas été retrouvé ;
- le 40.94 de BA4 (adversarial) n'a pas été retrouvé dans le Tableau VII ;
- cellule BA2 D2M2 du bloc Ideal du Tableau VI (90.41 / 73.78) différente du Tableau VII
  (84.78 / 83.99, cohérent avec le Tableau V).

## 6. Limites et biais

Listées par les auteurs :
- observations centrées sur l'image ; les cadres d'évaluation sont dits applicables au texte,
  audio, tabulaire et graphe, sans le montrer (Sec. VIII) ;
- presque toutes les méthodes visent la classification (Obs. 2, Sec. II-C) ;
- trois directions ouvertes (Sec. VI) : (1) cadre d'évaluation complet sur tout le pipeline,
  type boîte à outils red team / blue team inspirée d'Adversarial Robustness Toolbox ; (2) outils
  d'audit pour LLM et modèles multimodaux : le pré-entraînement à grande échelle et multi-source
  **dilue le signal d'audit**, les méthodes sont mono-modales ; pistes : domain watermarking
  [54, 31] fondé sur des échantillons difficiles, optimisation de prompts [92] ; (3) garanties
  formelles : « Only a handful of methods offer formal assurances » ; seuils et classifieurs
  entraînés jugés peu interprétables et fragiles quand la distribution du dataset auxiliaire
  diffère de celle audité ; recommandation de rapporter la précision à plusieurs niveaux de
  significativité.
- L'introduction annonce « six open problems » ; le HTML ne les énumère pas explicitement sous ce
  nom (à revérifier sur le PDF).

Nos remarques :
- Métrique A-Acc seule : pas d'AUC, pas de TPR à bas FPR, pas d'intervalles de confiance ni de
  répétitions rapportées ; incompatible avec nos règles (CLAUDE.md) et peu comparable aux papiers MIA.
- Banc d'essai vision uniquement (CIFAR, PubFig, ResNet, VGG), entraînement from scratch 100
  epochs : très loin d'un LLM pré-entraîné.
- Membres / non-membres issus d'un split aléatoire du même dataset : le biais temporel, problème
  central pour les LLM (Duan et al. 2024), n'est jamais discuté. La seule mention apparentée est le
  risque de décalage de distribution du dataset auxiliaire (takeaway IV-C2, direction 3).
- Rien sur le code source ni les modèles de code ; aucune mention de CodeMark, CoProtector ou des
  MIA spécifiques aux LLM (Min-K%, etc.) dans les passages lus. Pour les LLM : seulement
  FunctionMarker [31], PromptCARE [34] et Digger [35], et une remarque sur la mémorisation verbatim
  des œuvres populaires [90, 91].
- Les incohérences texte / tableaux du point 5 fragilisent la citation de chiffres du texte.

## 7. Réutilisable pour CodeTrace

- **Cadre conceptuel pour l'état de l'art** (section « approches proactives : marquage ») : la
  dichotomie intrusif / non intrusif situe CodeTrace (non intrusif, niveau échantillon, boîte
  noire ou grise) face à CodeMark, CoProtector, STAMP, copyright traps (intrusifs).
- **Grille de critères du Tableau I** réutilisable telle quelle pour methods/tableau_comparatif.md :
  granularité, accès, modification du dataset, dataset auxiliaire, discrétion, étapes de
  robustesse S1 / S2 / S3, code publié.
- **Découpage du pipeline en S1 / S2 / S3** pour organiser nos tests de robustesse (perturbations
  du code = S1 ; fine-tuning = S2 ; API qui tronque / bruite les logprobs ou ne renvoie que top-k = S3).
- Distinction MIA (échantillon) vs audit de dataset (lot) : justifie d'agréger nos scores par dépôt
  pour un test au niveau dataset en plus de l'AUC par extrait.
- Pas de lien GitHub repéré dans le HTML lu (colonne Code du Tableau I illisible) : à revérifier
  sur le PDF.

## 8. Idées d'expériences

- Ajouter à nos résultats une lecture « audit de dataset » : agréger les scores MIA sur N extraits
  d'un même dépôt et faire un test d'hypothèse (comme les DBA / MBA avec test), en rapportant la
  puissance à plusieurs niveaux de significativité (direction 3, Sec. VI).
- Tester la robustesse de nos scores à des opérations S3 côté API (bruit ou arrondi des logprobs,
  top-k seulement), inspirées du scénario Adv. 3 qui est le plus destructeur pour les méthodes
  clean label.
- Si un volet proactif est envisagé : comparer, sur un petit modèle de code fine-tuné, un marquage
  intrusif (SPT CodeMark) et notre score non intrusif, avec la même métrique (AUC, TPR à 1 % FPR),
  pour reproduire l'écart intrusif / non intrusif du Tableau IV dans le domaine du code.

## Questions ouvertes

- Numéros de page, contenu des colonnes à symboles du Tableau I, liste explicite des « six open
  problems » et incohérences du point 5 : à vérifier sur le PDF déchiffré (par exemple
  `qpdf --decrypt` puis pdftotext).
- La dilution du signal par le pré-entraînement massif (direction 2) rend-elle les méthodes
  intrusives aussi inefficaces que les MIA sur les LLM de code ? Les papiers dédiés (Meeus et al.
  2024 copyright traps, Rastogi et al. 2025 STAMP) sont plus pertinents que ce SoK sur ce point.
