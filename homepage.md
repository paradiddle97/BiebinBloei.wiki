# Homepage

De homepage van Bieb in Bloei bestaat uit een image slider, 3 card partials, een tekstje over de buurtcampus, agenda items en een partner sectie. Voor sommige elementen zijn partials gemaakt omdat deze vaker voorkomen over de website.

## Image Slider

<img width="576" alt="Scherm­afbeelding 2024-06-11 om 14 34 04" src="https://github.com/N13L5A97/BiebinBloei/assets/112495196/1e616a36-5898-449a-be7e-0e3076fd3ef0">


### Slider Data

De homepage van Bieb in Bloei heeft een image slider met een aantal afbeeldingen van planten. Deze worden oorspronkelijk opgehaald uit een database, om dit na te bootsen staat er in pageData.js een object voor deze data. Hierin staan de titel en de subtitel van de pagina en de images voor de image slider.

```javascript
export const sliderData = {
	title: "Samen Groen bij <br> de Buurtcampus ",
	subtitle: "<span>Ruilen</span><span>Leren</span><span>Inspireren</span>",
	sliderImages: [
		{
			src: "./images/image-slide-1.png",
		},
		{
			src: "./images/image-slide-2.png",
		},
		{
			src: "./images/image-slide-3.png",
		},
		{
			src: "./images/stekjes1.png",
		},
		{
			src: "./images/zaad1.png",
		},
	],
};
```

Net zoals footerData wordt dit in de index.js opgehaald en vanaf de backend naar de pagina gestuurd.

```javascript
import { sliderData, footerData } from './scripts/pageData.js'

app.get('/', async (req, res) => {
  return res.send(renderTemplate('views/index.liquid', { 
    sliderData,
    footerData
  }));
});
```

### Slider HTML

De image slider is een partial voor het geval deze hergebruikt moet worden op een andere pagina. Deze partial heeft een titel (h1), een subtitel (h2) en daarin de slider zelf. Als de data meer dan 1 url bevat wordt er voor iedere url een slide gemaakt en daarna nog een extra slide toegevoegd die het zelfde is als de eerste slide. Dit is om de image slider te kunnen laten loopen.

```html
<section class="image-slider-section">
  <h1>{{ sliderData.title }}</h1>
  <h2>{{ sliderData.subtitle }}</h2>
  <div class="image-slider" id="imageSlider">
    {% if sliderData.sliderImages.length > 1 %}
      {% for slide in sliderData.sliderImages %}
        <img class="slide" src="{{ slide.src }}" />
      {% endfor %}
      <img class="slide" src="{{ sliderData.sliderImages[0].src }}" />
    {% endif %}
  </div>
</section>
``` 

### Slider Javascript 

De image slider begint wanneer de pagina is geladen. dit script haalt het slider element op en stopt dit in de slider variabele. Alle losse slides staan in de slides variabele. Het totale aantal slides wordt berekend door slides.length. currentSlide en de translateX beginnen altijd op 0, dit is namelijk de eerste slide en die moet in het begin nog niet verplaatst zijn.

```javascript
document.addEventListener("DOMContentLoaded", function () {
	const slider = document.getElementById("imageSlider");
	const slides = slider.querySelectorAll(".slide");
	const totalSlides = slides.length;
	let currentSlide = 0;
	let translateX = 0;
```
SetInterval zorgt er voor dat deze functie iedere (in dit geval) 4500 milliseconden wordt uitgevoerd. Met currentSlide++ wordt de index verhoogd en wanneer dit het max aantal slides bereikt moet de transition-duration uit worden gezet om een seamless loop te maken. Hierin worden de currentSlide en translateX weer gereset. Daarna zorgt de setTimeout function er voor dat de javascript even de tijd heeft (10 milliseconden) om alles weer aan te zetten.

```javascript
	setInterval(() => {
		console.log("current slide:", currentSlide);
		//go to next slide
		currentSlide++;

		// if the current slide is equal to the total slides, go back to the first slide
		if (currentSlide === totalSlides) {
			slider.style.setProperty("transition-duration", "0s");
			translateX = 0;
			currentSlide = 0;

			setTimeout(() => {
				slider.style.setProperty("--translateX", translateX);

				setTimeout(() => {
					currentSlide++;
					translateX = (100 / totalSlides) * currentSlide;
					slider.style.setProperty("transition-duration", "1s");
					slider.style.setProperty("--translateX", translateX);
				}, 10);
			}, 10);
```
Wanneer de currentSlide nog niet zo hoog is als de maximale hoeveelheid aan slides zal elke 4 seconde een slide naar links uit het beeld verplaatsen met een transitie snelheid van 1 seconde. Hier wordt de translateX berekend door de volledige breedte van de container te delen door het aantal slides en deze te vermenigvuldigen met de currentSlide.

```javascript

			// if the current slide is greater or equal to 0, move to the next slide
		} else if (currentSlide < totalSlides) {
			let translateX = (100 / totalSlides) * currentSlide;
			slider.style.setProperty("transition-duration", "1s");
			slider.style.setProperty("--translateX", translateX);
		}
		//after how many seconds the slide should change 
	}, 4500);
});

```

## Cards
<img width="318" alt="3 kaarten onder elkaar met een tekstje aan de linker kant en een planten afbeelding aan de rechter kant" src="https://github.com/N13L5A97/BiebinBloei/assets/112495196/16080fe2-68fa-45ca-b3fc-0febf05bf487">

### Cards Data

Net als bij de image slider wordt de data voor de cards opgehaald uit een JSON format en via de index.js naar de pagina gestuurd.

```javascript
export const cardData = [
	{
		title: "Onze <br> Stekjes <br> Bieb",
		content:
			"<p>Bij Buurtcampus Oost kun je de stekjeskast bezoeken om stekjes te ruilen, je kunt ook op onze website inzien welke stekjes beschikbaar zijn. Dit is een geweldige manier voor plantenliefhebbers om met elkaar in contact te komen en planten te delen.</p><p>Het maakt het gemakkelijk om je favoriete stekjes te vinden en te ruilen met anderen in de buurt, zonder gedoe. Kom langs bij Buurtcampus Oost en ontmoet mede-plantenliefhebbers!</p>",
		image: {
			src: "../images/plant1.png",
			alt: "planten potjes",
		},
		button: {
			url: "/stekjes",
			text: "Bekijk de Bieb",
			aria: "Ga naar de stekjes bieb",
		},
	}
]
```

### Cards HTML

Omdat de cards hergebruikt worden is het een gemaakt als een partial. In deze partial zit ook een button component die ook vaker wordt hergebruikt. In de partial wordt alle data doorgegeven die uit de index.js komt. Omdat het button component niet alleen maar data vanuit card nodig heeft wordt de value card.button omgezet naar button zodat dit in het button component bruikbaar is. [Lees hier meer over het button component](https://github.com/N13L5A97/BiebinBloei/wiki/html-structuur#button).

```HTML
<section class="card" data="card">
  <article>
    <h2>
      {{ card.title }}
    </h2>
    {{ card.content }}
    {% include "./components/button.liquid"
      , button: card.button %}
  </article>
  <div 
    class="card-image-container" 
    style="--background-image: url('{{ card.image.src }}')"
  >
  </div>
</section>
```

In de index.liquid wordt er voor iedere card die in het data bestand staat een partial aangemaakt. Daar wordt de data ook naartoe gestuurd.

```HTML
 {% for card in cardData %}
    {% include "partials/card.liquid"
      , {card} %}
  {% endfor %}
```

### Card CSS

De card heeft een grid met 2 columns die precies even breed zijn. De hoogte van de card wordt bepaald door de tekst. Het blad in de achtergrond van de card wordt met een background-image ingevoegd. Deze is dynamisch en veranderd mee met de seizoenen.   

```css
.card{
    --sun-color: rgba(255, 232, 109, 0.8);
    --moon-color: rgba(199, 238, 255, 0.8);
    
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--h-padding-small);
    z-index: 1;
    
    height: min-content;
    max-width: clamp(30rem, 100%, 100rem);
    
    margin: var(--margin-small) 5rem;
    margin-top: calc(var(--margin-small) * -2);
    padding: var(--h-padding-small) var(--h-padding-small) var(--h-padding-medium);
    padding-left: var(--h-padding-large);
    
    align-self: center;
    
    border-radius: 5rem;
    box-shadow: rgba(0, 0, 0, .4) 0 -2px 10px;

    background-image: var(--leaf-image);
	background-repeat: no-repeat;
	background-attachment: fixed;
    background-blend-mode: soft-light;
    background-position: calc(var(--margin-small) + 1rem);
```

Voor de titel komt een cirkel. Deze is gemaakt met een before element en schaalt mee op basis van de font grootte.

```css 
    article{
        height: 100%;
        display: flex;
        flex-direction: column;
        justify-content: center;
    }

    h2 {
        position: relative;
        line-height: 1.1em;
        margin-bottom: .25em;

        &:before {
            content: "";
            position: absolute;
            top: .5em;
            left: calc(var(--h-padding-large) / -2);
            transform: translate(-50%, -50%);
            height: .25em;
            width: .25em;
            border-radius: 50%;
        }
    }

    p {
        margin-bottom: 1em;
        max-width: 75ch;
    }
```

Op de image-container hover state zit een box-shadow waarvan de kleur gebaseerd wordt op de stand van de zon en de positie wordt bepaald door de positie van de muis.

```css
    .card-image-container{
        --position-x: 0;
        --position-y: 0;

        background-image: var(--background-image);
        background-size: cover;
        background-position: center;
        border-radius: 3rem;
        transition: all .8s;

        &:hover{
            box-shadow: inset var(--box-shadow-color) var(--position-x) var(--position-y) 5rem;
        }
    }
}

svg {
    transition: 200ms;
}

.card {
    .button {
        transition: 200ms;

        &:hover {
            padding: .5rem 1.5rem;

            svg {
                transform: translateX(0.5rem);
            }
        }
    }
}
```

Iedere 3e card krijg een andere kleuren combinatie door de nth-of-type selector. Omdat de cards en de image-slider beide sections zijn strart het tellen vanaf 2 en niet vanaf 1. 

```css
.card:nth-of-type(3n + 2) {
    background-color: var(--secondary-color);
    color: var(--primary-color);

    h2:before {
        background-color: var(--tertiary-color);
    }

    .button {
        background-color: var(--primary-color);
        color: var(--secondary-color);

        &:focus {
            outline: 4px dashed var(--tertiary-color);
            outline-offset: 4px;
        }

        svg {
            fill: var(--secondary-color);
        }
    }
}

.card:nth-of-type(3n + 3) {
    background-color: var(--tertiary-color);
    color: var(--quaternary-color);

    h2:before {
        background-color: var(--secondary-color);
    }

    .button {
        background-color: var(--quaternary-color);
        color: var(--secondary-color);

        &:focus {
            outline: 4px dashed var(--secondary-color);
            outline-offset: 4px;
        }

        svg {
            fill: var(--secondary-color);
        }
    }
}

.card:nth-of-type(3n + 4) {
    background-color: var(--primary-color);
    color: var(--secondary-color);

    h2:before {
        background-color: var(--tertiary-color);
    }

    .button {
        background-color: var(--secondary-color);
        color: var(--quaternary-color);

        &:focus {
            outline: 4px dashed var(--secondary-color);
            outline-offset: 4px;
        }

        svg {
            fill: var(--quaternary-color);
        }
    }
}
```

## Agenda
Op de hoofdpagina is een sectie te vinden met daarin geplande bijeenkomsten, zoals workshops. Dit werkt als een sectie waarin doorheen te scrollen is, met per bijeenkomst de datum, onderwerp, eventuele prijs en een knop om naar de bijbehorende pagina te navigeren.

![agenda](https://github.com/N13L5A97/BiebinBloei/assets/159013968/67d5aec7-71e2-4b46-846f-70ee1f0977fb)

### Agenda - CSS


```css
.agenda {
    padding: var(--v-padding-large) var(--h-padding-large);
    background-color: var(--secondary-color);
    color: white;
    scroll-behavior: smooth;    

    h2 {
        color: var(--quaternary-color);
    }
}

.agenda-items {
    display: flex;
    gap: 2rem;
    width: 100%;
    overflow-x: scroll;
    padding-bottom: 1rem;
    list-style-type: none;
}

.agenda-card {
    transition: 200ms;
    transform-origin: bottom;
    filter: drop-shadow(0px 2px 4px rgba(0, 0, 0, 0.4));

    &:hover {
        transform: scale(0.98);
        filter: drop-shadow(0px 0px 0px rgba(0, 0, 0, 0));
    }
}

.link-block.events{
    grid-template-columns: 30rem;
    height: 20rem;
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
    border-radius: 17px;
    background-image: linear-gradient(180deg, rgb(27, 27, 27), transparent), var(--background-image);
    text-decoration: none;
    color: white;

    &:focus {
        outline: 4px dashed var(--quaternary-color);
        outline-offset: 4px;

    }
}

.link-block p {
    margin: 0;

}

.link-block.events p{

    &:nth-of-type(1) {
        grid-column: 1;
        grid-row: 1;
    }

    &:nth-of-type(2) {
        grid-column: 1;
        grid-row: 2;
    }

    &:nth-of-type(3) {
        grid-column: 1;
        grid-row: 3;
    }
}

.link-block .button {
    grid-column: 1;
    grid-row: 4;
    justify-self: end;
    align-self: flex-end;
    background-color: var(--tertiary-color);
    color: var(--quaternary-color);

    svg {
        fill: var(--quaternary-color);
    }
}
```

## Partners
Op de hoofdpagina is een sectie waarin de partners van Buurtcampus-Oost staan toegelicht. De partners hebben ook een logo die in de footer te vinden is i.p.v. in de sectie van de partners. 

![partners](https://github.com/N13L5A97/BiebinBloei/assets/159013968/acc48143-7bdb-4074-b766-87226b1e85eb)

### Partners - CSS
```css
.partners {
    padding: var(--v-padding-large) var(--h-padding-large);
    background-color: var(--primary-color);
    height: auto;
    justify-content: center;

    background-image: var(--leaf-pattern);
    background-repeat: repeat;
    background-size: 20%;
    background-blend-mode: soft-light;
    background-attachment: fixed;
}

.partners{
    color: white;
}

.partners > div {
    margin-top: var(--margin-small);
    display: flex;
    width: min-content;
    padding: 1rem;
    background-color: var(--tertiary-color);
    border-radius: 17px;
    gap: 1rem;
    align-items: center;
}

.partners > div svg {
    height: 5rem;
    fill: var(--quaternary-color);
}
```
