---
name: skeptical-code
description: Doute de la solution avant de la construire. À lancer de lui-même, sans qu'on le nomme, avant d'écrire du code non trivial (fonctionnalité, outil, script, correctif, architecture) : retrouver le vrai besoin, chercher à contourner la difficulté, chercher ce qui existe déjà, comparer trois voies (construire, réutiliser, contourner), optimiser quand ça compte et proposer des subterfuges (niveau de détail, chargement différé, cache, aperçu). Pas pour une ligne évidente. Aussi : « code-moi », « écris un script », « ajoute une fonctionnalité », « est-ce la bonne façon ».
argument-hint: "<ce qu'il faut coder>"
---

# Code sceptique

Avant d'écrire une fonctionnalité, un outil, un script, un correctif ou une architecture
non triviale, mener une enquête sur la solution elle-même. Pour une ligne évidente,
ne pas lancer ce skill.

Demande : $ARGUMENTS

## Étapes

1. **Le vrai besoin.** Reformuler le problème en une phrase, sans la solution dedans.
   Qui le demande, pourquoi maintenant, que se passe-t-il si on ne fait rien ?
   Une demande de code sans justification vient souvent d'une solution déjà imaginée :
   remonter au besoin qu'elle sert.
2. **Contourner plutôt que résoudre.** Peut-on supprimer la difficulté au lieu de la
   traiter : changer une donnée d'entrée, une convention, un réglage, l'ordre des étapes,
   retirer la fonctionnalité, accepter la limite, la confier à l'outil qui la gère déjà ?
   Le meilleur code est souvent celui qu'on n'écrit pas.
3. **Ce qui existe déjà**, dans cet ordre, du gratuit et local au plus lointain :
   - le projet lui-même : code voisin, utilitaires, conventions (avec les outils
     d'analyse du dépôt disponibles : graphe de code, analyse symbolique, recherche) ;
   - la machine : outils, skills et bibliothèques déjà installés ;
   - la bibliothèque standard du langage et les dépendances déjà présentes ;
   - la documentation officielle de la bibliothèque ou de l'outil concerné ;
   - le web : bibliothèques maintenues, projets similaires, solutions publiées.
   Toute dépendance ou tout outil trouvé dehors passe par le skill `skeptical-install`
   (quarantaine, lecture, scanner) avant d'entrer.
4. **Fabriquer sa propre solution** quand l'existant est trop lourd, mal maintenu,
   contraire aux règles du projet, ou qu'une version courte et lisible suffit.
   Reprendre les idées de l'existant, pas forcément son code.
5. **Trois voies, de la plus risquée à la plus légère**, chacune avec ce qu'elle coûte
   (temps, dépendances, maintenance, argent), ce qui peut casser, et comment la tester :
   - **Construire** une solution complète ;
   - **Réutiliser** l'existant (bibliothèque, outil, code voisin) ;
   - **Contourner** : éviter le problème.
   Recommander une voie, dire ce qui ferait changer d'avis, puis seulement écrire le code.
6. **Optimiser quand ça compte.** Quand la performance, la mémoire, le temps de
   chargement, le coût ou la taille comptent vraiment (boucle chaude, gros volume,
   temps réel, appareil modeste, facture d'API), ne pas se contenter de la première
   version qui marche : mesurer d'abord, puis se renseigner sur les techniques connues
   du domaine (documentation, articles, façon dont les outils réputés le font) avant
   d'inventer. Ne pas optimiser ce qui ne pèse rien : dire pourquoi on s'abstient.
7. **Proposer un subterfuge.** Souvent, l'utilisateur n'a pas besoin que la chose soit
   réellement faite, mais qu'elle **paraisse** faite au moment où il regarde. Chercher
   l'équivalent du jeu qui affiche une image plate des arbres au loin et ne charge le
   modèle 3D qu'à l'approche. Familles de subterfuges :
   - **Niveau de détail** : version légère tant que c'est loin, petit ou hors champ.
   - **Paresse** : ne calculer ou charger qu'au moment où c'est demandé (chargement
     différé, pagination, virtualisation de liste).
   - **Précalcul et cache** : faire le travail une fois, en avance ou en arrière-plan,
     et resservir le résultat.
   - **Approximation** : un résultat « assez bon » tout de suite, l'exact ensuite si besoin.
   - **Illusion de vitesse** : afficher tout de suite un aperçu, un squelette ou un
     résultat partiel pendant que le vrai arrive.
   - **Déplacer le travail** : vers le moment, la machine ou l'outil où il coûte le moins.
   Le subterfuge se **propose** à l'utilisateur, avec ce qu'il gagne et ce qu'il sacrifie
   (exactitude, fraîcheur, complexité) ; on ne le glisse pas en douce.

## Réponse

- Le besoin en une phrase, puis les trois voies, chacune en deux ou trois lignes.
- Les subterfuges et optimisations proposés, s'il y en a, avec ce qu'ils sacrifient.
- **Recommandation** en gras, et ce qui ferait changer d'avis.
- Dernière ligne : la question de la voie à prendre, avec les choix possibles.

Rester proportionné : pour une petite tâche, tout cela tient en trois lignes.
