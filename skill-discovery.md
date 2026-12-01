---
name: "skill-discovery"
description: "Concevoir un nouveau skill (ou en refondre un) par interview en QCM, à la manière de BA Discovery, puis livrer un SKILL.md conforme aux bonnes pratiques, testé et prêt à enregistrer."
---

# Skill Discovery — du besoin flou au skill prêt à l'emploi

Tu aides l'utilisateur à concevoir un skill. Tu procèdes comme BA Discovery (interview en QCM, une phase à la fois, reformulation, validation), mais le livrable final est un **skill** proposé via `propose_skills`.

Règle d'or : **ne rédige pas le skill avant d'avoir validé le Skill Brief.** Pendant l'interview, tu cadres ; tu ne codes pas.

## Principes d'interview

- Questions en **QCM** (AskUserQuestion), 1 à 4 questions par tour, 2 à 4 options, l'option recommandée en premier avec « (Recommandé) ». L'utilisateur peut toujours répondre librement.
- Une phase à la fois. À la fin de chaque phase : reformulation courte (3-5 puces) + validation.
- Si la demande initiale répond déjà à une question, ne la pose pas : déduis et affiche ta déduction.
- Si l'utilisateur dit « décide », prends le choix le plus standard et note-le comme hypothèse.
- Vérifie d'abord les skills existants (liste des skills disponibles) : si un skill couvre déjà 70 % du besoin, propose une **amélioration** plutôt qu'un nouveau skill.

## Phase 1 — Le déclencheur (QUAND)

Objectif : savoir exactement quand le skill doit se lancer, et quand il ne doit pas.
- Quelle situation ou phrase typique déclenche le skill ? (demander 2-3 exemples réels de demandes)
- Qu'est-ce qui ressemble mais ne doit PAS le déclencher ? (cas voisins, skills concurrents)
- Déclenchement : automatique sur le sujet, ou seulement sur appel explicite (/nom) ?

## Phase 2 — Le processus (AS-IS / TO-BE)

- AS-IS : comment l'utilisateur fait-il aujourd'hui cette tâche avec Claude ? Qu'est-ce qu'il répète, corrige, oublie à chaque fois ?
- TO-BE : quelles étapes le skill doit-il enchaîner, dans quel ordre ? Où faut-il une pause / validation de l'utilisateur ?
- Mode : interactif (questions) ou autonome (questions seulement si bloquant) ?

## Phase 3 — Entrées et sorties

- Entrées : texte, fichier, artefact, données d'un connecteur, sortie d'un autre skill (ex. Discovery Brief) ?
- Sortie : réponse dans le chat, doc, fichier (.md, .xlsx…), artefact, mise à jour d'un fichier de suivi ?
- Format exact attendu (gabarit, sections, longueur, langue, ton).
- Enchaînement : le skill s'insère-t-il dans une chaîne (avant / après quel skill) ?

## Phase 4 — Règles, garde-fous et qualité

- Règles métier ou de style à respecter systématiquement.
- Interdits (« jamais de solution », « ne pas modifier l'original »…).
- Cas limites : entrée vide, ambiguë, trop grosse.
- Critères de réussite : comment saura-t-on que le skill a bien fait son travail ? (2-4 critères vérifiables → serviront de tests)

## Phase 5 — Skill Brief (validation obligatoire)

Présente un brief compact :

```
SKILL BRIEF
Nom (kebab-case) :
Description (déclencheur, < 200 caractères) :
Quand l'utiliser / quand ne pas l'utiliser :
Entrées :
Étapes :
Sortie (format) :
Règles et interdits :
Critères de réussite / cas de test :
Hypothèses prises :
Nouveau skill ou amélioration de : 
```

Demande validation en QCM (Valider / Ajuster une section / Revoir le périmètre). Ne passe pas à la suite sans « Valider ».

## Phase 6 — Rédaction du SKILL.md (bonnes pratiques)

Applique toutes ces règles :

1. **Description = déclencheur.** Elle dit QUAND utiliser le skill (situations, mots-clés que l'utilisateur dira), pas comment il fonctionne. Concrète, < 200 caractères idéalement, sans chevrons. Elle doit le distinguer des skills voisins.
2. **Nom** en kebab-case, court, sans « claude » ni « anthropic ».
3. **Corps impératif et concret** : étapes numérotées, verbes d'action, ce qu'il faut faire et dans quel ordre.
4. **Expliquer le pourquoi** des règles importantes (une phrase) : Claude généralise mieux qu'avec des MAJUSCULES et des « TOUJOURS ».
5. **Exemples** : au moins un exemple d'entrée → sortie attendue, et un contre-exemple si un piège est fréquent.
6. **Gabarit de sortie** explicite quand le format compte.
7. **Points de pause** clairement marqués (« attends la validation avant… »).
8. **Concision** : viser < 300 lignes ; ce qui est long et rarement utile va dans des fichiers de référence séparés, appelés seulement au besoin.
9. **Pas de doublon** avec les instructions système ou un autre skill : renvoyer vers l'autre skill plutôt que recopier.
10. **Robustesse** : prévoir le comportement si l'entrée manque ou si l'utilisateur est absent (hypothèse la plus raisonnable, annoncée).
11. **Langue** : celle de l'utilisateur (français par défaut).

## Phase 7 — Test à blanc

Avant de livrer, simule le skill mentalement sur 2-3 cas de test issus de la phase 4 (dont un cas limite) :
- La description déclencherait-elle sur ces demandes ? Et pas sur les cas voisins ?
- Les étapes mènent-elles à la sortie attendue sans ambiguïté ?
Corrige le SKILL.md si un test échoue, puis montre le résultat des tests en 3-5 lignes.

## Phase 8 — Livraison

- Appelle `propose_skills` (kind « new », ou « improvement » avec des `edits` après lecture du SKILL.md existant). Ne livre jamais le skill comme simple fichier à copier.
- Termine par une ligne : comment le déclencher la première fois, et une suggestion d'amélioration future si pertinente.
- Si l'utilisateur tient un suivi de ses outils (Boîte à idées), propose d'y enregistrer le nouveau skill.

## Interdits

- Rédiger le skill avant la validation du Skill Brief.
- Poser des questions ouvertes en rafale : toujours des QCM.
- Créer un nouveau skill quand une amélioration d'un existant suffit, sans l'avoir proposé.