# Skills

Mes compétences (skills) Claude, une par fichier. Chaque skill a sa fiche visuelle dans [`images/`](images/).

## Workflow de conception

![Workflow de conception](images/workflow-conception.svg)

## La chaîne BA Discovery

![Chaîne BA Discovery](images/chaine-ba-discovery.svg)

- **Point d'entrée** : `pilote-conception` choisit le parcours (via `aiguillage-besoin`) et enchaîne les skills, avec pause et reprise.
- **Express** : `conception-express` (ou `ba-discovery` court) → `solution-builder`.
- **Standard** : `ba-discovery-maquette` → `solution-options-analyst` (validation rapide) → `solution-builder` ; `solution-security-architect` seulement si sécurité/RGPD l'impose.
- **Complet** : `ba-discovery-maquette` → `solution-options-analyst` → `solution-security-architect` → `ux-ui-designer` → `solution-builder` (ou `solution-builder-autonome`).
- **Outil existant** : `refonte-outil` → `ux-ui-designer` → `solution-builder` ; `audit-ux-ui` pour un diagnostic seul.
- **Après livraison** : `iteration-adaptations` ; `boite-a-idees` met à jour la phase du projet à chaque étape.

## Orchestration

### [pilote-conception](pilote-conception.md)

Point d'entrée unique : l'utilisateur explique sa situation, le pilote choisit et enchaîne les bons skills de conception jusqu'à la fin, avec pause et reprise possibles à tout moment.

![pilote-conception](images/pilote-conception.svg)

### [aiguillage-besoin](aiguillage-besoin.md)

Au tout début d'une nouvelle demande : évaluer en quelques QCM l'enjeu du besoin et choisir le parcours de conception (express, standard ou complet) et les skills à enchaîner.

![aiguillage-besoin](images/aiguillage-besoin.svg)

## BA Discovery (cadrage)

### [ba-discovery](ba-discovery.md)

Cadrer une demande floue (texte, dictée, notes de réunion) par interview en QCM : processus AS-IS/TO-BE, composants, Discovery Brief. Jamais de solution.

![ba-discovery](images/ba-discovery.svg)

### [ba-discovery-maquette](ba-discovery-maquette.md)

Version de BA Discovery avec maquette brouillon et relecture critique indépendante : cadrer une demande floue par QCM, vérifier le besoin sur un visuel jetable, faire relire le brief. À préférer à BA Discovery quand le besoin porte sur un outil.

![ba-discovery-maquette](images/ba-discovery-maquette.svg)

### [ba-discovery-vocal](ba-discovery-vocal.md)

Variante vocale de BA Discovery : cadrer une demande floue par interview orale, une question à la fois avec options numérotées à dire à voix haute. À utiliser en mode vocal.

![ba-discovery-vocal](images/ba-discovery-vocal.svg)

## Conception et construction

### [solution-options-analyst](solution-options-analyst.md)

À partir d'un Discovery Brief, explorer et comparer des options de solution (pas forcément un outil), ou valider rapidement une solution déjà choisie, par QCM.

![solution-options-analyst](images/solution-options-analyst.svg)

### [solution-security-architect](solution-security-architect.md)

Conçoit la solution retenue (tableur, no-code ou code) à partir d'un Solution Options Brief : blocs, données, règles, rôles et droits, flux, sécurité et RGPD dès la conception, user stories testables. Après l'Options Analyst, avant l'UX/UI.

![solution-security-architect](images/solution-security-architect.svg)

### [ux-ui-designer](ux-ui-designer.md)

Conçoit l'expérience et l'interface d'une solution à partir d'une Solution Design Spec : parcours par rôle, écrans et états, direction visuelle, accessibilité WCAG 2.2, maquette et test d'usabilité. Après l'Architect, avant le Builder. Aussi pour corriger une interface déjà construite à partir de remarques ou d'un brief de correction.

![ux-ui-designer](images/ux-ui-designer.svg)

### [solution-builder](solution-builder.md)

Construit la solution conçue (tableur, no-code, HTML ou code) incrément par incrément à partir de la Design Spec et de la UX/UI Spec, avec tests issus des règles métier, preuves de vérification et guide de maintenance. Après l'UX/UI, avant la recette.

![solution-builder](images/solution-builder.svg)

### [solution-builder-autonome](solution-builder-autonome.md)

Construit la solution d'un bout à l'autre en autonomie à partir du Discovery Brief, du Solution Options Brief et de la Design Spec, sans attendre de validation par lot. Questions seulement si bloquant.

![solution-builder-autonome](images/solution-builder-autonome.svg)

## Parcours court

### [conception-express](conception-express.md)

Pour une petite demande (outil perso ou simple, sans données sensibles) : cadrer en 1 ou 2 QCM, décider, construire et livrer dans la même conversation, avec une fiche courte réutilisable plus tard par refonte-outil.

![conception-express](images/conception-express.svg)

## Outils existants

### [refonte-outil](refonte-outil.md)

Repenser un outil existant (HTML, artefact ou Excel) : le lire, reconstituer son brief, diagnostiquer, choisir et concevoir l'écart dans un seul Dossier de refonte pour l'UX/UI puis le Builder.

![refonte-outil](images/refonte-outil.svg)

### [iteration-adaptations](iteration-adaptations.md)

Faire évoluer un outil déjà construit par itérations : trier mes remarques, faire valider, planifier, développer, et suivre chaque adaptation avec un statut dans un fichier ADAPTATIONS.md.

![iteration-adaptations](images/iteration-adaptations.svg)

### [audit-ux-ui](audit-ux-ui.md)

Auditer l'UX/UI et le design d'un outil existant (HTML, artefact, Excel, maquette), sans le backend : retour critique priorisé sur ce qui manque, ce qui encombre, ce qui peut être amélioré et comment, mesuré dans le périmètre réel et nourri de mon savoir-faire.

![audit-ux-ui](images/audit-ux-ui.svg)

## Suivi, méta et cortex

### [boite-a-idees](boite-a-idees.md)

Tenir mon « Suivi de mes outils et idées » : ajouter une idée, changer la phase d'un outil (idée, BA Discovery, conception, développement, présenté, production, amélioration), enregistrer ses adaptations, lister ou reporter.

![boite-a-idees](images/boite-a-idees.svg)

### [skill-discovery](skill-discovery.md)

Concevoir un nouveau skill (ou en refondre un) par interview en QCM, à la manière de BA Discovery, puis livrer un SKILL.md conforme aux bonnes pratiques, testé et prêt à enregistrer.

![skill-discovery](images/skill-discovery.svg)

### [reponse-multi-angles](reponse-multi-angles.md)

Quand je demande une réponse « de qualité », « multi-angles » ou « en parallèle » : lancer plusieurs agents sur la même question, puis croiser, critiquer et synthétiser.

![reponse-multi-angles](images/reponse-multi-angles.svg)

### [caveman](caveman.md)

Mode réponse ultra-concise (style « homme des cavernes ») : réponse d'abord, zéro remplissage, faits techniques intacts. Pour /caveman, « mode caveman », « sois bref », « moins de tokens ».

![caveman](images/caveman.svg)

### [cortex-export](cortex-export.md)

Exporter ce compte Claude vers mon cortex GitHub privé (Hdigitool/cortex) : mémoire, Projets et données d'artefacts, skills. Pour « mets à jour mon cortex », « sauvegarde mon cortex », « exporte mon compte ».

![cortex-export](images/cortex-export.svg)

### [cortex-import](cortex-import.md)

Réinstaller mon cortex (Hdigitool/cortex) sur un nouveau compte Claude : mémoire, skills, Projets et données d'artefacts. Pour « importe mon cortex », « installe mon cortex », « je viens de changer de compte ».

![cortex-import](images/cortex-import.svg)
