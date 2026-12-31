# Hub d'Ethan

La page d'accueil de mes projets : https://eth-1213.github.io

## Ce que c'est

Une page statique, sans build ni dépendance. Elle interroge l'API GitHub au chargement
(`GET /users/Eth-1213/repos`, puis `GET /repos/Eth-1213/<dépôt>/releases/latest`)
et affiche mes dépôts publics, avec la description. Un bouton Télécharger apparaît
quand la dernière release contient un `.exe`, un `.msi` ou un `.zip` (dans cet ordre).
Un lien Aperçu apparaît quand le dépôt a une page d'accueil, et un lien GitHub
mène au dépôt, sauf pour les cartes décrites plus bas.

Les cartes sont triées par nom. La barre de recherche filtre par nom, description ou
langage. La liste est gardée 10 minutes dans le navigateur (`sessionStorage`).

Trois projets sont ajoutés à la main dans `EXTRA` (`index.html`) : `gabriel-island`,
`penn-du` et `ink-slash`, chacun avec un lien Aperçu vers son site Vercel
(`https://gabriel-island.vercel.app`, `https://penn-du.vercel.app`,
`https://ink-slash-2.vercel.app`).

Les dépôts `DownloadStore-releases` et `smallChat-releases` (liste `DL_SEUL`)
n'affichent que le bouton Télécharger.

Si un dépôt n'a pas de fichier téléchargeable, la page cherche aussi dans le dépôt
public `<nom>-releases`.

Le site est publié par GitHub Pages depuis la branche `main`, à la racine du dépôt.

## Ajouter un projet

Rendre un dépôt public suffit : il apparaît tout seul. La description est facultative ;
sans elle, la carte affiche « Pas encore de description. ». Pour un lien Aperçu,
renseigner la page d'accueil du dépôt sur GitHub.

Les forks, les dépôts archivés et les dépôts masqués sont ignorés. Les dépôts masqués
sont listés dans `MASQUES` dans `index.html` : `eth-1213.github.io` et `jeux-releases`.

Un projet hors GitHub s'ajoute dans le tableau `EXTRA` de `index.html`.

## Structure

- `index.html` : la page complète (styles et script inclus)
- `polices/roboto-flex.woff2` : la police Roboto Flex variable
- `assets/stickers/cartes-projets.png` : le logo de la page
- `assets/twin-code.webp` : image présente dans le dépôt, inutilisée par la page
- `LICENSE` : tous droits réservés

## En local

Ouvrir `index.html` dans un navigateur, ou servir le dossier :
`python3 -m http.server` (port 8000 par défaut), puis ouvrir http://localhost:8000.

## Style

Palette pop sur fond `#121016` : rose `#ff3d8b`, citron `#d4ff3a`, ciel `#52d6ff`,
orange `#ff6a2b`, vert `#18e08a`, violet `#7d33f5`, jaune `#ffc81f`, bleu `#3b4bff`,
crème `#fff6e9`. Texte noir sur les blocs clairs, texte blanc sur le bleu et le violet.
Titre en blanc. Titres en Roboto Flex avec `wght 900, wdth 125`, et titres étirés en
`wght 850, wdth 34` avec `scaleY(1.42)`.
