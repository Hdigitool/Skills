---
name: "reponse-multi-angles"
description: "Quand je demande une réponse « de qualité », « multi-angles » ou « en parallèle » : lancer plusieurs agents sur la même question, puis croiser, critiquer et synthétiser."
---

# Réponse multi-angles

Objectif : obtenir une réponse plus fiable en faisant travailler plusieurs agents en parallèle sur la même demande, chacun sous un angle différent, puis en confrontant leurs résultats.

## Étape 1 — Cadrer (rapide)
- Reformuler la question en une phrase.
- Si un point bloquant est ambigu, poser UNE question QCM (AskUserQuestion). Sinon, démarrer.
- Choisir 3 angles adaptés à la question. Par défaut :
  1. **Expert** : la meilleure réponse directe, argumentée.
  2. **Contradicteur** : chercher les failles, risques, cas limites, hypothèses fausses.
  3. **Alternatif** : une approche ou solution radicalement différente.
  Variantes possibles selon le sujet : métier / technique / utilisateur ; court terme / long terme ; recherche web / raisonnement pur.

## Étape 2 — Lancer en parallèle
- Lancer les 3 agents (outil Agent, type general-purpose) dans le MÊME bloc d'appels, pour qu'ils tournent en parallèle.
- Chaque prompt d'agent contient : la question complète, le contexte utile, son angle, et le format de retour attendu :
  - Réponse (max 300 mots)
  - Hypothèses faites
  - Niveau de confiance (faible / moyen / élevé) et pourquoi
  - Sources si recherche web
- Les agents ne voient pas la conversation : tout le contexte doit être dans le prompt.

## Étape 3 — Confronter
- Lister les points d'accord (probablement solides).
- Lister les désaccords et trancher chacun avec une justification ; vérifier soi-même (recherche, calcul) quand c'est factuel.
- Retenir les objections du contradicteur qui tiennent.

## Étape 4 — Synthèse finale
Réponse en français, courte (lisible sur mobile) :
1. **Réponse** : la recommandation finale, en premier.
2. **Pourquoi** : 2-3 points clés.
3. **Points de vigilance** : ce que le contradicteur a soulevé de valable.
4. **Alternative** : si l'angle alternatif apporte une vraie option.
5. **Confiance globale** et ce qui reste incertain.

Ne pas recopier les 3 réponses brutes ; ne pas raconter le processus.

## Règles
- Pour une question simple ou factuelle, ne pas lancer d'agents : répondre directement et le signaler en une ligne.
- Maximum 3 agents par défaut (5 si je le demande) : chaque agent coûte de l'usage.
- Si les 3 agents divergent fortement, le dire clairement plutôt que masquer l'incertitude.