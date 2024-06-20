De techniek achter de page-transitions bestaat voornamelijk uit JavaScript, maar ook een deel CSS voor de animaties

## JavaScript
Het script dat de page-transition regelt staat in /src/js/page-transition.js. Er wordt voor elk aria element dat geen # in de HREF bevat een onclick functie ingeladen. Het is belangrijk dat een # wordt uitgezonderd van de page-transition, omdat er op enkele pagina's een HREF voorkomt dat wordt gebruikt om naar een bepaalde sectie te scrollen. Als de # niet wordt uitgezonderd, zal er een page-transition plaats vinden naar een niet-bestaande pagina.

Wanneer er op een aria element wordt geklikt dat een gebruiker ergens naar toe doorverwijst, zal het element met de afbeelding van het blaadje worden gepakt en wordt de class 'fade-out' toegevoegd. Doordat deze class wordt toegevoegd, wordt de bijbehorende animatie direct gestart en zal het blaadje vanuit het midden worden vergroot, om zo het hele scherm te vullen. Voor de page-transition is het belangrijk dat de gebruiker niet direct wordt doorgestuurd naar een andere pagina. Hiervoor is het belangrijk dat het element waarop is geklikt de "preventDefault()" functie krijgt. Dit zorgt ervoor dat het element (tijdelijk) de default functie verliest, oftewel, van een aria label dat een HREF bevat wordt het doorsturen van de bezoeker tijdelijk gestopt. 

De functie "setTimeout()" maakt het mogelijk om het script dingen te laten doen na een gespecificeerde tijd. Hierdoor kan de gestopte default functie worden hersteld en zal de bezoeker na 0.5 seconden worden doorgestuurd naar de bestemde pagina.

Ook is er een functie genaamd "resetAnimationState()", wat het doel heeft om de animatie dat is afgespeeld wanneer er naar een andere pagina is genavigeerd te resetten wanneer de bezoeker via de browser een pagina terug gaat. Zonder deze functie zal de animatie van de page-transition door de cache nog aan het einde zijn, wat het plaatje op scale 5 is. Door de functie wordt de fade-out animatie opnieuw afgespeeld, waardoor het blaadje niet meer zichtbaar is.

```jsx
// Function to handle page transitions
function handlePageTransitions() {
    let isReduced = false; // Assume a value or get it from somewhere
    if (isReduced != true) {
        let links = document.querySelectorAll('a');
        if (links) {
            links.forEach((link) => {
                if (!link.href.includes('#')) {
                    link.onclick = (e) => {
                        let bodyElement = document.querySelector('.transition-image');
                        e.preventDefault();
                        bodyElement.classList.add('fade-out');

                        setTimeout(function() {
                            let allFaded = true;

                            if (!bodyElement.classList.contains('fade-out')) {
                                allFaded = false;
                            }

                            if (allFaded) {
                                if (!e.srcElement.parentElement.href) {
                                    window.location = e.srcElement.href;
                                } else {
                                    window.location = e.srcElement.parentElement.href;
                                }
                            } else {
                                console.log('Something went wrong...', e.srcElement);
                            }
                        }, 500);
                    };
                }
            });
        }
    }
}

// Function to reset the animation state
function resetAnimationState() {
    let bodyElement = document.querySelector('.transition-image');
    if (bodyElement) {
        bodyElement.classList.remove('fade-out');
        bodyElement.style.transform = 'scale(1)'; // Reset scale if needed
    }
}

// Call the function to handle page transitions
handlePageTransitions();

// Reset animation state on page show (including back navigation)
window.addEventListener('pageshow', resetAnimationState);
```

## CSS
De CSS dat nodig is om de page-transition mogelijk te maken bestaat uit twee animaties en enkele styling om ervoor te zorgen dat de vergrote afbeelding van een blaadje niet buiten het scherm te zien is. Beide animaties zijn in principe hetzelfde, maar dan omgekeerd en de waarde dat veranderd is de scale van de afbeelding. Deze gaat met de fade-in van 0 naar 5 en met de fade-out van 5 naar 0. Deze getallen moeten worden gezien als 0% en 500%. De animaties duren 0.5 seconden, bescikken over een ease-in of ease-out en hebben beide de forwards richting. De reden dat er twee verschillende animaties zijn is, omdat het niet mogelijk is om één animatie voor de page-transition te gebruiken. Dit zorgt voor complicaties, waardoor de animatie alleen bij, of het openen van de pagina wordt afgespeeld, of wanneer er op een link is gedrukt wordt afgespeeld. 

```css
.fade-in {
    animation: fade-in .5s ease-in forwards;
}

@keyframes fade-in {
    0% {
        transform: translate(-50%, -50%)  scale(0);
    }

    100% {
        transform: translate(-50%, -50%)  scale(5);
    }
}

.fade-out {
    animation: fade-out .5s ease-out forwards;
}

@keyframes fade-out {
    0% {
        transform: translate(-50%, -50%)  scale(5);
    }

    100% {
        transform: translate(-50%, -50%)  scale(0);
    }
}

@media (prefers-reduced-motion) {
    .transition-image {
        display: none;
    }
}

.transition-container {
    width: 99vw;
    height: 100vh;
    overflow: hidden;
}

.transition-image {
    z-index: 10000;
    height: 130vh;
    overflow: hidden;
    top: 49vh;
    animation-direction: reverse;
    transform-origin: center;
    position: fixed;
    left: 50vw;
    transform: translate(-50%, -50%);
    rotate: 5deg;
}
```