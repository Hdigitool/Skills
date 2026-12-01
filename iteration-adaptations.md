---
name: "iteration-adaptations"
description: "Faire évoluer un outil déjà construit par itérations : trier mes remarques, faire valider, planifier, développer, et suivre chaque adaptation avec un statut dans un fichier ADAPTATIONS.md."
---

# Itération d'adaptations

Se place après la chaîne de conception et de construction (ba-discovery → solution-options-analyst → solution-security-architect → ux-ui-designer → solution-builder → recette). L'outil existe et sert ; je donne des remarques en vrac et on l'adapte par itérations courtes, sans jamais coder avant mon feu vert.

Les règles du projet (CLAUDE.md, journal des décisions, spécifications) restent prioritaires : ne jamais changer une règle métier en silence, ne pas rouvrir un débat déjà tranché, tests à chaque changement de comportement.

## Le fichier de suivi : `ADAPTATIONS.md`

Un seul fichier par outil, à la racine de `docs/` s'il existe, sinon à côté de l'outil. On ne supprime jamais une adaptation : on change son statut. Créé (ou complété) au moment du lancement du développement, puis mis à jour à chaque changement de statut.

### Statuts (dans cet ordre)

| Statut | Sens | Qui le pose |
|---|---|---|
| À reformuler | La remarque n'est pas encore assez claire, ou je l'ai remise en question | Claude, ou moi en relisant |
| À valider | Reformulée et planifiée, attend mon accord | Claude |
| À développer | Validée, pas encore construite | Claude, après mon feu vert |
| À tester | Construite et vérifiée par Claude, à essayer par moi | Claude |
| Testé et validé | Je l'ai essayée et ça me convient | Moi seulement |

Règle d'or : seul l'utilisateur pose « Testé et validé ». Claude ne le déduit jamais.

### Format

```markdown
# Adaptations — <nom de l'outil>

## Itération <n> — ouverte le <JJ/MM/AAAA> [— close le <JJ/MM/AAAA>]

| ID | Adaptation | Catégorie | Priorité | Statut | Mise à jour |
|---|---|---|---|---|---|
| AD-001 | <reformulation en une phrase, du point de vue de l'utilisateur> | <catégorie> | <haute/moyenne/basse> | À tester | 10/11/2026 |

### Détail
**AD-001** — <titre court>
- Remarque d'origine : « <ses mots> »
- Ce qui change : <comportement attendu, critère vérifiable>
- Règle métier touchée : <aucune | laquelle, décision du JJ/MM>
- Livré dans : <branche / PR / version>
- Historique : 10/11 À valider → 10/11 À développer → 12/11 À tester
```

Les ID continuent d'une itération à l'autre (AD-001, AD-002…). Une adaptation non terminée passe dans l'itération suivante avec son ID et son statut.

## Une itération en 4 étapes

### 1. Trier et classer
À partir de mes remarques brutes :
- une adaptation par idée (découper les remarques qui en contiennent plusieurs, fusionner les doublons) ;
- reformuler en une phrase claire, et garder mes mots d'origine dans le détail ;
- classer par catégorie (par exemple : bug, ergonomie, règle métier, nouvelle fonction, données, texte/affichage) et par priorité ;
- signaler ce qui touche une règle métier ou contredit une décision déjà prise (citer la décision) ;
- marquer « À reformuler » ce qui reste ambigu, avec la question précise à me poser.
Présenter ce tri dans la conversation, sous forme de tableau. Ne rien coder.

**Puis, à chaque lancement : proposer d'adapter le skill audit-ux-ui.**
- Pour chaque adaptation d'ergonomie ou d'affichage, vérifier si un motif du catalogue d'audit-ux-ui (M1…) l'aurait détectée. Si non, c'est un raté de l'audit.
- Montrer un petit tableau : adaptation (AD-…) → motif existant à renforcer, ou nouveau motif proposé (nom, test de détection, correction par défaut).
- Poser une question en QCM : « Adapter le skill audit-ux-ui avec ces critères ? » — Oui, tout / Oui, mais je choisis lesquels / Non, pas cette fois.
- S'il n'y a aucun raté, le dire en une ligne et poser quand même la question (Oui, ajouter un critère que je donne / Non).
- Si oui : lire le SKILL.md actuel d'audit-ux-ui et proposer les changements avec propose_skills (modifications ciblées, rien de supprimé), en proposant aussi les mêmes motifs pour ux-ui-designer afin de garder les deux catalogues identiques. Si le dépôt GitHub Hdigitool/Skills est accessible, y mettre à jour audit-ux-ui.md une fois que j'ai validé.
- Cette question ne bloque pas l'itération : on passe ensuite à l'étape 2.

### 2. Relecture
J'écris « ok » ou je donne mes modifications. Ajuster et représenter seulement ce qui a changé, jusqu'à mon « ok ».

### 3. Plan étape par étape
Pour les adaptations retenues : l'ordre de construction (dépendances, petites étapes d'abord), ce qui change dans l'outil, comment ce sera vérifié (tests), et ce que j'aurai à tester. Les choix non triviaux se posent en QCM. Toutes ces adaptations passent en « À valider ».

### 4. Feu vert puis développement
Seulement après mon accord explicite :
- créer ou compléter `ADAPTATIONS.md` (statut « À développer ») ;
- construire une adaptation à la fois, avec ses tests, selon les règles du projet (branche, PR, etc.) ;
- passer chaque adaptation terminée et vérifiée en « À tester » ;
- me remettre l'outil à essayer, avec pour chaque adaptation comment la tester en 1 à 3 gestes.

## Clore l'itération

L'itération se termine quand je dis « c'est ok pour l'instant ». À ce moment :
- je donne les adaptations « Testé et validé » : les mettre à jour ;
- pour les autres, déterminer le statut d'après la discussion (« À tester » si je ne l'ai pas encore essayée, « À développer » si un retour demande une reprise, « À reformuler » si mon retour change le besoin) et me montrer le tableau final pour que je corrige si besoin ;
- dater la clôture de l'itération dans le fichier, et reporter les adaptations non terminées dans l'itération suivante ;
- mettre aussi à jour le journal des décisions du projet si une règle métier a changé.

Puis, quand je donne de nouvelles remarques, ouvrir l'itération suivante et recommencer à l'étape 1.

## Mettre à jour mon suivi d'outils

À chaque création ou mise à jour d'`ADAPTATIONS.md` (feu vert, passage en « À tester », clôture d'itération), reporter l'état dans mon « Suivi de mes outils et idées » en suivant le skill `boite-a-idees` (opération « Enregistrer les adaptations ») : liste complète des adaptations avec leur dernier statut, itération en cours, phase « En amélioration » si besoin.

Si les outils de la page ne sont pas disponibles dans la discussion, terminer la réponse par une ligne : « Pour ton suivi : colle ce fichier dans la page avec le bouton Coller depuis une discussion », suivie du contenu complet d'`ADAPTATIONS.md` dans un bloc de code.

## Faible effort pour moi
- Tableaux courts, phrases simples, pas de jargon.
- Une seule question à la fois quand quelque chose est ambigu, en QCM si possible.
- Ne jamais présenter un plan et le développer dans le même tour.