---
title: Horizon - Bases HTML CSS
tags: [horizon, HTML, CSS, revision]
---
# Les bases HTML et CSS

[[Horizon - Sommaire]]

## Squelette HTML
```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>L'horizon</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Orbitron&display=swap" rel="stylesheet">
</head>
<body>
    <header>...</header>
    <main>...</main>
    <footer>...</footer>
</body>
</html>
```

| Balise | Rôle |
|---|---|
| head | Configuration, titre de l'onglet, feuilles CSS |
| body | Contenu visible |
| header | En-tête |
| nav | Liens de navigation |
| main | Contenu principal |
| section | Section thématique |
| article | Contenu autonome |
| h1 à h6 | Hiérarchie des titres |
| p | Paragraphe |
| span | Partie de texte à personnaliser |
| a | Lien |
| img | Image, avec attribut alt |
| div | Conteneur générique |
| footer | Pied de page |

## Sélecteurs
- `.mission` : classe, réutilisable.
- `#accueil` : identifiant unique, sans espaces.
- `header p` : paragraphe descendant de header.
- `h1 span` : portion du titre.
- `button:hover + .des` : description immédiatement après le bouton survolé.

## Mise en forme
```css
body {
    margin: 0;
    font-family: Montserrat, sans-serif;
    background-color: #000103;
    color: white;
}
h1 {
    font-family: Orbitron, sans-serif;
    font-size: 60px;
}
h1 span {
    color: #B28947;
}
```

Pour espacer des paragraphes, utiliser plusieurs balises p et régler leur marge en CSS ; br est un retour à la ligne, pas un outil de mise en page.

## Erreurs rencontrées
- Liaison style.css oubliée : le CSS ne s'applique pas.
- Police Montserrat non importée.
- p1, p2, p3 n'existent pas : utiliser nav et a.
- Accolade } en trop avant .missions.
- max-width: px est invalide ; il faut une valeur.
- Les astérisques éventuels de mise en forme du chat ne doivent pas apparaître dans les fonctions CSS.
- href="#explorer" nécessite id="explorer", pas uniquement class="explorer".
- Éviter les identifiants comportant des espaces.
- Pour les images, vérifier notamment le nom apollo18.jpg utilisé pour Apollo 17.
