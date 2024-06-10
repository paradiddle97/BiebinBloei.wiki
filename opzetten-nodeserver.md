# Opzetten van de App (website)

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

## Installeren

De node server kan worden opgezet door in het gedownloade folder het volgende commando uit te voeren:
```sh
npm install
```

Met dit commando worden alle benodigde packages die in het bestand packages.json als node_mobules geïnstalleerd.

Om te beginnen moeten we tiny http installeren. Dit is een framework voor Node.js geschreven in TypeScript.  Dat doen we als volgt:

```sh
npm i -g @tinyhttp/cli
npm i @tinyhttp/app
```

Daarna kunnen we de basis app bouwen:

```sh
# Maak nieew project
tinyhttp new basic bieb-in-bloei

# Ga inn de project map
cd bieb-in-bloei

# Run your app
node index.js
```

Liquid gaan we gebruiken als template engine. Dit maakt het bouwen van pagina's veel makkelijker dan met normale html. Om liquid te installeren moeten we het volgende in de terminal typen:

```sh
npm install --save liquidjs
```

We hebben nog een aantal andere dependencies nodig die we moeten installeren. Dit gaat om een aantal scripts die ons helpen met het vinden van onze statische bestanden en om een programma dat .env bestanden kan lezen.

```sh
npm i dotenv
npm i path
npm i url
npm i serve-static
```

## Index.js Opzetten

Boven in het bestand van onze index.js moeten we alles wat we nodig hebben nog even importeren

```javascript
import { App } from '@tinyhttp/app'
import { logger } from '@tinyhttp/logger'
import { Liquid } from 'liquidjs';
import serveStatic from 'serve-static';
import path from 'path';
import { dirname } from 'path';
import { fileURLToPath } from 'url';
```

Daaronder komt de volgende code. Dit zorgt er voor dat liquid en tiny http goed met elkaar communiceren, dat er wordt doorgeven waar de statische assets staan, hoe de index.js met contact kan maken met het .env bestand, hoe de render template werkt en op welke port de localhost moet staan.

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

Wanneer dit is gebeurd hoeven we alleen nog maar aan te geven welke pagina's er gerenderd moeten worden per url. Hier onder renderen we index.liquid wanneer iemand op de homepage komt. Hier zullen later nog nieuwe paden bij komen.

```javascript
app.get('/', async (req, res) => {
  return res.send(renderTemplate('views/index.liquid'));
});
```

## Mappen Structuur

Hier zie je hoe onze mappen structuur er uit ziet. 

<img width="231" alt="mappen structuur van Bieb in Bloei" src="https://github.com/N13L5A97/BiebinBloei/assets/112495196/c79950eb-7f3d-469a-90dc-aa720b9845d2">


## Data Bestanden 

Bieb in Bloei werkt met een CMS waarin allemaal data staat over stekjes en waarin de opdrachtgever content kan aanpassen. Om dat na te bootsen hebben we een JSON bestand gemaakt met alle data om die via de server mee te sturen naar de pagina's. Hiervoor hebben we een bestand aangemaakt in de map "scripts". Dit bestand hebben wij pageData.js genoemd. Dit zouden we kunnen doen in index.js, maar dit hebben we los getrokken van elkaar om het overzichtelijk te houden. In dit voorbeeld kun je zien hoe deze data wordt opgezet.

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

In dit voorbeeld zullen we de footer data gebruiken.
Om deze data op te halen in de index.js schrijven we onder alle andere imports:

```javascript
import { footerData } from './scripts/pageData.js'
```

Om deze data mee te sturen naar de pagina moeten we deze als volgt toevoegen aan de route:

```javascript
app.get('/', async (req, res) => {
 return res.send(renderTemplate('views/index.liquid', { 
    footerData 
 }
});
```

Dit kunnen we dus met alle data doen die de pagina nodig heeft.
