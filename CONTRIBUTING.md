#SafeOps

## Protection de la branche `main`

La branche `main` est protégée sur GitHub par les règles suivantes :

- **Suppression interdite** (*Restrict deletions*) : Personne, y compris les administrateurs du dépôt, ne peut supprimer la branche main. Cela évite de perdre l'historique du projet par erreur ou à la suite d'une action malveillante.

- **Pull Request obligatoire** (*Require a pull request before merging*) : Il est impossible de pousser directement sur main.
Chaque modification doit :
    - être développée sur une branche dédiée ;
    - passer par une Pull Request ;
    - être relue et approuvée par un autre membre avant d'être mergée.
    
- **Force push bloqué** (*Block force pushes*) : git push --force est refusé sur main. L'historique ne peut donc pas être réécrit ni écrasé : chaque commit mergé reste visible et traçable, ce qui permet de retrouver qui a changé quoi et quand.


## Branches

Chaque changement est développé sur une branche dédiée, nommée `type/sujet` (ex. `docs/inspection`).

## Commits

Les messages suivent la convention **Conventional Commits** : `type: description`.

## Pull Requests

Chaque PR est **relue et approuvée par un collègue** avant d'être mergée.
