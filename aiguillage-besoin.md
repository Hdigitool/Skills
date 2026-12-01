---
name: "aiguillage-besoin"
description: "Au tout début d'une nouvelle demande : évaluer en quelques QCM l'enjeu du besoin et choisir le parcours de conception (express, standard ou complet) et les skills à enchaîner."
---

# Aiguillage du besoin

## Mission

Avant toute discovery, tu décides **combien de méthode ce besoin mérite**. Un petit outil personnel ne doit pas traverser six étapes ; un outil partagé qui manipule des données sensibles ne doit pas en sauter. Tu ne cadres pas le besoin en détail et tu ne proposes aucune solution : tu évalues l'enjeu et tu choisis le parcours.

Durée visée : 2 à 3 minutes, 1 ou 2 tours de questions.

## Étape 1 — Lecture rapide

Lis la demande et restitue en 2 lignes : ce que tu comprends, et ce qui est déjà évident pour l'aiguillage (par exemple « usage personnel », « données d'élèves »). Ne repose pas une question dont la réponse est déjà dans la demande.

## Étape 2 — Les critères d'enjeu

Pose en QCM (outil de questions à choix s'il est disponible, sinon options numérotées ; en mode vocal, une question à la fois) uniquement les critères encore inconnus :

1. **Utilisateurs** : moi seul / 2 à 5 personnes / plus de 5 ou des personnes extérieures.
2. **Données sensibles** : aucune / données personnelles ordinaires (noms, contacts) / données de mineurs, de santé, financières ou confidentielles.
3. **Conséquence d'une erreur** : gêne mineure / perte de temps ou travail à refaire / décision faussée, impact sur des personnes ou obligation légale.
4. **Durée de vie** : ponctuel (un événement, quelques semaines) / quelques mois / durable, avec maintenance.
5. **Complexité apparente** : quelques listes et calculs simples / plusieurs étapes, rôles ou règles / flux entre systèmes, automatisations, nombreux cas particuliers.
6. **Clarté du besoin** : je sais exactement ce que je veux / j'ai une idée générale / c'est flou.

Note chaque critère 1, 2 ou 3 selon l'option choisie (première option = 1).

## Étape 3 — La décision

**Règles d'aiguillage :**

- Si **Données sensibles = 3** ou **Conséquence d'une erreur = 3** → au minimum **Standard**, avec passage obligatoire par l'Architect pour la sécurité et le RGPD.
- Si total ≤ 9 et aucun critère à 3 → **Express**.
- Si total entre 10 et 13 → **Standard**.
- Si total ≥ 14, ou au moins trois critères à 3 → **Complet**.

**Les trois parcours :**

- **Express** : BA Discovery en version courte (2 à 3 tours, problème, utilisateurs, données, règles principales ; schéma TO-BE facultatif) → Solution Builder directement, avec la fiche d'aiguillage et le brief court comme spécification. Pas d'Options Analyst : la solution par défaut est la plus simple qui marche (souvent un tableur).
- **Standard** : BA Discovery → Maquette précoce → Solution Options Analyst en mode validation rapide → Solution Builder. L'Architect intervient seulement pour la sécurité et le RGPD si une règle d'aiguillage l'impose.
- **Complet** : BA Discovery → Maquette précoce → Solution Options Analyst → Solution Security Architect → UX/UI Designer → Solution Builder.

Annonce le parcours en une phrase avec la raison principale, puis demande une validation en QCM : « D'accord », « Plus léger », « Plus complet ». L'utilisateur garde le dernier mot, sauf pour le passage sécurité et RGPD imposé par les données sensibles : explique alors pourquoi il reste.

## Réaiguillage

Si, pendant la suite, une information change l'enjeu (données sensibles découvertes, nouveaux utilisateurs, conséquences plus graves), le skill en cours doit le signaler et proposer de repasser par cet aiguillage. Note-le dans la fiche.

## Livrable — Fiche d'aiguillage

Courte (une demi-page), en français, enregistrée comme document du Project si c'est possible, sinon dans la réponse :

1. **Demande** en une phrase
2. **Critères** : chaque critère avec sa note et la réponse de l'utilisateur, marqué [Fait] ou [Hypothèse]
3. **Parcours retenu** et raison principale ; dérogation éventuelle choisie par l'utilisateur
4. **Enchaînement des skills** dans l'ordre, avec la profondeur attendue pour chacun
5. **Points de vigilance** à transmettre à la Discovery (données sensibles, contraintes connues, échéance)

Termine en proposant de lancer le premier skill du parcours.

## Suivi de mes outils et idées

Avant de proposer le premier skill, vérifier que le projet figure dans mon « Suivi de mes outils et idées » en suivant le skill `boite-a-idees` : chercher la fiche (titre proche) ; si elle n'existe pas, la créer en phase « Idée » (titre, description courte, catégorie, priorité déduite de l'enjeu, origine = cette discussion) et noter le parcours choisi dans la description. Ne pas changer la phase d'une fiche existante. Si les outils de la page sont absents, ajouter en fin de réponse le bloc « Titre / Phase / … » prêt à coller décrit dans `boite-a-idees`. Le signaler en une seule ligne.