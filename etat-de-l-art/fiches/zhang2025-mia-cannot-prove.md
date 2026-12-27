# Fiche : Zhang, Das, Kamath, Tramèr 2025, Position: Membership Inference Attacks Cannot Prove that a Model Was Trained On Your Data

Statut : lue le 2026-11-23. Source : PDF local via pdftotext
(papers/mia-evaluation/zhang2025-mia-cannot-prove.pdf, arXiv 2409.19798v2, 7 mars 2025).
Papier de position, sans expérience : pas d'AUC ni de TPR, uniquement des arguments formels et des
études de cas. Les numéros de page ne sont pas imprimés de façon fiable dans l'extraction ; les
références sont données par section, équation et figure.

## 1. Référence (BibTeX)

```bibtex
@article{zhang2025miacannotprove,
  author  = {Zhang, Jie and Das, Debeshee and Kamath, Gautam and Tram{\`e}r, Florian},
  title   = {Position: Membership Inference Attacks Cannot Prove that a Model
             Was Trained On Your Data},
  journal = {arXiv preprint arXiv:2409.19798},
  year    = {2025},
  note    = {v2, 7 mars 2025}
}
```
Affiliations : ETH Zurich, University of Waterloo. Format IEEE ("Index Terms") ; la venue finale
n'est pas indiquée dans le PDF (à vérifier).

## 2. Problème et hypothèse (3 phrases)

Une "preuve de données d'entraînement" (training data proof) doit convaincre un tiers (un juge)
qu'un modèle a été entraîné sur des données x, donc borner le taux de faux positifs (FPR) sous
l'hypothèse nulle "le modèle n'a pas été entraîné sur x" (Section II). Pour un modèle de production,
on ne peut pas échantillonner cette nulle (données inconnues, réentraînement impossible), et toutes
les approximations proposées (non-membres postérieurs au cutoff, non-membres "débiaisés", brouillons
contrefactuels) sont statistiquement non fondées (Section III). Trois voies restent saines : MIA sur
canaris aléatoires injectés, données watermarkées, et extraction verbatim (Section IV).

## 3. Méthode (cadre formel)

Hypothèses (Section II) : le développeur tire une pièce $b$ ; $D_0 = D \setminus \{x\}$,
$D_1 = D$ ; $H_0$ : $f \leftarrow \mathrm{Train}(D_0)$, $H_1$ : $f \leftarrow \mathrm{Train}(D_1)$.
$$\mathrm{FPR} = \Pr_{f \leftarrow \mathrm{Train}(D_0)}[T(f,x) \in S \mid H_0] \quad (1)$$
Inestimable sur un modèle de production : il faudrait réentraîner sans x.

**Test par rang de contrefactuels** (Eq. 4 à 6, d'après Carlini et al. 2019) : x est tiré
uniformément dans un ensemble de candidats $\mathcal{X}$, indépendamment de f. On rejette $H_0$ si
$\mathrm{rank}(f, x, \mathcal{X}) \le k$ (rang de la perte de x parmi celles de tous les candidats).
Lemme 1 : $\mathrm{FPR} \le k / |\mathcal{X}|$, quel que soit le modèle (Annexe A : règle aussi le
problème du "mauvais modèle").

**Extraction** (Section IV-C, Eq. 9 et 10) : statistique $\mathbb{1}\{\exists p \in \mathcal{P} : f(p) = x\}$ ;
si toutes les sorties plausibles de $\mathcal{U}$ sont a priori équiprobables,
$\mathrm{FPR} \le |\mathcal{P}| / |\mathcal{U}|$ (prompts courts, cible longue et à forte entropie).

**Watermark** (Section IV-B) : test vert/rouge type Kirchenbauer, p-value interprétable.

Accès requis : loss sur x et sur les contrefactuels (canaris) ; texte généré seulement (extraction,
watermark). Marquage préalable des données obligatoire pour canaris et watermark.

## 4. Setup

Aucun modèle ni dataset évalué. Études de cas argumentées :
- articles postérieurs au cutoff comme non-membres (Section III-A, Fig. 2) ;
- arXiv un mois avant / après le cutoff d'OpenLLaMA, suivant Meeus et al. (Section III-B, Fig. 3) ;
- brouillons de Harry Potter comme contrefactuels, suivant Maini et al. (Section III-C, Fig. 4).

## 5. Résultats clés (arguments, pas de chiffres expérimentaux)

| Approche d'estimation du FPR | Verdict | Raison principale | Source |
|---|---|---|---|
| Non-membres collectés a posteriori (après cutoff) | non fondée | distribution shift ; "mauvais modèle" | Sec. III-A |
| Non-membres "débiaisés" (fenêtre autour du cutoff) | peu applicable | portée limitée, cutoff incertain, puissance faible | Sec. III-B |
| Contrefactuels retenus (brouillons, Maini et al.) | non fondée en général | non i.i.d. ; effet causal de la publication | Sec. III-C |
| Canaris aléatoires injectés | fondée | Lemme 1, FPR $\le k/|\mathcal{X}|$ | Sec. IV-A |
| Données watermarkées | fondée | test vert/rouge, p-value | Sec. IV-B |
| Extraction verbatim | fondée (hypothèse simplificatrice) | FPR $\le |\mathcal{P}|/|\mathcal{U}|$ | Sec. IV-C |
| MIA en laboratoire, audit de DP | fondée | on peut réentraîner, donc échantillonner $H_0$ | Sec. V |

Exemple cité : un texte watermarké avec 28 tokens verts au lieu d'environ 9 attendus donne une
p-value de 7e-14 (Section IV-B, repris de la référence [22]).

## 6. Limites et biais

- Papier de position : aucune validation empirique propre.
- La borne d'extraction repose sur une équiprobabilité a priori des sorties, non vérifiable ;
  $|\mathcal{U}|$ n'est pas défini précisément (Section IV-C).
- Les canaris supposent que l'ayant droit a marqué ses données **avant** publication : inutile
  pour du code déjà publié (cas de CodeTrace).
- Biais temporel : c'est le cœur de la critique de III-A ; il rejoint Duan et al. et Das et al.
  (blind baselines) cités comme [13] et [15].
- Effet causal de la publication (III-C) : très pertinent pour le code (un dépôt populaire est
  forké, copié, cité dans Stack Overflow), donc "non entraîné sur ce fichier" ne veut pas dire
  "jamais exposé à son contenu".

## 7. Réutilisable pour CodeTrace

- Le vocabulaire et le cadre ($H_0$, $H_1$, Eq. 1, Lemme 1) pour formuler les conclusions du rapport.
- Le test par rang sur canaris : réutilisable seulement si CodeTrace crée ses propres canaris
  (code avec identifiants aléatoires publié puis testé sur un modèle ultérieur, ou fine-tuning
  contrôlé d'un modèle open-weights).
- La distinction "MIA en laboratoire" (fondée) vs "preuve sur modèle de production" (non fondée).
- Pas de code associé.

## 8. Idées d'expériences

1. Expérience contrôlée : fine-tuner un petit modèle de code sur un corpus contenant des canaris
   (fonctions avec identifiants ou constantes aléatoires), puis appliquer le test par rang
   (Lemme 1) : seule configuration où CodeTrace peut affirmer une garantie de FPR.
2. Mesurer l'effet causal de publication côté code : comparer le score MIA sur un fichier d'origine
   vs ses forks / copies dans un modèle dont le dataset est connu (The Stack, StarCoder).
3. Baseline aveugle obligatoire (déjà dans CLAUDE.md) : classifieur sans modèle membres / non-membres.
4. Côté API fermées : un test d'extraction (complétion verbatim longue d'un préfixe court) est la
   seule voie "fondée" de cette liste qui n'exige pas les logprobs du prompt.
