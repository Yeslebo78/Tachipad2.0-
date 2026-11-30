# Correction Anime-Sama – TachiPad

## Modifications

- One Piece utilise maintenant des chemins de scan d'édition distincts : `scan_noir-et-blanc/vf/` pour l'édition classique et `scan_couleur/vf/` pour l'édition couleur.
- Le `Referer` envoyé à Anime-Sama suit le chemin de l'édition sélectionnée.
- La lecture des métadonnées JSON accepte aussi les maps imbriquées, les tableaux de pages et les numéros de chapitre décimaux.
- Les métadonnées `title` et `max_chapter` ne sont plus interprétées comme des chapitres.
- Les variantes de titre One Piece sont essayées avant le nom générique.
- Protection ajoutée pour éviter une plage de pages invalide si le nombre de pages vaut zéro.

## Vérification

Le fichier Swift a passé une vérification syntaxique (`swiftc -frontend -parse`). La compilation iOS complète nécessite Xcode/macOS et doit être exécutée par GitHub Actions. L'accès réseau direct à Anime-Sama n'était pas disponible dans l'environnement de préparation : la réponse réelle de l'endpoint et la présence des chapitres doivent donc être confirmées après installation.
