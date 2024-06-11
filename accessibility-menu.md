# Accessibility Menu

## Font Scale

Met toegankelijkheid in het vizier en de doelgroep een zo'n prettig mogelijke ervaring te geven is er een font-scale functie gebouwd.
Dit is gedaan door middel van CSS. Wanneer de checkbox in het accessibility menu checked is wordt de custom property van de paragrafen met 1.5 vermenigvuldigd.

```css
/* if checkbox is checked */
html:has(#font-size:checked){
    --font-size-paragraph: calc(clamp(1rem, 2vw, 1.2rem) * 1.5);
}
```

<img width="300" alt="Accessibility menu met darkmode en font-scale functies" src="https://github.com/N13L5A97/BiebinBloei/assets/112495196/835f4a12-9837-4e69-a3f9-1fa2d88be954">
