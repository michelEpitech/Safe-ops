
## 1. Protection de `main`

- **Objectif :** empêcher qu'un code non relu arrive sur `main`, ou que l'historique soit réécrit.
- **Méthode et outil :** ruleset GitHub. PR obligatoire avec 1 approbation, pas de force push, pas de suppression, aucune exception (voir [`CONTRIBUTING.md`](CONTRIBUTING.md)).
- **Limites :** la relecture est humaine, et elle ne vérifie pas le contenu du code.

## 2. `.gitignore`

- **Objectif :** ne pas versionner de fichiers sensibles (`.env`, clés et certificats, base SQLite `*.db` qui contient les mots de passe en clair, logs) ou inutiles (caches Python, `.venv`, fichiers d'IDE). Seul `.env.example`, sans vraie valeur, reste versionnable.
- **Méthode et outil :** liste d'exclusion de Git.
- **Limites :** sans effet sur un fichier déjà commité ou ajouté avec `git add -f`. Ne voit pas un secret écrit dans un fichier versionné.

## 3. Hooks pre-commit ([`.pre-commit-config.yaml`](.pre-commit-config.yaml))

Ils se lancent à chaque `git commit`, une fois `pre-commit install` exécuté.

| Hook | Objectif | Méthode et outil | Limites |
|---|---|---|---|
| `no-commit-to-branch` | Pas de commit direct sur `main` | pre-commit-hooks | Local uniquement, le ruleset reste la vraie protection |
| `check-yaml`, `check-json`, `check-toml` | Pas de fichier de config invalide | Analyse syntaxique, pre-commit-hooks | Vérifie la syntaxe, pas le contenu |
| `gitleaks` | Pas de secret (token, mot de passe, JWT) dans Git | Détection de secrets, gitleaks | Faux positifs possibles, secrets au format inconnu non détectés |
| `detect-private-key` | Pas de clé privée commitée | Recherche d'en-têtes `PRIVATE KEY` | Seulement les clés au format PEM/SSH |
| `check-added-large-files`, `check-merge-conflict`, `check-case-conflict` | Hygiène du dépôt (fichiers > 500 Ko, conflits oubliés) | pre-commit-hooks | N'analyse pas la sécurité du contenu |
| `hadolint` | Bonnes pratiques du `Dockerfile` | Lint de Dockerfile, hadolint | Ne voit pas l'absence de `USER` ni les CVE de l'image |
| `trivy-deps` | Pas de dépendance avec une CVE HIGH/CRITICAL | SCA, Trivy | Trivy doit être installé ; ne voit pas les CVE publiées après le commit |
| `trivy-config` | Pas de Dockerfile/compose mal configuré (root, cache) | Scan de configuration, Trivy | Règles génériques, n'analyse pas l'image construite |
| `pip-audit` | Audit des dépendances transitives | SCA, pip-audit (lancement manuel) | Ne bloque pas le commit |

**Limite commune :** un hook se contourne avec `git commit --no-verify` ou en ne lançant pas `pre-commit install`. C'est interdit sur le projet, et la CI (phase 4) rejouera ces contrôles.

## 4. Seuils

- **HIGH et CRITICAL** bloquent le commit quand un correctif existe.
- **MEDIUM et LOW** sont signalés sans bloquer. Exception : un secret bloque toujours.
- Un faux positif s'ignore au cas par cas (`.gitleaks.toml`, `.trivyignore`, `# hadolint ignore`), avec une justification et une date.

