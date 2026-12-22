---
title: Horizon - Design et navigation
tags: [horizon, design, HTML, CSS]
---
# Design et navigation

[[Horizon - Sommaire]]

## Direction artistique
- Nom : Horizon / L'horizon.
- Sujet : exploration spatiale.
- Style : sombre, cinématographique, futuriste.
- Fond actuel : `#000103`.
- Titres dorés : `#B28947` (choix actuel).
- Texte blanc.
- Titres : Orbitron ; texte courant : Montserrat.
- Image de Saturne en accueil, créée pour la maquette : [image originale](https://horizon-exploration-spatiale.arcticmulberry256.chatgpt.site/assets/saturn.png).

## Pages et menu
- index.html : accueil et aperçu d'Explorer.
- exploration.html : quatre sections, dans cet ordre : missions lunaires, fusées, télescopes spatiaux, planètes du système solaire.
- a-propos.html : auteur, BUT RT, objectif et sources.
- Éventuellement planetes.html en quatrième page.

Le futur menu « Explorer » sera un menu déroulant donnant accès à ces quatre sections. Un menu burger pourra être ajouté pour mobile. Un menu déroulant et un menu burger sont deux comportements différents.

## Ancres et liens

```html
<a href="#explorer">Explorer</a>
<section id="explorer">...</section>
<a href="exploration.html#missions">Les missions lunaires</a>
```

```css
html {
    scroll-behavior: smooth;
}
```

## Hero : image et fondus

```css
#accueil {
    background-image:
        linear-gradient(to right, #000103 0%, rgba(0,0,0,.6) 35%, transparent 75%),
        linear-gradient(to top, #000103 0%, transparent 30%),
        url("image/saturn.png");
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
    min-height: 80vh;
    padding: 0 50px;
    display: flex;
    flex-direction: column;
    justify-content: center;
}
```

Adapter le nom de fichier au véritable nom de l'image. Le premier dégradé aide à rendre le texte lisible, le second fond l'image dans la page. Sur mobile, revoir le cadrage et le padding.
