---
title: Horizon - Animations et interactions
tags: [horizon, CSS, animations, accessibilite]
---
# Animations et interactions

[[Horizon - Sommaire]]

## La transition du bouton Learn More
Actuellement : bouton animé repris d'Uiverse, crédit cssbuttons-io conservé. Chaque bouton est suivi d'un paragraphe de classe des.

```css
.des {
    opacity: 0;
    transition: opacity .5s ease;
}
button:hover + .des,
button:focus + .des {
    opacity: 1;
}
```

La transition indique la propriété, la durée, la courbe de vitesse et éventuellement le délai : transition: opacity .5s ease 0s. La valeur d'opacité se définit séparément (0 à 1). Placer transition sur l'état normal pour animer aussi la disparition.

Alternative pour garder le texte visible lorsqu'on passe de la souris du bouton vers le texte :

```css
.mission:hover .des,
.mission:focus-within .des {
    opacity: 1;
}
```

> [!warning] Limites
> opacity: 0 laisse le texte occuper de la place. Le survol seul ne convient pas aux écrans tactiles. Pour la version finale, privilégier une interaction activable au clavier et au clic.

## Alternative conseillée : details et summary
```html
<details class="mission">
    <summary>En savoir plus sur Apollo 8</summary>
    <p>La description de la mission.</p>
</details>
```

Le contenu s'ouvre au clic et se ferme au clic suivant, sans JavaScript. Le bouton Learn More actuel n'a pas d'action au clic ; le transformer en summary stylé est une piste pour la suite.

## Autres animations
```css
.image-mission {
    transition: transform .3s ease;
}
.image-mission:hover {
    transform: scale(1.05);
}
@keyframes apparition {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}
#accueil h1 {
    animation: apparition .8s ease both;
}
@media (prefers-reduced-motion: reduce) {
    html { scroll-behavior: auto; }
    *, *::before, *::after {
        animation-duration: .01ms !important;
        transition-duration: .01ms !important;
    }
}
```

## Points à surveiller
- L'état de focus doit rester visible (ne pas supprimer outline sans remplacement).
- Les textes du bouton doivent avoir un contraste suffisant.
- Le texte « En savoir plus » est cohérent avec une page en français.
- Le script sessionStorage de restauration du défilement n'est pas nécessaire à l'objectif HTML/CSS ; il peut gêner les ancres au chargement.
