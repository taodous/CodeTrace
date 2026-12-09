# MIA boîte noire fondées sur le texte généré (sans logprobs du prompt)

## Principe (définition, formules clés)
Quand l'API ne renvoie pas les logprobs des tokens d'entrée, on observe ce que le modèle **génère**
à partir d'un préfixe de l'extrait candidat $x$ et on compare au vrai suite. Idée commune : un
modèle régénère plus fidèlement ce qu'il a vu à l'entraînement.
- Couverture n-gram (Hallinan et al. 2025) : $d$ continuations $o^{(i)}\sim M(\cdot\mid p,x_{\le k})$,
  $S=\max_i \mathrm{Cov}_L(o^{(i)},x_{>k})$, où $\mathrm{Cov}_L$ = fraction des mots du suffixe couverts
  par un n-gram de longueur $\ge L$ commun avec la génération.
- Pseudo-vraisemblance par échantillonnage, SaMIA (Kaneko et al. 2024) :
  $S=\frac{1}{m}\sum_j \mathrm{ROUGE\text{-}1}(x^{j}_{cand},x_{ref})$ (rappel des unigrammes du suffixe),
  variante $\times\,\mathrm{zlib}(x^{j}_{cand})$.
- Label-only par token, PETAL (He et al. 2025) : pour chaque position, un seul token généré
  $\hat t_i$ ; $\log\tilde p(t_i\mid t_{<i})=\alpha\,\mathrm{sim}(t_i,\hat t_i)+\beta$ avec $(\alpha,\beta)$
  régressés sur un modèle substitut open-weights ; score = perplexité approchée
  $\exp(-\frac1n\sum_i\log\tilde p)$.

## Variantes (une ligne par variante / papier)
- N-gram Coverage Attack (Hallinan 2025) : Coverage, Creativity Index, LCS caractère / mot ; agrégation max ; préfixe 50 %, $d$ = 50 à 100, T = 1.0.
- SaMIA / SaMIA*zlib (Kaneko 2024) : ROUGE-1 moyen sur $m$ = 10 échantillons, préfixe 50 %, pondération zlib.
- PETAL (He 2025) : similarité sémantique token par token (sentence transformer) calibrée en log-probabilité via un substitut (GPT-2 xl).
- Baselines label-only antérieures (Tang et al., citées par He 2025) : robustesse à des perturbations de l'entrée (WS, RS, BT), quasi aléatoires sur LLM pré-entraînés (Tableau 1, p. 4).
- DE-COP (Duarte et al. 2024, baseline dans Hallinan 2025) : QCM original vs paraphrases ; pas de fiche ici.

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)
- Logprobs du prompt : **non** pour les trois. Logprobs de la complétion : non utilisées.
- Texte généré : oui, avec échantillonnage (température ~1) pour N-gram et SaMIA ; un token
  greedy par requête pour PETAL.
- Contrôle du préfixe : N-gram et SaMIA passent par une instruction ("continue verbatim"), compatible
  chat ; PETAL suppose une complétion brute d'un préfixe arbitraire.
- Poids : non. Marquage préalable : non. Modèle de référence : non pour N-gram et SaMIA ; PETAL
  utilise un **substitut** open-weights (calibration) et un sentence transformer.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)
Niveau **extrait / document** (un texte de 32 à 512 mots). Sortie : score continu seuillé
(AUC rapportée) ; pas de p-value. Agrégation au niveau dataset non traitée dans ces papiers.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)
| Papier | Modèle | Benchmark | Métrique | Valeur | Source |
|---|---|---|---|---|---|
| Hallinan 2025 | GPT-3.5 Instruct | BookMIA | AUC (Cov) | 0.91 (DE-COP 0.68) | Tab. 2, p. 8 |
| Hallinan 2025 | GPT-4o (lecture à revérifier) | WikiMIA2024 Hard | AUC (Cov) | 0.55 | Tab. 1, p. 7 |
| Hallinan 2025 | LLaMA-65B | WikiMIA2024 Hard | AUC (Cov) | 0.64 (Min-K% 0.58) | Tab. 1, p. 7 |
| Hallinan 2025 | Pythia 12B | Pile (MIMIR) | AUC (Cov) | 0.54 (R-Loss 0.62) | Tab. 4, p. 18 |
| Kaneko 2024 | OPT-6.7B | WikiMIA (moy.) | AUC / TPR@10% | 0.71 / 37.3 % (Min-K% 0.64) | Tab. 1, p. 5 |
| Kaneko 2024 | LLaMA-2-7B | WikiMIA (moy.) | AUC | 0.62 (Min-K% 0.54) | Tab. 1, p. 5 |
| He 2025 | Pythia-6.9B | MIMIR GitHub | AUC / TPR@1% | 0.87 / 44.4 % (PPL 0.88 / 48.8 %) | Tab. 4-5, p. 8-9 |
| He 2025 | Pythia-6.9B | WikiMIA | AUC / TPR@1% | 0.64 / 4.9 % (Min-K% 0.66 / 8.8 %) | Tab. 3, p. 8 |
| He 2025 | GPT-3.5-Turbo-Instruct | WikiMIA cutoff 2024 | AUC / TPR@1% | 0.67 / 4.2 % | Tab. 14, p. 14 |
| He 2025 | Gemini-1.5-Flash | WikiMIA cutoff 2024 | AUC / TPR@1% | 0.61 / 2.5 % | Tab. 14, p. 14 |

## Testé sur du code ? (oui/non, détails)
- PETAL : **oui, partiellement** : sous-ensemble GitHub de MIMIR (Pile train vs test) sur Pythia,
  AUC 0.83 à 0.87, proche de PPL (Tableau 4). Pas de code moderne, pas de modèle de code.
- N-gram Coverage : non (Code Alpaca n'apparaît que comme sous-partie du mix Tülu, Tableau 8).
- SaMIA : non (WikiMIA seulement).

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)
**Oui pour N-gram Coverage et SaMIA** : seules des continuations échantillonnées sont nécessaires,
démontré sur GPT-3.5, GPT-4, GPT-4o (Hallinan 2025). Réserve : les modèles chat peuvent refuser de
reproduire verbatim ou reformuler ; les modèles à raisonnement n'exposent pas toujours la
température. **Partiel pour PETAL** : démontré sur GPT-3.5-Turbo-Instruct (API de complétion) et
Gemini-1.5-Flash, mais suppose de faire continuer d'exactement un token un préfixe brut, ce qu'une
API chat garantit mal. À vérifier modèle par modèle dans docs/model_access.md.

## Coût (requêtes / passes forward / générations par échantillon)
- N-gram Coverage : $d$ générations (50 à 100) de longueur $\approx n/2$, soit $\approx d\cdot n$ tokens
  (Section 4.6) ; AUC croissante avec $d$ (Figure 2).
- SaMIA : $m$ = 10 générations, plateau dès ~5 (Tableau 4, p. 7).
- PETAL : $n$ requêtes d'un token, $\approx n^2/2$ tokens d'entrée, réductible à $\approx n^2/8$
  (Section 8) ; 0.003 dollar pour 128 tokens sur GPT-3.5-Turbo-Instruct selon les auteurs.

## Avantages
- Seule famille utilisable si GPT-5 / Gemini ne renvoient pas les logprobs du prompt.
- N-gram et SaMIA : implémentation triviale, fonctions pures, aucun modèle auxiliaire.
- PETAL : produit une pseudo log-probabilité par token, donc compatible avec Min-K% et la
  comparaison de voisins ; mesure TPR@1%FPR proche des attaques à logits.
- Résistance aux défenses de masquage de probabilités (MemGuard, He 2025 Section 6).

## Limites et biais
- **Biais temporel** dans presque toutes les évaluations (WikiMIA, BookMIA, WikiMIA-24, études sur
  modèles fermés) ; sur des splits IID (Pile, Dolma) N-gram tombe à ~0.54.
- Aucune vérité terrain pour les modèles fermés : membres présumés.
- Hallinan et Kaneko : AUC seulement (ou TPR@10%), pas d'intervalles de confiance.
- Sur code : mots-clés et boilerplate gonflent le recouvrement pour tous les extraits ; le code
  très idiomatique est prédictible sans mémorisation (faux positifs).
- Sensibilité au prompt, à la température, au refus de reproduction (filtres anti-régurgitation).
- PETAL : coût quadratique, similarité sémantique de tokens de code mal définie, substitut requis.

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)
- Implémenter dans src/codetrace/attacks deux scores purs : `ngram_coverage(gens, suffix, L, agg)`
  et `rouge_recall(gens, suffix, n)`, sur une tokenisation lexicale du code (pas les espaces).
- Découpage naturel du code : préfixe = signature + docstring + début du corps, suffixe = reste.
- Protocole authentique vs perturbé : générer à partir du préfixe authentique et à partir d'un
  préfixe perturbé (renommage, reformatage) ; score = couverture(auth) - couverture(pert). Un
  membre mémorisé devrait perdre davantage quand on casse les indices de surface.
- PETAL en second temps sur les open-weights d'abord, avec similarité adaptée au code, pour
  obtenir des pseudo-logprobs et réutiliser Min-K%++ ; comparer aux vraies logprobs (calibration).
- Obligatoire : baseline temporelle sans modèle, et validation sur open-weights avec vérité
  terrain (The Stack / dataset dédupliqué connu) avant d'interpréter un chiffre sur GPT-5.
- Chiffrer $d$ (5, 10, 20, 50) pour estimer le coût API avant tout run, avec cache .cache/.

## Papiers lus (liste des fiches notes/)
- notes/hallinan2025-ngram-coverage.md
- notes/kaneko2024-samia.md
- notes/he2025-petal.md

## Fiche résumé
Famille : MIA boîte noire par génération (recouvrement n-gram, pseudo-vraisemblance, label-only)
Accès : texte généré seulement (+ substitut open-weights pour PETAL)
Niveau : extrait / document, score continu seuillé
Code testé : partiellement (PETAL sur Pile GitHub / Pythia) ; non pour N-gram et SaMIA
API fermées : oui (N-gram, SaMIA) ; partiel (PETAL, exige complétion brute)
Coût : 10 à 100 générations par extrait (N-gram, SaMIA) ; n requêtes d'un token (PETAL)
Force principale : seule voie démontrée sur GPT-3.5 / GPT-4o / Gemini sans logprobs
Faiblesse principale : évaluations surtout temporelles, AUC ~0.54 sur splits IID
Priorité CodeTrace : haute
