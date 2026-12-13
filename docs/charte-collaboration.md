# Charte de collaboration

## 1. Nommage des branches

- `main` : version stable, aucun commit direct après l'initialisation.
- `feature/<sujet>` : nouvelle fonctionnalité ou nouveau contenu.
- `fix/<sujet>` : correction d'une anomalie.
- `docs/<sujet>` : documentation seule.
- Noms en minuscules, sans accents, mots séparés par des traits d'union.

## 2. Règles de commits

- Un commit porte une seule intention.
- Message court, commençant par un verbe à l'infinitif (Ajouter, Corriger, Supprimer).
- Relire avec `git diff --cached` avant de valider.
- Aucun mot de passe, token ou secret dans le dépôt.
