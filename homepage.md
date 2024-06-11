# Homepage

## Image Slider

### Data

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

### HTML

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

### Javascript 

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