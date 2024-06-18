De Weather API is afkomstig van weatherapi.com. Dit is een site dat real-time informatie weergeeft over het weer van een vooraf gespecificeerde locatie. Als locatie is de lengtegraad en breedtegraad van de locatie van Buurtcampus-Oost gespecificeerd. Voor de API is een token nodig, dat kan worden verkregen door een account aan te maken op de website. Er kan gebruik worden gemaakt van de gratis versie, waarmee 1 miljoen verzoeken per maand kunnen worden gestuurd naar de website. Mocht er meer nodig zijn, zijn er ook betaalde versies waarmee meer verzoeken kunnen worden verstuurd naar de website, maar de functionaliteit die wordt gebruikt in dit project komt voor in zowel de gratis als de betaalde versie.

## Waarom?
De Weather API wordt gebruikt om bepaalde thema's op de site te kunnen gebruiken. De reden hierachter is om de website een nog levendigere uitstraling te geven dan wat is bereikt met de seizoens thema's. De thema's die o.a. gebruikt worden zijn weersomstandigheden, zoals regen, wolken en mist. Maar er zijn ook seizoensgebonden thema's die zichtbaar zijn wanneer er een gespecificeerde weersomstandigheid plaats vind. Er is gekozen om de meest neutrale weersomstandigheid hiervoor te gebruiken, namelijk zonnig. Als het lente is, is er te zien dat de bloesem blaadjes naar beneden vallen en wanneer het herfst is zullen er herfstblaadjes naar beneden vallen, als het zonnig is.

## Opgehaalde data
A.d.h.v. een back-end script kunnen er verzoeken naar de API worden verstuurd op basis van een URL waarin de API-key, lengtegraad en breedtegraad in staan vermeld. Dit wordt gefetched en het resultaat is een data-object dat kan worden omgezet naar een JSON-object. Dit object ziet er als volgt uit:

```jsx
{
  location: {
    name: 'Amsterdam',
    region: 'North Holland',
    country: 'Netherlands',
    lat: 52.36,
    lon: 4.93,
    tz_id: 'Europe/Amsterdam',
    localtime_epoch: 1718711138,
    localtime: '2024-06-18 13:45'
  },
  current: {
    last_updated_epoch: 1718711100,
    last_updated: '2024-06-18 13:45',
    temp_c: 18.3,
    temp_f: 64.9,
    is_day: 1,
    condition: {
      text: 'Light rain',
      icon: '//cdn.weatherapi.com/weather/64x64/day/296.png',
      code: 1183
    },
    wind_mph: 6.9,
    wind_kph: 11.2,
    wind_degree: 80,
    wind_dir: 'E',
    pressure_mb: 1013,
    pressure_in: 29.91,
    precip_mm: 0.25,
    precip_in: 0.01,
    humidity: 73,
    cloud: 0,
    feelslike_c: 18.3,
    feelslike_f: 64.9,
    windchill_c: 19.7,
    windchill_f: 67.4,
    heatindex_c: 19.7,
    heatindex_f: 67.4,
    dewpoint_c: 11.7,
    dewpoint_f: 53,
    vis_km: 10,
    vis_miles: 6,
    uv: 4,
    gust_mph: 11.4,
    gust_kph: 18.4,
    air_quality: {
      co: 191.9,
      no2: 15.3,
      o3: 94.4,
      so2: 1.9,
      pm2_5: 3.4,
      pm10: 4.7,
      'us-epa-index': 1,
      'gb-defra-index': 1
    }
  }
}
```

Zoals te zien is, is er een hoop informatie dat gebruikt kan worden. Voor nu wordt nog alleen de code van het huidige weersomstandigheid, het percentage van de bewolking en de hoeveelheid neerslag direct gebruikt voor de thema's. Maar de UV-index, windsnelheid en temperatuur zouden ook nog op een één of andere manier verwerkt kunnen worden in de thema's. Zo kan de snelheid waarop de wolken over het scherm bewegen worden bepaald door de windsnelheid of kan een omlijning van plaatjes oplichten op basis van hoe hoog de UV-index is.

## Verwerken van de data
Om de data te kunnen gebruiken in de thema's is er een manier bedacht om het vanuit de back-end naar de front-end te krijgen. Hiervoor zijn CSS-root waardes gebruikt. Zo kan de hoeveelheid neerslag of het percentage van de bewolking als root-waarde meegestuurd worden naar de renderer, zodat deze in de CSS-stylesheet belandt. Vanuit de stylesheet kunnen deze waardes weer worden gebruikt in een andere CSS-stylesheet of client-side JavaScript scripts. De root waardes worden ingesteld door de waardes aan LiquidJS mee te geven, die vervolgens a.d.h.v. het volgende stuk code ervoor zorgt dat de gegenereerde HTML de variabele waardes bevat
```html
{% block head %}
  <style>
    :root {
        --amount: {{ amount }};
        --cloud: {{ cloud }}
    }
  </style>
{% endblock %}
```

De root waarde "--amount" wordt gebruikt voor de hoeveelheid neerslag en "--cloud" voor het percentage van de bewolking. "--amount" kan worden gebruikt a.d.h.v. het volgende stuk code in JavaScript:

```jsx
var style = getComputedStyle(document.body)
const druppels = style.getPropertyValue('--amount') * 15;
```
"--cloud" kan worden gebruikt a.d.h.v. het volgende stuk code in CSS:
```css
background-image: linear-gradient(to bottom, hsl(231, 1%, var(--cloud)) 50%, hsl(231, 1%, 21%) 70%);
```

## Inladen van de thema's
Het laden van de thema's wordt in de back-end gedaan a.d.h.v. een functie die in index.js wordt aangeroepen. Dit is een functie dat de code dat bij de huidige weersomstandigheid ophaalt en op basis daarvan een switch-case bevat waar er wordt gekeken naar de code. Als de code een match heeft, wordt er van het bijbehorende thema het path naar de bijbehorende CSS en JavaScript bestand als return value gezet. Hierdoor beschikt index.js over het path naar de bestanden die aan de client-side moeten worden ingeladen om het juiste thema te tonen. Bijvoorbeeld, als de code van de huidige weersomstandigheid 1003 (bewolkt) is, zal het bijbehorende CSS en JavaScript bestand met de bewolking worden meegestuurd naar de client.

Op één weersomstandigheid na is de werking precies hetzelfde. Voor een zonnige weersomstandigheid wordt eerst nog gekeken naar het huidige seizoen en op basis daarvan wordt een thema's ingeladen, zoals met de bloesemblaadjes en herfstblaadjes.