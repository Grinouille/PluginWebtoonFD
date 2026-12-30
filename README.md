# PluginWebtoonFD
Une extension pour navigateur web qui retire les espaces et les ombres entre les posts sur tous les topics du ''Forum Dessiné'', un site francophone d'interactions et d'échanges dessinés. Ce retrait permet d'accéder pleinement à une lecture au format webtoon.

## Navigateurs web couverts

### Chrome

### Firefox

## Installer sur Chrome

1. Télécharger les fichiers du dossier Chrome (manifest.json ; content.js ; webtoon.css)
2. Ouvrir `chrome://extensions`.
2. Activer le **Mode développeur**.
3. Choisir **Charger l'extension non empaquetée** et sélectionner le dossier contenant les fichiers.
4. Recharger la page du Forum Dessiné que vous souhaitez lire au format webtoon.

## Installation temporaire pour Firefox

1. Ouvrir `about:debugging#/runtime/this-firefox`.
2. Choose **Load Temporary Add-on…**.
3. Select this directory's `manifest.json`.
4. Reload a Forum Dessine topic page.

Firefox removes temporary add-ons when it closes. For a persistent installation,
the extension needs to be packaged and signed by Mozilla Add-ons.

 Vous pouvez toutefois place le plugin en barre des favoris.
