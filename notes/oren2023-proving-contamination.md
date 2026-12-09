# Fiche : Oren, Meister, Chatterji, Ladhak, Hashimoto 2023, Proving Test Set Contamination in Black Box Language Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext
(papers/contamination/oren2023-proving-contamination.pdf, arXiv 2310.17623v2, 24 nov. 2023, "Preprint").
Le Tableau 1 est mal aligné en mode -layout ; ses valeurs ont été relues avec pdftotext sans -layout
(page 7), qui donne les deux colonnes de p-values dans l'ordre des lignes.

## 1. Référence (BibTeX)

```bibtex
@article{oren2023proving,
  author  = {Oren, Yonatan and Meister, Nicole and Chatterji, Niladri and
             Ladhak, Faisal and Hashimoto, Tatsunori B.},
  title   = {Proving Test Set Contamination in Black Box Language Models},
  journal = {arXiv preprint arXiv:2310.17623},
  year    = {2023}
}
```
Affiliations : Stanford, Columbia. Venue de publication finale non indiquée dans le PDF (à vérifier).
Code et modèles : https://github.com/tatsu-lab/test_set_contamination (note 1, p. 3).

## 2. Problème et hypothèse (3 phrases)

Les méthodes heuristiques de MIA ou de détection de contamination ne transforment pas un soupçon en
preuve, faute de garantie sur le taux de faux positifs (Section 1). Si un dataset est échangeable
(toutes les permutations de ses exemples sont équiprobables), un modèle indépendant de ce dataset
attribue la même loi de log-vraisemblance à l'ordre canonique et à n'importe quel ordre mélangé
(Proposition 1, Section 2). Un modèle entraîné sur le dataset tel que publié mémorise l'ordre des
exemples et préfère l'ordre canonique : tester cette préférence donne un test d'hypothèse à FPR
contrôlé, avec seulement des requêtes de log-probabilité (Sections 2 et 3).

## 3. Méthode

Hypothèses (Section 2) : $H_0$ : $\theta$ indépendant de $X$ ; $H_1$ : $\theta$ dépendant de $X$.
Sous $H_0$ et échangeabilité : $\log p_\theta(\mathrm{seq}(X)) \overset{d}{=} \log p_\theta(\mathrm{seq}(X_\pi))$.

**Test de permutation (Section 3.1)**, avec correction de Phipson et Smyth :
$$\hat p = \frac{\sum_{i=1}^{m} \mathbb{1}\{\log p_\theta(\mathrm{seq}(X)) < \log p_\theta(\mathrm{seq}(X_{\pi_i}))\} + 1}{m+1}$$
Valide en échantillon fini, mais $\hat p \ge 1/(m+1)$ et coût $O(m|X|)$.

**Test par shards (Section 3.2, Algorithme 1)** : découper $X$ en $r$ shards contigus
$S_1,\dots,S_r$ ; pour chaque shard
$$s_i = \log p_\theta(\mathrm{seq}(S_i)) - \frac{1}{m}\sum_{j=1}^{m}\log p_\theta(\mathrm{seq}(S_{i,\pi_j}))$$
puis t-test unilatéral sur $\mathbb{E}[s_i] > 0$. Théorème 2 : sous $H_0$, $X$ i.i.d. et moments
d'ordre 2 finis, $|P(p<\alpha) - \alpha| \to 0$ (validité asymptotique, plus de plancher $1/(m+1)$).

Accès requis : log-probabilité d'une séquence fournie (logprobs du prompt), boîte noire sinon.
Pas besoin des poids ni des données d'entraînement. Niveau de décision : **dataset entier**
(une p-value par dataset), jamais un exemple isolé.

## 4. Setup

- **Canaris (Section 4.1)** : GPT-2 1,4 B entraîné de zéro sur Wikitext (RedPajama) + 10 test sets
  (BoolQ, HellaSwag, OpenbookQA, MNLI, NQ, TruthfulQA, PIQA, 3 sous-ensembles MMLU), environ 1000
  exemples chacun, mélangés aléatoirement avant injection (donc échangeables par construction),
  dupliqués 1 à 100 fois. 20,2 B tokens dont 20 M de benchmarks. Paramètres : 50 shards,
  51 permutations (texte p. 6 ; noter une inversion m/r dans la phrase du papier).
- **Membres / non-membres** : connus par construction (canaris injectés).
- **Modèles publics (Section 4.3)** : LLaMA2-7B, Mistral-7B, Pythia-1.4B, GPT-2 XL, avec
  BioMedLM (entraîné uniquement sur PubMed) comme **contrôle négatif** ; 8 benchmarks, 50 shards,
  250 permutations, tronqués à 5000 exemples.

## 5. Résultats clés

| Cas | Dup. | Permutation p | Sharded p | Source |
|---|---|---|---|---|
| BoolQ (1000 ex.) | 1 | 0.099 | 0.156 | Tab. 1, p. 7 |
| HellaSwag | 1 | 0.485 | 0.478 | Tab. 1 |
| OpenbookQA (500) | 1 | 0.544 | 0.462 | Tab. 1 |
| MNLI | 10 | 0.009 | 1.96e-11 | Tab. 1 |
| TruthfulQA | 10 | 0.009 | 3.43e-13 | Tab. 1 |
| NQ, PIQA, MMLU x3 | 10 à 100 | 0.009 | 1e-38 (zéro numérique) | Tab. 1 |
| Arc-Easy / Mistral-7B | inconnue | n/a | 0.001 | Tab. 2, p. 9 |
| MMLU / LLaMA2-7B, Mistral-7B (Fisher, filtré) | inconnue | n/a | 0.014 / 0.011 | Tab. 2 |
| Tous benchmarks / BioMedLM (contrôle) | 0 | n/a | tous > 0.2 | Tab. 2 |

- Seuil de détection autour de 4 duplications ; non détectable à 1 duplication (Fig. 2, p. 7).
- Sensibilité : optimum vers 10 à 20 shards ; gains faibles au-delà de 25 permutations (Section 4.2, Fig. 3).
- 65 fichiers testés en moins de 24 h sur un modèle 7B (Section 4.3).
- Les auteurs présentent Arc/Mistral comme "à la limite" après correction multiple et refusent d'y
  voir une preuve (Section 4.3).

## 6. Limites et biais

- **Échangeabilité** : non vérifiable pour un benchmark existant (index séquentiels, doublons) ;
  14 fichiers MMLU exclus heuristiquement via contrôles négatifs, ce qui fait perdre la garantie
  (Sections 4.3 et 6).
- Pas de correction pour tests multiples (Section 6).
- Ne détecte que la contamination **verbatim avec l'ordre canonique** ; ne détecte pas les
  versions reformulées ni un entraînement sur données mélangées ou dédupliquées (Section 6).
- Puissance faible à 1 duplication (Fig. 2).
- Biais temporel : **sans objet pour la validité** (la nulle est construite par permutation du
  même dataset, pas par des non-membres datés), c'est son principal intérêt.
- Validité asymptotique seulement pour le test par shards (Théorème 2).

## 7. Réutilisable pour CodeTrace

- Code officiel : https://github.com/tatsu-lab/test_set_contamination.
- Principe : une nulle **construite** (permutation) plutôt qu'**échantillonnée** (non-membres datés).
  Pour du code, l'analogue serait un ordre canonique observable : ordre des fichiers d'un dépôt,
  ordre des fonctions dans un fichier, ordre des problèmes d'un benchmark de code (HumanEval, MBPP).
- Exige les logprobs du prompt : faisable sur les modèles open-weights (Mistral, LLaMA, DeepSeek),
  pas sur GPT-5 / Gemini si les logprobs du prompt ne sont pas exposées (voir docs/model_access.md).

## 8. Idées d'expériences

1. Test d'échangeabilité sur HumanEval / MBPP (ordre canonique des problèmes) avec un modèle
   open-weights : reproduire le protocole au niveau "benchmark de code".
2. Variante intra-fichier : permuter l'ordre des fonctions top-level indépendantes d'un fichier
   Python (permutation qui préserve la sémantique) et comparer à l'ordre original. Attention :
   l'ordre des fonctions dans du code réel n'est pas échangeable (conventions, dépendances), il
   faut un contrôle négatif (modèle dont le cutoff précède le dépôt).
3. Contrôle négatif systématique type BioMedLM : un modèle antérieur au dataset testé.
4. Pour CodeTrace, réutiliser la mécanique "statistique par shard puis t-test" pour agréger les
   écarts authentique vs perturbé au niveau d'un dépôt.
