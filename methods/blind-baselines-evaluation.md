# Baselines aveugles et évaluation sans biais (dates, n-grams, biais temporel, MIMIR, splits IID)

## Principe (définition, formules clés)

Une évaluation MIA n'a de sens que si un classifieur qui **n'interroge pas le modèle** fait au mieux
le hasard (AUC = 0,5, TPR = FPR) (Das et al. 2024, Section 3.1). Si membres et non-membres diffèrent
déjà par leur contenu (dates, vocabulaire, format), une MIA peut obtenir une bonne AUC en détectant ce
décalage et non l'appartenance. Les baselines aveugles mesurent ce décalage :

- **Détection de dates** (Das, §3.2) : prédire membre si $\max(\text{dates}(x)) < \tau$ (regex ;
  variante arXiv : années dans les clés `\cite`, §4.1.4).
- **Sac de mots** (Das, §3.2 ; Meeus 2025, §IV-B) : classifieur sur comptes de 1-grams, 80/20 ou
  validation croisée ; Meeus utilise une random forest (500 arbres, profondeur 2, >= 10 exemples par
  feuille, mots présents dans >= 5 % des documents).
- **n-grams gloutons** (Das, §3.2) : choisir itérativement le n-gram ($n \in [1,5]$, mots ou
  caractères) de meilleur rapport TPR/FPR jusqu'à la FPR visée ;
  $\hat{y}(x) = \mathbb{1}\{\exists g \in G : g \subset x\}$. Cible le régime faible FPR.
- **Recouvrement de n-grams** (Duan 2024, §3.2.2), diagnostic de représentativité des non-membres :
  $\mathrm{ov}_n(x) = \frac{1}{m-n+1}\sum_{i}\mathbb{1}\{\exists y \in D : x_i \dots x_{i+n-1} \subset y\}$.
  On compare sa distribution sur les non-membres à celle d'un échantillon de membres mis de côté
  (Duan, §4).

Côté protocole : préférer un **split IID** (train/test randomisé publié : Pile, DataComp, DCLM) ou,
à défaut, un contrôle a posteriori (RDD : données juste avant / juste après le cutoff) (Meeus 2025,
§VI).

## Variantes (une ligne par variante / papier)

- MIMIR (Duan 2024) : benchmark Pile train/test IID, 7 domaines dont GitHub, dédupliqué 13-gram 0,8 ou 7-gram 0,2.
- Détection de dates, sac de mots, n-grams gloutons sur 8 jeux publiés (Das 2024, Tab. 1-2).
- Sac de mots random forest sur 6 jeux a posteriori et 3 jeux randomisés (Meeus 2025, Tab. II-III).
- RDD arXiv février vs mars 2023 pour OpenLLaMA (Meeus 2025, §VI-D).
- Séquences injectées randomisées (copyright traps CroissantLLM) comme setup contrôlé (Meeus 2025, §VI-B).
- Fine-tuning sur un sous-ensemble aléatoire comme setup IID peu coûteux (Meeus 2025, §VI-C).

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)

**Aucun accès au modèle n'est nécessaire pour les baselines aveugles** : ni logprobs, ni génération,
ni poids, ni modèle de référence. Il faut seulement les textes (le code) et les labels d'une partie
du jeu pour entraîner le classifieur. Le recouvrement de n-grams demande en plus l'accès au corpus
d'entraînement (ou à un échantillon de membres connus, par ex. The Stack). Le split IID suppose un
modèle dont le corpus et le split sont publiés (Pythia/Pile, DCLM) ; les séquences injectées
supposent un marquage préalable.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)

Évaluation au niveau du **jeu de données** (le benchmark est-il biaisé ?), à partir de prédictions
par extrait ou document. Sortie : score continu (probabilité du classifieur) résumé en AUC et TPR à
faible FPR ; règle binaire pour dates et n-grams gloutons.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)

| Papier | Modèle | Benchmark | Métrique | Résultat | Source |
|---|---|---|---|---|---|
| Duan 2024 | Pythia-dedup 12B | Pile IID, Wikipedia / Pile entière | AUC des MIA | 0,516-0,579 / 0,511-0,558 | Tab. 1 |
| Duan 2024 | Pythia-dedup 12B | Pile IID, **GitHub** | AUC zlib | 0,690 | Tab. 1 |
| Duan 2024 | Pythia-dedup 12B | Wikipedia décalé dans le temps | AUC Ref | 0,796 | Tab. 3 |
| Duan 2024 | Pythia-dedup 12B | GitHub, non-membres <= 20 % 7-gram | AUC zlib | 0,908 | Tab. 2 |
| Duan 2024 | aucun | recouvrement 7-gram moyen GitHub vs Wikipedia | % | 76,9 vs 32,5 | §3.2.2 |
| Das 2024 | aucun (aveugle) | WikiMIA | TPR@5%FPR | 94,7 % (MIA : 43,2 %) | Tab. 1 |
| Das 2024 | aucun | BookMIA | AUC | 91,4 % (MIA : 88,0 %) | Tab. 1 |
| Das 2024 | aucun | Gutenberg | TPR@1%FPR | 55,1 % (MIA : 18,8 %) | Tab. 1 |
| Meeus 2025 | aucun (sac de mots) | WikiMIA / ArXivMIA | AUC | 0,99 / 0,60 | §IV-B |
| Meeus 2025 | aucun | MIMIR 13-gram 0,8, GitHub | AUC | 0,68 | §VI-A |
| Meeus 2025 | Pythia-dedup 6.9B | MIMIR sans GitHub, 11 MIA | AUC | 0,468-0,539 | Tab. IV |
| Meeus 2025 | aucun | RDD arXiv fév. vs mars 2023 | AUC | 0,534 | §VI-D |

## Testé sur du code ? (oui/non, détails)

Partiellement. Duan 2024 et Meeus 2025 incluent le sous-domaine **GitHub de la Pile** : c'est le
domaine où les MIA semblent le mieux marcher (AUC 0,69), mais Duan l'attribue à la décontamination
13-gram qui, vu le recouvrement naturel du code (licences, signatures, balises ; 76,9 % de 7-grams
partagés), ne garde que des non-membres atypiques (Annexe B.3) ; Meeus le confirme avec un sac de
mots à 0,68 sur MIMIR-GitHub et exclut GitHub de son benchmark recommandé (Tab. VI). StackMIA (Stack
Exchange, contient du code) est biaisé aussi (Meeus, Tab. II). Das 2024 ne traite aucun jeu de code.

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)

Oui pour les baselines aveugles : elles ne touchent pas au modèle. Mais elles ne détectent rien
sur le modèle ; elles valident le jeu d'évaluation. Le remède "split IID" est **inapplicable** aux
modèles fermés (corpus inconnu) : pour GPT-5 / Gemini, seul un contrôle a posteriori (RDD,
appariement, baseline aveugle obligatoire) est possible, avec un cutoff connu de façon imprécise.

## Coût (requêtes / passes forward / générations par échantillon)

Zéro requête au modèle. Coût CPU d'un classifieur sac de mots ou TF-IDF (secondes à minutes).
Le recouvrement de n-grams contre un gros corpus (The Stack) demande un index (Bloom filter ou
suffix array, cf. Groeneveld et al. 2023 cité par Duan) : coût de construction non négligeable.

## Avantages

- Gratuit, rapide, interprétable (mots prédictifs = cause du biais).
- Indispensable pour qu'une AUC de MIA soit interprétable.
- Fonctionne quel que soit le modèle, y compris fermé.

## Limites et biais

- **Borne inférieure** du décalage : une AUC aveugle proche de 0,5 ne prouve pas l'absence de biais
  (Meeus §VI-A ; Das §3.2).
- La déduplication a posteriori peut créer un biais au lieu d'en retirer (MIMIR-GitHub, 7-gram 0,2).
- Même un mois d'écart crée un biais exploitable ("GPT-4", "iccvfinalcopy", Das §4.1.5).
- Les classifieurs aveugles utilisent une partie des labels ; c'est un outil d'audit, pas une attaque.
- La frontière membre / non-membre est floue pour du code très dupliqué (Duan §3.2.2, §5).

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)

Règles concrètes pour construire un jeu membres / non-membres de code sans biais :
1. **Préférer un split IID** quand le corpus est public : Pile train/test (Pythia, GPT-Neo). Le
   GitHub de MIMIR n'est pas propre tel quel (Meeus Tab. VI) : utiliser le split Pile brut et mesurer
   le biais nous-mêmes.
2. **Fine-tuning contrôlé** : tirer aléatoirement des fonctions d'un même pool, en fine-tuner la
   moitié sur un petit modèle de code ; seul setup vraiment IID pour le code récent.
3. Si on doit utiliser une date (modèles fermés) : **RDD**, fenêtre étroite autour du cutoff
   (+/- 1 mois), même source, même filtre, même langage, même distribution de longueur ; label
   documenté par la date du premier commit du fichier, pas la date de création du dépôt.
4. **Nettoyer les marqueurs datables** avant tout scoring : en-têtes de licence et copyright,
   dates, numéros de version, `requirements`/imports de bibliothèques récentes, noms de modèles.
5. **Dépôts disjoints** : aucun dépôt ni auteur partagé entre membres et non-membres, ni entre
   train et test du classifieur aveugle (analogue au contrôle auteur de Das §4.1.2).
6. **Dédupliquer de façon symétrique** (même filtre pour membres et non-membres), puis comparer les
   distributions de recouvrement 7- et 13-gram contre The Stack ; choisir le seuil qui ne fait pas
   monter l'AUC aveugle (Meeus §VI-A).

Baselines aveugles à implémenter (src/codetrace/eval, aucune dépendance au modèle) :
- regex de dates et d'années (licences, commentaires, changelogs) ;
- détecteur de syntaxe / API récentes (version minimale de Python, `match`, f-strings imbriquées, versions de dépendances) ;
- TF-IDF ou comptes de tokens de code + régression logistique et la random forest de Meeus ;
- n-grams gloutons (tokens et caractères) pour TPR@1%FPR ;
- histogrammes de recouvrement de n-grams.
Toutes en validation croisée 10 plis, AUC et TPR@1%/5%FPR avec IC bootstrap, publiées à côté de chaque MIA.

Lien avec authentique vs perturbé : le score différentiel $s(x) - s(\tilde{x})$ compare deux
versions **du même extrait**, ce qui annule en partie les traits de contenu (date, sujet) ; c'est un
argument fort pour CodeTrace, à vérifier en montrant que la baseline aveugle appliquée au jeu ne
prédit pas ce différentiel. Les perturbations ne doivent pas elles-mêmes retirer ou ajouter des
marqueurs datables (sinon le biais revient par la perturbation). Duan §5 montre qu'un membre modifié
d'un token est classé non-membre : il faut documenter ce que devient le label d'un extrait perturbé.

## Papiers lus (liste des fiches notes/)

- notes/duan2024-do-mias-work.md
- notes/das2024-blind-baselines.md
- notes/meeus2025-sok-rushing-nowhere.md (lecture ciblée)

## Fiche résumé

Famille : baselines aveugles (sans modèle) et protocoles d'évaluation sans biais
Accès : aucun accès au modèle ; textes + labels ; corpus d'entraînement pour le recouvrement de n-grams
Niveau : audit du jeu de données (prédictions par extrait), AUC / TPR@faible FPR
Code testé : partiellement (Pile-GitHub / MIMIR-GitHub, StackMIA) ; biais fort détecté sur GitHub dédupliqué
API fermées : oui pour la baseline (ne touche pas au modèle) ; split IID impossible, seulement RDD / contrôles
Coût : zéro requête ; CPU négligeable, sauf index n-gram sur The Stack
Force principale : révèle qu'une AUC de MIA peut venir du jeu et non du modèle
Faiblesse principale : borne inférieure seulement ; ne prouve jamais l'absence de biais
Priorité CodeTrace : haute (baseline obligatoire)
