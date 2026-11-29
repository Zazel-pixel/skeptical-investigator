# skeptical-investigator

*[English below](#english)*

Trois skills pour agents de code (écrits pour Claude Code, au format `SKILL.md`) qui
apprennent à l'agent à douter avec méthode, au lieu de donner raison à l'utilisateur.

| Skill | Quand il se lance |
|---|---|
| `skeptical-investigator` | Un éloge ou une accusation sans justification sur une personne, un produit ou une rumeur ; une consigne brutale ; un événement qui étonne. |
| `skeptical-install` | Avant d'installer ou de lancer un dépôt, un plugin, un serveur MCP ou un exécutable venu d'un lien. |
| `skeptical-code` | Avant d'écrire du code non trivial : vrai besoin, contournement, existant, trois voies, optimisation, subterfuges. |

## Ce qu'il fait différemment

- **Chiffres stables sous la pression.** Une probabilité bouge pour un fait nouveau,
  jamais parce que l'utilisateur insiste. Demander un verdict plus sévère que les faits
  donne un **verdict par étages** : le constaté, le plausible, l'accusation,
  chacun chiffré à part.
- **Collecte par angles** (argent, amplification, réseau, canal médiatique, antécédents,
  contradicteurs, ancienneté de l'identité…), avec une ligne par angle dans la réponse :
  un angle oublié se voit.
- **Trois théories**, de la plus pessimiste à la plus bénigne, avec pour chacune le
  test qui la trancherait et le prix de l'erreur.
- **Contact ≠ alignement ≠ contrepartie**, analogie ≠ preuve, indices indépendants
  comptés une seule fois, théories composées découpées.
- **Neutralité politique** : même exigence de preuve quel que soit le camp, aucun délit
  présenté comme établi sans décision de justice.
- **L'index de recherche a des trous** : quand l'outil de recherche ne trouve rien,
  le skill refait la recherche par un autre chemin (navigateur, paires de noms) avant
  de conclure à l'absence.
- **Étoiles achetées** (`skeptical-install`) : une méthode validée par un achat contrôlé
  pour reconnaître des étoiles, forks et abonnés GitHub achetés, même quand la liste des
  stargazers est indisponible. Elle repose sur les mêmes comptes retrouvés sur des dépôts
  sans rapport entre eux, et sur les comptes que tout le lot suit.
- **Douter du code avant de l'écrire** (`skeptical-code`) : retrouver le vrai besoin,
  chercher à contourner la difficulté, chercher ce qui existe déjà, comparer construire,
  réutiliser et contourner, optimiser seulement ce qui pèse, et proposer des subterfuges
  (comme un jeu qui affiche une image plate des arbres au loin et ne charge le modèle 3D
  qu'à l'approche), toujours annoncés avec ce qu'ils sacrifient.
- Un tableau de **sources primaires françaises** (HATVP, CNCCFP, chambres régionales
  des comptes, Commission des sondages…), à adapter pour un autre pays.

## Installation

Copier le dossier du skill voulu dans `~/.claude/skills/` (pour tous les projets) ou
dans `.claude/skills/` d'un projet :

```bash
cp -r skills/skeptical-investigator ~/.claude/skills/
```

Les skills sont rédigés en français. Ils ne contiennent aucun script et n'appellent
aucun service payant. Ils fonctionnent mieux avec un outil de recherche web et, si
possible, un navigateur.

### Outils d'analyse conseillés

`skeptical-install` s'appuie, quand ils sont présents, sur deux outils libres :

- **[SkillSpector](https://github.com/NVIDIA/skillspector)** : scanne un skill, un plugin
  ou un serveur MCP avant installation (motifs dangereux, scripts, couverture).
  À lancer avec `--no-llm` pour rester local et gratuit.
- **[REA](https://github.com/morluto/rea)** : rétro-ingénierie locale d'applications,
  binaires, APK, applis Electron et firmwares, avec le skill `reverse-engineer-anything`.

Sans eux, le skill le dit et traite l'artefact comme non vérifié.

## Limites

- C'est une méthode, pas un vérificateur : la qualité dépend des sources que l'agent
  peut atteindre.
- Les probabilités sont des ordres de grandeur argumentés, pas des mesures.
- Ne pas s'en servir pour constituer un dossier sur un particulier.

---

## English

Three skills for coding agents (written for Claude Code, in `SKILL.md` format) that teach
the agent to doubt with a method instead of agreeing with the user.

- `skeptical-investigator`: runs on unsupported praise or accusations about a person,
  product or rumour, on abrupt instructions, and on surprising events.
- `skeptical-code`: runs before writing non-trivial code. It finds the real need, looks for
  a way around the problem, checks what already exists, compares building, reusing and
  sidestepping, optimises only what matters, and suggests tricks (like a game that shows a
  flat picture of distant trees and loads the 3D model only up close), always stating
  what they give up.
- `skeptical-install`: runs before installing or launching a repository, plugin, MCP
  server or executable from a link.

What sets it apart:

- **Numbers that hold under pressure.** A probability moves for a new fact, never because
  the user insists. Asking for a harsher verdict than the facts support gets a tiered
  verdict instead: what is established, what is plausible, what would be an accusation,
  each rated separately.
- **Evidence gathered by angle** (money, amplification, network, media channel, track
  record, critics, account age), with one line per angle in the answer, so a skipped
  angle shows.
- **Three theories**, from the most pessimistic to the most benign, each with the test
  that would settle it and the cost of being wrong.
- Contact is not alignment and alignment is not a quid pro quo; an analogy is not proof;
  evidence from one source counts once.
- **Political neutrality**: the same standard of proof for every side, and no offence
  presented as established without a court ruling.
- **Search indexes have gaps**: when the search tool finds nothing, the skill searches
  again another way before concluding that nothing exists.
- **Purchased stars** (`skeptical-install`): a method, checked against a controlled
  purchase, for spotting bought GitHub stars, forks and followers, even when the
  stargazer list is unavailable. It looks for the same accounts across unrelated
  repositories and for the accounts the whole batch follows.

The skills are written in French. The primary-source table targets France and needs
adapting elsewhere. No scripts, no paid services. `skeptical-install` uses two free
analysis tools when they are installed:
[SkillSpector](https://github.com/NVIDIA/skillspector) to scan skills, plugins and MCP
servers (run it with `--no-llm`), and [REA](https://github.com/morluto/rea) for local
reverse engineering of apps, binaries, APKs and firmware.

Install: copy a skill folder into `~/.claude/skills/` or a project's `.claude/skills/`.

## Licence / License

MIT, voir [LICENSE](LICENSE).
