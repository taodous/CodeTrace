# Comparaison avec des voisins / versions perturbées

## Principe (définition, formules clés)
On compare le comportement du modèle cible sur l'extrait authentique $x$ et sur des voisins
$\tilde{x}_1..\tilde{x}_n$ obtenus par de petites perturbations. Si $x$ a été vu à
l'entraînement, le modèle lui est "anormalement" favorable par rapport à ses voisins, qui jouent
le rôle de calibration de la difficulté intrinsèque (à la place d'un modèle de référence).
- Version vraisemblance (Mattern 2023, éq. 3) : $S(x) = \mathcal{L}(x) - \frac{1}{n}\sum_i \mathcal{L}(\tilde{x}_i)$,
  membre si $S(x) < \gamma$.
- Version calibrée PAC / AST-PAC (Koohestani 2026, Sect. 2.1) : $s(x) = d(x) - \frac{1}{m}\sum_i d(\tilde{x}_i)$,
  $d$ = "polarized distance" entre tokens les plus et les moins confiants.
- Version stabilité des sorties (Jiang 2025, Sect. IV) : on perturbe le préfixe et on mesure la
  stabilité des complétions générées : $\text{sim}(y, \hat{y}_i)$ (CodeBERT) et
  $\Delta\text{PPL}(\hat{y}_i) = (\text{PPL}(\hat{y}_i) - \text{PPL}(\hat{y}))/\text{PPL}(\hat{y})$,
  agrégées (moyenne, écart-type) puis classées par un MLP.

## Variantes (une ligne par variante / papier)
- Neighbourhood comparison (Mattern 2023, fiche existante) : 100 voisins par substitution d'1 mot
  via BERT avec dropout d'embedding ; texte, GPT-2 fine-tuné ; $m=1$ mot remplacé est le meilleur.
- PAC (Ye et al. 2024, non lu, décrit dans Koohestani 2026) : voisins par échanges aléatoires de
  tokens, score polarisé ; casse la syntaxe du code.
- AST-PAC (Koohestani 2026) : voisins par échange de contenus entre nœuds AST de même catégorie
  (déclarateurs, littéraux, instructions de premier niveau), Tree-Sitter ; syntaxe préservée.
- AdvPrompt-MIA (Jiang 2025) : 11 variantes du préfixe par 5 perturbations sémantiquement
  équivalentes (IDC, IRV, VR, IDP, IDL), signal = stabilité de la complétion, classifieur supervisé.
- SECT (Yang 2026, ICSE) : pas une MIA mais un catalogue de 23 transformations équivalentes
  appliquées aux données d'entraînement ; mesure quelles perturbations détruisent le signal MIA.

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)
- Mattern, PAC, AST-PAC : logprobs de tous les tokens du code fourni en entrée (prompt), sur
  l'original et chaque voisin. Pas de poids, pas de modèle de référence, pas de marquage.
  Générateur de voisins local (MLM ou parseur AST).
- AdvPrompt-MIA : texte généré + probabilités des tokens générés (perplexité des complétions),
  plus un encodeur local (CodeBERT) et des membres labellisés (20 % par défaut, 5 % donne
  encore 0.79 d'AUC, Sect. VI-E) pour entraîner le classifieur.
- Aucune ne demande de marquage préalable des données.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)
Extrait (snippet ou fichier). Sortie : score continu seuillé (Mattern, PAC, AST-PAC ; seuil
choisi pour un FPR cible chez Mattern) ou probabilité / label binaire d'un MLP (AdvPrompt-MIA).
Aucune ne fournit de p-value par extrait ; une agrégation par dataset (test statistique sur
les écarts authentique vs perturbé) reste à construire.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)
| Papier | Modèle | Benchmark | Métrique | Source |
|---|---|---|---|---|
| Mattern 2023 | GPT-2 fine-tuné | AG News / Twitter / Wikitext | AUC 0.79 / 0.77 / 0.62 (LOSS 0.64 / 0.60 / 0.52) ; TPR@1%FPR 8.29 % / 7.35 % / 2.32 % | Tab. 2, 3 |
| Koohestani 2026 | StarCoder2-7B (attribution déduite) | The Heap Java, all vs NM | ROC-AUC PAC 0.675 vs Loss 0.635 | Tab. 1 |
| Koohestani 2026 | SmolLM3-3B (déduit) | idem | ROC-AUC PAC 0.578 vs Loss 0.573 | Tab. 1 |
| Koohestani 2026 | AST-PAC | idem | pas de chiffre agrégé ; meilleur que PAC sur gros fichiers, pire sur petits | Sect. 5.2, Fig. 2 |
| Jiang 2025 | Code Llama 7B fine-tuné | HumanEval / APPS | AUC 0.97 / 0.95 (meilleure baseline 0.58) | Tab. I |
| Jiang 2025 | StarCoder2 7B fine-tuné | HumanEval / APPS | AUC 0.92 / 0.91 | Tab. II |
| Yang 2026 | deepseek-coder-1.3b fine-tuné | GitHub Java Corpus | AUC LOSS 95.36 tombe à 85.17 si training renommé (Règle 1) | Sect. 5.1, Tab. 2 |

## Testé sur du code ? (oui/non, détails)
Oui pour trois papiers sur quatre. Koohestani : Java (The Heap), pré-entraînement de modèles 3-7B
(cadre le plus proche du nôtre). Jiang : Python (HumanEval, APPS), mais après fine-tuning
5 époques. Yang : Java, fine-tuning. Mattern : texte uniquement. Aucun papier ne teste des
modèles > 7B ni des API fermées.

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)
Partiel. Les variantes à vraisemblance (Mattern, PAC, AST-PAC) exigent les logprobs du prompt :
non applicables si les API ne les donnent que sur la complétion (à confirmer dans
docs/model_access.md). La variante stabilité de complétion (Jiang) ne demande que le texte
généré et éventuellement les logprobs des tokens générés : applicable en principe, mais
supervisée (membres connus nécessaires) et validée seulement en fine-tuning.

## Coût (requêtes / passes forward / générations par échantillon)
- Mattern : $1 + n$ passes forward, $n = 100$ (Sect. 3.3) ; gain quasi nul entre 50 et 100 sur
  News (Tab. 4).
- PAC / AST-PAC : $1 + m$ passes forward ; paramètres par défaut contenant 30 et 5 (symboles
  illisibles dans l'extraction), donc probablement quelques dizaines de voisins.
- AdvPrompt-MIA : 12 générations (1 + 11 variantes) + 12 encodages CodeBERT + entraînement d'un
  MLP sur les membres connus.
- Génération des voisins : locale et peu coûteuse (AST, règles) sauf MLM.

## Avantages
- Pas de modèle de référence ni de données de la distribution d'entraînement (Mattern Sect. 1).
- Calibre la difficulté propre à chaque extrait, ce qui réduit les faux positifs de LOSS.
- Pour le code, les perturbations peuvent être vérifiées (parse, AST, tests), plus strictes que
  pour le texte.
- Le signal semble résister aux quasi-doublons : near-members détectés comme membres exacts
  (Koohestani Sect. 6, 0.663 vs 0.664).

## Limites et biais
- Le choix de la perturbation pilote le résultat : token swaps cassent la syntaxe (PAC) ;
  AST-PAC sous-mute les petits fichiers et rate le code riche en identifiants (Koohestani
  Sect. 5.2) ; trop de changements dégradent (Mattern Tab. 5, $m=1$ meilleur).
- Confusion entre "voisin non naturel" et "voisin non vu" : un voisin plus étrange a une perte
  plus haute pour une raison de naturalité (cf. renommage aléatoire, Yang Sect. 5.1, étude
  utilisateur).
- Résultats forts (AUC > 0.9) obtenus seulement en fine-tuning (Jiang, Yang) ; en
  pré-entraînement réel les AUC sont faibles (0.57 à 0.70, Koohestani Tab. 1).
- Biais temporel : Koohestani utilise The Heap (code postérieur aux cutoffs comme non-membres),
  sans baseline temporelle ; Jiang, Yang, Mattern utilisent des splits IID (pas de biais
  temporel, mais cadre éloigné du nôtre).
- Peu de TPR à faible FPR (seul Mattern), pas d'IC sauf bootstrap AUC chez Yang.
- Adversarial : renommer les variables avant entraînement réduit la détectabilité (Yang).

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)
C'est la méthode centrale. Catalogue de perturbations de code à implémenter dans
src/codetrace/perturb, avec leur effet rapporté :
- Renommage d'identifiants (VR de Jiang ; Règle 1 RenameVariable de Yang) : la perturbation qui
  déplace le plus le signal MIA (Yang Sect. 5.1, 5.3) ; préférer des noms plausibles (MLM de code)
  aux chaînes aléatoires pour ne pas confondre avec la naturalité.
- Échange de nœuds AST de même catégorie (AST-PAC) : syntaxe valide, utile sur gros fichiers ;
  rendre le budget adaptatif à la taille.
- Échange aléatoire de tokens (PAC) : baseline seulement, casse la syntaxe.
- Substitution d'un seul token par un MLM (Mattern) : version "minimale", $m=1$.
- Code mort : branche morte (IDC), boucle morte (IDL, la plus utile chez Jiang Fig. 9), variable
  redondante (IRV), print de debug (IDP).
- Transformations de contrôle de flot et d'expressions (Yang Tab. 1) : For2While, While2For,
  Do2While, Switch2If, ReverseIf, If2CondExp, SwapStatement, ModifyConstant, Unary2Add,
  Divide/MergeVarDecl, InfixDividing... ; effet plus faible que le renommage sauf Règles 7, 8, 13.
- Reformatage / commentaires : non testés dans ces papiers, à évaluer.
Protocole proposé : pour chaque extrait, générer $n$ voisins par famille, calculer
$\Delta = \mathcal{L}(x) - \overline{\mathcal{L}(\tilde{x})}$ (open-weights) et la stabilité des
complétions (API fermées) ; contrôler l'amplitude effective (fraction de tokens modifiés) et la
longueur ; comparer les familles par Wilcoxon apparié ; stratifier par taille, ratio
alphanumérique, nœuds AST (Koohestani Tab. 2) ; baseline temporelle obligatoire.

## Papiers lus (liste des fiches notes/)
- notes/mattern2023-neighbourhood-comparison.md (existante, sections 3 et 5 relues)
- notes/koohestani2026-ast-pac.md
- notes/yang2025-equivalent-transformations-mia.md
- notes/jiang2025-advprompt-mia-code.md

## Fiche résumé
- Famille : calibration par voisinage / perturbations (référence-free).
- Accès : logprobs du prompt (Mattern, PAC, AST-PAC) ou sorties générées + labels (AdvPrompt-MIA).
- Niveau : extrait ; score continu ou label binaire.
- Code testé : oui (Java, Python), modèles 1-7B, surtout en fine-tuning.
- API fermées : partiel (seulement la variante stabilité des complétions).
- Coût : 1 + n passes forward (n de 11 à 100) par extrait.
- Force principale : calibration de la difficulté sans modèle de référence, perturbations
  vérifiables sur le code.
- Faiblesse principale : très sensible au choix et à l'amplitude des perturbations ; AUC faibles
  en pré-entraînement.
- Priorité CodeTrace : haute.
