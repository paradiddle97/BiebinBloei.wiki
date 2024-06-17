# HTML / CSS 

Voor het bouwen van de pagina's gebruiken we liquid.js. Hierin kun je een layout, components en partials bouwen en deze hergebruiken. Ook de css hebben we samengevoegd in een globaal bestand zodat het overzichtelijk blijft en alles makkelijk aan te passen is. 

## Layout

In de layout folder zit 1 bestand met base.liquid. Dit is de standaard layout die we gebruiken in onze website. Hierin staat de head tag waarin de stylesheets worden geladen, de titel van de website en de titel van de pagina wanneer je naar een andere pagina gaat en een extra style element die we nodig hebben voor de seizoenen animaties. 

In de body tag importeren we de header, footer en script partial. Deze worden namelijk op alle pagina's het zelfde en staan in een losse map om deze makkelijk aan te passen.  

In de main tag zie je {% block content %}{% endblock %} staan. Dit geeft aan dat hier content in kan komen te staan. Later gaan we hierin content toevoegen per specifieke pagina.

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

Partials zijn grote onderdelen die vaker terug komen op de website. Door er een partial van te maken hoef je er dus maar 1 te maken en vervolgens alleen maar te importeren waar je hem nodig hebt.

### Header

De header bestaat uit een logo die ook als link fungeert en daarnaast zijn ook nog alle andere links aan de andere kant van de header. Eigenlijk een doorsnee header die je normaal ook ziet. Hieronder zie je hoe de header is opgebouwd in code. In het begin van de site is de header nog transparant aangezien dat mooier is naar mate de gebruiker naar beneden scrolt krijgt de header een background-color dit om de leesbaarheid van de links te garanderen. 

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
*Hamburger menu*
Deze header heeft daarbij nog meerdere functies. Een daarvan is ook heel gebruikelijk en is bedoeld voor de responsiveness van de website. Dat is namelijk dat bij een bepaalde breedte de links verdwijnen en terecht komen in een Hamburger menu.

Hoe dit in zijn werking gaat is als volgt. In de header zit een nav met daarin een lijst van linkjes. Wanneer het scherm een bepaalde breedte heeft wordt de nav buiten het scherm verplaats. Aangezien er ook styling op de header staat blijft er dus een balk staan. Ook komt er tegelijkertijd een button tevoorschijn, het hamburger icoontje. Als er op het hamburger icoontje wordt gedrukt wordt er een classlist op de nav gezet waardoor deze weer in beeld verschijnt. 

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

*Hide on scroll*
Ook hebben wij bedacht dat wanneer de gebruiker naar beneden scrolt de header uit beeld verdwijnt. Als iemand toch bezig is om de site te bekijken heeft de gebruiker niet perse direct de navigatie nodig. Zo heeft de gebruiker de volledige hoogte van het scherm om de site te bekijken. Wanneer de gebruiker weer naar boven scrolt komt de header weer in beeld.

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

Hieronder zie je dat de footer is opgebouwd uit 3 articles met daarin data van de website. Deze wordt in de backend meegestuurd. Ook deze is op elke pagina hetzelfde en deze kunnen we dus importeren als een partial op elke webpagina.

```html
<footer>
  <article>
    <h3>Adres</h3>
    <p>
      {{ footerData.adres.name }}
    </p>
    <p>
      {{ footerData.adres.street }}
    </p>
    <p>
      {{ footerData.adres.zip }} {{ footerData.adres.city }}
    </p>
  </article>
  <article>
    <h3>Samenwerken</h3>
    <p>
      {{ footerData.samenwerken }}
      <a href="mailto:{{ footerData.contact.email }}" > {{ footerData.contact.email }}</a>.
    </p>
  </article>
  <article>
    <h3>Contact</h3>
    <p class="email">
      📮
      <a href="mailto:{{ footerData.contact.email }}"> {{ footerData.contact.email }} </a>
    </p>
    <p class="tel">
      ☎️
      <a href="tel:{{ footerData.contact.tel }}">{{ footerData.contact.tel }}</a>
    </p>
    <p>BTW {{ footerData.contact.btw }}</p>
  </article>
</footer>
```
<img width="1207" alt="footer section van Bieb in Bloei met adresgegevens, contact gegevens en een stukje tekst over samenwerken" src="https://github.com/N13L5A97/BiebinBloei/assets/112495196/376c168c-1ae2-4da7-b474-c781215946f0">

## Components

Components kun je zien als kleine partials. Het zijn kleine onderdelen die ook vaker voor kunnen komen.

### Button

Een component die vaak voor komt op een website is een button. Het is handiger om deze maar 1 keer te maken en vervolgens de juiste data mee te laten sturen. Deze kan vervolgens hergebruikt worden in de hele website. In het geval voor Bieb in Bloei is het een link die gestyled is als een button, hierin wordt via de backend de juiste data naartoe gestuurd.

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

Scripts in de front-end kunnen voor chaos zorgen in de layout. Daarom is het handig om dit in een component te zetten. Deze kunnen vervolgens in de layout worden geïmporteerd. 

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
## Global CSS

Om de chaos te beperken is het handig om een global css te hebben om alle globale styling in te zetten en css van andere componenten en partials in te importeren. Dit is makkelijk als er losse onderdelen aangepast moeten worden. Die kunnen op deze manier makkelijk terug gevonden worden. Bovenin worden alle losse bestanden geïmporteerd en daaronder de fonts.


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

Het is handig om variabelen te gebruiken voor terugkerende waardes, zo kunnen deze makkelijk op een overzichtelijke plek worden aangepast. 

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

In het global.css wordt voornamelijk styling geplaatst die voor elke pagina van toepassing is. In dit geval  gaat dat vooral om headings, kleuren, de main section en de body. Zo blijft een website consistent in zijn design.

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

