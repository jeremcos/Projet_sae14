---
title: Horizon - Flexbox et images responsive
tags: [horizon, CSS, flexbox, responsive]
---
# Flexbox et images responsive

[[Horizon - Sommaire]]

## Navigation
```css
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 50px;
    border-bottom: 1px solid #303540;
}
nav {
    display: flex;
    gap: 30px;
}
nav a {
    color: white;
    text-decoration: none;
    transition: color .3s;
}
nav a:hover { color: gold; }
```

## Cartes Apollo
Structure : un parent .missions contenant trois enfants .mission. Le titre reste hors du conteneur Flexbox.

```html
<div class="missions">
    <div class="mission" id="apollo8">
        <img class="image-mission" src="image/explorer/apollo8.webp" alt="Apollo 8">
        <p>Apollo 8</p>
    </div>
    <!-- Répéter pour Apollo 11 et 17 -->
</div>
```

```css
.missions {
    display: flex;
    flex-direction: row;
    justify-content: center;
    gap: 20px;
    padding: 20px;
}
.mission {
    flex: 1 1 0;
    min-width: 0;
    max-width: 450px;
}
.image-mission {
    display: block;
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: cover;
    border-radius: 10px;
}
@media (max-width: 700px) {
    .missions {
        flex-wrap: wrap;
    }
    .mission {
        flex: 1 1 220px;
        min-width: min(220px, 100%);
    }
}
```

Sur grand écran, les cartes ont la même largeur et un maximum de 450px. Sur petit écran, elles peuvent passer à la ligne. Les images conservent leur ratio et sont recadrées sans déformation.

## Propriétés essentielles
| Propriété | Effet |
|---|---|
| display: flex | Active Flexbox sur le parent |
| flex-direction: row | Axe horizontal |
| flex: 1 | Partage l'espace |
| min-width / max-width | Limites de taille |
| flex-wrap | Autorise ou non les retours à la ligne |
| gap | Espacement |
| aspect-ratio | Proportions |
| object-fit: cover | Recadrage |

CSS Grid est également possible : display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px.

> [!tip] Débogage
> Vérifier les classes, les accolades, la liaison CSS et les règles appliquées dans l'inspecteur. Recharger avec Ctrl+F5.
