---
name: "cortex-import"
description: "Réinstaller mon cortex (Hdigitool/cortex) sur un nouveau compte Claude : mémoire, skills, Projets et données d'artefacts. Pour « importe mon cortex », « installe mon cortex », « je viens de changer de compte »."
---

# Cortex — Import

Objectif : redonner à un nouveau compte Claude tout ce que contient le cortex. Avancer étape par étape et cocher une checklist (TaskCreate) au fur et à mesure.

## Étapes
1. **Lire le cortex** : cloner `Hdigitool/cortex` (add_repo, puis clone ; compte anciennement nommé Houssam-ALC). Lire `README.md`, puis `00-identite/methode-de-travail.md`.
2. **Mémoire** : importer `20-memoire/` dans la mémoire Claude. Utiliser le skill **import-memory** s'il est disponible ; sinon, appeler memory_write fichier par fichier en gardant les chemins (`profile.md` va dans `/profile.md`, `areas/x.md` dans `/areas/x.md`). Si la session est liée à un Projet, écrire sous `/projects/<uuid>/` comme l'exige la règle de la mémoire, et le signaler. L'import est additif : ne jamais écraser un fichier déjà présent sans le fusionner d'abord.
3. **Skills** : les skills ne peuvent pas être installés automatiquement. Préparer un ZIP par dossier de `10-skills/` (chaque ZIP contient `<nom>/SKILL.md`), l'envoyer avec SendUserFile, et dire : « Paramètres → Capacités → Skills → Téléverser un skill, une fois par ZIP ». Installer **cortex-export** et **cortex-import** en premier.
4. **Projets** : pour chaque dossier de `30-projets/`, donner à l'utilisateur le nom, la description et les instructions à coller dans un nouveau Projet claude.ai. Une fois le Projet créé et attaché à la session, écrire ses docs avec project_write.
5. **Artefacts avec données** (ex. boîte à idées) : recréer la page dans un nouvel artefact, réinsérer les documents de `donnees/*.json` avec db_write (op « set », même id), puis mettre à jour le slug et le lien dans le doc du Projet et dans le cortex.
6. **Vérifier** : demander à Claude, dans une nouvelle discussion, « que sais-tu de moi ? », puis lancer un skill importé.
7. **Journal** : ajouter `90-journal/<date>-import.md` (compte de destination, ce qui a été fait, ce qui reste à faire), puis commit et push.