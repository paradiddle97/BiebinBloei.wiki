# Stekjes Pagina

Voor de stekjes pagina is er een nieuwe route aangemaakt. Hier word de juiste data uit het data bestand gehaald en meegestuurd naar de pagina.
Ook wordt de titel van de pagina uit de url gehaald de slash verwijderd en meegestuurd.

```js
app.get('/stekjes', async (req, res) => {
  // send title to the template
  const pageTitle = req.url.slice(1);
  console.log(pageTitle)

  return res.send(renderTemplate('views/stekjes.liquid', { 
    pageTitle,
    sliderData,
    stekjesData,
    stekjesKastInfo,
    footerData,
  }));
});
```

## Stekjes Data

De stekjes data is als volgt opgebouwd. Met toegankelijkheid in gedachten is er ook een aria-label toegevoegd om de knop duidelijker te maken voor screenreaders.

```js
export const stekjesData = [
	{
		name: "Monstera",
		image: "../images/monstera.png",
		button: {
			url: "/stekjes/monstera",
			text: "Bekijk stekje",
			aria: "Bekijk monstera stekje",
		},
	},
]
```

 ## Stekjes Cards

De cards voor de stekjes zijn allemaal duplicaten van hetzelfde element, daarom zijn er voor deze cards components gebouwd. De cards zijn een link block omdat niet alleen de knop klikbaar moet zijn maar het hele element. Deze worden grotendeels op dezelfde manier gestyled als de agenda items. In het component zit ook nog een button component en net als bij de homepage cards wordt de stekje.button data omgezet naar button zodat dit bruikbaar is in het button component.

```html
<article style="--background-image: url({{ stekje.image }})">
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

In de stekjes pagina wordt er voor iedere plant die in het data bestand staat een eigen card aangemaakt met de juiste data.

```html
 <section class="stekjes-section">
    <h2>Stekjes Ruilen</h2>
    <div class="stekjes">
    {% for stekje in stekjesData %}
      {% include "components/stekjes-card.liquid"
        , {stekje} %}
    {% endfor %}
    </div>
  </section>
```
De stekjes worden in een grid geplaatst. Daarin mogen de stekjes iets groeien en iets krimpen en als dat niet past verspringen ze naar de volgende regel. Het enige verschil tussen de agenda items en de stekjes items is dat er minder content in staat en dat ze een grotere hoogte hebben dan breedte. 

```css
.stekjes-section{
    padding: 3rem;
}

.stekjes{
    display: grid;
    gap: 3rem;
    padding-bottom: var(--v-padding-large);
    grid-template-columns: repeat(auto-fit, minmax(min(13em, 100%), 1fr));
}

.link-block.stek-item{
    height: 60vh;
    grid-template-columns: 1fr;
}
```