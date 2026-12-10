# Hub d'Ethan

La page d'accueil de mes projets : https://eth-1213.github.io

## Ce que c'est

Une page statique, sans build ni dépendance. Elle interroge l'API GitHub au chargement
et affiche mes dépôts publics, avec la description, un bouton de téléchargement quand
une release contient un `.exe` ou un `.zip`, et un lien vers le dépôt.

## Ajouter un projet

Rien à modifier ici : rendre un dépôt public et lui donner une description suffit,
il apparaît tout seul. Les dépôts masqués et les forks sont ignorés.

## Structure

- `index.html` : la page complète (styles et script inclus)
- `polices/roboto-flex.woff2` : la police Roboto Flex variable
- `assets/stickers/` : les visuels de la page

## En local

Ouvrir `index.html` dans un navigateur. Pour que l'API GitHub réponde, servir le
dossier plutôt que l'ouvrir en `file://` : `python3 -m http.server`.

## Style

Palette pop sur fond noir : rose `#ff3d8b`, citron `#d4ff3a`, ciel `#52d6ff`,
crème `#fff6e9`, texte noir sur les blocs clairs. Titres en Roboto Flex avec
`wght 900, wdth 125`, et titres étirés en `wght 850, wdth 34` avec `scaleY(1.42)`.
