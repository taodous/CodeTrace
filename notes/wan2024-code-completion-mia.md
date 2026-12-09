# Fiche : Wan et al. 2024, Does Your Neural Code Completion Model Use My Code? A Membership Inference Approach (CodeMI)

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/mia-code/wan2024-code-completion-mia.pdf, arXiv 2404.14296v2, 7 sept. 2024.) Lu : sections 1 à 9.
Le Tableau 1 (p. 12) est mal aligné dans l'extraction -layout ; relu avec pdftotext sans -layout.

## 1. Référence (BibTeX)

```bibtex
@article{wan2024codemi,
  author  = {Wan, Yao and Wan, Guanghua and Zhang, Shijie and Zhang, Hongyu and
             Zhou, Pan and Jin, Hai and Sun, Lichao},
  title   = {Does Your Neural Code Completion Model Use My Code? A Membership Inference Approach},
  journal = {arXiv preprint arXiv:2404.14296},
  year    = {2024}
}
```
Affiliations : HUST, Chongqing University, Lehigh University. Venue de publication : non précisée dans le PDF.

## 2. Problème et hypothèse (3 phrases)

Un développeur veut savoir si son code a servi à entraîner un modèle de complétion de code accessible
en boîte noire (Section 1, scénario 1). Les auteurs adaptent l'attaque par modèles shadow de Shokri
et al. (classification) à la complétion token par token. Hypothèse : le rang du token vrai dans la
distribution de sortie est systématiquement meilleur sur le code d'entraînement, surtout pour les
tokens rares (Sections 4.2.2, 7.1.2).

## 3. Méthode

CodeMI (Section 4, Fig. 5) :
1. Entraîner $k$ modèles shadow (architecture devinée : LSTM ou Transformer type CodeGPT) sur des
   données auxiliaires (Py150), chacun avec un split membre $D^{train}_{s_i}$ / non-membre
   $D^{test}_{s_i}$ (Section 4.1, 5.2).
2. Pour chaque échantillon $c=\{c_1,\dots,c_{|c|}\}$, interroger le modèle à chaque préfixe et
   convertir chaque vecteur de probabilité en rang du token vrai (Section 4.2.2) :
   $$R(c) = \{\, r(c_2 \mid c_1),\ r(c_3 \mid c_{\le 2}),\ \dots,\ r([\mathrm{EOS}] \mid c_{\le |c|}) \,\}$$
   puis histogramme à nombre fixe de bins $h(R(c))$.
3. Classifieur MLP $g(h(R(c));\phi)\in\{0,1\}$ entraîné par entropie croisée (Eq. 4) sur les
   histogrammes étiquetés des shadow models, puis appliqué aux rangs obtenus sur le modèle cible
   (Section 4.3).

Accès requis : pour chaque position du code, le rang du token vrai dans la sortie (liste top-$m$
suffit ; Section 3.3 "Partial Output"), donc $|c|$ requêtes de complétion d'un token, ou une passe
forward avec logits si on a les poids. Plus : données auxiliaires de même distribution et
capacité d'entraîner des shadow models. Pas de logprobs numériques nécessaires (rangs seulement).
Sélection des requêtes si budget limité : tokens de plus basse fréquence (Section 4.3, 6.4).

## 4. Setup

- Cibles (Section 5.1) : LSTM (entraîné par les auteurs sur Py150, 24k fichiers membres / 24k
  non-membres) ; CodeGPT-small-py fine-tuné sur Py150 (membres) vs "Github-Python" (non-membres) ;
  CodeGen-2B-mono et StarCoder 15.5B en inférence seule.
- Membres CodeGen : sous-ensemble de CodeSearchNet ; membres StarCoder : sous-ensemble de The Stack.
- Non-membres CodeGPT / CodeGen / StarCoder : "Github-Python", ~100k fichiers Python dédupliqués de
  dépôts créés après le 2023-01-01 avec au moins 20 étoiles (Section 5.1).
- Shadow : LSTM et CodeGPT entraînés sur des parties disjointes de Py150 (Section 5.2).
- Baselines : confiance maximale moyenne (Salem et al.) et perplexité, seuil au médian (50 %).
- Métriques : Accuracy, AUC, Precision, Recall. Python uniquement.

## 5. Résultats clés

| Cible | CodeMI shadow LSTM (Acc / AUC) | CodeMI shadow Transformer (Acc / AUC) | Highest posterior AUC | Source |
|---|---|---|---|---|
| LSTM | 0.842 / 0.902 | 0.838 / 0.853 | 0.649 | Tab. 1, p. 12 |
| CodeGPT | 0.688 / 0.725 | 0.730 / 0.804 | 0.649 | Tab. 1 |
| CodeGen-2B | 0.512 / 0.435 | 0.535 / 0.656 | 0.625 | Tab. 1 |
| StarCoder | 0.582 / 0.590 | 0.548 / 0.584 | 0.390 | Tab. 1 |

Baseline perplexité (Tab. 1, colonnes mal séparées dans l'extraction, lecture probable) : AUC
0.776 (LSTM), 0.717 (CodeGPT), 0.661 (CodeGen), 0.388 (StarCoder). Si cette lecture est juste, la
simple perplexité bat CodeMI sur CodeGen et égale presque le meilleur CodeMI sur CodeGPT.
Autres : le nombre de shadow models (2 à 10) ne change rien (Fig. 7, Section 6.2) ; la performance
croît avec la taille de la liste de sortie (Fig. 8) ; avec sélection des tokens rares, 20 requêtes
suffisent (Acc 0.814 LSTM, 0.607 CodeGPT, Section 6.4). Écart train/test : LSTM 0.707 / 0.540,
CodeGPT 0.767 / 0.740 (Tab. 2).

## 6. Limites et biais

- Les auteurs reconnaissent que CodeMI échoue presque sur les LLM de code (CodeGen, StarCoder,
  AUC 0.44 à 0.66) : modèles 1 epoch, peu de surapprentissage (Section 7.1.1).
- Biais temporel et de source massif pour CodeGen / StarCoder : membres CodeSearchNet / The Stack vs
  non-membres GitHub post-2023 ; les auteurs ne peuvent pas garantir l'absence de duplication
  (Section 7.3). Une AUC de 0.39 pour la perplexité sur StarCoder (< 0.5) suggère un décalage de
  distribution. Aucun classifieur "sans modèle" (date, style) n'est testé.
- Les shadow models sont entraînés sur Py150, la même source que les membres des cibles LSTM et
  CodeGPT : cas très favorable, irréaliste pour un LLM fermé.
- Pas de TPR à bas FPR, pas d'intervalle de confiance, baselines faibles (pas Min-K%, zlib, référence).
- Python uniquement ; complétion au niveau token.

## 7. Réutilisable pour CodeTrace

- Code et données : https://github.com/CGCL-codes/naturalcc/tree/main/examples/code-membership-inference
  (Data Availability, p. 21), dont le corpus "Github-Python" post-2023.
- Feature "rang du token vrai" : utilisable quand une API ne renvoie que des top-$k$ logprobs ou
  une liste ordonnée (top_logprobs OpenAI : rang <= 20, sinon "hors top").
- Protocole shadow + classifieur : coûteux et peu efficace sur LLM ; à garder comme référence
  historique plutôt que comme méthode principale.

## 8. Idées d'expériences

1. Feature rang (ou "token vrai dans le top-$k$ ou non") comme score dégradé pour les API fermées,
   comparé au score logprob complet sur un modèle ouvert (mesurer la perte d'AUC selon $k$).
2. Pondérer le score par la rareté des tokens (sélection basse fréquence de la Section 6.4), à
   combiner avec les perturbations : comparer les rangs authentique vs perturbé sur les tokens rares.
3. Reproduire la baseline perplexité StarCoder The Stack vs GitHub post-2023 avec un classifieur
   de date pour quantifier le biais temporel du setup.
