# Carnet de liaison (HANDOFF)

Ce fichier sert de carnet de liaison entre les différents Claude qui travaillent sur ce projet :

- **Claude Code dans VS Code** (sur l'ordinateur)
- **Claude dans le projet Desktop** « Préparation intensive pour le concours de l'ENA »
- **Claude Code dans l'app mobile** (session cloud)

Ils ne partagent pas leur mémoire. Ce fichier est leur seul moyen de savoir ce que les autres ont fait.

## Règles pour chaque Claude

1. **Avant de commencer** : récupérer la dernière version du dépôt (`git pull`) et lire ce fichier en entier.
2. **Pendant le travail** : respecter les décisions notées plus bas, sauf si l'utilisateur demande autre chose.
3. **Avant de s'arrêter** : ajouter une entrée dans le « Journal » (en haut de la liste, la plus récente d'abord), mettre à jour « À faire », puis envoyer les changements sur GitHub (`git push`).
4. Écrire en français simple : l'utilisateur n'est pas développeur.

## Le projet en bref

Site de révision pour l'écrit du concours de l'ENA du Sénégal (cycle B), publié avec GitHub Pages.

- `index.html` : tout le site (pages, quiz, exercices, badges).
- `fiches.json` : les 22 fiches thèmes utilisées par le site.
- `README.md` : présentation et marche à suivre pour la mise en ligne.

La progression de chaque visiteur reste dans son navigateur : rien n'est envoyé sur Internet.

## Décisions déjà prises

- Sur GitHub Pages, les quiz sont générés à partir des fiches, sans appel à Claude. Sur la version Claude du site (claude.ai), ils sont préparés par Claude, et un quiz tiré des fiches prend le relais si Claude ne répond pas.
- Le site de GitHub doit rester identique aux fichiers source du projet Claude (`index.html`, `fiches.json`).
- Modifications du dépôt par le Claude du projet : une branche `claude/…`, une pull request, puis fusion sur `main` après l'accord de l'utilisateur.
- Un quiz de secours fonctionne hors ligne, avec un délai d'attente (correction fusionnée dans `main`).

## À faire

- [ ] Décider quoi faire du sous-dossier `prepa-ena/` sur le PC : c'est une ancienne copie du dépôt (sans la correction du quiz). Il peut sans doute être supprimé, mais seulement avec l'accord de l'utilisateur.
- [ ] Décider si `mobile-preview.html` (petite page qui affiche le site dans un cadre de téléphone, pour tester) doit être envoyé sur GitHub ou rester seulement sur le PC.

## Journal

### 2026-12-16 — Claude du projet (Claude Desktop)
- `git pull` fait et carnet lu.
- Vérifié : `index.html` et `fiches.json` du dépôt sont identiques aux fichiers source du projet. Aucun changement au site.
- Corrigé dans « Décisions » la phrase sur les quiz, qui était inexacte, et noté la façon de travailler sur le dépôt.

### 2026-12-16 — Claude Code (VS Code)
- La conversation commencée sur l'app mobile continue maintenant dans VS Code.
- Le carnet est fusionné dans `main` (pull request n°2). Travail désormais sur `main`.
- Repéré deux éléments présents seulement sur le PC (voir « À faire »). Rien n'a été modifié ni supprimé.
- Aucun changement au site lui-même.
- L'outil `gh` n'est pas installé sur le PC : `git` suffit pour envoyer les changements.

### 2026-12-16 — Claude Code (app mobile)
- Création de ce carnet de liaison.
- Aucun changement au site lui-même.
- Branche de travail de cette session : `claude/jolly-knuth-79n7dd`.
