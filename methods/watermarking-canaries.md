# Approches proactives : watermarking des données, canaris et copyright traps

## Principe (définition, formules clés)

L'auteur du contenu le marque AVANT publication, puis teste le modèle suspect sur ce marquage.
Contrairement aux MIA passives, la vérité terrain est contrôlée (c'est l'auteur qui a injecté la
marque), ce qui supprime le biais de distribution entre membres et non-membres.
Trois mécanismes :
- **Copyright trap / canari** (Meeus 2024) : injecter une séquence unique $M_D$ répétée $n_{rep}$
  fois, puis MIA au niveau séquence sur $M_D$ contre des séquences générées par le même procédé et
  non injectées. Score Ratio : $\alpha = \mathcal{L}_{LM}(X) / \mathcal{L}_{LM_{ref}}(X)$ avec
  $\mathcal{L}_{LM}(X) = -\frac{1}{L}\sum_i \log LM(t_i \mid t_{<i})$.
- **Backdoor marking** (CodeMark, Sun 2023) : transformations préservant la sémantique (SPT) qui
  augmentent la co-occurrence d'un déclencheur $\tau_t^+$ et d'une cible $\tau_g^+$ ; test t sur le
  nombre de cibles générées après prompts avec déclencheur ($R^+$) vs équivalent sans ($R^-$).
- **Contrastive marking** (RepoMark, Qu 2025) : $m$ variantes équivalentes par fichier, une seule
  publiée au hasard ; somme des rangs $S = \sum_{i=1}^n r_i$ de la perte de la version publiée ;
  sous $H_0$ (non entraîné) $r_i \sim \mathcal{U}\{1..m\}$, loi exacte de $S$ via
  $G_n(x) = ((x + \dots + x^m)/m)^n$, d'où un FDR garanti.

## Variantes (une ligne par variante / papier)

- Meeus et al. 2024 (ICML) : copyright traps en texte (livres), pièges synthétiques ou réels,
  longueur 25 à 100 tokens, 1 à 1000 répétitions ; MIA Loss / Min-K% / Ratio.
- Sun et al. 2023 (FSE, CodeMark) : watermark de dataset de code par SPT ligne (sucre syntaxique,
  paramètre par défaut, paramètre nommé, implémentation équivalente) ; vérification boîte noire
  sur les générations.
- Qu et al. 2025 (arXiv, RepoMark) : renommage de variables locales à vraisemblance oracle égale,
  test de rang au niveau dépôt avec FDR prouvé.
- Non lus ici (dans papers/watermarking/) : CoProtector, Wei 2024 data watermarks, radioactive
  data, STAMP, Ward, DuCodeMark, SIGIL, DeCoMa ; non cités.

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)

| Méthode | Marquage préalable | Accès modèle cible | Référence |
|---|---|---|---|
| Copyright traps | oui | logprobs des tokens d'entrée (le piège) | LLaMA-2 7B pour Ratio et la génération des pièges |
| CodeMark | oui | texte généré seulement | aucune |
| RepoMark | oui + garder les variantes privées | logits sur les tokens d'entrée (le nom de variable) | oracle code LLM (marquage uniquement) |

Aucune n'exige les poids.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)

- Copyright traps : séquence (piège) comme proxy du document ; score continu, évalué en AUC.
- CodeMark : dataset entier (le modèle a-t-il été entraîné sur le corpus marqué ?) ; p-value par
  backdoor, binaire à $\alpha = 0.05$.
- RepoMark : dépôt (agrégation de marques par fichier) ; p-value exacte, binaire à FDR $p$.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)

| Papier | Modèle | Benchmark | Métrique | Valeur | Source |
|---|---|---|---|---|---|
| Meeus 2024 | CroissantLLM 1.3B | livres Gutenberg sans piège | AUC Min-K% | 0.524 | Tab. 1 |
| Meeus 2024 | CroissantLLM 1.3B | piège 100 tokens x 1000 | AUC Ratio | 0.748 | Tab. 2 |
| Meeus 2024 | CroissantLLM 1.3B | piège 50 tokens x 100 | AUC (toutes MIA) | proche de 0.5 | Tab. 2, Sec. 5.2 |
| Sun 2023 | GPT-2 / CodeT5 | CodeSearchNet Py/Java | p-value max (modèles marqués) | $2.1\times10^{-3}$ | Sec. 5.2, Tab. 2 |
| Sun 2023 | GPT-2 | CSN Python, 10 % marqué | p-value B1 | $1.9\times10^{-3}$ | Sec. 5.4, Tab. 5 |
| Qu 2025 | Qwen2.5-Coder-1.5B | CodeParrot | DSR à FDR 5 % | 92.44 % | Tab. 1 |
| Qu 2025 | Qwen2.5-Coder-1.5B | CodeParrot | meilleure MIA, DSR à FDR empirique 5 % | 18.68 % | Tab. 1 |
| Qu 2025 | Qwen2.5-Coder-1.5B | CodeParrot, renommage adverse 100 % | DSR | 66.34 à 70.52 % | Tab. 6 |

Aucun TPR à bas FPR au sens MIA classique ; RepoMark donne l'équivalent (DSR à FDR 1 % : 84.94 %,
Tab. 1).

## Testé sur du code ? (oui/non, détails)

Oui pour CodeMark (Python, Java ; GPT-2 124M et CodeT5 60M fine-tunés) et RepoMark (Python ;
Qwen2.5-Coder-1.5B, StarCoder2-3B, InCoder-6B). Non pour Meeus 2024 (livres ; le corpus de
CroissantLLM contient du code mais les pièges sont textuels).

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)

Partiel. CodeMark : oui en principe, la vérification ne demande que des complétions, mais aucun
papier ne montre qu'un backdoor dilué dans un pré-entraînement à grande échelle survit. Copyright
traps et RepoMark : non tels quels, ils exigent les logprobs des tokens d'entrée ; RepoMark suppose
qu'un tribunal obtiendrait ces logits du fournisseur (Sec. 3.1). Dans tous les cas, inapplicable
si le contenu n'a pas été marqué avant le cutoff du modèle.

## Coût (requêtes / passes forward / générations par échantillon)

- Copyright traps : 1 passe forward cible + 1 passe référence par séquence (Ratio).
- CodeMark : 1 génération par prompt, jusqu'à 1000 prompts x 2 ensembles ($V^+$, $V^-$) par backdoor.
- RepoMark : 1 passe forward par fichier donne les logits des $m$ candidats à chaque position
  marquée (Sec. 5.4) ; estimation des auteurs : moins de 120 USD pour un dépôt de 4M tokens au prix
  API de $10^{-5}$ USD/token. Marquage : 15.6 s pour un dépôt de 20 fichiers.
- Coût caché commun : il faut avoir marqué le contenu avant la collecte, puis attendre un modèle
  entraîné après publication.

## Avantages

- Vérité terrain causale : membres et non-membres générés par le même procédé, aucun biais
  temporel (Meeus 2024 Sec. 4.5, RepoMark Théorème 1).
- RepoMark : FDR prouvé sans besoin de non-membres, efficace sur des dépôts de 10 à 50 fichiers.
- CodeMark : boîte noire sur les sorties seulement ; marques imperceptibles pour des humains
  (taux "suspect" 15.6 % vs 43.9 % pour CoProtector, Tab. 3).
- Bien plus puissant que les MIA passives quand la mémorisation naturelle est faible (Meeus Tab. 1
  vs Tab. 2 ; RepoMark Tab. 1).

## Limites et biais

- **Inapplicable rétroactivement** : ne dit rien sur le code déjà publié sans marque, ni sur les
  modèles déjà entraînés, donc pas sur la question centrale de CodeTrace (code existant, GPT-5,
  Gemini, LLaMA, DeepSeek déjà entraînés). RepoMark le reconnaît (Sec. 6).
- **Robustesse à la purification** : copyright traps sensibles à la déduplication au niveau
  séquence (Meeus Sec. 6) ; CodeMark casse partiellement par dilution à 10 % (Sec. 5.4) et n'est
  testé que contre AC / SS ; RepoMark perd 20 à 26 points sous renommage adverse à 100 % (Tab. 6).
  Aucun des trois ne teste une normalisation par formatteur ou une réécriture par LLM.
- **Coût de détectabilité** : il faut des pièges longs et très répétés (100 tokens x 1000 pour AUC
  0.75), nuisibles à la lisibilité (Meeus Sec. 6).
- **Échelle** : modèles de 60M à 6B, fine-tunés ou entraînés quelques epochs ; rien sur un LLM
  frontière en pré-entraînement.
- Métriques hétérogènes (AUC, p-value, DSR à FDR) : comparaisons croisées délicates.

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)

- **Canaris contrôlés comme vérité terrain pour valider nos MIA** : fine-tuner un petit code LLM
  open-weights sur un corpus où des fonctions canaris (ou des dépôts marqués RepoMark) sont
  injectées à fréquence contrôlée ; mesurer AUC et TPR à 1 % / 5 % FPR de Loss, Min-K%, Min-K%++
  et du score perturbé sur ces canaris. C'est le seul cadre sans biais temporel possible.
- Utiliser CroissantLLM et ses pièges publiés (Meeus) comme second banc de validation contrôlé.
- RepoMark = notre protocole authentique vs perturbé avec randomisation : réutiliser le test de rang
  (somme de rangs, loi exacte par FFT) comme statistique, et la génération de renommages à
  vraisemblance oracle égale comme famille de perturbations dans src/codetrace/perturb.
- Version passive à étudier : rang de l'authentique parmi $m-1$ variantes oracle ; sans
  randomisation $H_0$ n'est plus garantie, il faudra calibrer sur des non-membres et appliquer la
  baseline de biais temporel.
- SPT de CodeMark : catalogue de perturbations sémantiquement neutres réutilisable.
- Pour le rapport : section "méthodes proactives" présentée comme complément, pas comme réponse à
  la question de recherche.

## Papiers lus (liste des fiches notes/)

- notes/meeus2024-copyright-traps.md
- notes/sun2023-codemark.md
- notes/qu2025-repomark.md

## Fiche résumé

- Famille : marquage proactif (copyright traps, watermarking de dataset, marquage contrastif)
- Accès : marquage préalable obligatoire ; logprobs d'entrée (traps, RepoMark) ou génération seule (CodeMark)
- Niveau : séquence (traps), dépôt (RepoMark), dataset (CodeMark)
- Code testé : oui (CodeMark, RepoMark), non (copyright traps)
- API fermées : partiel (CodeMark seulement, non démontré à grande échelle)
- Coût : faible à la détection (1 passe ou quelques milliers de générations), élevé en amont (marquer puis attendre un entraînement)
- Force principale : vérité terrain causale sans biais temporel, FDR garanti (RepoMark)
- Faiblesse principale : inapplicable rétroactivement au code déjà publié et aux modèles déjà entraînés
- Priorité CodeTrace : moyenne (basse comme méthode de détection, haute comme banc de validation des MIA)
