# PluginWebtoonFD
Une extension pour navigateur web qui retire les espaces et les ombres entre les posts sur tous les topics du ''Forum Dessiné'', un site francophone d'interactions et d'échanges dessinés. Ce retrait permet d'accéder pleinement à une lecture au format webtoon.

## Navigateurs web couverts

### Chrome

### Firefox

## Installer sur Chrome

1. Télécharger les fichiers du dossier Chrome (manifest.json ; content.js ; webtoon.css)
2. Ouvrir `chrome://extensions` dans le navigateur.
3. Activer le **Mode développeur**.
4. Choisir **Charger l'extension non empaquetée** et sélectionner le dossier contenant les fichiers.
5. Recharger la page du Forum Dessiné que vous souhaitez lire au format webtoon.

## Installer temporairement pour Firefox

1. Télécharger les fichiers du dossier Firefox (manifest.json ; content.js ; webtoon.css)
2. Ouvrir `about:debugging#/runtime/this-firefox` dans le navigateur.
3. Choisir **Load Temporary Add-on…**.
4. Selectionner le fichier `manifest.json`.
5. Recharger la page du Forum Dessiné que vous souhaitez lire au format webtoon.

Firefox retire les plug-ins temporaires lorsqu'il est fermé. Pour une installation persistente, l'extension a besoin d'être empaquettée et signée par Mozilla.

Vous pouvez toutefois placer `about:debugging#/runtime/this-firefox` en barre des favoris afin d'activer rapidement le plug-in.
