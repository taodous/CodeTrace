# Fiche : Yang et al. 2024, Unveiling Memorization in Code Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/memorisation/yang2024-unveiling-memorization-code.pdf, arXiv 2308.09932v2, ICSE 2024.
Sections 1 à 6 et conclusion lues, related work survolé. Références par section et tableau, les
pages ne sont pas fiables dans l'extraction.)

## 1. Référence

```bibtex
@inproceedings{yang2024unveiling,
  author    = {Yang, Zhou and Zhao, Zhipeng and Wang, Chenyu and Shi, Jieke and
               Kim, Dongsun and Han, DongGyun and Lo, David},
  title     = {Unveiling Memorization in Code Models},
  booktitle = {Proceedings of the IEEE/ACM 46th International Conference on Software
               Engineering (ICSE '24)},
  year      = {2024},
  address   = {Lisbon, Portugal},
  doi       = {10.1145/3597503.3639074},
  eprint    = {2308.09932},
  archivePrefix = {arXiv}
}
```

Singapore Management University (et Copenhague, Kyungpook, Royal Holloway).

## 2. Problème et hypothèse (3 phrases)

Les modèles de code peuvent régurgiter du code d'entraînement verbatim (licences, vulnérabilités,
secrets), mais l'ampleur et la nature de cette mémorisation sont mal connues (Section 1). Les
auteurs génèrent massivement des sorties (extraction non ciblée, à la Carlini 2021) depuis des
modèles dont le training set est public, et détectent la mémorisation par détection de clones
exacts contre ce training set. Hypothèse : la mémorisation croît avec la taille du modèle, la
longueur et le nombre de sorties, et la fréquence du fragment dans les données (Sections 1, 5.2).

## 3. Méthode

Définition (Section 2.2, éq. 2) : $s$ est mémorisée si $\exists\, p \in P : s \subseteq f(p)
\wedge s \subseteq D$. En pratique : clone de Type 1 (identique, espaces et commentaires
compris) d'au moins $\theta = 6$ lignes entre une sortie et le training set, détecté par Simian
(Section 3.2). Pas de fuzzy match n-gram, jugé inadapté au code (idiomes fréquents).

Génération (Section 3.1), top-$k$ sampling :
- NPG : prompt = token de début seul ; TDG : température décroissante de 20 à 1 sur les 20
  premiers tokens (Section 4.3) ; PCG : prompt = signature de fonction tirée de fichiers non
  vus ; TSG : prompt = mémorisation la plus fréquente trouvée par NPG.

Prédiction sans accès aux données (Section 3.3), classement des sorties par :
$$\mathrm{PPL}(x),\quad \frac{\mathrm{PPL}_{\text{large}}(x)}{\mathrm{PPL}_{\text{small}}(x)}
\ \text{(l'ordre exact du ratio est tronqué dans l'extraction)},\quad
\frac{\mathrm{PPL}(x)}{\mathrm{zlib}(x)},\quad \overline{\mathrm{PPL}}_{\text{fenêtres de 6 lignes}}(x)$$
Évaluation : fraction des 100 premières sorties classées qui contiennent une mémorisation.

Accès requis : génération avec contrôle de $k$ (supposé disponible via API, Section 2.1) pour
l'extraction ; logprobs (sur la sortie générée) pour les métriques de classement ; training set
pour la vérification (ou recherche GitHub comme proxy, Section 6.1).

## 4. Setup

- Modèles : CodeParrot 1.5B et CodeParrot-small 110M (GPT-2, Python), entraînés sur
  codeparrot-clean (BigQuery GitHub, environ 22M fichiers, 180 GB, dédup exacte par hash,
  environ 5M fichiers / 50 GB après nettoyage) (Section 4.1.1). Cas d'étude : InCoder 6B,
  StarCoder 15.5B (Section 4.1.2).
- Membres / non-membres : pas de jeu de non-membres. Une sortie est "mémorisée" si elle est un
  clone d'au moins 6 lignes du training set (connu). Pour InCoder / StarCoder, vérification
  manuelle par recherche GitHub (Section 6.1).
- Volume : 20 000 sorties de 512 tokens par stratégie ; jusqu'à 10 millions de sorties pour
  l'étude des rendements décroissants (Section 5.2).

## 5. Résultats clés

| Résultat | Valeur | Source |
|---|---|---|
| Sorties contenant de la mémorisation (moyenne) | environ 43 % (small), 57 % (CodeParrot) | Sec. 5.1 |
| Clones uniques, CodeParrot, 20 000 sorties x 512 tokens (NPG) | 40 125 (6 à 53 lignes) | Sec. 4.2.1, Table 3 |
| Clones uniques, 5 000 sorties, 256 -> 1024 tokens | small 6 666 -> 14 031 ; CodeParrot 9 785 -> 22 570 | Table 3, Sec. 5.2 |
| 10M sorties | plus de 8M mémorisations uniques, rendements décroissants | Sec. 5.2, Fig. 1b |
| Fréquence training vs fréquence en sortie | Spearman 0.804, Pearson 0.752 ($p < 0.01$) | Sec. 5.2, Fig. 1c |
| Top-$k$ | pic de mémorisation unique à $k = 10$ | Sec. 5.2, Fig. 1a |
| Top-100 mémorisé, PPL-zlib ratio | 1.00 dans les 4 configurations | Table 4 |
| Top-100, PPL / PPL-PPL / Average PPL (CodeParrot, t=512) | 0.92 / 0.79 / 0.24 | Table 4 |
| InCoder / StarCoder, top-100 par PPL-PPL confirmés sur GitHub | 81 % / 75 % | Sec. 6.1 |
| Secrets mémorisés (NPG, 20 000 sorties) | 25 IP, 914 emails, 25 clés | Sec. 5.1 |

Catégories (Table 2, 381 sorties annotées par stratégie) : licence et copyright (216 en NPG) et
imports sont les plus fréquents ; PCG (signature de fonction comme prompt, proche de l'usage réel)
fait ressortir le plus de logique de code (méthodes appelées 25 -> 60, exceptions 9 -> 32). Le
classement par PPL et PPL-zlib met en tête surtout des licences ; PPL-PPL fait remonter plus de
logique (12 %) (Section 5.3).

## 6. Limites et biais

- Pas une MIA au sens strict : on part des sorties du modèle, pas d'un extrait candidat donné ;
  pas de non-membres, donc pas d'AUC ni de TPR@FPR. Le top-100 sur 20 000 est une précision@100.
- Clone Type 1 de 6 lignes : sous-estime la mémorisation approximative (Section 6.3) ; et du
  boilerplate (licences, imports) compte comme "mémorisé" alors qu'il est générique.
- Deux modèles GPT-2 petits et anciens ; Python seul ; vérification GitHub manuelle pour les
  modèles déployés (Section 6.3).
- Biais temporel : non discuté (le training set est connu, donc le label est exact ici). Pour les
  modèles déployés, "trouvé sur GitHub" ne prouve pas l'appartenance au training set (code
  possiblement publié après, ou copié ailleurs).
- Les annotations et le seuil de 6 lignes sont des choix non validés par une analyse de
  sensibilité.

## 7. Réutilisable pour CodeTrace

- Dépôt : https://github.com/yangzhou6666/Privacy-in-CodeModels (Section 8).
- Dataset : https://huggingface.co/datasets/codeparrot/codeparrot-clean (training set public,
  utile pour avoir des membres certains sur CodeParrot).
- Détection par clones Type 1 (Simian) ou similarité de code comme critère de "régénération".
- Ratio de perplexité grand / petit modèle (même famille) comme calibrage qui défavorise les
  extraits triviaux.
- Stratégie PCG : prompt = signature de fonction, proche de la complétion de code réelle.

## 8. Idées d'expériences

- CodeParrot comme banc d'essai "vérité terrain" : membres tirés de codeparrot-clean, non-membres
  = fichiers Python postérieurs, pour calibrer nos scores avant de passer aux gros modèles.
- Test ciblé PCG : donner la signature (et éventuellement le docstring) d'une fonction candidate,
  mesurer la similarité de la complétion avec le corps authentique, puis comparer avec la même
  procédure sur une version perturbée (identifiants renommés).
- Mesurer l'effet de $k$ / température sur le taux de régénération (pic à $k = 10$ ici).
- Exclure ou stratifier licences et imports pour éviter qu'ils dominent les scores.
