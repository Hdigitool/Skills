---
name: "cortex-export"
description: "Exporter ce compte Claude vers mon cortex GitHub privé (Hdigitool/cortex) : mémoire, Projets et données d'artefacts, skills. Pour « mets à jour mon cortex », « sauvegarde mon cortex », « exporte mon compte »."
---

# Cortex — Export

Objectif : le dépôt GitHub privé **Hdigitool/cortex** (compte anciennement nommé Houssam-ALC) doit refléter ce compte Claude, pour pouvoir changer de compte sans rien perdre. Le contenu du dépôt est en français.

## Structure attendue du dépôt
```
00-identite/        profil et méthode de travail (fichiers rédigés à la main, à ne modifier que sur demande)
10-skills/<nom>/SKILL.md   un dossier par skill, plus MANQUANTS.md
20-memoire/         export brut de la mémoire Claude (mêmes chemins et même format qu'en mémoire)
30-projets/<slug>/  projet.md, docs/, donnees/ (JSON des bases d'artefacts)
90-journal/AAAA-MM-JJ.md   ce qui a changé à chaque export
```

## Étapes
1. **Dépôt** : attacher `Hdigitool/cortex` avec un accès en écriture (add_repo, access « push »), puis le cloner. Si add_repo refuse parce qu'un autre dépôt « cortex » est déjà attaché à la session (par exemple `Houssam-ALC/cortex`), utiliser celui-là : GitHub redirige l'ancien nom vers le nouveau. S'il n'existe pas, demander à l'utilisateur de le créer en **privé** et s'arrêter là.
2. **Mémoire** : lister tous les fichiers mémoire (memory_list), puis tous les lire en une seule fois (memory_read, 20 chemins au plus par appel). Écrire chaque fichier dans `20-memoire/` sans les en-têtes ajoutés par l'outil (taille, version) :
   - `/profile.md` va dans `20-memoire/profile.md` ;
   - `/areas/x.md` va dans `20-memoire/areas/x.md` ;
   - `/projects/<uuid>/…` va dans `20-memoire/projet-<slug-du-projet>/…`.

   Supprimer du dépôt les fichiers qui n'existent plus en mémoire.
3. **Projets** : pour le Projet attaché à la session, appeler project_info, puis lire chaque doc avec project_read. Écrire `30-projets/<slug>/projet.md` (nom, description, instructions) et `docs/`. Si un doc cite le slug d'un artefact avec base de données (db_*), exporter chaque collection en JSON dans `donnees/` avec db_list (limit 1000, suivre nextCursor). Les autres Projets ne sont pas lisibles depuis ici : le signaler dans le journal.
4. **Skills** : la source de vérité est la version **installée sur le compte**.
   - Chercher la copie synchronisée sur le disque : `find /root/.claude/skills ~/.claude/skills -name SKILL.md 2>/dev/null`. Elle se trouve en général dans `/root/.claude/skills/synced/<id>/<nom>/`.
   - Ne garder que **mes** skills : ceux qui figurent déjà dans `10-skills/`, plus les nouveaux qui ne sont pas des skills fournis par Anthropic (docx, xlsx, pptx, pdf, docs, skill-creator, import-memory, deep-research, morning, chrome-browser, built-in-browser, computer-use, google-workspace, etc.). En cas de doute sur un nouveau skill, demander à l'utilisateur.
   - Copier **tout le dossier** de chaque skill (`cp -r <source>/<nom>/. 10-skills/<nom>/`), pas seulement le SKILL.md, pour garder ses fichiers annexes.
   - Si la copie synchronisée est introuvable, se rabattre sur le dépôt `Hdigitool/Skills` (un fichier .md par skill) et le signaler dans le journal.
   - Indiquer dans le journal les skills qui sont sur le compte mais absents du dépôt public `Hdigitool/Skills`, ou différents de leur version là-bas. Ne jamais pousser vers ce dépôt public sans que l'utilisateur le demande.
   - Mettre à jour `MANQUANTS.md` : y lister les skills visibles dans la session mais introuvables sur le disque, et rappeler le chemin Paramètres → Capacités → Skills → Télécharger.
5. **Journal** : écrire `90-journal/<date>.md` avec les fichiers ajoutés, modifiés ou supprimés (`git status --short`) et les limites rencontrées.
6. **Contrôle** : aucun numéro d'identité, de carte ou de compte bancaire, ni aucun mot de passe ou jeton dans le dépôt (faire un grep rapide). Vérifier que le dépôt est bien **privé** (`gh repo view --json visibility`, ou demander à l'utilisateur si `gh` n'est pas authentifié).
7. **Commit et push** : message `cortex: export du <date>`, puis push sur `main`.

## Fin
Résumer en 3 lignes : le nombre de fichiers mémoire, de skills et de projets exportés, ainsi que ce qui reste dans MANQUANTS.md.