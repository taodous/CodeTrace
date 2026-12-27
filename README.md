# CodeTrace

Détecter si une fonction Python a servi à entraîner un LLM, en comparant le comportement du modèle
sur le code authentique et sur des versions perturbées, une fois retiré l'effet de naturalité.
Projet de recherche ECE 2026-2027.

Statut : phase de recherche terminée, implémentation pas encore commencée.

- État de l'art : `etat-de-l-art/etat-de-l-art.md` (15 papiers, fiches dans `etat-de-l-art/fiches/`)
- Solution retenue : `docs/solution.md`
- Décisions : `docs/decisions.md`

## Installation
```
uv sync
uv run pytest
```
