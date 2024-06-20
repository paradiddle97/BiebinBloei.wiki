# HTML / CSS 

Voor het bouwen van de pagina's wordt er gebruik gemaakt van LiquidJS. LiquidJS is een template language dat volledig werkt op JavaScript. Hierin is het mogelijk om een layout, components en partials te bouwen en te herbruiken. Ook de CSS is samengevoegd in een globaal bestand zodat het overzichtelijk blijft en alles makkelijk aan te passen is. 

## Layout

In de layout folder zit één bestand, namelijk base.liquid. Dit is de standaard layout dat gebruikt wordt in de website. Hierin staat de head tag waarin de stylesheets worden geladen, de titel van de website, de titel van de pagina wanneer er naar een andere pagina wordt genavigeerd en een extra style element dat nodig is voor de seizoenen animaties. 

In de body tag wordt de header, footer en script partial geïmporteerd. Deze worden namelijk op alle pagina's hetzelfde en staan in een losse map om deze makkelijk aan te passen.  

In de main tag staat {% block content %}{% endblock %}. Dit geeft aan dat hier content in kan komen te staan. Dit block element wordt gebruikt om een plek te specificeren waar data uit een view-template in kan worden gezet.

```html
<html lang="nl-NL">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" href="/css/global.css">
        <link rel="stylesheet" href= {{ weatherCSS }}>
        <link rel="icon" type="image/x-icon" href="">
        
        <style>
            :root {
                --amount: {{ amount }}
                --cloud: {{ cloud }}
            }
        </style>

        <title> Bieb in Bloei 
            {% if pageTitle %}
            | {{ pageTitle }} 
            {% endif %}
        </title>
        {% block head %}{% endblock %}
    </head>

    <body class="scroll scroll-vertical">
        {% include "partials/header.liquid" %}
        <main>
        {% block content %}{% endblock %}
        </main>
        {% include  "partials/footer.liquid" %}
        {% include  "components/scripts.liquid" %}
    </body>
</html> 
```

## Partials
### Header

De header bestaat uit een logo die ook als link fungeert en daarnaast zijn ook nog alle andere links aan de andere kant van de header. Hieronder staan twee voorbeelden van hoe de header eruit ziet, gevolgd door de code dat voor de header is gebruikt. Bovenaan de website is de header nog transparant en wanneer de gebruiker naar beneden scrolled, krijgt de header een background-color. Dit, om de leesbaarheid van de links te garanderen. 

<img width="1785" alt="Scherm­afbeelding 2024-06-17 om 22 42 23" src="https://github.com/N13L5A97/BiebinBloei/assets/112852815/460e2a39-7ddd-4137-9e44-250e0956e750">
<img width="1786" alt="Scherm­afbeelding 2024-06-17 om 22 44 26" src="https://github.com/N13L5A97/BiebinBloei/assets/112852815/f5bd377e-c4f9-4977-a4dc-306aa4dcd5ce">

```html
  <header>
    <nav>
      <a class="logo" href="/">
        <img src="./images/logo.png" alt="logo">
      </a>
      <button id="hamburger" aria-label="Menu openen"> 
        <div class="cross"></div>
        <div id="middle">
          <div></div>
          <div></div>
        </div>
        <div class="cross"></div>
      </button>
      <ul>
        <li><a href="/stekjes">Stekjes</a></li>
        <li><a href="/zaden">Zaden</a></li>
        <li><a href="/geveltuin">Geveltuin</a></li>
        <li><a href="/partners">Partners</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
  </header>
```
#### Hamburger menu
Voor de responsiveness van de header wordt de navigatiebalk omgezet naar een hamburger menu wanneer het scherm te smal wordt. Bij een bepaalde breedte verwijdenen de links en komen deze terecht in een hamburger menu. Hiervoor is de navigatiebalk niet dubbel geschreven, maar wordt de positie van de links verplaatst naar de hamburger menu. Wanneer het scherm te smal wordt, komt er in de header een icoon te staan voor het hamburger menu. Wanneer er op dit icoon wordt gedrukt, wordt er een classlist op de navigatiebalk gezet, waardoor de links uit de navigatiebalk zichtbaar zijn in het hamburger menu.

```javascript
// Open/close hamburgermenu
document.addEventListener("DOMContentLoaded", function () {
    const menuButton = document.querySelector("header nav button");
    menuButton.addEventListener("click", menuOpenen);

    function menuOpenen() {
        const deHeader = document.querySelector("header");
        deHeader.classList.toggle("menuOpen");
    }

});
```
<img width="705" alt="Scherm­afbeelding 2024-06-17 om 22 45 28" src="https://github.com/N13L5A97/BiebinBloei/assets/112852815/e08216c9-db69-488a-af37-d62383de2948">

<img width="705" alt="Scherm­afbeelding 2024-06-17 om 22 45 39" src="https://github.com/N13L5A97/BiebinBloei/assets/112852815/8fc9556d-3ba2-45ee-b685-1c9a9b408072">

#### Hide on scroll
De header verwijdt wanneer er naar beneden wordt gescrolled. De reden hierachter is dat het de content op de website hierdoor zichtbaarder wordt. Mocht een bezoeker toch naar een andere pagina willen navigeren via de navigatiebalk, hoeft de gebruiker niet helemaal naar boven te scrollen. Wanneer er naar boven wordt gescrolled, zal de header weer in beeld komen en kan er gebruik worden gemaakt van de navigatiebalk.

```javascript
// Show/hide header on scroll
const isReduced = window.matchMedia(`(prefers-reduced-motion: reduce)`) === true || window.matchMedia(`(prefers-reduced-motion: reduce)`).matches === true;
let prevScrollPos = window.scrollY;
const minWidth = 768;

function handleScroll() {
    let currentScrollPos = window.scrollY;
    if (window.innerWidth >= minWidth) {
        if (prevScrollPos < currentScrollPos) {
            document.querySelector("header").style.top = "-6rem";
        } else {
            document.querySelector("header").style.top = "0";
        }
    }
    prevScrollPos = currentScrollPos;
}

if (isReduced === false) {
    window.onscroll = handleScroll;
    window.onresize = handleScroll;
}
```

### Footer
De footer is opgebouwd uit twee divs, waarvan het eerste div de tekstuele content bevat op basis van drie verschillende articles en het tweede div 

Hieronder zie je dat de footer is opgebouwd uit 3 articles met daarin data van de website. Deze wordt in de backend meegestuurd. Ook deze is op elke pagina hetzelfde en deze kunnen we dus importeren als een partial op elke webpagina.

```html
<footer>
  <div>
  <article>
    <h3>Adres</h3>
    <p class="notranslate">
      {{ footerData.adres.name }}
    </p>
    <p class="notranslate">
      {{ footerData.adres.street }}
    </p>
    <p class="notranslate">
      {{ footerData.adres.zip }} {{ footerData.adres.city }}
    </p>
  </article>
  <article>
    <h3>Samenwerken</h3>
    <p>
      {{ footerData.samenwerken }}
      <a class="notranslate" href="mailto:{{ footerData.contact.email }}" > {{ footerData.contact.email }}</a>.
    </p>
  </article>
  <article>
    <h3>Contact</h3>
    <p class="email notranslate">
      <a href="mailto:{{ footerData.contact.email }}"> {{ footerData.contact.email }} </a>
    </p>
    <p class="tel notranslate">
      <a href="tel:{{ footerData.contact.tel }}">{{ footerData.contact.tel }}</a>
    </p>
    <p>BTW {{ footerData.contact.btw }}</p>
  </article>
  </div>
  
  <div>
    Bieb in Bloei wordt mogelijk gemaakt door:
    {% include "components/oba.liquid"%}
    {% include "components/hva.liquid"%}
  </div>
</footer>
```

![footer](https://github.com/N13L5A97/BiebinBloei/assets/159013968/60ee93f0-2a60-45b9-b6aa-6a5d62656839)

## Components
### Button

De button is een link dat gestyled is als een button. De button is een onderdeel van de website dat redelijk vaak voor komt en elke button bevat hetzelfde design, maar niet dezelfde inhoud. Hierdoor is het handig om deze één keer te maken en de inhoud van de button dynamisch te maken door de inhoud a.d.h.v. Liquid in te laden.

```html
<a 
    href="{{ button.url }}" 
    class="button"
    aria-label="{{ button.aria }}"
>
    {{ button.text }}
    <svg width="20" height="21" viewBox="0 0 20 21" xmlns="http://www.w3.org/2000/svg">
        <path d="M17.5777 8.06697L4.84296 0.959223C2.84327 -0.15688 0.380859 1.28875 0.380859 3.57882V17.4712C0.380859 19.7354 2.79319 21.1835 4.79146 20.1189L17.5262 13.3342C19.622 12.2177 19.6512 9.22431 17.5777 8.06697Z"/>
    </svg>  
</a>
```

### Scripts

Voor de website worden verschillende scripts gebruikt die op elke pagina voor komen. In principe zou dit in één scripts kunnen, maar voor het overzicht en om ervoor te zorgen dat, als er in het script een fout ontstaat, niet heel het script ermee stopt, is dit opgesplitst in delen. Maar omdat dit veel scripts zijn geworden, kan dit de HTML-layout van base.liquid onoverzichtelijker en onnodig lang maken. Hierom is ervoor gekozen om alle scripts in een component te zetten.

```html
<script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>
<script type="text/javascript" src="/js/google-translate.js"></script>
<script type="text/javascript" src="/js/transparent-card.js"></script>
<script type="text/javascript" src="/js/image-slider.js"></script>
<script type="text/javascript" src="/js/header.js"></script>
<script type="text/javascript" src="/js/seasons.js"></script>
<script> window.sunStatus = "{{ is_sun_up }}"; </script>
<script type="text/javascript" src="/js/sun-moon-hover.js"></script>
<script type="text/javascript" src={{ weatherScript }}></script>
```

### Stekjes-card
Op de gehele website komen meerdere card voor met dezelfde design en styling. Hierdoor is het mogelijk om de card waar nodig is te hergebruiken. Om deze reden is dit tot een component omgezet.

```html
<article style="--background-image: url({{ stekje.image.src }})">
  <a class="link-block stek-item" href="{{ stekje.button.url }}" aria-label="{{ stekje.button.aria }}">
    <h4>{{ stekje.name }}</h4>
    <div class="button">
      <p>
        {{ stekje.button.text }}
      </p>
      <svg
        width="20"
        height="21"
        viewBox="0 0 20 21"
        xmlns="http://www.w3.org/2000/svg">
        <path d="M17.5777 8.06697L4.84296 0.959223C2.84327 -0.15688 0.380859 1.28875 0.380859 3.57882V17.4712C0.380859 19.7354 2.79319 21.1835 4.79146 20.1189L17.5262 13.3342C19.622 12.2177 19.6512 9.22431 17.5777 8.06697Z" />
      </svg>
    </div>
  </a>
</article>
```

### SVGs
Er zijn twee SVG's die op de pagina's zelf komen te staan i.p.v. als background image in de CSS. Om de algemene HTML zelf schoon te houden, is ervoor gekozen om elke SVG in een aparte component te zetten.

### Harry
Harry bestaat ook één SVG en is ook als aparte component neergezet.

## Global CSS

Om de CSS overzichtelijker te maken is ervoor gekozen om één globaal CSS-bestand te hebben waarin de verschillende losse onderdelen en fonts worden geïmporteerd en de waardes die op elke pagina hetzelfde moeten zijn staan gespecificeerd in global.css.


```css
@import 'header.css';
@import 'footer.css';
@import 'button.css';
@import 'card.css';
@import 'agenda.css';
@import 'scroll-bar.css';
@import 'google-translate-button.css';
@import 'buurtcampus.css';
@import 'transparent-card-test.css';
@import 'partners.css';
@import 'image-slider.css';
@import 'stekjes.css';
@import 'link-block.css';
@import 'hero.css';
@import 'page-transition.css';

/* import poppins black and medium */

@font-face {
	font-family: 'Poppins Medium';
	src: url(../fonts/Poppins-Medium.ttf);
	type: truetype;
}

@font-face {
	font-family: 'Poppins Black';
	src: url(../fonts/Poppins-Black.ttf);
	type: truetype;
}

@font-face {
	font-family: 'Poppins Bold';
	src: url(../fonts/Poppins-Bold.ttf);
	type: truetype;
}
```

Voor de terugkerende waardes worden variabelen gebruikt, zodat de styling van bepaalde elementen en onderdelen in één keer kunnen worden aangepast. Hierdoor hoeft dit niet voor elk element en onderdeel apart te worden aangepast.

```css
:root {
	--v-padding-small: 2rem;
	--v-padding-medium: 4rem;
	--v-padding-large: 10rem;

	--h-padding-small: 2rem;
	--h-padding-medium: 4rem;
	--h-padding-large: 10rem;

	--margin-small: 2rem;
	--margin-medium: 4rem;
	--margin-large: 6rem;

	--font-size-paragraph: clamp(1rem, 2vw, 1.2rem);
	--font-size-headings: clamp(3rem, 8vw ,8rem);

	--font-family-headings: 'Poppins Black', sans-serif;
	--font-family-alternative: 'Poppins Bold', sans-serif;
	--font-family-text: 'Poppins Medium', sans-serif;

	--primary-color: #3C593E;
	--secondary-color: #F9E9C2;
	--tertiary-color: #FF9A41;
	--quaternary-color: #491B02;

	--background-color: #fff;
	--leaf-image: url(../images/zomer-blad.svg);
	--leaf-pattern: url(../images/summer-pattern.svg);
}

.spring {
	--primary-color: #265010;
	--secondary-color: #F7FFC3;
	--tertiary-color: #D4EF31;
	--quaternary-color: #261E00;
	--leaf-image: url(../images/lente-blad.svg);
	--leaf-pattern: url(../images/spring-pattern.svg);
}

.summer {
	--primary-color: #2B4021;
	--secondary-color: #FFDEF0;
	--tertiary-color: #FA89B9;
	--quaternary-color: #1F000D;
	--leaf-image: url(../images/zomer-blad.svg);
	--leaf-pattern: url(../images/summer-pattern.svg);
}

.fall {
	--primary-color: #3C593E;
	--secondary-color: #F9E9C2;
	--tertiary-color: #FF8D06;
	--quaternary-color: #491B02;
	--leaf-image: url(../images/herfst-blad.svg);
	--leaf-pattern: url(../images/fall-pattern.svg);
}

.winter {
	--primary-color: #304849;
	--secondary-color: #E5EFFF;
	--tertiary-color: #A9A2F9;
	--quaternary-color: #03002B;
	--leaf-image: url(../images/winter-blad.svg);
	--leaf-pattern: url(../images/winter-pattern.svg);
}
```

Zoals is benoemd staat in global.css ook de styling van onderdelen en elementen die voor elke pagina van toepassing zijn. Dit gaat vooral om heading, kleuren, de main section en de body. Zo blijft de website consistent in het design.

```css
html{
	background-color: black;
}

* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
}

body {
	background-color: var(--background-color);
	font-family: var(--font-family-text);
	font-size: var(--font-size-paragraph);
	z-index: 1;
}

main {
	display: flex;
	flex-direction: column;
}

h1, h2, h3, h4, h5, h6{
	font-family: var(--font-family-headings);
	line-height: 1.1;
}

h1{
	font-size: var(--font-size-headings);
}

h2{
	font-size: calc(var(--font-size-headings) * 0.8);
	margin-bottom: .8em;
}

h2.smaller{
	font-size: calc(var(--font-size-headings) * 0.4);
}

h3{
	font-size: calc(var(--font-size-headings) * 0.3);
}

p{
	max-width: 75ch;
	margin: 1rem 0;
}

.email,
.tel {
		white-space: nowrap;
	}
```

