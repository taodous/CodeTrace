# Détection par interrogation du modèle (boîte noire : QCM, complétion guidée, concentration des sorties)

## Principe (définition, formules clés)
On n'utilise que le texte renvoyé par le modèle. Trois façons de l'interroger :
- QCM verbatim vs paraphrases (DE-COP, Duarte 2024, Sect. 4) : le modèle doit désigner le passage
  authentique parmi lui-même et 3 paraphrases, sur les 24 permutations des options. Score document :
  $A(d) = \frac{1}{24n}\sum_{i=1}^{n}\sum_{\pi=1}^{24}\mathbb{1}[\hat y_{i,\pi} = y_{i,\pi}]$,
  comparé à la précision moyenne sur des documents non vus (hasard = 0.25).
- Complétion guidée (Time Travel, Golchin 2024, Sect. 3) : on donne le nom du dataset, la partition et
  le début $p$ d'une instance $x = [p\|s]$, et on demande la suite exacte. Contraste avec une instruction
  générale sans nom : $\Delta = \overline{\text{sim}}(\hat s_{guided}, s) - \overline{\text{sim}}(\hat s_{general}, s)$
  (ROUGE-L ou BLEURT, test bootstrap), ou règle "au moins 1 copie exacte ou 2 quasi-copies sur 10".
- Concentration des sorties échantillonnées (CDD, Dong 2024, Sect. 3) : $n = 50$ échantillons à
  température 0.8 et la sortie gloutonne $s_{t=0}$ ;
  $\rho(d) = \frac{1}{n}\sum_i \mathbb{1}[\mathrm{ED}(s_i, s_{t=0}) = d]$,
  $\mathrm{Peak}(M;x) = \sum_{d \le \alpha l}\rho(d)$, fuite si $\mathrm{Peak} > \xi$.

Idée commune : un modèle entraîné sur $x$ le reconnaît (QCM), le reproduit (complétion) ou le
génère de façon anormalement déterministe (pic de distribution).

## Variantes (une ligne par variante / papier)
- DE-COP (Duarte 2024) : QCM 4 options, paraphrases par Claude 2.0, 24 permutations, calibration
  optionnelle des probabilités des lettres A-D sur 30 livres non vus (Algo. 1, Annexe E).
- Time Travel, Algorithme 1 (Golchin 2024) : guided vs general, ROUGE-L / BLEURT, bootstrap 10 000.
- Time Travel, Algorithme 2 (Golchin 2024) : juge GPT-4 few-shot, copie exacte / quasi-copie.
- CDD (Dong 2024) : pic de la distribution des distances d'édition entre échantillons.
- TED (Dong 2024) : pas un détecteur, correction de Pass@1 en retirant le pic.
- Mentionnés, non lus : ChatGPT-Cheat? (Sainz 2023), Data Contamination Quiz (Golchin 2024b, QCM),
  name cloze (Chang 2023), prompts d'extraction (Karamolegkou 2023).

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)
- Texte généré seulement pour les trois méthodes. Aucun logprob du prompt, aucun poids, aucun marquage.
- DE-COP : un LLM paraphraseur externe ; la calibration demande les top-logprobs de la sortie
  (disponibles chez ChatGPT selon Duarte 2024, note 2 p. 6). Ensemble de non-membres connus pour la
  ligne de base.
- Time Travel : un identifiant (nom du dataset, partition) et, pour l'Algo. 2, un LLM juge (GPT-4).
- CDD : échantillonnage à température > 0 (n = 50) ; aucun autre modèle.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)
- DE-COP : document (livre, ~34 passages x 24 requêtes) ; précision continue, AUC entre groupes,
  t-test (Sect. 5.1). Une précision par extrait existe mais est trop bruitée seule.
- Time Travel : partition de dataset (10 instances) ; binaire (p-value bootstrap ou règle de comptage).
- CDD : extrait (un couple prompt / réponse) ; score continu $\mathrm{Peak} \in [0,1]$ puis seuil binaire.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)
| Papier | Modèle | Benchmark | Métrique | Valeur | Source |
|---|---|---|---|---|---|
| Duarte 2024 | 5 modèles à logits (moyenne) | BookTection-128 | AUC | 0.921 (Min-K% 0.840, Lowercase 0.900) | Tab. 2 |
| Duarte 2024 | LLaMA-2 70B | BookTection-128 | AUC | 0.972 | Tab. 2 |
| Duarte 2024 | ChatGPT / Claude 2.1 | BookTection-128 | précision sur Suspect | 0.720 / 0.734 (name cloze 0.311 / 0.387) | Tab. 3 |
| Duarte 2024 | Claude 2.1 | arXivTection | AUC | 0.908 | Tab. 1 |
| Golchin 2024 | GPT-4 / GPT-3.5 | 14 partitions NLP | accord avec humains (Alg. 2) | 14/14 / 13/14 | Tab. 3 |
| Golchin 2024 | GPT-4 / GPT-3.5 | 14 partitions NLP | accord (Alg. 1 ROUGE-L) | 13/14 / 7/14 | Tab. 3 |
| Dong 2024 | CodeLlama / CodeGen (LoRA) | DETCON code (HumanEval) | AUC | 0.761 (Min-K% 0.565) | Tab. 3 |
| Dong 2024 | Llama2 / Bloom (LoRA) | DETCON raisonnement | AUC | 0.846 (Min-K% 0.698) | Tab. 3 |
| Dong 2024 | ChatGPT 0613 / 1106 | HumanEval vs CodeForces2305 | Avg. Peak | 0.131 / 0.233 vs 0.005 / 0.006 | Tab. 5 |

Aucun des trois papiers ne rapporte de TPR à bas FPR.

## Testé sur du code ? (oui/non, détails)
- DE-COP : non (livres, articles arXiv).
- Time Travel : non (classification, résumé, NLI ; GSM8k en contrôle).
- CDD : oui, génération de code : HumanEval fuité par LoRA dans CodeLlama-7B / CodeGen-6.7B (DETCON),
  et ChatGPT sur HumanEval, HumanEval_R et CodeForces2305. Mais l'unité est un problème (prompt ->
  solution), pas un extrait de code de dépôt.

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)
Oui. C'est l'intérêt principal de la famille : les trois méthodes ont été appliquées à ChatGPT, GPT-4 ou
Claude via le seul texte généré. Réserves : refus de reproduire du contenu protégé (Duarte, Annexe A ;
Golchin, Sect. 5), non-déterminisme et changements de snapshot, et pour CDD le besoin de contrôler la
température (à vérifier pour les modèles "reasoning" où elle peut être imposée ; à consigner dans
docs/model_access.md).

## Coût (requêtes / passes forward / générations par échantillon)
- DE-COP : 3 paraphrases (1 appel) + 24 requêtes courtes (1 lettre) par extrait ; 331 s par livre sur
  ChatGPT, 590 s sur LLaMA-2 70B contre 14-15 s pour Min-K% (Tab. 13-14).
- Time Travel : 2 générations par instance (guided + general), 10 instances par partition, + 1 appel
  juge GPT-4 par complétion (Alg. 2).
- CDD : 51 générations par extrait (50 à T = 0.8 + 1 gloutonne), sortie jusqu'à la longueur de la
  réponse ; plus $O(n)$ distances d'édition.

## Avantages
- Fonctionne sans logprobs, donc seule famille directement applicable à GPT-5 / Gemini si leurs API ne
  renvoient pas les logprobs du prompt.
- DE-COP et Time Travel contiennent un témoin interne (paraphrases, instruction générale) qui contrôle
  en partie la difficulté intrinsèque du texte.
- CDD ne suppose pas connaître la forme exacte du membre (référence = sortie gloutonne) et résiste à la
  contamination "implicite" par variantes (Dong, Fig. 5b).
- DE-COP bat Min-K% même sur modèles à logits (Tab. 2), donc pas seulement un pis-aller.

## Limites et biais
- Biais temporel non contrôlé partout : DE-COP compare livres d'avant 2021 et de 2023+ ; CDD sur ChatGPT
  compare HumanEval (2021) et CodeForces 2023 ; aucune baseline "ancien vs récent" sans MIA.
- Confusion avec la popularité et la difficulté : best-sellers cités partout (Duarte, Impact Statement),
  problèmes faciles à réponse canonique (CDD : Pass@1 0.61 vs 0.06).
- Biais du générateur de variantes : Claude reconnaît mieux le verbatim quand Claude a paraphrasé
  (AUC 0.948 vs 0.884, Duarte Tab. 4). Le QCM peut détecter "texte humain vs réécrit par LLM".
- Biais de position dans les QCM (Duarte, Annexe D) : impose les 24 permutations ou une calibration.
- Granularité grossière : DE-COP et Time Travel décident au niveau document / partition.
- Évaluations faibles : Time Travel = 28 décisions jugées par humains avec la même règle que l'Algo. 2 ;
  CDD = contamination simulée par LoRA jusqu'à 20 époques, régime éloigné du pré-entraînement.
- Hyperparamètres de CDD fixés à la main et modifiés pour le cas réel (Sect. 4.4).

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)
**Un QCM "code original vs variantes perturbées" est-il un analogue naturel du protocole authentique vs
perturbé ?** Oui, c'est l'analogue le plus direct en boîte noire, avec trois différences à gérer :
1. Même structure : DE-COP compare déjà un original à des versions perturbées (paraphrases) ; on
   remplace les paraphrases par nos perturbations de code. Le score $A(x)$ est la version "décision" du
   score de voisinage de Mattern 2023 : au lieu de comparer des pertes, on demande au modèle laquelle des
   versions il préfère.
2. Avantage propre au code : nos perturbations (renommage, reformatage, réordonnancement d'instructions
   indépendantes) sont sémantiquement équivalentes et vérifiables (tests, AST), donc moins de différence
   de "qualité" entre original et variantes que des paraphrases LLM. Elles sont aussi générées par
   programme, ce qui supprime le biais "le modèle reconnaît ses propres réécritures" (Duarte Tab. 4).
3. Piège propre au code : l'original a souvent des marques "humaines" (noms idiomatiques, style du
   projet, commentaires) que les variantes automatiques détruisent. Un modèle peut choisir l'original
   parce qu'il est plus naturel, pas parce qu'il l'a vu. Contrôles obligatoires : (a) appliquer le même
   QCM à des non-membres récents (post-cutoff) pour estimer la précision "naturalité" ; (b) varier
   l'amplitude des perturbations ; (c) ajouter une baseline sans modèle (un petit LM de référence ou un
   classifieur de naturalité qui fait le même QCM).
Intégration au protocole :
- Méthode boîte noire n° 1 pour GPT-5 / Gemini : "Code-COP", 4 options (original + 3 perturbations),
  4 permutations cycliques au lieu de 24 pour le coût, prompt citant dépôt et chemin de fichier.
- Méthode n° 2 : complétion guidée à la Time Travel, guided (nom du dépôt / fichier) vs general, score
  $\Delta$ par extrait avec exact match, CodeBLEU, distance d'édition, AST normalisé.
- Méthode n° 3 : CDD sur prompt = signature + docstring ou préfixe ; variante perturbée = même prompt
  renommé, et mesurer la chute du pic.
- Sur les modèles open-weights, faire tourner les trois méthodes en parallèle de Min-K% / Mattern sur les
  mêmes extraits, pour calibrer la boîte noire contre la boîte blanche.

## Papiers lus (liste des fiches notes/)
- notes/duarte2024-de-cop.md
- notes/golchin2024-time-travel.md
- notes/dong2024-cdd.md

## Fiche résumé
- Famille : interrogation boîte noire (QCM de reconnaissance, complétion guidée, concentration des sorties).
- Accès : texte généré seulement (+ paraphraseur ou juge LLM selon la variante ; température pour CDD).
- Niveau : document / partition (DE-COP, Time Travel), extrait (CDD) ; score continu ou binaire.
- Code testé : seulement CDD (HumanEval en fine-tuning LoRA, ChatGPT sur HumanEval / CodeForces).
- API fermées : oui (ChatGPT, GPT-4, Claude testés).
- Coût : 24 requêtes (DE-COP), 2 générations + juge (Time Travel), 51 générations (CDD) par extrait.
- Force principale : seule famille utilisable sans logprobs ; QCM directement transposable au protocole
  authentique vs perturbé.
- Faiblesse principale : biais temporel, de popularité et de "naturalité" non contrôlés ; évaluations
  peu rigoureuses (pas de TPR à bas FPR).
- Priorité CodeTrace : haute.
