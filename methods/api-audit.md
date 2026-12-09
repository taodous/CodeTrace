# Audit statistique des modèles servis par API (logprob tracking, model equality testing)

## Principe (définition, formules clés)

Ce n'est pas une MIA : on teste si deux sources de sorties (une API et des poids de référence, ou
la même API à deux dates) suivent la même distribution. Problème commun (Gao et al. 2025,
Section 2, éq. 2) : $H_0 : \pi(x)P(y|x) = \pi(x)Q(y|x)$, avec contrôle de l'erreur de type 1 à
$\alpha$. Pour CodeTrace, l'intérêt est double : (1) savoir si le modèle mesuré via une API est
bien celui qu'on croit, et stable pendant la campagne ; (2) disposer de tests à deux échantillons
réutilisables pour comparer authentique et perturbé.

- **Model Equality Testing, MMD Hamming** (Gao et al. 2025, éq. 4 et 7) : sur N paires
  (prompt, complétion) de chaque côté, noyau $k(z,z') = \mathbb{1}\{x=x'\}\sum_{i=1}^{L}\mathbb{1}\{y_i=y'_i\}$,
  statistique $\widehat{\mathrm{MMD}} = \overline{k}_{PP} + \overline{k}_{QQ} - 2\,\overline{k}_{PQ}$
  (moyennes intra sans diagonale, inter sur $N^2$ paires). p-valeur par simulation de la nulle ou
  par permutation (Annexe A.2).
- **Logprob tracking, LT** (Chauvin et al. 2026, éq. 2 à 4) : N requêtes identiques par source,
  1 token de sortie, top-k logprobs ; tokens absents imputés au minimum de l'échantillon ;
  $S = \frac{1}{n_{tok}}\sum_i |\bar a^{(1)}_i - \bar a^{(2)}_i|$ ;
  $\hat p = \frac{1}{B}\sum_b \mathbb{1}[S^{(b)} \ge S]$ par permutation des 2N échantillons.
- Fondement de LT (Chauvin et al. 2026, Section 2.2) : les logprobs renvoyés ne sont **pas
  déterministes** (taille de batch variable, routage vers des GPU/stacks différents), donc chaque
  vecteur de logprobs est traité comme un tirage aléatoire.

## Variantes (une ligne par variante / papier)

- MMD Hamming, nulle simulée ou permutation, espace token ou caractère (Gao et al. 2025, Sections 3 à 5).
- MMD all-substrings, one-hot, L1 et $\chi^2$ à deux échantillons (Gao et al. 2025, éq. 5, 6, 8, 9) : moins puissants.
- Nulle composite fp32 OU fp16, rejet si $p_1 < \alpha$ et $p_2 < \alpha$ (Gao et al. 2025, éq. 11).
- Tests d'adéquation avec $P(y|x)$ du modèle de référence : L1, L2, Pearson, $\chi^2$ tronqué, LRT (Gao et al. 2025, Annexe C.5).
- LT, permutation sur moyennes de top-k logprobs du premier token (Chauvin et al. 2026, Section 2.3).
- LT en production : fenêtres adjacentes de 24 échantillons, alerte si S > moyenne glissante + 12 écarts-types et S > 1.0 (Chauvin et al. 2026, Section 3.2.3).
- MMLU-ALG, écart moyen d'exactitude par question (Chauvin et al. 2026, Annexe A.3) : baseline.

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)

- MMD (Gao) : **texte généré seulement**, échantillonné à T = 1 ; pas de logprobs ; une référence
  (poids locaux, ou historique de la même API). Même gabarit de chat et mêmes paramètres de décodage
  requis des deux côtés (Annexe B.1).
- LT (Chauvin) : **top-k logprobs des tokens générés** (complétion), pas du prompt. k observé en
  2025 : 5 (Fireworks, Azure), 8 (xAI), 20 (autres fournisseurs) (Annexe A.1).
- Prévalence (Chauvin, Annexe A.1, mesure 2025) : 164 sur 710 endpoints OpenRouter joignables (23 %)
  renvoient des logprobs ; dont tous les modèles xAI, plusieurs OpenAI dont GPT-4.1, des
  open-weights Qwen, Gemma, Llama, DeepSeek, Mistral (Section 2.1).
- Restriction datée : depuis le 24/09/2025 (16h-17h UTC), via OpenRouter, la série GPT-4.1 exige au
  moins 16 tokens de sortie (pas sur l'API OpenAI directe) (Chauvin, Section 4).
- Aucun des deux papiers ne traite des logprobs du prompt (echo), de Gemini, du paramètre seed ou du
  déterminisme à T = 0. Ces points restent à vérifier dans les documentations fournisseurs.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)

Niveau **endpoint / modèle** (une distribution de prompts), pas extrait. Sortie : p-valeur et
décision binaire à $\alpha$ ; la statistique (MMD, S) sert aussi de distance continue entre modèles
(Gao, Section 4.3) ou de magnitude de changement (Chauvin, Section 4).

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)

| Papier | Modèle(s) | Benchmark | Métrique | Valeur | Source |
|---|---|---|---|---|---|
| Gao 2025 | Mistral 7B, Llama-3/3.1 8B/70B | Wikipedia, quantif. + watermark | puissance médiane, 10 éch./prompt | 77.4 % | Section 4.1, Fig. 2 |
| Gao 2025 | Llama-3 8B fine-tuné 1 époque | Wikipedia (FT Wikipedia ou CodeAlpaca) | puissance | > 50 % | Section 4.2, Fig. 3 |
| Gao 2025 | 31 endpoints Llama, 9 fournisseurs, été 2024 | Wikipedia, HumanEval, UltraChat | endpoints rejetés | 11 / 31 | Section 5, Tableau 1 |
| Chauvin 2026 | 5 modèles 0.5B à 8B, 290 variantes | TinyChange | ROC AUC LT / MMLU-ALG / MET | 0.915 / 0.878 / 0.670 | Tableau 1 |
| Chauvin 2026 | idem | TinyChange | coût annuel suivi horaire LT / MET | 0.14 $ / 146 $ | Tableau 1 |
| Chauvin 2026 | 189 endpoints, 10 fournisseurs, > 4 mois (2025) | prompt "x" | changements détectés | 37 (34 sur open-weights), 0 chez OpenAI | Section 3.2.3, Tableau 2 |

## Testé sur du code ? (oui/non, détails)

Partiellement. Gao 2025 utilise HumanEval comme distribution de prompts pour l'audit des Llama 8B
(m = 20, L = 250) et un fine-tuning sur CodeAlpaca, détecté même sur prompts Wikipedia (Sections
4.2 et 5) ; HumanEval provoque plus d'échecs que Wikipedia. Chauvin 2026 : aucun test sur code
(prompt "x"), mais des endpoints de code sont suivis (qwen-2.5-coder-32b, devstral-small) (Fig. 5).

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)

Partiel. MMD : oui en principe (texte seul), mais seulement pour comparer l'API à elle-même dans le
temps, faute de poids de référence. LT : seulement si l'API renvoie des logprobs de complétion ;
le papier le constate pour GPT-4.1 et xAI en 2025, rien n'est dit pour GPT-5 ni Gemini.

## Coût (requêtes / passes forward / générations par échantillon)

- MMD : N = 10m complétions par source (m = 20 à 25 prompts, L = 50 à 250 tokens), soit environ
  250 générations ; moins de 1 $ par audit (Gao, Section 5) ; (2.9e4, 2.0e4) tokens par test dans la
  réimplémentation de Chauvin (Tableau 1).
- LT : N = 10 requêtes par source de (28, 20) tokens au total par test (Tableau 1) ; coût négligeable.

## Avantages

- Contrôle explicite du FPR et p-valeurs, procédures par permutation simples et sans hypothèse
  paramétrique, réutilisables telles quelles (code public pour les deux papiers).
- LT : sensibilité très élevée (un pas de fine-tuning), coût quasi nul, utilisable comme sonde.
- MMD : fonctionne sans logprobs, donc compatible avec les API fermées.

## Limites et biais

- Ni l'un ni l'autre ne mesure l'appartenance d'un extrait aux données d'entraînement.
- LT dépend des logprobs exposés et peut être obstrué (minimum de tokens de sortie) ou évité
  (réponses spéciales aux sondes, cache) (Chauvin, Section 4).
- MMD Hamming : non universel, faible contre fp16 ; nulle composite conservatrice ; sensible au
  gabarit de chat (Gao, Section 4.1, Annexe A.1, Annexe B.1).
- Résultats datés (2024, 2025) sur des fournisseurs qui changent sans prévenir : à revérifier.
- Biais temporel au sens MIA : sans objet ici, mais les deux papiers montrent une dérive temporelle
  du modèle servi, autre source de non-reproductibilité.

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)

- **Impact sur docs/model_access.md** (sans le modifier ici) : ajouter par modèle et par fournisseur
  (i) logprobs disponibles ou non, sur prompt ou complétion seulement, (ii) valeur de k, (iii) nombre
  minimal de tokens de sortie imposé, (iv) non-déterminisme mesuré des logprobs, (v) date et source.
  Pistes datées à vérifier : top-k 5/8/20 selon fournisseur, 23 % d'endpoints OpenRouter avec
  logprobs, GPT-4.1 via OpenRouter limité à 16 tokens min. depuis le 24/09/2025 (Chauvin 2025-2026).
  Aucune information sur Gemini, GPT-5 ni sur les logprobs du prompt : la question critique de
  CLAUDE.md reste ouverte.
- **Reproductibilité** : comme les logprobs ne sont pas déterministes, répéter chaque requête
  (N = 5 à 10) et moyenner, ou au moins mesurer la variance intra-extrait et la comparer à l'écart
  membres / non-membres ; enregistrer dans le cache .cache/ l'horodatage, le fournisseur et
  l'identifiant exact de l'endpoint ; lancer une sonde LT (prompt "x", 1 token) au début et à la fin
  de chaque campagne et invalider le run si $\hat p < 0.05$.
- **Fournisseurs tiers pour open-weights** : avant de mesurer Llama 3.3 70B, Mistral 24B ou DeepSeek
  via un provider, vérifier par MMD (ou LT) qu'il est équivalent aux poids publiés (Gao a trouvé
  11/31 endpoints non conformes en 2024 ; Chauvin des changements surtout sur open-weights).
- **Tests réutilisables pour authentique vs perturbé** : la statistique S de LT (permutation sur
  moyennes de logprobs) et le MMD sur complétions donnent des p-valeurs au niveau extrait ou
  dataset, cohérentes avec la règle "tests statistiques explicites" de CLAUDE.md.

## Papiers lus (liste des fiches notes/)

- notes/chauvin2026-logprob-tracking.md
- notes/gao2025-model-equality-testing.md

## Fiche résumé

Famille : audit d'API par tests à deux échantillons (MMD sur complétions, permutation sur logprobs)
Accès : texte généré seul (MMD) ; top-k logprobs de complétion (LT) ; référence locale ou historique
Niveau : endpoint / modèle, p-valeur et décision binaire
Code testé : partiellement (prompts HumanEval et fine-tuning CodeAlpaca chez Gao ; aucun chez Chauvin)
API fermées : partiel (MMD oui sans référence de poids ; LT seulement si logprobs, constaté pour GPT-4.1)
Coût : environ 250 générations par audit (MMD) ; 10 requêtes de 1 token par source (LT)
Force principale : contrôle du FPR, coût faible, détecte des changements minimes du modèle servi
Faiblesse principale : ne mesure pas l'appartenance ; informations d'accès datées et incomplètes (rien sur Gemini, GPT-5, logprobs du prompt)
Priorité CodeTrace : moyenne (haute pour la reproductibilité et docs/model_access.md, basse comme MIA)
