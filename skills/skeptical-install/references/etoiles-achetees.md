# Étoiles, forks et abonnés achetés

À lire quand un dépôt a beaucoup d'étoiles pour son âge, ou quand sa popularité pèse
dans la décision d'installer. Méthode validée par un achat contrôlé : un lot d'étoiles
acheté exprès sur des dépôts témoins, puis retrouvé sur un dépôt suspect dont la liste
des stargazers était indisponible. Les chiffres entre crochets viennent de cet essai.

## L'idée

Une étoile isolée ne prouve rien. Un **lot** se trahit parce que les mêmes comptes
servent plusieurs clients à la fois. On ne cherche donc pas « des comptes louches » :
on cherche **des comptes qui ont étoilé le même ensemble de dépôts sans rapport entre
eux**. Ce recouvrement fait la preuve. Les autres signaux la renforcent.

## Les signaux, du plus fort au plus faible

| # | Signal | Comment le mesurer | Dans l'essai | Seuil d'alerte |
|---|---|---|---|---|
| 1 | Dépôts sans rapport étoilés par les mêmes comptes | les 100 dernières étoiles de chaque compte de l'échantillon | 5 dépôts sans lien entre eux étoilés par 80 à 98 % du lot | > 30 % |
| 2 | Comptes suivis en commun | `following` de chaque compte | 96 % du lot suit un panneau de vente « SMM » | > 30 % |
| 3 | Rafale | étoiles dans une fenêtre glissante d'une heure | 492 étoiles sur 492 en 32 minutes | > 50 % du total |
| 4 | Étoiles sans visites | trafic du dépôt (visible par le propriétaire seul) | 204 étoiles pour 1 visite | plus d'étoiles que de visiteurs uniques |
| 5 | Watchers rapportés aux étoiles | `subscribers_count` | 8 watchers pour 2 100 étoiles | < 1 % |
| 6 | Promotion en masse | `gh search prs --author <auteur>` | plus de 30 PR en un jour vers des listes « awesome » | plus de 10 par jour |
| 7 | Profil des comptes | voir plus bas | médianes : 0 abonné, 2 dépôts, 2 contributions par an | médiane d'abonnés à 0 |

Les signaux 3, 4 et 5 seuls ne prouvent rien : un lancement viral donne aussi une
rafale. Mais il amène des visites, des watchers et des comptes variés. Les signaux 1
et 2 ne s'expliquent pas par un succès naturel.

## Quand la liste des stargazers est indisponible

L'API peut répondre 404, ou une liste vide en GraphQL, alors que le compteur affiche
des milliers d'étoiles. Chaque compte publie pourtant **ce qu'il a lui-même étoilé**,
avec la date et l'heure. On passe donc par l'autre côté :

1. **Trouver un échantillon de comptes du lot.**
   - Les abonnés du compte suspect : publics, rarement masqués, souvent achetés au
     même vendeur.
   - Les propriétaires de forks : la liste des forks reste publique.
   - Les stargazers d'un autre dépôt étoilé par le même lot.
2. **Lire leurs étoiles**, puis compter combien ont étoilé le dépôt suspect, et quand.
3. **Comparer les dates.** Des comptes qui ont étoilé le dépôt suspect avant de servir
   ailleurs étaient déjà employés pour lui. [191 comptes sur 197 l'avaient étoilé avant
   de livrer les dépôts témoins.]

```bash
# ce qu'un compte a étoilé, avec l'heure
gh api graphql -f query='{user(login:"<login>"){starredRepositories(first:100,orderBy:{field:STARRED_AT,direction:DESC}){edges{starredAt node{nameWithOwner}}}}}'
# qui il suit
gh api users/<login>/following --jq '.[].login'
# propriétaires et dates des forks d'un dépôt
gh api "repos/<owner>/<repo>/forks?per_page=100" --paginate --jq '.[] | .owner.login + " " + .created_at'
```

GraphQL accepte plusieurs comptes par requête (`u0:user(login:"…"){…} u1:user(…)`).
Une dizaine par requête suffit pour rester sous les délais de réponse. 200 comptes
coûtent une trentaine de requêtes, gratuites avec un compte GitHub.

## Les abonnés et les forks

- **Les abonnés** sont la porte d'entrée la plus fiable : ils sont rarement masqués et
  viennent souvent du même lot que les étoiles.
- **Les comptes suivis en commun** désignent le vendeur. Lire la bio et le site des
  comptes les plus suivis par l'échantillon. Ne parler de vendeur que si le compte le
  dit lui-même (« SMM panel », « échange de tâches ») : un compte très suivi par le lot
  peut aussi être un autre client. [Dans l'essai, le compte le plus suivi avait lui-même
  un dépôt étoilé par le lot.]
- **Les forks achetés** arrivent par paquets (une dizaine dans la même heure), souvent
  après plusieurs jours sans aucun fork. Compter ceux qui appartiennent à l'échantillon,
  puis ceux dont le propriétaire suit le vendeur déclaré. [Au moins 57 % des forks du
  dépôt suspect.]

## Livraison au compte-gouttes

Le vendeur sait étaler une commande sur plusieurs jours. [Dépôts témoins : tout en
32 minutes. Dépôt suspect : 2 à 7 par jour, puis une centaine un jour, puis quelques
dizaines.] Une livraison étalée efface la rafale : ne jamais conclure « pas de rafale,
pas d'achat ». Le recouvrement (signal 1) résiste à l'étalement.

## Profil des comptes

| Type | Règle | Dans l'essai (207 comptes) |
|---|---|---|
| coquille vide | 0 dépôt, 0 abonné, 0 contribution | 28 |
| ancien compte dormant | plus d'un an, 0 contribution dans l'année | 26 |
| compte récent, peu actif | moins de 6 mois, moins de 10 contributions | 5 |
| faible activité | le reste, hors comptes vivants | 132 |
| compte vivant | 50 contributions ou plus, avec des abonnés ou un profil rempli | 16 |

Les fermes ne sont plus faites de coquilles vides. La plupart des comptes ont quelques
dépôts et un profil rempli [201 sur 207], et beaucoup ont plus d'un an. Ce sont des
comptes réels payés à la tâche, ou vieillis exprès. Un tri par type de compte passe à
côté : c'est le recouvrement qui les trahit.

## Déclin

GitHub retire une partie des fausses étoiles après détection, et les vendeurs promettent
souvent de remplacer ce qui tombe. Relever les compteurs et les listes à J+1, J+7 et
J+30. Une chute brusque suivie d'une remontée signe une recharge par le vendeur.

## Ce que la preuve établit, et ce qu'elle n'établit pas

- **Établi** : d'où viennent les étoiles et les forks (un lot identifié, avec dates).
- **Non établi** : qui a payé. Un tiers peut acheter des étoiles pour nuire à un dépôt.
  Les signaux autour de l'auteur (promotion en masse, identité récente) rendent un
  acheteur plus probable qu'un autre, sans le prouver.
- Seules les 100 dernières étoiles de chaque compte sont lisibles d'un coup. Un compte
  très actif a pu étoiler la cible plus tôt.
- L'agent n'achète jamais d'étoiles lui-même. Un achat contrôlé reste une décision de
  l'humain : il est contraire aux règles d'usage de GitHub, et le compte acheteur en
  porte le risque. Sans lui, partir des abonnés et des forks suffit le plus souvent.

## Dans la réponse

Une ligne dans le tableau des éléments, par exemple : « 95 % d'un échantillon de comptes
d'un lot connu ont étoilé le dépôt | constaté | 5/5 | popularité achetée ». La popularité
achetée ne prouve pas que le code est malveillant. Elle prouve qu'il ne faut accorder
aucun crédit aux étoiles, ni à ce que l'auteur affirme sans preuve.
