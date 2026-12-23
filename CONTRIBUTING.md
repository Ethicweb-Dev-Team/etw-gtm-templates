# Contribuer

Ce dépôt est public : n'y mettez aucune clé, aucun identifiant réel (`GTM-…`, `G-…`) ni aucune donnée de client.

## Modifier

```sh
git switch main
git pull
git switch -c correction-courte-description
```

Les fichiers de `gtm/` sont générés. Modifiez `scripts/build-gtm-templates.js`, puis relancez-le : une correction faite directement dans le JSON serait perdue à la génération suivante.

Les documents de `docs/` se modifient directement ici.

## Vérifier

Node.js suffit, sans dépendance :

```sh
node scripts/build-gtm-templates.js
node tests/gtm.templates.test.js
git diff
```

Importez ensuite le modèle dans un conteneur GTM de test, puis ouvrez une *pull request*.

## Publier

Les extensions téléchargent une version précise, désignée par un tag. Une fusion dans `main` ne change donc rien pour elles.

Après validation, un nouveau tag `vX.Y.Z` est créé sur `main`. Un tag existant ne se déplace jamais : les extensions déjà installées recevraient un contenu différent sans le savoir.

## Avec une IA

Le parcours est le même et les consignes sont dans `AGENTS.md`. La personne qui envoie le code le relit, le teste et en reste responsable.
