# Tests statistiques avec garanties (preuves d'entraînement)

## Principe (définition, formules clés)

Formuler la détection comme un test d'hypothèse dont le taux de faux positifs (FPR) est **borné
par construction**, au lieu d'un score MIA seuillé dont le FPR est estimé empiriquement.
Cadre commun (Zhang 2025, Section II) : $H_0$ "f entraîné sur $D_0 = D \setminus \{x\}$",
$H_1$ "f entraîné sur $D_1 = D$", et
$\mathrm{FPR} = \Pr_{f \leftarrow \mathrm{Train}(D_0)}[T(f,x) \in S \mid H_0]$ (Eq. 1).
Le problème : sur un modèle de production, on ne peut pas échantillonner $H_0$. Les tests sains
remplacent cet échantillonnage par une **nulle construite par randomisation** connue de l'auditeur :
- **Échangeabilité / ordre des exemples** (Oren 2023) : si le dataset est échangeable et f
  indépendant de X, $\log p(\mathrm{seq}(X)) \overset{d}{=} \log p(\mathrm{seq}(X_\pi))$
  (Proposition 1). Test de permutation
  $\hat p = \frac{1 + \sum_{i=1}^m \mathbb{1}\{\log p(\mathrm{seq}(X)) < \log p(\mathrm{seq}(X_{\pi_i}))\}}{m+1}$,
  ou test par shards : $s_i = \log p(\mathrm{seq}(S_i)) - \overline{\log p(\mathrm{seq}(S_{i,\pi}))}$
  puis t-test unilatéral sur $\mathbb{E}[s_i]>0$ (Algorithme 1, Théorème 2).
- **Rang de contrefactuels / canaris** (Zhang 2025, Eq. 4 à 6, d'après Carlini 2019) : x tiré
  uniformément dans $\mathcal{X}$ avant publication ; rejeter si $\mathrm{rank}(f,x,\mathcal{X}) \le k$ ;
  Lemme 1 : $\mathrm{FPR} \le k/|\mathcal{X}|$.
- **Extraction verbatim** (Zhang 2025, Eq. 9 et 10) : $\mathrm{FPR} \le |\mathcal{P}|/|\mathcal{U}|$
  sous hypothèse d'équiprobabilité a priori des sorties plausibles.
- **Watermark des données** : test vert/rouge à p-value exacte (Zhang 2025, Section IV-B ; détails
  dans methods/watermarking-canaries.md).

## Variantes (une ligne par variante / papier)

- Oren 2023 : test de permutation exact sur l'ordre canonique d'un benchmark (p-value $\ge 1/(m+1)$).
- Oren 2023 : test par shards + t-test (asymptotiquement valide, p-values très petites accessibles).
- Oren 2023 : agrégation de Fisher sur sous-fichiers filtrés (MMLU) ; heuristique, perd la garantie.
- Zhang 2025 : test par rang sur canaris aléatoires injectés (Lemme 1).
- Zhang 2025 : extraction verbatim formalisée comme test de rang (Eq. 9, 10).
- Zhang 2025 : critique des estimations de FPR par non-membres postérieurs, débiaisés ou brouillons.
- Proches, fichés ailleurs : RepoMark (somme des rangs, FDR garanti), copyright traps (Meeus 2024),
  dataset inference (Maini 2024, t-test agrégé mais nulle par contrefactuels).

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)

- Échangeabilité : **logprobs du prompt** sur des séquences longues (shard entier). Ni poids, ni
  marquage, ni modèle de référence. Il faut un dataset **réellement échangeable** dans son ordre publié.
- Canaris / rang : loss de x et des contrefactuels (logprobs du prompt) ; **marquage préalable**.
- Extraction : texte généré seulement.
- Watermark : texte généré (ou logprobs) ; **marquage préalable**.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)

- Échangeabilité : **dataset** (benchmark, ensemble ordonné) ; sortie p-value.
- Canaris : un canari ou un ensemble de canaris ; p-value (rang) ou décision binaire à FPR borné.
- Extraction : extrait ou document ; binaire avec borne de FPR théorique.
- Aucune de ces méthodes ne donne une décision **sûre et à FPR garanti pour un extrait de code
  arbitraire déjà publié**.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)

| Papier | Modèle | Benchmark | Métrique | Valeur | Source |
|---|---|---|---|---|---|
| Oren 2023 | GPT-2 1,4 B (contaminé) | 10 test sets, dup. 1 | p (shards) | 0.156 / 0.478 / 0.462 (non détecté) | Tab. 1, p. 7 |
| Oren 2023 | GPT-2 1,4 B | MNLI, dup. 10 | p (shards) | 1.96e-11 | Tab. 1 |
| Oren 2023 | GPT-2 1,4 B | 5 sets, dup. 10 à 100 | p (shards) | 1e-38 (zéro numérique) | Tab. 1 |
| Oren 2023 | GPT-2 1,4 B | dup. 1 à 7 | seuil de détection | environ 4 duplications | Fig. 2, Sec. 4.1 |
| Oren 2023 | Mistral-7B | Arc-Easy | p (shards) | 0.001 (limite après correction) | Tab. 2, p. 9 |
| Oren 2023 | LLaMA2-7B / Mistral-7B | MMLU (Fisher, filtré) | p | 0.014 / 0.011 | Tab. 2 |
| Oren 2023 | BioMedLM (contrôle négatif) | 7 benchmarks | p | toutes > 0.2 | Tab. 2 |
| Zhang 2025 | aucun (position) | n/a | n/a | aucun résultat expérimental | n/a |

## Testé sur du code ? (oui/non, détails)

Non. Oren 2023 : benchmarks QA / NLI / MMLU ; GSM8K est le plus proche (math), aucun benchmark de
code. Zhang 2025 : aucun test ; mentionne le procès Doe v. GitHub (Section I) comme motivation.

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)

Partiel.
- Échangeabilité et canaris : **non** si l'API ne renvoie pas les logprobs du prompt (à confirmer
  dans docs/model_access.md). Le papier d'Oren se place explicitement dans un cadre "requête de
  log-probabilité" (Section 2).
- Extraction verbatim : **oui**, texte généré seulement ; c'est la seule voie "fondée" au sens de
  Zhang 2025 qui fonctionne sans logprobs.

## Coût (requêtes / passes forward / générations par échantillon)

- Test par shards : $r \times (m+1)$ passes forward sur des séquences de taille $n/r$ exemples, soit
  environ $(m+1)$ fois le dataset. Oren : 50 shards x 51 permutations (canaris), 50 x 250 (modèles
  publics), 65 fichiers en moins de 24 h sur un 7B (Section 4.3). Gains faibles au-delà de 25
  permutations (Fig. 3b).
- Test de permutation exact : pour atteindre $p \approx 10^{-11}$, il faudrait $10^{11}$
  permutations (Section 4.1), irréaliste.
- Canaris : $|\mathcal{X}|$ (ou un échantillon) passes forward par canari, plus le coût de publication.
- Extraction : quelques générations par préfixe.

## Avantages

- Garantie de FPR exacte ou asymptotique, indépendante du modèle : ce qu'une MIA classique n'offre pas.
- Échangeabilité : **immunisée contre le biais temporel** (la nulle vient de permutations du même
  dataset, pas de non-membres datés).
- Contrôles négatifs simples (modèle antérieur au dataset, BioMedLM chez Oren).
- Sortie en p-value, combinable (Fisher) et corrigeable pour tests multiples.

## Limites et biais

- Échangeabilité invérifiable sur un dataset existant ; du code réel ne l'est presque jamais
  (ordre des fonctions imposé par les dépendances, conventions, index) (Oren Section 6).
- Ne détecte que la contamination verbatim **avec l'ordre canonique** ; un corpus mélangé ou
  dédupliqué (cas fréquent du pré-entraînement de code, fichiers isolés) échappe au test.
- Puissance faible à 1 duplication (Oren Fig. 2).
- Canaris et watermark : exigent un marquage **avant** la publication ; inapplicables au code déjà
  public que CodeTrace veut auditer.
- Effet causal de la publication (Zhang Section III-C) : un fichier populaire est copié, forké,
  cité ; le modèle peut le "connaître" sans s'être entraîné sur cette copie.
- Zhang 2025 : toute estimation de FPR par non-membres postérieurs au cutoff (protocole MIA standard,
  y compris celui envisagé pour CodeTrace) est non fondée pour un modèle de production.

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)

**Formulation des conclusions ("preuve" vs "indice").** Conséquence directe de Zhang 2025 :
la comparaison authentique vs perturbé de CodeTrace est une MIA passive sur du code déjà publié.
Elle ne peut **pas** fournir une preuve d'entraînement sur GPT-5, Gemini ou tout modèle à données
inconnues, car son FPR n'est pas bornable. Le rapport et l'outil interactif doivent donc :
1. parler d'**indice** ou de **score d'appartenance**, jamais de "preuve" ni de "le modèle a été
   entraîné sur ce code" ;
2. réserver le mot "garantie" aux cas où la nulle est contrôlée : modèles à données connues
   (The Stack / StarCoder, Pythia) ou expériences de fine-tuning faites par l'équipe, où l'on
   échantillonne réellement $H_0$ (Zhang Section V, "MIA en laboratoire") ;
3. présenter les AUC / TPR@FPR comme des mesures de performance sur un benchmark, pas comme des
   FPR valables pour un extrait isolé ;
4. mentionner l'effet causal de publication (forks, copies) parmi les limites.

**À réutiliser concrètement.**
- Une **perturbation sémantiquement neutre tirée au hasard** joue le rôle d'un contrefactuel : si
  l'auteur avait publié une variante au hasard, la nulle serait exacte (c'est RepoMark). Pour du code
  déjà publié, l'original n'a pas été tiré au hasard parmi ses perturbations (style humain vs style
  généré) : le test par rang authentique vs voisins n'a **pas** la garantie du Lemme 1. Le dire.
- Test d'échangeabilité d'Oren sur benchmarks de code (HumanEval, MBPP) avec modèles
  open-weights : sous-expérience "contamination de benchmark" à p-value valide, peu coûteuse.
- Variante intra-fichier (permuter les fonctions indépendantes) seulement avec contrôle négatif
  (modèle dont le cutoff précède le dépôt), car l'échangeabilité n'est pas acquise.
- Expérience de validation : fine-tuning d'un petit modèle de code avec canaris (identifiants
  aléatoires) pour avoir un cadre où le FPR est garanti et calibrer les scores authentique vs perturbé.
- Agréger les écarts authentique vs perturbé au niveau dépôt par t-test sur shards (mécanique
  d'Oren), en le présentant comme test sur un benchmark, pas comme preuve.

## Papiers lus (liste des fiches notes/)

- notes/oren2023-proving-contamination.md
- notes/zhang2025-mia-cannot-prove.md
- Liés (fiches existantes) : notes/meeus2024-copyright-traps.md, notes/qu2025-repomark.md,
  notes/maini2024-dataset-inference.md, notes/sun2023-codemark.md.

## Fiche résumé

- Famille : tests d'hypothèse à FPR garanti (échangeabilité, rang de canaris, extraction) et critique des MIA comme preuve
- Accès : logprobs du prompt (échangeabilité, canaris) ; texte généré seulement (extraction)
- Niveau : dataset (échangeabilité), canari (rang), extrait (extraction)
- Code testé : non
- API fermées : partiel (extraction seulement, sauf si logprobs du prompt exposées)
- Coût : environ (m+1) passes du dataset pour le test par shards (m = 25 à 250)
- Force principale : p-value valide sans biais temporel, indépendante du modèle
- Faiblesse principale : exige échangeabilité ou marquage préalable, rarement réunis pour du code publié
- Priorité CodeTrace : haute pour le cadrage des conclusions ; moyenne pour l'expérience d'échangeabilité sur benchmarks de code
