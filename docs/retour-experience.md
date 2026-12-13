# Retour d'expérience

## Difficulté rencontrée

Pendant l'atelier guidé, mon premier clone de vérification était vide : seul le dossier `.git` apparaissait et la branche affichée était `master`. Pourtant, le commit avait bien été poussé vers le dépôt central.

## Méthode de résolution

La branche publiée était `main`, alors que le dépôt bare pointait encore vers `master` : l'option `init.defaultBranch` n'avait pas été appliquée avant sa création. J'ai réglé cette option sur `main`, corrigé la référence `HEAD` du dépôt central avec `git symbolic-ref`, puis refait le clone. Les fichiers et l'historique sont alors apparus.

Dans la partie B, j'ai aussi fusionné ma première Pull Request avant de publier mon commentaire de revue. J'ai ajouté une relecture en précisant qu'elle venait après la fusion, et je place la revue avant la fusion sur la Pull Request suivante.

## Pratique DevOps retenue

Je retiens la vérification systématique : un push réussi ne suffit pas, un clone neuf montre ce qu'une autre personne reçoit réellement. La revue doit précéder la fusion, et une erreur se documente pour améliorer la façon de travailler.
