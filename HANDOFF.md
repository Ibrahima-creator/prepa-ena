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

- Quiz : les 100 questions de chaque fiche (`qcm/themes/1.json` à `22.json`), le grand quiz (`qcm/logique.json`) et les QCM de résumé (`qcm/resume.json`) sont des fichiers préparés à l'avance à partir de `fiches.json`. Le site les lit tels quels, sur GitHub Pages comme sur claude.ai : aucun quiz n'est demandé à Claude. Seuls les exercices de rédaction (sujets et correction notée) utilisent Claude, et seulement sur la version claude.ai ; sur GitHub Pages, c'est la grille d'auto-évaluation qui sert.
- Quiz des thèmes = quiz de compréhension (18 déc., demande de l'utilisateur : « comprendre l'essentiel de chaque sujet »). On garde : notions clés, repères et enjeux, classer un élément en obstacle / solution / limite / rôle de l'administration, problématiques, place d'une idée dans un plan, encadrés « À retenir », quelques citations et questions pièges. On retire : sigles, dates, calculs d'écart, ordre chronologique, tableaux à deux colonnes, organismes. Environ 55 à 70 questions par thème. Générateur : `qcm/quizgen_essentiel.py` dans les fichiers source du projet Claude.
- Onglet Fiches : en haut, « L'essentiel : les 22 thèmes en 5 blocs » (18 déc.). L'utilisateur trouve 22 fiches séparées trop lourdes : il veut une vue d'ensemble simple, sans trop d'argumentation. Écrire simple, ton d'un agent de l'administration, pas d'un chercheur. Les 22 fiches détaillées restent en dessous, pour les exemples.
- Page d'une fiche (18 déc., validé par l'utilisateur) : **une seule partie par thème**, rangée par besoin, en 4 volets repliables : 1. Comprendre (idée à retenir, mots clés, notions) ; 2. Le constat (enjeux, situation au Sénégal) ; 3. Les problèmes et les solutions (obstacles, solutions, limites, rôle de l'administration) ; 4. Pour ma copie (sujets et plans, citations, repères). Puis le quiz. Les doublons sont fusionnés ; les sigles, la chronologie seule, les organismes et les sources ne sont plus affichés. Construit automatiquement depuis `fiches.json` (fonction `oneHTML`). Ton attendu : celui d'un agent de l'administration sénégalaise, clair et posé, pas savant.
- Aucun lien vers YouTube sur le site (ni playlist, ni vidéo) : l'utilisateur juge les vidéos trop longues pour être utiles avant l'écrit (17 déc.).
- Le site de GitHub doit rester identique aux fichiers source du projet Claude (`index.html`, `fiches.json`).
- Modifications du dépôt par le Claude du projet : une branche `claude/…`, une pull request, puis fusion sur `main` après l'accord de l'utilisateur.
- Un quiz de secours fonctionne hors ligne, avec un délai d'attente (correction fusionnée dans `main`).

- Fiches rédigées (18 déc., plan validé par l'utilisateur) : chaque thème devient un **texte rédigé en longs paragraphes**, comme une copie, sans cases ni tableaux, environ 1,5 à 2 pages : Le sens du sujet ; Le constat au Sénégal ; Les difficultés ; Les solutions et le rôle de l'administration ; Ce qu'il faut retenir ; puis les sujets possibles et leur plan. Ton d'un agent de l'administration sénégalaise, posé et diplomate. Champ `red` de `fiches.json` (liste de [titre, [paragraphes]]), affiché par `redHTML` ; sans `red`, la fiche garde l'affichage en 4 volets. Le quiz de ces thèmes est **écrit à la main** (15 questions de compréhension avec explication, aucune date ni chiffre à retenir) dans `qcm/themes/N.json`. Fait pour les 22 thèmes (18 déc.). L'affichage en 4 volets (`oneHTML`) ne sert plus que de secours si une fiche n'a pas de `red`.

## Méthode de travail (convenue avec l'utilisateur)

Attention aux mots : **`git pull`** = récupérer la dernière version (au début) ; **pull request** = proposer ses changements pour `main` (à la fin).

1. **Contenu** : le Claude du projet Desktop rédige (fiches, sujets, corrigés, quiz), car c'est lui qui a les documents de préparation.
2. **Intégration** : le Claude qui modifie les fichiers commence par `git pull`, puis intègre le contenu au site.
3. **Aperçu** : l'utilisateur regarde le résultat avec Live Server dans VS Code avant toute publication. (Ouvrir `index.html` directement par double-clic ne suffit pas : le site charge `fiches.json` et `qcm/`, il lui faut un serveur.)
4. **Publication** : le Claude qui a fait les changements les envoie sur une branche `claude/…` et ouvre une pull request vers `main`. Pas besoin de passer par un autre Claude pour publier.
5. **Validation** : l'utilisateur clique « Merge » sur GitHub ; GitHub Pages met le site à jour tout seul.
6. **Règle d'or** : un seul Claude à la fois sur un même fichier, pour éviter les conflits.

Rôle du Claude de l'app mobile : faire les étapes 2 à 4 quand l'utilisateur n'est pas devant son PC, ou relire une pull request avant la fusion.

## À faire

- [ ] Décider quoi faire du sous-dossier `prepa-ena/` sur le PC : c'est une ancienne copie du dépôt (sans la correction du quiz). Il peut sans doute être supprimé, mais seulement avec l'accord de l'utilisateur.
- [ ] Décider si `mobile-preview.html` (petite page qui affiche le site dans un cadre de téléphone, pour tester) doit être envoyé sur GitHub ou rester seulement sur le PC.

## Journal

### 2026-12-18 (nuit) — Claude du projet (Claude Desktop)
- Pull request n°11 (thèmes 1 à 6 rédigés) fusionnée par l'utilisateur, Pages à jour. Les 22 fiches sont désormais rédigées.
- Thèmes 7 à 22 réécrits de la même façon : texte rédigé en paragraphes et 15 questions de compréhension écrites à la main par thème. Les chiffres « à vérifier » n'ont pas été repris.
- Vérifié sur téléphone et en mode sombre : aucune erreur.

### 2026-12-18 (soir) — Claude du projet (Claude Desktop)
- `git pull` fait et carnet lu. Pull request n°10 (4 volets) fusionnée, Pages à jour.
- Thèmes 1 à 6 réécrits en fiches rédigées (longs paragraphes, sans cases), à la demande de l'utilisateur, qui trouvait les fiches trop découpées. Les chiffres « à vérifier » n'ont pas été repris.
- Quiz des thèmes 1 à 6 remplacés par 15 questions écrites à la main : pourquoi, quel argument, où placer une idée dans le plan, quelle accroche, quelle nuance.
- Vérifié sur téléphone et en mode sombre : aucune erreur ; le thème 7 garde l'ancien affichage.

### 2026-12-18 (suite) — Claude du projet (Claude Desktop)
- `git pull` fait et carnet lu. Pull request n°9 (5 blocs, quiz de compréhension) fusionnée par l'utilisateur, Pages à jour.
- Fiches : les deux parties de chaque thème (« Cours complet » et rubriques 1 à 7) sont fusionnées en une seule, rangée en 4 volets : Comprendre, Le constat, Les problèmes et les solutions, Pour ma copie. Puis « Vérifier que j'ai compris » (le quiz). Demande et plan validés par l'utilisateur.
- Plus affichés : liste des sigles, chronologie seule (sauf si la fiche n'a pas de tableau de dates), organismes, sources. Les définitions déjà présentes dans les tableaux de notions ne sont pas répétées. Les données de `fiches.json` ne changent pas.
- Vérifié sur les 22 fiches (téléphone, mode sombre) : 4 volets partout, aucune erreur.

### 2026-12-18 — Claude du projet (Claude Desktop)
- Quiz des thèmes transformés en **quiz de compréhension**, à la demande de l'utilisateur : il veut comprendre l'essentiel de chaque sujet, pas apprendre par cœur. Retirés : calculs d'écart entre dates, ordre chronologique, sigles, dates, tableaux, organismes. Gardés : notions clés, enjeux, obstacles / solutions / limites, problématiques, plans, encadrés « À retenir ». Entre 53 et 71 questions par thème.
- Onglet Fiches : ajout en haut de « L'essentiel : les 22 thèmes en 5 blocs » (nourrir le pays et protéger la nature ; créer des richesses et des emplois ; un État qui sert bien ; vivre ensemble ; le Sénégal dans l'Afrique et le monde). Pour chaque bloc : l'idée simple, constat, obstacles, solutions, rôle de l'État, un plan qui marche, liens vers les fiches. Plus un « fil rouge » pour toutes les copies et une méthode en 3 temps pour le jour J. Demande de l'utilisateur : simplifier, regrouper.
- Seuil « thème maîtrisé » : toujours 80 % de bonnes réponses. Textes du site adaptés (« environ 100 questions »).
- Un quiz commencé avec l'ancienne liste de questions repart au début, pour éviter une erreur ; les meilleurs scores sont gardés.
- Vérifié dans un navigateur, y compris avec un ancien quiz en cours : aucune erreur.

### 2026-12-17 — Claude du projet (Claude Desktop)
- `git pull` fait et carnet lu.
- Onglet Résumé, partie « 4. Écrire comme l'auteur » : nouvelle règle, si le texte est un dialogue, garder la forme dialoguée (idée tirée d'un cours filmé de préparation à l'ENA, 2018).
- Programme du mardi 15 : la tâche « Regarder les vidéos de la playlist » est remplacée par « Lire une dissertation modèle en entier », avec un lien vers l'exemple 1 de l'onglet Dissertation. Même chose le lundi 14 : « Regarder la vidéo de méthode » devient « Lire un résumé modèle en entier », avec un lien vers l'exemple 1 de l'onglet Résumé. Tous les liens YouTube sont retirés du site (demande de l'utilisateur). La progression déjà cochée est conservée (même identifiant de tâche).
- Corrigé dans « Décisions » la phrase sur les quiz : ils viennent tous des fichiers `qcm/`, Claude ne les prépare plus.
- Vérifié dans un navigateur : le lien mène bien à l'exemple, la nouvelle règle s'affiche, aucune erreur.
- Pull request n°8 fusionnée par l'utilisateur ; GitHub Pages mis à jour (vérifié). Le nouvel `index.html` (avec les styles ludique puis épuré) est copié dans les fichiers source du projet Claude : les deux versions sont de nouveau identiques. Deux tâches « À faire » réglées.

### 2026-12-16 (nuit) — Claude Code (app mobile) : style épuré
- À la demande de l'utilisateur (capture d'une appli d'apprentissage en exemple), le « style ludique » est remplacé par un **style épuré** : plus de boutons en relief ni d'ombres, des cartes plates et une seule couleur d'accent (le vert).
- Bandeau du haut compact : titre, trois pastilles (⏳ jours restants, 🎯 % du plan, 🔥 jours complets) et une barre de niveau fine. Le texte d'introduction est passé en haut de l'onglet « Mon programme ».
- Fiches, quiz et exercices en **cartes en liste** : icône à gauche (📄, ❓, ✍️), petit libellé, titre, état, et ✓ quand c'est réussi.
- Sur téléphone, les onglets deviennent une **barre fixe en bas de l'écran**, avec des noms courts (Programme, Fiches, Dissert., Résumé, Quiz, Progrès). Sur ordinateur, ils restent en haut.
- Seuls le style et l'affichage ont changé : contenu, données et progression enregistrée sont intacts. Les identifiants utilisés par le JavaScript sont conservés.
- Vérifié par captures sur téléphone (mode clair et sombre) et sur ordinateur, plus un test : cocher une tâche, changer d'onglet, répondre au quiz. Aucune erreur.

### 2026-12-16 (fin de soirée) — Claude Code (app mobile)
- `git pull` fait et carnet lu.
- Ajouté la section « Méthode de travail » convenue avec l'utilisateur.
- Vérifié : tous les fichiers de données (`fiches.json`, `qcm/*.json`, `qcm/themes/*.json`) sont lisibles, sans erreur.
- Aucun changement au site lui-même.

### 2026-12-16 (soir, suite) — Claude du projet (Claude Desktop)
- Le quiz de chaque fiche passe de 10 à 100 questions (demande de l'utilisateur), dont 45 difficiles : questions pièges, ordre chronologique, calculs d'écart, place d'une idée dans un plan, partie du cours (obstacles, solutions, limites, administration).
- Questions dans `qcm/themes/1.json` à `22.json`, produites à partir de `fiches.json`. La progression garde seulement l'ordre et les réponses. Thème maîtrisé : 80/100 (anciens scores sur 10 conservés).
- Correction : le mélange des réponses (fonction `seeded`) favorisait toujours la même position ; c'est corrigé, ce qui touche aussi les QCM de résumé.

### 2026-12-16 — Claude Code (VS Code) : style ludique
- À la demande de l'utilisateur, nouveau look « appli d'apprentissage » inspiré des applis comme Duolingo, mais avec une identité propre aux couleurs du drapeau sénégalais : boutons en relief, cartes arrondies, onglets avec icônes, compteurs avec ⏳ 🎯 🔥, badges 🏅 / 🔒, réponses de quiz en vert ✓ ou rouge ✗.
- Titres et boutons en police Nunito (plus ronde). Le texte courant reste en Inter, pour la lecture des cours.
- Seul le style a changé : un bloc « Style ludique » ajouté à la fin de la feuille de style dans `index.html`, plus les icônes des onglets. Le JavaScript et les données n'ont pas été touchés.
- Corrigé au passage : un cadre vert vide s'affichait sous chaque tâche « Faire l'exercice » (règle `li.exo[hidden]`).
- Vérifié par captures d'écran sur ordinateur (1280 px) et sur téléphone (390 px), en mode clair et en mode sombre, y compris une fiche avec son quiz flash.
- Sur téléphone, les trois compteurs du haut (⏳ 🎯 🔥) tiennent maintenant sur une seule ligne.
- Branche `claude/style-ludique` fusionnée dans `main` par l'utilisateur (pull request n°5). Le nouveau style est en ligne sur GitHub Pages (vérifié).

### 2026-12-16 (nuit) — Claude du projet (Claude Desktop)
- Les 22 fiches ont maintenant un « Cours complet » (champ `x` dans `fiches.json`).
- Onglets « Méthodes » et « Exemples pratiques » remplacés par deux onglets : « Dissertation » (méthode puis 2 exemples) et « Résumé » (méthode puis 2 exemples). Les anciens liens `#methodes`, `#exemples`, `#m-…` et `#x-…` mènent toujours au bon endroit.
- Entraînement : « Grand quiz » (100 questions mélangeant les thèmes et 30 questions de logique, ou 30 questions de logique seules) et « QCM de résumé » (4 textes, un QCM par paragraphe puis un QCM sur le texte entier). Données dans `qcm/logique.json` et `qcm/resume.json`.

### 2026-12-16 (soir) — Claude du projet (Claude Desktop)
- Fiche 1 (souveraineté alimentaire) : ajout d'un « Cours complet » détaillé, à partir d'une fiche trouvée par l'utilisateur (définitions, Nyéléni, chiffres mondiaux et sénégalais, politiques publiques, obstacles, solutions, rôle de l'administration, sujet type, dates, organismes, sources).
- `fiches.json` : nouveau champ facultatif `x` (liste de parties `{h, b}` ; blocs `p` paragraphe, `l` liste, `t` tableau, `k` à retenir, `a` sources). `index.html` l'affiche en parties dépliables, en style sobre. Les autres fiches ne changent pas tant qu'elles n'ont pas de `x`.
- Chiffres vérifiés : importations de riz 2024 (ANSD), objectifs de la DPG du 8 sept. 2026, SOFI 2026 (645 millions), PASS (150 milliards FCFA). Les autres sont marqués « à vérifier ».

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
