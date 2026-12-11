#SafeOps

## Protection de la branche `main`

La branche `main` est protégée sur GitHub par les règles suivantes :

- **Suppression interdite** (*Restrict deletions*) : Personne, y compris les administrateurs du dépôt, ne peut supprimer la branche main. Cela évite de perdre l'historique du projet par erreur ou à la suite d'une action malveillante.

- **Pull Request obligatoire** (*Require a pull request before merging*) : Il est impossible de pousser directement sur main.
Chaque modification doit :
    - être développée sur une branche dédiée ;
    - passer par une Pull Request ;
    - être relue et approuvée par un autre membre avant d'être mergée.

- **Au moins une validation obligatoire** (*Required approvals : 1*) : Le bouton « Merge » reste bloqué tant qu'un collègue n'a pas approuvé la PR. L'auteur d'une PR ne peut pas valider la sienne.

- **Validation annulée après un nouveau push** (*Dismiss stale pull request approvals when new commits are pushed*) : Si un commit est poussé après l'approbation, celle-ci est annulée et la PR doit être relue. Ce qui arrive dans main est exactement ce qui a été relu.

- **Force push bloqué** (*Block force pushes*) : git push --force est refusé sur main. L'historique ne peut donc pas être réécrit ni écrasé : chaque commit mergé reste visible et traçable, ce qui permet de retrouver qui a changé quoi et quand.

- **Aucune exception** (*Bypass list vide*) : Ces règles s'appliquent à tout le monde, y compris aux administrateurs et au propriétaire du dépôt.


## Branches

Chaque changement est développé sur une branche dédiée, nommée `type/sujet` (ex. `docs/inspection`).

## Commits

Les messages suivent la convention **Conventional Commits** : `type: description`.

## Pull Requests

Chaque PR est **relue et approuvée par un collègue** avant d'être mergée.

## Workflow Git

Commandes utilisées sur le projet et leur rôle :

| Commande | Rôle | Pourquoi c'est important |
|---|---|---|
| `git clone <url>` | Copie le dépôt GitHub en local | Tout le monde part de la même base de code |
| `git checkout -b docs/<sujet>` | Crée une branche et bascule dessus | `main` est protégée : chaque changement est isolé sur sa branche |
| `git status` | Affiche la branche courante et les fichiers modifiés | Vérifier ce qui sera commité et repérer les fichiers non suivis (`??`) |
| `git add <fichier>` | Ajoute un fichier au prochain commit | Choisir précisément ce qui part dans le commit |
| `git commit -m "docs: ..."` | Enregistre les changements avec un message | Historique lisible grâce à la convention `type: description` |
| `git commit --amend -m "..."` | Corrige le message du dernier commit | Uniquement **avant** le push, pour ne pas réécrire un historique partagé |
| `git push -u origin docs/<sujet>` | Envoie la branche sur GitHub | Rend le travail visible et permet d'ouvrir une Pull Request |
| `git fetch origin` | Récupère les nouveautés de GitHub sans modifier ses fichiers | Voir le travail des collègues avant de l'intégrer |
| `git pull` | Récupère et intègre les nouveautés de la branche courante | Travailler sur la dernière version et éviter les conflits |
| `git checkout <branche>` | Change de branche | Passer de `main` à une branche de travail (ou récupérer celle d'un collègue) |
| `git merge main` | Intègre `main` dans la branche courante | Garder la branche de travail à jour après une fusion |
| `git log --oneline --graph --all` | Affiche l'historique des branches | Vérifier où en est chaque branche |
| `pre-commit install` | Active les hooks pre-commit dans le dépôt local | Les vérifications se lancent à chaque commit |

Intégration dans `main` : Pull Request sur GitHub, relue et approuvée par un collègue. **Squash and merge** permet de corriger le message du commit au moment de la fusion.

## Hooks pre-commit

Avant chaque commit, des vérifications automatiques se lancent. Si l'une échoue, le commit est bloqué : il faut corriger puis recommencer.

### Installation (une seule fois par clone)

Il faut avoir installé [`pre-commit`](https://pre-commit.com) et [`trivy`](https://trivy.dev).

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files   # premier test sur tout le dépôt
```

### Ce qui est vérifié

| Hook | Ce qu'il bloque |
|---|---|
| `no-commit-to-branch` | Un commit directement sur `main` |
| `gitleaks`, `detect-private-key` | Un secret dans le code (clé, mot de passe, JWT) |
| `trivy-deps` | Une dépendance avec une faille HIGH ou CRITICAL |
| `trivy-config`, `hadolint` | Une erreur dans le Dockerfile ou le docker-compose |
| Autres (`check-yaml`, `trailing-whitespace`…) | Fichiers mal formés, espaces en trop, fichiers trop gros |

`pip-audit` ne se lance pas tout seul. Pour l'utiliser :

```bash
pre-commit run --hook-stage manual pip-audit
```

### Règles

- Ne pas utiliser `git commit --no-verify` pour passer outre les hooks.
- Tant que les problèmes du scan Trivy ne sont pas corrigés (JWT dans `openapi3.yml`, PyJWT, Flask, Dockerfile), un commit qui touche ces fichiers sera bloqué. C'est normal.

## Scan de sécurité Trivy

[Trivy](https://trivy.dev) analyse le code source à la recherche de dépendances vulnérables (CVE), de secrets et d'erreurs de configuration.

### Commande

```bash
trivy fs --scanners vuln,secret,misconfig . > reports/trivy-2026-12-09.txt
```

Lancée à la racine de VAmPI. Rapport complet : [`reports/trivy-2026-12-09.txt`](reports/trivy-2026-12-09.txt).

### Résultats (09/12/2026)

| Cible | Type | Résultat |
|---|---|---|
| `requirements.txt` | Dépendances | 15 vulnérabilités (1 CRITICAL, 6 HIGH, 6 MEDIUM, 2 LOW) |
| `Dockerfile` | Configuration | 3 erreurs (2 HIGH, 1 LOW) |
| `openapi_specs/openapi3.yml` | Secrets | 1 JWT en clair (MEDIUM) |

**Dépendances**

| Paquet | Version | Vulnérabilités | Version corrigée |
|---|---|---|---|
| PyJWT | 2.6.0 | 13, dont 1 CRITICAL et 5 HIGH (contournements d'authentification, SSRF, DoS) | 2.15.0 |
| Flask | 2.2.2 | 2 (1 HIGH : fuite du cookie de session, 1 LOW) | 3.1.3 |

**Dockerfile**

| Règle | Sévérité | Problème |
|---|---|---|
| DS-0002 | HIGH | Pas d'instruction `USER` : le conteneur tourne en root |
| DS-0025 | HIGH | `apk add` sans `--no-cache` |
| DS-0026 | LOW | Pas de `HEALTHCHECK` |

**Secret** : un JWT d'exemple est écrit en clair dans `openapi_specs/openapi3.yml` (ligne 193).

### Priorités

1. Mettre à jour PyJWT (≥ 2.15.0) et Flask (≥ 3.1.3).
2. Faire tourner le conteneur avec un utilisateur non-root.
3. Retirer le JWT de la spec OpenAPI.
