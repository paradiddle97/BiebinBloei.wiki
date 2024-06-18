# Accessibility Menu
Het accessibility menu is bedoeld om opties die te maken hebben met de toegankelijkheid van de website weer te geven. Hierin staan opties om dark mode aan te zetten, de grote van de letters te vergroten en een vertaal functie. Om de eerste twee opties in en uit te schakelen wordt er gebruik gemaakt van een checkbox, waarmee a.d.h.v. de CSS-functie ":has()" een bepaalde styling te veranderen.

## Dark Mode
De Dark Mode functionaliteit die momenteel geïmplementeerd is zorgt er alleen voor dat een donker thema wordt ingeschakeld. Met dit thema worden elementen met een donkere kleur op een lichte kleur (donkere tekst op een licht element) omgedraaid. Dit werkt door op de body de color-schemes "light" en "dark" te zetten, waarmee vervolgens op bepaalde elementen de background-color wordt veranderd naar "Canvas" en de tekstkleur wordt veranderd naar "CanvasTekst". Dit zijn color keywords die zijn gedefineerd door de "CSS Color Module Level 4". Canvas representeerd de "canvas area", wat de onderdelen zijn waarop content wordt getoond, zoals de achtergrond. CanvasText is simpel gezegd één van die onderdelen, wat bedoelt is voor de standaard tekst. De browser herkent deze keywords en past op basis van het keyword een bepaalde styling toe.

```css
body {
    color-scheme: light dark;
}

.darkMode {
    background-color: Canvas;
    color: CanvasText;
}

body:has(.accessibilityMenu div ul li:nth-of-type(1) label input[type=checkbox]:checked) {
    background-color: Canvas;
    color: CanvasText;
}

.accessibilityMenu:has(div ul li:nth-of-type(1) label input[type=checkbox]:checked) > * {
    background-color: Canvas;
    color: CanvasText;
}
```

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

## Vertaalfunctie
Om de website toegankelijker te maken voor laag-geletterden is een widget van Google ingebouwd waarmee de gehele website, exclusief uitgezonderde elementen, kan worden vertaald. De widget wordt ingeladen door het volgende in de header te zetten en door een client-side script te gebruiken.

```html
<script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>
```

google-translate.js
```jsx
function googleTranslateElementInit() {
    new google.translate.TranslateElement({
        pageLanguage: 'nl',
        includedLanguages: 'en,es,fr,de,zh,ja,nl,sp,pt,pl,tr,ko,zh,af,sq,lb,mk,lt,ln,it,ga,id,et,da,cs,no,,ro,ru.sv.uk',  // Add more languages as needed
        layout: google.translate.TranslateElement.InlineLayout.SIMPLE
    }, 'google_translate_element');
}
```

De widget doet alles uit zichzelf, waardoor er weinig tot geen aanpassingen nodig zijn om de widget te laten werken. De aanpassingen die mogelijk zijn, zijn de talen waarin de website vertaald kan worden en welke elementen niet vertaald mogen worden. Dit laatste kan worden ingesteld door op het element zelf de class "notranslate" toe te voegen.

Doordat de widget weinig aan te passen onderdelen bevat, is het lastig om de widget zelf te stylen. Het is mogelijk om met standaard CSS het menu-knopje te stylen, maar het menu van de widget kan niet met standaard CSS worden gestyled. Dit komt, omdat de menu van de widget als iframe wordt ingeladen, wat een apart stuk HTML is in de HTML code. Het apart stuk HTML bevat een stylesheet van de widget zelf en de elementen in dit stuk HTML kunnen niet worden beïnvloed door CSS dat niet in dit stuk HTML aanwezig is. Om toch de styling van het menu aan te passen, moet er in het aparte stuk HTML een stylesheet worden geïnjecteerd in de iframe. Dit wordt gedaan a.d.h.v. het volgende stuk code:

```jsx
window.addEventListener('load', function() {
    const observer = new MutationObserver(() => {
        const iframe = document.querySelector('body > iframe');
        if (iframe) {
            iframe.onload = function() {
                const iframeDoc = iframe.contentDocument || iframe.contentWindow.document;
                const style = iframeDoc.createElement('link');
                style.setAttribute('rel', 'stylesheet')
                style.setAttribute('href', './css/google-translate-dropdown.css')

                iframeDoc.head.appendChild(style);
            };

            if (iframe.contentDocument.readyState === 'complete') {
                iframe.onload();
            }
            observer.disconnect();
        }
    });
    observer.observe(document.body, { childList: true, subtree: true });
});
``` 

De werking van dit stuk code is vrij simpel. Er wordt gebruik gemaakt van de functie "MutationObserver()". Deze functie luistert naar mutaties in een gespecificeerd stuk code, wat in dit geval de iframe is in de body. Wanneer een iframe wordt toegevoegd aan de body, wordt de "MutationObserver()" getriggered en kan er iets worden uitgevoerd. Hetgeen dat zal worden uitgevoerd is het injecteren van een CSS-stylesheet in de iframe. Dit wordt gedaan door eerst het iframe op te halen, een link-element te genereren met daarin een HREF naar de stylesheet en het link-element als child toe te voegen aan de iframe. Als dit proces geslaagd is, zal de "MutationObserver" worden afgesloten, omdat er geen mutaties meer zullen plaats vinden als het iframe eenmaal beschikt over het geïnjecteerde stylesheet.

Het is van belang om zelf CSS toe te voegen aan het menu van de widget, omdat zo bijvoorbeeld het font kan worden aangepast naar het font dat op de website zelf gebruikt wordt of de maximale hoogte van het menu. 

```css
@font-face {
	font-family: 'Poppins Medium';
	src: url(../fonts/Poppins-Medium.ttf);
	type: truetype;
}

:root {
    --font-family-text: 'Poppins Medium', sans-serif;
}

.VIpgJd-ZVi9od-vH1Gmf-ibnC6b {
    overflow-y: scroll;
    position: relative;
    height: 400px !important;
}

.VIpgJd-ZVi9od-vH1Gmf {
    overflow-y: scroll;
    width: 400px !important;
    /* position: relative; */
    /* height: 400px; */
}

.VIpgJd-ZVi9od-vH1Gmf-ibnC6b div .text {
    font-family: var(--font-family-text);
}
```