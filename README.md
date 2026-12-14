<!-- Fichier produit par site/build.mjs depuis site/presentation.md (dépôt ecritoire) : ne pas modifier ici. -->

# Encre

![Capture de l’appli Encre](https://ecritoire-apps.pages.dev/img/encre.webp)

## Encre (français)

Un éditeur pour écrire un livre, chapitre par chapitre et scène par scène. Le plan se réorganise en glissant, chaque scène a son état et son résumé, et les versions sont gardées toutes seules.

- Plan à gauche, nombre de mots par scène, chapitre et livre.
- Dialogues, guillemets et séparateurs de scène à portée de main, aperçu en page de livre.
- Commentaires en marge pour se relire et noter ce qui reste à reprendre.
- Recueil de poésie : un vers par ligne, syllabes comptées au bout de chaque vers, rimes proposées dans la marge (dictionnaire facultatif).
- Versions automatiques (git) et sauvegarde en ligne facultative vers un dépôt privé.

**Télécharger** : [dernière version](https://github.com/ExoKayn/encre-releases/releases/latest)

### Installer

Chaque appli se télécharge sur sa page de versions : Windows (installateur `.exe`), macOS (le `.zip` « universal », pour puce Apple ou Intel) et Linux (`.AppImage`). Elles préviennent elles-mêmes quand une nouvelle version sort.

Les applis ne sont pas signées. Sous Windows, « Informations complémentaires » puis « Exécuter quand même ». Sous macOS, clic droit sur l'appli puis « Ouvrir » la première fois. Sous Linux, rendre l'AppImage exécutable.

Pour vérifier un téléchargement, chaque version joint `SHA256SUMS` et sa signature `SHA256SUMS.minisig`, à contrôler avec [minisign](https://jedisct1.github.io/minisign/) et cette clé publique :

    RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    minisign -Vm SHA256SUMS -P RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    sha256sum -c SHA256SUMS --ignore-missing

### Écritoire

Quatre applis de bureau pour écrire, chacune à sa place : Plume pour le blog, Encre pour le livre, Carnet pour le quotidien, Mémoire pour le TFE ou le mémoire. Elles se ressemblent, partagent leurs réglages et se passent des textes, mais chacune s'installe et fonctionne seule.

- [Plume](https://ecritoire-apps.pages.dev/#plume) : Un éditeur pour blogs Markdown.
- [Carnet](https://ecritoire-apps.pages.dev/#carnet) : Un bullet journal : journal du jour, du mois, futur log, migration des tâches, collections, habitudes et humeur.
- [Mémoire](https://ecritoire-apps.pages.dev/#memoire) : Un éditeur pour écrire un TFE ou un mémoire.

[Site de la suite](https://ecritoire-apps.pages.dev/)

## Encre (English)

An editor for writing a book, chapter by chapter and scene by scene. The outline is rearranged by dragging, each scene has its status and summary, and versions are kept automatically.

- Outline on the left, word counts per scene, chapter and book.
- Dialogue, quotation marks and scene breaks at hand, preview as a book page.
- Comments in the margin to review your text and note what is left to rework.
- Poetry collection: one line per verse, syllables counted at the end of each line, rhymes suggested in the margin (optional dictionary, French).
- Automatic versions (git) and optional online backup to a private repository.

**Download**: [latest release](https://github.com/ExoKayn/encre-releases/releases/latest)

### Install

Each app is downloaded from its releases page: Windows (`.exe` installer), macOS (the “universal” `.zip`, for Apple silicon or Intel) and Linux (`.AppImage`). They tell you themselves when a new version is out.

The apps are not signed. On Windows, “More info” then “Run anyway”. On macOS, right-click the app then “Open” the first time. On Linux, make the AppImage executable.

To check a download, each release includes `SHA256SUMS` and its signature `SHA256SUMS.minisig`, to verify with [minisign](https://jedisct1.github.io/minisign/) and this public key:

    RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    minisign -Vm SHA256SUMS -P RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    sha256sum -c SHA256SUMS --ignore-missing

### Écritoire

Four desktop apps for writing, each in its place: Plume for the blog, Encre for the book, Carnet for everyday life, Mémoire for a thesis. They look alike, share their settings and pass texts to each other, but each one installs and works on its own.

- [Plume](https://ecritoire-apps.pages.dev/en/#plume): An editor for Markdown blogs.
- [Carnet](https://ecritoire-apps.pages.dev/en/#carnet): A bullet journal: daily log, monthly log, future log, task migration, collections, habits and mood.
- [Mémoire](https://ecritoire-apps.pages.dev/en/#memoire): An editor for writing a school project or a thesis.

[Suite website](https://ecritoire-apps.pages.dev/en/)
