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

## 3. Critères de revue

- Le changement répond à l'objectif annoncé.
- Le contenu est lisible et compréhensible par un tiers.
- Aucun fichier inutile ni information sensible.
- Toute remarque est traitée avant la fusion.

## 4. Traitement des conflits

1. Mettre à jour la branche : `git fetch origin` puis `git merge origin/main`.
2. Ouvrir les fichiers en conflit et choisir le contenu correct, avec l'auteur concerné si besoin.
3. Supprimer les marqueurs de conflit et vérifier le résultat.
4. Valider avec `git add` puis `git commit`.

## 5. Definition of Done

- [ ] Les fichiers demandés sont présents et relus.
- [ ] Les commits sont atomiques et explicites.
- [ ] La revue est faite et les remarques sont traitées.
- [ ] La branche est fusionnée dans `main` et `main` est publiée.
- [ ] Un clone neuf contient les fichiers et l'historique.
