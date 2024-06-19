# Opzetten van de App (website)
## Installatie

Voor het opzetten van de nodeserver moet het volgende commando worden uitgevoerd:
```sh
npm install
```

Door dit commando uit te voeren worden alle benodigde/vereiste packages voor de nodeserver geïnstalleerd. De packages die worden geïnstalleerd staan gespecificeerd in packages.json en worden geïnstalleerd in de folder node_modules. Hieronder is een lijst te vinden met alle packages die geïnstalleerd worden:
- @tinyhttp/dotenv
    - dotenv wordt gebruikt om .env bestanden in te kunnen laden. Dit soort bestanden worden gebruikt om waardes, zoals wachtwoorden of API-keys, te kunnen opslaan zonder dat deze zichtbaar zijn in bijvoorbeeld de GitHub repository.
- @tinyhttp/app
    - Deze package
- @tinyhttp/logger
    - ff
- liquidjs
    - LiquidJS wordt gebruikt voor het dynamisch renderen van alle pagina's op basis van een basis template, partials (onderdelen) en templates per individuele pagina. LiquidJS werkt op basis van JavaScript en dit maakt het mogelijk om vanuit index.js waardes mee te geven die op een gespecificeerde positie worden gezet. Denk hierbij aan een dynamische titel.
- serveStatic
    - Dit is een package dat wordt gebruikt om het mogelijk te maken dat bestanden die client-side moeten worden geladen, zoals JavaScript scripts, worden meegestuurd naar de client vanuit de server. Dit soort bestanden staan allemaal in de folder /src. Om serveStatic werkend te krijgen zijn de packages path en url nodig.
- path
    - path wordt
- url
    - ff

Na de installatie kunnen de packages gebruikt worden in het script index.js, vanuit waar de nodeserver wordt opgestart a.d.h.v. het volgende commando:
```sh
node index.js

nodemon index.js
```

## Index.js Opzetten

Aan het begin van het bestand worden alle geïnstalleerde packages geïmporteerd, zoals hieronder te zien is.

```javascript
import { App } from '@tinyhttp/app'
import { logger } from '@tinyhttp/logger'
import { Liquid } from 'liquidjs';
import serveStatic from 'serve-static';
import path from 'path';
import { dirname } from 'path';
import { fileURLToPath } from 'url';
```

Het volgende stuk code is nodig voor de werking van de back-end server. Hierin staan de volgende dingen gecodeerd:
- Inladen API token voor de Weather API.
- Aanmaken LiquidJS app
- Configureren van de statische bestanden voor de client.
- Renderen van de template, dat wordt aangeroepen bij elke path.
- Instellingen voor de app configureren, zoals het netwerkpoort waar de server naar luistert voor inkomende verzoeken, map voor de LiquidJS templates die kunnen worden gerenderd, welke engine er wordt gebruikt (LiquidJS).


```javascript
const envFile = dotenv.config({path:'token.env'})
var apiToken = process.env.API_TOKEN

const engine = new Liquid();
const app = new App()

const __filename = fileURLToPath(import.meta.url); // Convert the URL of the current module to a file path
const __dirname = dirname(__filename); // Get the directory name of the current module

const renderTemplate = (template, data) => {
  return engine.renderFileSync(template, data)
}

app
  .use(logger())
  .use(serveStatic(path.join(__dirname, 'src')))
  .engine('liquid', engine)
  .set('views', './views')
  .set('view engine', 'liquid')
  .listen(8080, () => console.log(`Listening on http://localhost:8080`))
```

Vervolgens hoeven nog alleen de beschikbare URL-paden te worden gespecificeerd. Voor elk path kunnen er diverse variaties bestaan, maar de basis, dat hieronder te zien is, blijft hetzelfde. Er wordt een path gespecificeerd a.d.h.v. "app.get", vanuit waar een request en response waarde is. Deze waardes bevatten een object met talloze informatie over een request of response. Om ervoor te zorgen dat het path werkend is, wordt het renderen van een template aangeroepen, met daarbij het path naar het bestand voor de pagina. Voor de hoofdpagina is het path "/" en het Liquid template heet index.liquid.

```javascript
app.get('/', async (req, res) => {
  return res.send(renderTemplate('views/index.liquid'));
});
```

## Mappen Structuur

Hieronder is een afbeelding van hoe de mappen structuur eruit ziet:

<img width="231" alt="mappen structuur van Bieb in Bloei" src="https://github.com/N13L5A97/BiebinBloei/assets/112495196/c79950eb-7f3d-469a-90dc-aa720b9845d2">


## Data Bestanden 

Bieb in Bloei werkt met een CMS waarin allemaal data staat over stekjes en waarin de opdrachtgever content kan aanpassen. Om dat na te bootsen is een JavaScript bestand gemaakt met alle data, om die vervolgens via de server mee te sturen naar de pagina's. Het bestand bestaat uit meerdere JSON-objecten die zijn geëxporteerd en daardoor bruikbaar zijn in index.js. Dit bestand hebben wij pageData.js genoemd. Wanneer er gebruik zal worden gemaakt van data uit de CMS i.p.v. uit het JavaScript bestand, zal de site nog perfect functioneren. In het onderstaande voorbeeld is te zien hoe de data structuur is opgezet.

```javascript
export const footerData = {
	adres: {
		name: "OBA Linnaeusstraat",
		street: "Linnaeusstraat 44",
		zip: "1092 CL",
		city: "Amsterdam",
	},
	contact: {
		email: "buurtcampusoost@hva.nl",
		tel: "06-43450198",
		btw: "0055.81.205.B01",
	},
	samenwerken:
		"Wil jij met andere organisaties, buurtbewoners en studenten samenwerken aan de stedelijke uitdagingen van Amsterdam Oost? Stuur een e-mail naar",
};
```

Hieronder is een voorbeeld beschreven waarin duidelijk wordt gemaakt hoe de data kan worden gebruikt in een Liquid-template, beginnend bij het importeren van de data uit het JavaScript bestand:

```javascript
import { footerData } from './scripts/pageData.js'
```

Om de data te kunnen gebruiken moet het worden meegestuurd naar de pagina door dit toe te voegen aan de route.

```javascript
app.get('/', async (req, res) => {
 return res.send(renderTemplate('views/index.liquid', { 
    footerData 
 }
});
```

Tenslotte kan er op een Liquid pagina gebruik worden gemaakt van de data door de volgende structuur te hanteren:
```html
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
```

Op de plekken waar footerData te vinden is, komt dynamische data te staan. Op basis van de inhoud van het JSON-object in het JavaScript bestand veranderd de data in de footer. Het dynamisch maken van de inhoud op de pagina wordt gedaan d.m.v. "{{ [inhoud] }}". Dit werkt niet alleen met tekst, maar ook met source locaties van afbeeldingen of href-links.