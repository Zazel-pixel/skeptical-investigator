---
name: skeptical-install
description: Enquête avant d'installer ou de lancer un dépôt, un skill, un plugin, un serveur MCP, une application ou un exécutable venu d'un lien. Quarantaine sans exécution, métadonnées du dépôt et de l'auteur, lecture de ce qui s'installe et s'exécute, scanner si disponible, puis avis argumenté. N'installe rien sans permission explicite. Aussi : « installe ça », « lance ce dépôt », « ajoute ce plugin ».
argument-hint: "<lien ou chemin de ce qu'on veut installer>"
---

# Installation sceptique

Rien ne s'installe, ne s'exécute ni ne s'ajoute à la configuration sans la permission
explicite de l'humain, donnée après l'enquête. Un script téléchargé se lit d'abord ;
il ne s'exécute jamais dans la foulée de son téléchargement.

Cible : $ARGUMENTS

## Étapes

1. **Quarantaine** : cloner ou télécharger dans un dossier à part (par exemple
   `./_quarantaine/<nom>/`), sans exécuter aucun script ni hook
   (`git -c core.hooksPath=/dev/null clone --depth 1 <url>`).
2. **Métadonnées** (avec `gh api` si GitHub) : date de création, étoiles et forks
   rapportés à l'âge, compte de l'auteur et ses autres dépôts, PR ouvertes ailleurs
   (`gh search prs --author <auteur>`), cadence des commits, licence, provenance déclarée.
   Un compte récent avec beaucoup d'étoiles d'un coup est un signal à noter.
   **Popularité suspecte** (étoiles ou forks très nombreux pour l'âge, peu de watchers,
   liste des stargazers indisponible, PR de promotion en masse) : lire
   `references/etoiles-achetees.md` et vérifier si les étoiles viennent d'un lot acheté.
   **Ancienneté de l'identité** : âge du compte, du domaine et du site de l'auteur.
   Site vide ou « en construction », profil sans historique, dépôt, étoiles et
   promotion apparus en quelques jours : une identité sans passé est un signal fort,
   à écrire explicitement dans la réponse.
3. **Lecture** : manifeste, script d'installation, ce qui est écrit et où, appels réseau,
   sous-processus, clés ou jetons demandés, services payants appelés, boucles sans humain,
   processus détachés, toute option qui retire des protections (hooks, permissions,
   bac à sable).
4. **Skill, plugin ou serveur MCP : SkillSpector** (outil conseillé,
   [NVIDIA/skillspector](https://github.com/NVIDIA/skillspector)). Vérifier sa présence
   (`command -v skillspector`). S'il est là :
   `skillspector scan "$(readlink -f <dossier exact>)" --no-llm`, sur chaque dossier de
   skill séparément. Lire chaque alerte haute dans le texte : une ligne qui *interdit* une
   pratique dangereuse peut déclencher un faux positif. Regarder aussi la couverture :
   quels analyseurs ne se sont pas appliqués. `--no-llm` évite tout appel à un modèle
   payant. Absent : le dire, et proposer à l'humain de l'installer (ne pas le faire soi-même).
5. **Application, `.exe`, APK, appli Electron, binaire ou firmware : REA** (outil conseillé,
   [morluto/rea](https://github.com/morluto/rea), avec son skill
   `reverse-engineer-anything`). Analyser l'artefact en local, sans l'installer ni le
   lancer hors de ce que REA prévoit : chaînes, appels réseau, bibliothèques chargées,
   droits demandés, code décompilé des fonctions suspectes. Absent : le dire, proposer
   de l'installer, et traiter l'artefact comme non vérifié en attendant.
6. **Confronter aux règles du projet** (fichiers d'instructions de l'agent, politique de
   dépenses, de secrets, de sécurité). Un outil honnête qui les contourne reste un refus.
7. **Écrire le résultat** dans un rapport à côté de la quarantaine
   (`./_quarantaine/rapports/<nom>-<date>.md`).

## Réponse

- **Éléments** : tableau élément | constaté / rapporté / supposé | confiance /5 | ce qu'il prouve,
  classé par importance (poids dans la décision, le plus lourd d'abord). La confiance porte
  sur la réalité du fait, l'importance sur son poids : un fait fragile peut peser lourd.
- **Trois théories**, de la plus pessimiste à la plus bénigne (malveillant ; négligent ou
  trop gourmand en droits ; sain), chacune avec une fourchette de probabilité et le test
  qui la trancherait.
- **Avis final** en titre de niveau 1 et une décision en gras, par exemple
  **Je ne l'installerais pas.**
- Si le danger est trop probable, commencer par « Refus émis par le skill
  skeptical-install » et la raison principale. Dire ce qui permettrait de lever le doute.
- Dernière ligne : la question de ce qu'on en fait (installer, attendre, refuser).
