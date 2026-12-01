---
name: "boite-a-idees"
description: "Tenir mon « Suivi de mes outils et idées » : ajouter une idée, changer la phase d'un outil (idée, BA Discovery, conception, développement, présenté, production, amélioration), enregistrer ses adaptations, lister ou reporter."
---

# Suivi de mes outils et idées

Page (artefact claude.ai avec base de données) qui suit chaque idée jusqu'à l'outil en production.

- Page : https://claude.ai/artifact/KsWziyqmnbVyRjo35oYkPU
- Slug : `98d22b6b-0799-4553-8a2c-e1b80eedbddb`

Déclencheurs : « ajoute ça à ma boîte à idées / à mon suivi », « note cette idée », « mets à jour mon suivi », « passe X en développement », « où en est X ? », ou la fin d'une phase de conception d'un outil.

## Outils

Outils db de l'artefact, toujours avec le slug ci-dessus : `mcp__claude-artifacts__db_list`, `db_get`, `db_query`, `db_write`. S'ils n'apparaissent pas, les chercher avec ToolSearch (« db_write artifacts »).

S'ils restent introuvables : ne pas s'excuser longuement. Donner le lien de la page en une phrase, puis un bloc de code prêt à coller via le bouton « Coller depuis une discussion » de la page (formats ci-dessous).

## Modèle de données

Collection `idees`, un document par idée ou outil : `idees/<id>` (id court en minuscules avec tirets, ex. `outil-menus-sejour`). Avant de créer, faire `db_list` sur `idees` et réutiliser la fiche existante si le titre correspond.

Champs :
- `titre` (obligatoire), `description`, `categorie` (ex. Skill, Outil HTML, Application, Anaplan, Outil IA, Séjour ; réutiliser une catégorie existante), `priorite` : `haute` | `moyenne` | `basse` (défaut `moyenne`)
- `phase` : `idee` | `cadrage` (BA Discovery) | `conception` (options, architecture, UX/UI) | `developpement` | `presente` | `production` | `amelioration` | `abandon`
- `historique` : liste `[{phase, date}]` (date ISO) ; ajouter une entrée à chaque changement de phase, sans effacer les précédentes
- `rappel` (`AAAA-MM-JJ` ou `""`), `rappelNote` (quoi faire au moment du rappel), `source` (discussion d'origine), `lien` (URL de la discussion ou de l'outil, facultatif)
- `adaptations` : liste `[{id, texte, categorie, priorite, statut, maj}]` où `statut` ∈ `reformuler` | `valider` | `developper` | `tester` | `valide` (Testé et validé) ; `iteration` (ex. « Itération 2 — ouverte le 12/11/2026 ») ; `adaptationsMaj` (ISO)
- `creeLe`, `modifieLe` (ISO, heure actuelle)
- L'ancien champ `statut` peut exister sur de vieilles fiches : `phase` prime.

## Opérations

- **Ajouter une idée** : `op: "set"` sans `ifVersion`, `phase: "idee"` par défaut, `historique` avec une entrée. Déduire titre/description/catégorie de la discussion, mettre les défauts pour le reste ; ne poser une question que si le titre est vraiment flou.
- **Changer de phase** : `db_get` (version), puis `op: "update"` avec `ifVersion`, la nouvelle `phase`, l'`historique` complété et `modifieLe`. Correspondance avec mes skills : ba-discovery / ba-discovery-maquette / ba-discovery-vocal / aiguillage-besoin → `cadrage` ; solution-options-analyst / solution-security-architect / ux-ui-designer → `conception` ; solution-builder / conception-express → `developpement` ; recette ou démonstration → `presente` ; mise en service → `production` ; iteration-adaptations → `amelioration`.
- **Enregistrer les adaptations** : quand un fichier ADAPTATIONS.md est créé ou mis à jour, écrire sur la fiche de l'outil (`update` avec `ifVersion`) la liste complète `adaptations` (dernier statut de chaque ID), `iteration`, `adaptationsMaj`, et passer la phase en `amelioration` si l'outil n'y est pas et que des adaptations ne sont pas « Testé et validé ».
- **Modifier / reporter un rappel** : `db_get` pour la version, puis `op: "update"` avec `ifVersion` et `modifieLe`.
- **Lister / chercher** : `db_list` ou `db_query` sur `idees` ; résumé court par phase, rappels dus en premier.
- **Supprimer** : confirmer d'abord avec moi quelle fiche, puis `db_get` et `op: "delete"` avec `ifVersion`.

## Formats à coller (si les outils sont absents)

Fiche d'idée ou changement de phase (plusieurs fiches possibles, chaque ligne « Titre : » en commence une ; une fiche au même titre est mise à jour) :

```
Titre : <titre exact>
Description : <description>
Phase : Idée | Cadrage | Conception | Développement | Présenté | En production | En amélioration | Abandonnée
Catégorie : <catégorie>
Priorité : Haute | Moyenne | Basse
Date de rappel : <AAAA-MM-JJ ou aucune>
Note de rappel : <texte>
Origine : <discussion d'origine>
Lien : <URL ou vide>
```

Adaptations : coller le contenu complet du fichier ADAPTATIONS.md tel quel (la page lit le titre « # Adaptations — <outil> » et les lignes « | AD-001 | … | »).

## Réponse

Confirmer en une ou deux phrases ce qui a été ajouté ou changé (titre, phase, rappel). Ne pas recopier toute la fiche.