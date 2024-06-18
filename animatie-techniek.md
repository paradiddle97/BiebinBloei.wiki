# De basis
De animaties hebben allemaal dezelfde basis qua code, en vanuit die basis zijn de unieke kenmerken per animatie tot stand gebracht.
De HTML bestaat voor elke animatie uit 1 body en 1 div. Deze body en div zijn de grootte van het hele scherm en worden op de home-pagina bovenaan de pagina weergegeven. Hieronder een voorbeeld van de code van de regenanimatie, omdat uit deze animatie alle andere animaties zijn ontstaan.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="./regen.css">
    <title>Document</title>
</head>
<body>
    <div class="regen"></div>
</body>
<script src="./regen.js"></script>
</html>
```

In de CSS wordt de body zo groot als het scherm gemaakt en de div zo groot als de body. In de CSS wordt er een class aangemaakt voor een div die nog niet bestaat. Deze div wordt in de Javascript aangemaakt en doorgegeven aan de div uit de html. en krijgt dan de styling die al gemaakt is in de CSS. Deze div krijgt ook een animatie toegewezen in CSS. Soms wordt die aangewezen in Javascript wanneer er meerdere animaties zijn die willekeurig gekozen moet worden.

```CSS
/* druppel regen */

.druppel {
    position: absolute;
    bottom: 100%;
    width: 1px;
    height: 50px;
    background: rgb(144, 144, 153);
    opacity: 0.5;
    animation: fall linear infinite;
}

/* vallen van de regen */

@keyframes fall {
    to {
        transform: translateY(100vh);
    }
}
```
In de Javascript wordt er een constante aangemaakt, die in dit geval bepaald wat de hoeveelheid regen is die nodig is. Deze constante is aan te passen in de weer API. Zo kan er voor gezorgd worden dat er weinig druppels te zien zijn wanneer het miezert en veel druppels te zien zijn wanneer het hard regent. Daarna wordt er voor de lengte van die constante voor elk nummer een div aangemaakt. Deze div krijgt dan de class, en dus de opmaak, uit de CSS. Daarna wordt de positie, de duur van de animatie, de animatie vertraging en de doorzichtigheid van het element willekeurig bepaald door een rekensom. Daarna wordt de div elke keer als de for-loop gedaan wordt aan de div in de html toegevoegd. 
```JS
document.addEventListener('DOMContentLoaded', () => {
    const regen = document.querySelector('.regen');
    const druppels = 100;

    for (let i = 0; i < druppels; i++) {
        //maak een nieuw div element voor elke druppel
        const drop = document.createElement('div');
        
        drop.classList.add('druppel');

        // willekeurige positie, animatie duratie, de delay en de opacity
        drop.style.left = `${Math.random() * 100}vw`;
        drop.style.animationDuration = `${Math.random() * 0.1 + 1}s`;
        drop.style.animationDelay = `${Math.random() * 1}s`;
        drop.style.opacity = `${Math.random() * 1}`;

        //voeg de regendruppel toe aan de regencontainer
        regen.appendChild(drop);
    }
});
```
# Uitleg andere animaties
## sneeuw
De sneeuw animatie is hetzelfde als de regen, alleen is de styling van elk vlokje net anders. Ook is het tempo veel lager dan bij de regen. Dat wordt in de Javascript bepaald. 
```CSS
.vlok {
    position: absolute;
    bottom: 100%;
    width: 10px;
    height: 10px;
    background: white;
    border-radius: 50%;
    opacity: 0.5;
    animation: fall linear infinite;
}
```
```Javascript
vlok.style.left = `${Math.random() * 100}vw`;
vlok.style.animationDuration = `${Math.random() *  5 + 2}s`;
vlok.style.animationDelay = `${Math.random() * 3}s`;
vlok.style.opacity = `${Math.random() * 1}`;
```
## hagel
```CSS
```
## mist & wolken
```html
```
```CSS
```
```js
```
##bloesem & Herfst blaadjes
```CSS
```
```js
```

