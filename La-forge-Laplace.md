*Étude de cas datée du 1er octobre 2026. Les règles générales vivent dans le skill
[`tenir-la-forge`](https://github.com/MasterLaplace/LplCraftSkills/blob/main/skills/tenir-la-forge/SKILL.md) et
l'outil dans [`forgeron etabli`](https://github.com/MasterLaplace/LplCraftSkills/blob/main/forgeron/docs/ETABLI.md).
Cette page montre comment ils ont servi sur un compte réel : ce qui a été décidé, ce qui a été écarté, et ce
qui a coûté. Elle ne sera pas mise à jour : la suite aura sa propre page datée.*

## En bref

Le compte MasterLaplace porte cinq dépôts publics qui forment le cœur de Laplace. Un seul mainteneur y
travaille, un bot (forgeron) peut y ouvrir des PR, et des contributeurs viendront. On y a posé, dans cet ordre :

1. un vocabulaire d'étiquettes fermé, le même partout ;
2. une seule méthode de fusion, le squash, et une règle de branche sur `main` ;
3. la sécurité que GitHub offre aux dépôts publics ;
4. les fichiers d'accueil dans un dépôt `.github`, dont tous les dépôts héritent ;
5. un projet public, avec une vue par question.

Tout ce que l'API permet est déclaré dans un fichier et appliqué par `forgeron etabli`. Le reste se règle une
fois dans l'interface, et la liste de ce qu'il faut cocher est écrite plus bas.

## Le point de départ

| Ce qui manquait | Ce que ça coûtait |
|---|---|
| des étiquettes communes | chaque dépôt avait les étiquettes par défaut de GitHub, et aucune vue ne pouvait les croiser |
| une licence sur LplCraftSkills | personne n'avait le droit de réutiliser le pack |
| des modèles d'issue et de PR | une issue arrivait sans dire ce qui était attendu |
| un board | la seule liste de travail était le TODO personnel du mainteneur |
| une CI qui ne touche pas à `main` | le linter formatait une branche, puis poussait le résultat sur `main`, sans revue |
| un contrôle des messages qui contrôle | sur une PR, il lisait le commit de fusion fabriqué par GitHub, et l'ignorait parce que c'était une fusion |
| une release qui marche | le workflow de release de LplKernel échouait à chaque run, et aucune release n'avait jamais été publiée |

## Trois couches, trois façons d'agir

C'est la distinction de `tenir-la-forge`, section 2, appliquée ici :

```mermaid
flowchart LR
  F["etabli.json<br/>in MasterLaplace/.github"] -->|"forgeron etabli --write"| S["labels, settings,<br/>security, branch rules"]
  U["project settings,<br/>set once in the UI"] --> W["project workflows,<br/>charts"]
  H["maintainer, forgeron,<br/>contributors"] --> I["issues, pull requests,<br/>reviews"]
  S --> R[("repositories")]
  W --> P[("project Laplace")]
  I --> R
  I --> P
```

La config déclarée se relit dans une PR, comme du code. Les automatismes de la plateforme se règlent une fois,
à la main, parce que l'API ne sait pas les écrire. Le travail, lui, n'est pas de la config : il appartient à
ceux qui travaillent.

## Les décisions

Chaque décision dit ce qui a été choisi, pourquoi, ce qui a été écarté, et ce qui ferait changer d'avis.

### Un compte personnel, pas une organisation

Les dépôts y sont déjà, et rien d'indispensable ne demande une organisation pour un mainteneur seul. On
renonce aux types d'issues, aux champs d'issue, aux modèles de projet, à la file de fusion et aux étiquettes
par défaut des nouveaux dépôts (le tableau complet est dans la
[référence GitHub](https://github.com/MasterLaplace/LplCraftSkills/blob/main/skills/tenir-la-forge/references/github.md)).

Ce qui ferait changer d'avis : une deuxième personne avec des droits d'écriture. Le jour venu, les dépôts se
transfèrent, mais un projet ne se transfère pas : on le copie (vues, champs et workflows, sauf l'ajout
automatique), puis on y remet les items.

### Le cœur seulement

Cinq dépôts sur une cinquantaine : LplKernel, LplPlugin, LplKnowledge, LplCraftSkills et LplAssistant, qui
appartient à un autre compte. Les dépôts anciens et les essais abandonnés ne sont pas touchés : une règle s'éprouve
sur peu de dépôts avant d'être étendue.

### Le squash, et rien d'autre

Le titre de la PR devient le commit sur `main`, et son corps devient le message. L'historique de la branche
ne compte plus : on peut y empiler des corrections sans les réécrire.

Écartés : le commit de fusion, qui double chaque PR d'un commit sans contenu, et le rebase, qui exige que
chaque commit de la branche soit propre. Conséquence directe : le contrôle de convention lit le **titre** de
la PR, puisque c'est lui qui arrive sur `main`.

### Un contournement permanent pour le mainteneur

La règle de branche de `main` exige une PR et interdit la suppression et le push forcé. Le rôle admin du
dépôt la contourne, toujours : le mainteneur doit pouvoir réécrire l'histoire en urgence.

Le prix est connu et accepté : forgeron parle avec le jeton du mainteneur, donc il hérite du même droit.
`forgeron etabli` refuse d'ajouter un contournement, parce qu'il ne pose jamais une règle plus faible que celle
qu'il trouve. Ce contournement a donc été posé à la main.

### Des étiquettes fermées, nommées d'après l'outil

| Famille | Étiquettes |
|---|---|
| type | `type:bug`, `type:feature`, `type:docs`, `type:chore` |
| zone, propres à chaque dépôt | par exemple `zone:skills`, `zone:agents`, `zone:forgeron` |
| accueil | `good first issue`, `help wanted` |
| bots | `dependencies`, `forgeron`, `forgeron:hold` |
| conduite | `abuse` |

Une étiquette ne porte ni statut, ni priorité, ni version : ce sont des champs du projet, qui n'acceptent
qu'une valeur à la fois. Les étiquettes du bot portent le nom de l'outil et jamais celui du modèle : le modèle
change, l'outil reste. Les étiquettes par défaut que personne n'utilise sont gardées et listées à chaque
passage d'etabli, pas supprimées.

### Un dépôt `.github` pour les fichiers d'accueil

Le dépôt public [MasterLaplace/.github](https://github.com/MasterLaplace/.github) donne ses fichiers à tous les
dépôts publics du compte qui n'ont pas les leurs : code de conduite, guide de contribution, politique de
sécurité, support, modèles d'issue et de PR. Le score de santé communautaire de
LplKnowledge est passé de 42 à 100 sans un seul commit dans LplKnowledge.

L'héritage se fait par type de fichier : un dépôt qui a son propre code de conduite garde le sien. La licence,
les étiquettes et `CODEOWNERS` ne s'héritent pas. À la racine de chaque dépôt ne restent que le README, la
licence et le CHANGELOG, et le reste va dans `.github/`.

### Un code de conduite sur le comportement

Le principe tient en une phrase : une contribution se juge sur ce qu'elle fait, jamais sur qui l'a écrite.
Le texte dit ce qui est attendu, ce qui n'est pas accepté, comment signaler, et ce qui se passe ensuite, avec
l'échelle de sanctions des règles de participation de Mozilla.

Écarté : le Contributor Covenant tel quel, qui énumère des catégories d'identité au lieu de décrire des
comportements.

### Un signalement public, avec un garde-fou

Un manquement se signale dans une discussion publique, catégorie `abuse-report`, et c'est là que le
mainteneur répond. Tout se passe dans le dépôt concerné, et le mainteneur n'a pas à publier d'adresse.

Le garde-fou : on ne colle jamais de donnée personnelle dans un signalement. Ce qui doit disparaître plutôt
qu'être discuté passe par « Report content », qui joint GitHub en privé.

### Une divulgation coordonnée pour les failles

Une faille se signale en privé, par le signalement privé de GitHub. Elle devient publique après le correctif,
ou au bout de 90 jours, avec un avis de sécurité et un identifiant CVE que GitHub attribue lui-même. La
détection de secrets, la protection au push et les alertes et mises à jour de Dependabot sont actives partout.

### Un seul projet, public

Le projet [Laplace](https://github.com/users/MasterLaplace/projects/7) couvre les cinq dépôts. Un projet par
dépôt aurait obligé à en ouvrir cinq pour savoir quoi faire. Il est public, parce que la feuille de route et
la vue « Newcomers » servent d'accueil.

| Champ | Valeurs | Qui le remplit |
|---|---|---|
| Status | Ready, In progress, To review, Changes requested, To re-review, Approved, Done | les workflows, sauf To re-review |
| Priority | Urgent, High, Medium, Low | le mainteneur, au tri |
| Forgeron | Queued, Planning, Awaiting answer, Working, In review, Blocked, Done | forgeron |
| Start date, Target date | des dates | le mainteneur, sur les objectifs |

Il n'y a pas de taille, parce que c'est la priorité qui décide de la suite, et pas d'itération au départ.

**Il n'y a pas de statut « Inbox ».** Le workflow qui pose un statut à l'arrivée d'un item ne se duplique
pas, donc un projet n'a qu'un statut d'entrée. Il est donné aux PR, qui entrent en To review. Les issues
entrent sans statut, et la colonne « No Status » sert de boîte d'entrée.

| Question | Vue |
|---|---|
| Que puis-je prendre ensuite ? | Next |
| Qu'est-ce qui attend une relecture ? | To review |
| Où en est forgeron ? | Forgeron |
| Où va le projet ? | Roadmap |
| Qu'est-ce qui attend le mainteneur ? | Waiting on me |
| Qu'est-ce qui n'a pas bougé depuis 14 jours ? | Stale |
| Qu'est-ce qui a été livré, version par version ? | Shipped |
| Que peut prendre un nouveau venu ? | Newcomers |

La feuille de route repose sur des objectifs. Un objectif est une issue du dépôt `.github`, avec une date de
début et une date cible. Ses sous-issues vivent dans les dépôts qui font le travail, et les jalons de chaque
dépôt marquent ses versions. Un jalon appartient à un seul dépôt, donc il ne peut pas porter un objectif
commun à plusieurs.

## Monter la tienne, dans l'ordre

Chaque étape renvoie à l'endroit où vit sa règle, pour ne pas la recopier ici.

1. **Les jetons.** `gh` avec les portées `repo` et `project` : `gh auth refresh -s project`. Un jeton à portée
   fine n'a pas accès aux projets d'un compte personnel.
2. **La déclaration.** Écris ton `etabli.json` en partant de
   [l'exemple](https://github.com/MasterLaplace/LplCraftSkills/blob/main/forgeron/etabli.example.json) ; chaque
   choix de l'exemple est expliqué dans
   [ETABLI.md](https://github.com/MasterLaplace/LplCraftSkills/blob/main/forgeron/docs/ETABLI.md). Celui de
   Laplace vit dans [MasterLaplace/.github](https://github.com/MasterLaplace/.github/blob/main/etabli.json).
3. **Le plan.** Depuis le dossier `forgeron/` du pack :
   `python3 -m forgeron etabli --file etabli.json --repo OWNER/NAME`. Rien n'est écrit, et le code de sortie
   dit s'il reste des changements (`python3 -m forgeron etabli --help` donne la table).
4. **L'application.** La même commande avec `--write`. etabli applique, relit la forge, et dit ce qui reste.
5. **Le contournement**, si tu en veux un : à la main, puisqu'etabli refuse d'affaiblir une règle.
6. **Le dépôt `.github`.** Pose-y les fichiers d'accueil, puis vérifie l'héritage sur un autre dépôt :
   `gh api repos/OWNER/NAME/community/profile --jq .health_percentage`.
7. **Les discussions.** Active-les, puis crée la catégorie `abuse-report` dans l'interface : aucune API ne crée
   de catégorie, et sans elle le formulaire de signalement ne sert à rien. Pose aussi le formulaire dans chaque
   dépôt qui a la catégorie : son héritage depuis `.github` n'est documenté que pour une organisation.
8. **Le projet.** Le domaine « project » d'etabli est en cours d'écriture. En attendant, les champs, la
   description, le README, les liens vers les dépôts et les vues se posent par l'API. Les vues se créent en
   REST avec le login dans le chemin : `POST users/OWNER/projectsV2/NUMBER/views`.
9. **Les workflows du projet**, dans l'interface :

   | Workflow | Réglage |
   |---|---|
   | Auto-add to project | un par dépôt, filtre `is:issue,pr is:open`. Avec Pro et l'ajout des sous-issues actif, le cinquième dépôt a été refusé : 4 dépôts au plus |
   | Auto-add sub-issues to project | actif |
   | Item added to project | filtre `is:pr`, statut To review |
   | Item reopened | filtre `is:issue`, statut Ready |
   | Pull request linked to issue | In progress |
   | Code changes requested | Changes requested |
   | Code review approved | Approved |
   | Item closed, Pull request merged | Done |
   | Auto-close issue | actif |
   | Auto-archive items | éteint, sinon la vue Shipped perd ses items |

10. **La CI.** Un contrôle ne prouve que ce qu'il lit : avec le squash, c'est le titre de la PR qu'il faut
    vérifier. Et un workflow ne pousse jamais sur `main` : s'il formate, il pousse sur la branche qu'il a
    formatée.

## Ce qui a coûté

| Ce qui s'est passé | Ce qui l'annule |
|---|---|
| Renommer par l'API la branche de 6 PR ouvertes les a fermées toutes les 6 : GitHub supprime l'ancien nom, et une PR sans branche se ferme. | Créer l'issue d'abord, et nommer la branche `<type>/<id>-<slug>` avant d'ouvrir la PR. |
| Une correction de CI réécrivait les deux workflows du mainteneur et retirait des fonctions voulues (le formatage automatique, des exclusions). Elle a été rejetée. | Corriger ce qui contredit l'intention, garder le reste, expliquer chaque ligne changée. Refaite, elle tenait en 3 endroits. |
| Un filtre `branches: ['*']` voulait dire « toutes les branches », mais `*` s'arrête au `/` : le contrôle ne tournait jamais sur `fix/9-…`. | `'**'`. |
| Un commit poussé avec le `GITHUB_TOKEN` ne déclenche aucun workflow et n'est pas signé : la tête de la PR est restée sans aucun contrôle. | Le savoir avant d'exiger des contrôles ou des signatures sur `main`. |
| Deux commits sont partis non signés, sans avertissement : le clone avait `commit.gpgsign=false` dans sa config locale. | Vérifier `git log --format='%h %G? %s' -1` après chaque commit. |
| Une affirmation sans source (« deux statuts d'entrée possibles ») était fausse. | Chaque fait de la référence porte sa source et sa date. |
| La doc de l'API des vues nomme l'identifiant numérique de l'utilisateur, qui répond 404. | Le login fonctionne. Une doc d'API se vérifie par un appel. |

## Où en est la forge au 1er octobre 2026

| Dépôt | Posé | Reste |
|---|---|---|
| LplCraftSkills | étiquettes, squash, règle de `main` et contournement, sécurité, licence MIT, CODEOWNERS | un CHANGELOG |
| `.github` | tout | rien |
| LplKernel | étiquettes, CI réparée | réglages, sécurité et règle de `main` après la décision sur les releases ; sa propre copie du code de conduite masque celle de `.github` |
| LplPlugin | étiquettes, CI réparée | comme LplKernel, plus un job qui construit et lance les tests |
| LplKnowledge | fichiers d'accueil hérités | etabli complet ; ses items entrent par forgeron ou à la main, faute de place pour un cinquième ajout automatique |
| LplAssistant | rien, il appartient à un autre compte | ses items entrent par forgeron ou à la main |

Et pour l'ensemble : le domaine « project » d'etabli, des releases et des versions dérivées des titres de PR,
et les objectifs de la feuille de route.
