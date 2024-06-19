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
In de Javascript wordt er een variabele aangemaakt, met als waarde een getal naar keuze, die in dit geval bepaald wat de hoeveelheid regendruppels gaat zijn. Deze constante is aan te passen in de weer API. Zo kan er voor gezorgd worden dat er weinig druppels te zien zijn wanneer het miezert en veel druppels te zien zijn wanneer het hard regent. Als dat getal in de variabele 10 is, dan worden er 10 divjes aangemaakt. In de code die ik gebruikt heb voor de regenanimatie heb ik dit getal op 100 gezet en worden er dus 100 regendruppels aangemaakt. Deze div krijgt dan de class, en dus de opmaak, uit de CSS. Daarna wordt de positie, de duur van de animatie, de animatie vertraging en de doorzichtigheid van het element willekeurig bepaald door een rekensom. Daarna wordt de div elke keer als de for-loop gedaan wordt aan de div in de html toegevoegd. 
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
## Sneeuw
De sneeuw animatie is hetzelfde als de regen, alleen is de styling van elk vlokje net anders. Ook is het tempo veel lager dan bij de regen. Dit wordt in Javascript bepaald. 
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
## Hagel
De hagel animatie is kleiner dan de sneeuw, gaat vrij snel naar beneden en de animatie is zodanig aangepast dat de hagel nog een stukje na stuitert. Ook hier worden de willekeurige attributen bepaald door Javascript. 
```CSS
.druppelHagel {
    position: absolute;
    bottom: 100%;
    width: 5px;
    height: 5px;
    background: white;
    opacity: 0.5;
    animation: bounces cubic-bezier(.5,.56,.97,.58) infinite;
    transform: rotate(20deg);
}

/* vallen van de hagel */

@keyframes bounces {
    0%{
        transform: translateY(0vh) translateX(0em) rotate(20deg);
    }
    50%{
        transform: translateY(100vh) translateX(-10em) rotate(20deg);
    }
    70%{
        transform: translateY(80vh) translateX(-20em) rotate(-60deg);
    }
    90%{
        transform: translateY(100vh) translateX(-30em) rotate(-60deg);
    }
    95%{
        transform: translateY(95vh) translateX(-35em) rotate(-80deg);
    }
    100%{
        transform: translateY(100vh) translateX(-40em) rotate(-80deg);
    }
}
```
## Mist & wolken
Voor de mist en wolken animatie is een SVG filter aan de html toegevoegd om het effect te kunnen creëren die nodig is om een realistische wolk te maken.
```html
<body>
    <svg xmlns="http://www.w3.org/2000/svg" version="1.1">
      <defs>
        <filter id="blurFilter">
          <feGaussianBlur in="SourceGraphic" stdDeviation="5" result="blur" />
          <feColorMatrix
            in="blur"
            mode="matrix"
            values="1 0 0 0 0 0 1 0 0 0 0 0 1 0 0 0 0 0 19 -9"
            result="goo"
          />
          <feComposite in="SourceGraphic" in2="goo" operator="atop" />
        </filter>
      </defs>
    </svg>
    <div class="mist"></div>
  </body>
```
De filter wordt in CSS aangebracht aan de div die niet met Javascript wordt aangemaakt, maar die al in de html staat. De div die wél wordt aangemaakt in Javascript heeft een clip-path om de vorm van een wolk na te bootsen, dankzij het SVG filter wordt de vorm realistisch gemaakt. De wolken worden op dezelfde manier gemaakt. Alleen is de positie, de grootte en de vervaging anders.
```CSS
.dampje {
    position: absolute;
    width: 50em;
    height: 5em;
     background: linear-gradient(to bottom, white 50%, lightblue 70% 100%);
    clip-path: polygon(84% 23%, 80% 8%, 63% 6%, 53% 16%, 
                       46% 10%, 38% 17%, 33% 6%, 6% 12%, 
                       4% 30%, 12% 34%, 17% 46%, 10% 50%, 
                       10% 61%, 26% 64%, 34% 77%, 53% 82%, 
                       72% 71%, 70% 56%, 80% 48%, 93% 48%, 
                       95% 38%, 90% 22%);
}
```
Mist heeft drie verschillende animaties. Elke wolk of mistwolk heeft telkens twee animaties. Óf ze gaan van links naar rechts, óf ze gaan van rechts naar links, daarnaast hebben ze allemaal een animatie waarin ze langzaam tevoorschijn komen en weer vervagen. Deze animaties worden in Javascript aan de wolken toegevoegd.
```js
for (let i = 0; i < mistDampen; i++) {
        //maak een nieuw div element voor elke mistwolk
        const dampje = document.createElement('div');
        // geef class aan elk div element
        dampje.classList.add('dampje');

        // laat verschillende wolken verschillende kanten op gaan
        if (i % 2 !== 0) {
            dampje.style.animation = 'left linear infinite, verschijnen linear infinite';
        }
        else {
            dampje.style.animation = 'right linear infinite, verschijnen linear infinite';
        }
        
        // willekeurige positie, animatie duratie, delay en opacity
        dampje.style.left = `${Math.random() * 100}vw`;
        dampje.style.animationDuration = `${Math.random() *  6 + 25}s`;
        dampje.style.animationDelay = `${Math.random() * -10}s`;
        dampje.style.height = `${Math.random() * 10 + 10}em`;
        dampje.style.bottom = `${Math.random() * 20}%`

        //voeg de mistwolk toe aan de mistcontainer
        mist.appendChild(dampje);
    }
```
## Bloesem & herfstblaadjes
De bloesem en de herfstblaadjes worden hetzelfde gemaakt. Het enige verschil is de vorm van het blaadje en de kleur. Er zijn twee animaties voor de blaadjes. Wanneer de blaadjes een bepaalde snelheid hebben die té hoog is om de blaadjes natuurlijk te laten vallen met de originele animatie, dan wordt er met Javascript een andere animatie aan de blaadjes gegeven. 
```CSS
.blaadje {
    --randomRotation: 0;
    position: absolute;
    bottom: 100%;
    width: 30px;
    height: 20px;
    background-image: var(--bladKleur);
    clip-path: var(--bladVorm);
    border-radius: 50%;
    opacity: 0.5;
    animation: dwarrelen ease-in-out infinite;
}

/* vallen van de bloesem */

@keyframes dwarrelen {
    0%{
        transform: translateY(0vh) translateX(2em) rotateX(0turn) var(--randomRotation);
        animation-timing-function: var(--timingFunction);
    }
    10%{
        transform: translateY(10vh) translateX(-2em) rotateX(1turn) var(--randomRotation);
        animation-timing-function: var(--timingFunction);
    }
    20%{
        transform: translateY(20vh) translateX(2em) var(--randomRotation);
        animation-timing-function: var(--timingFunction);
    }
    30%{
        transform: translateY(30vh) translateX(-2em);
        animation-timing-function: var(--timingFunction) var(--randomRotation);
    }
    40%{
        transform: translateY(40vh) translateX(2em) rotateX(1turn) var(--randomRotation);
        animation-timing-function: var(--timingFunction);
    }
    50%{
        transform: translateY(50vh) translateX(-2em) rotateX(3turn);
        animation-timing-function: var(--timingFunction);
    }
    60%{
        transform: translateY(60vh) translateX(2em) var(--randomRotation);
        animation-timing-function: var(--timingFunction);
    }
    70%{
        transform: translateY(70vh) translateX(-2em) rotateX(2turn);
        animation-timing-function: var(--timingFunction);
    }
    80%{
        transform: translateY(80vh) translateX(2em) rotateX(2turn) var(--randomRotation);
        animation-timing-function: var(--timingFunction);
    }
    90%{
        transform: translateY(90vh) translateX(-2em);
        animation-timing-function: var(--timingFunction);
    }
    100%{
        transform: translateY(100vh) translateX(2em) rotateX(4turn) var(--randomRotation);
        animation-timing-function: var(--timingFunction);
    }
}

@keyframes dwarrelRecht{
    0%{
        transform: translateY(0vh) translateX(2em) rotateX(0turn);
        animation-timing-function: var(--timingFunction);
    }
    100%{
        transform: translateY(100vh) translateX(-2em) rotateX(4turn);
    }
}
```
In Javasctipt wordt er met een if statement bepaald welke animatie er gegeven wordt aan de vallende blaadjes. Het willekeurig rond draaien van de blaadjes is bepaald doormiddel van een custom property. Deze wordt ook met Javascript gegeven aan de blaadjes, omdat hij dan gebruikt kan worden in de animatie. 
```js
for (let i = 0; i < bloesemBlaadjes; i++) {
        //maak een nieuw div element voor elk blaadje
        const blaadje = document.createElement('div');
        // maak een duration variabele aan zodat ik een if statement kan maken op basis van de duration
        const duration = Math.floor(Math.random() * 15 + 3);
        // maak een randomDegree variabele aan om dit toe te kunnen voegen aan een property
        const randomDegree = Math.floor(Math.random() * 361);
        
        blaadje.classList.add('blaadje');

        // willekeurige positie, animatie duratie, de delay en opacity
        blaadje.style.left = `${Math.random() * 100}vw`;
        blaadje.style.animationDuration = `${duration}s`;
        blaadje.style.animationDelay = `${Math.random() * 3}s`;
        blaadje.style.opacity = `${Math.random() * 1}`;

        // zet de --randomRotation property in de css
        blaadje.style.setProperty('--randomRotation', `rotate(${randomDegree}deg)`);

        // if statement zodat snellere blaadjes een andere animatie krijgen dan langzame blaajdes
        if (duration < 7) {
            blaadje.style.animationName = 'dwarrelRecht';
          } else {
            blaadje.style.animationName = 'dwarrelen';
          }
        
        //voeg de regendruppel toe aan de regencontainer
        bloesem.appendChild(blaadje);
    }
```

# Implementatie v/d animaties
Voor de implementatie van de animaties op de website is een kleine aanpassing gedaan aan het CSS-bestand en JavaScript script voor elke animatie. Er wordt namelijk geen gebruik meer gemaakt van het aparte HTML bestand en is er geen vaste DIV meer waar de elementen voor de animatie aan worden toegevoegd. Hierdoor is er in het JavaScript script het volgende stuk code worden toegevoegd:

```jsx
const body = document.querySelector('body'); // regen div pakken
const regen = document.createElement('div')
regen.classList.add('regen')

...
rest van het script.
...

body.appendChild(regen)

```

Ook in de CSS-stylesheet zijn er aanpassingen geweest. Zo wordt de styling op de body weggehaald en wordt er volgende styling op de class gezet van de bijbehorende animatie:

```css
position: absolute;
top: 0%;
left: -5%;
width: 140vw;
height: 100vh;
z-index: 1000;
pointer-events: none;
```
