# V2 (2026-12-09)

Base : commit a5a29c9042, depuis V1 (commit befd2492a1)

## Ajouts
- 02-etat-de-l-art : section réécrite (≈ 7 pages) à partir des fiches de `notes/` : question
  formalisée (II.A), cinq familles de solutions (S1 log-probabilités, S2 authentique contre
  perturbé, S3 boîte noire, S4 jeu de données, S5 marquage), évaluation sans biais, tableau
  comparatif (`tab:ea-comparaison`, tiré de `methods/tableau_comparatif.md`), conclusion et
  positionnement. 22 travaux cités, chiffres avec leur tableau source. Sources : fiches
  carlini2021, shi2024, zhang2025-min-k-plus-plus, xie2024, mattern2023, koohestani2026, jiang2025,
  yang2025, hallinan2025, duarte2024, alkaswan2024, maini2024, oren2023, du2025, sun2023,
  meeus2024, duan2024, das2024, meeus2025, li2025, maity2026, tong2026.
- 03-cadre : tableau d'accès aux log-probabilités des modèles du sujet (`tab:cadre-acces`),
  source `docs/model_access.md` (vérification documentaire du 2026-11-15) ; alertes de dépréciation.
- Annexe A : décision du 2026-11-15 (phase 1 restreinte aux modèles gratuits), source `notes/decisions.md`.
- Annexe C : sous-section Version 2.

## Modifications
- 00-resume : résumé et abstract réécrits (état de l'art fait, accès API documenté).
- 01-introduction : contributions mises à jour ; renvoi `sec:ea-code` remplacé par `sec:ea-question`.
- refs.bib : reconstruit depuis le bloc BibTeX des fiches. Corrige des clés V1 qui désignaient le
  mauvais article (`li2025` pointait vers SynPrune au lieu de CodeSnitch ; `meeus2024` vers le SoK
  au lieu des copyright traps, le SoK devient `meeus2025`) ; versions publiées (conférences)
  préférées aux prépublications.

## Suppressions
- 02-etat-de-l-art : tous les `\averifier` de V1 (conclusions désormais fichées) ; mentions de
  travaux non fichés (yang2024, zhang2023, yi2026, he2025, chauvin2025, CoProtector, DeCoMa),
  retirés faute de fiche lue sur ces points.

## Non fait
- Diff latexdiff V1 -> V2 : la compilation échoue (guillemets csquotes et `\qty` dans les blocs
  ajoutés, aussi avec `--type=CFONT`). Fichiers retirés.
