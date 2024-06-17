# Plantentips aan de hand van het weer en het seizoen
Bij de beginfase van dit project, waren we voornamelijk in eerste instantie gefocust op de site levendig maken aan de hand van de seizoenen en het weer. In de gesprekken met Cyd ontstond ook het idee om de gebruikers tuinier tips te geven. Met dit idee zijn wij aan de haal gegaan als groep en kwamen tot de conclusie, dat de gebruiker aan de hand van het weer en het tijd van het jaar tips kan krijgen over de planten. Alleen op welke manier lever je deze tips aan de gebruiker. In principe zou je simpelweg alleen de tips kunnen laten zien aan de gebruiker wanneer deze op de plantenpagina is. Wij verzonnen het idee om daar een figuurtje aan te linken. Zo ontstond Harry (pot(ter)), het stekje die de mensen helpt aan de hand van het weer en het seizoen.

## Plantentips
Het geven van de tips is aan de ene kant wel lastig, aangezien we de weather api gebruiken deze is natuurlijk gebaseerd op het klimaat buiten en in principe zijn de stekjes die het buurthuis heeft allemaal binnenstekjes. De meeste planten gaan dus nooit naar buiten. Dit geeft an sich niet want Harry wordt het figuurtje van de website en zal je dus op meerdere pagina's tegenkomen. Daarnaast geeft Harry alsnog handige tips over de planten. De tips die gegeven worden zijn handgeschreven en komen uit een JSON bestand. 
```javascript
export const plantenTips = {
	voeding:{
		geven: "Geef me alsjeblieft een keer per maand wat plantenvoeding. Ook ik heb mijn vitamientjes nodig!",
	},	

	zonlicht: {
		veel: "Hey hallo, mag ik even bijbruinen? Ik ben dol op zonlicht!",
		gemiddeld: "Ik hou van een beetje zonlicht, maar niet direct, dat is me te fel!",
		weinig: "Aaah wat fel! Ik hou van schaduw!",
	},

	bewolkt:{
		veel: "Eindelijk een dagje geen zon! Ik hou van bewolking.",
		gemiddeld: "Bewolkt of zonnig, ik vind het allemaal prima!",
		weinig: "Bleh, ik hou niet van bewolking. Geef mij maar zon!",
	},

	water: {
		veel: "Ik drink er op los! Vergeet me geen water te geven.",
		gemiddeld: "Hé, ik ben geen cactus! ik hou van een watertje op z'n tijd.",
		weinig: "Ik ben een beetje een droogkloot, ik hou van weinig water.",
	},

	temperatuur: {
		hoog: "Dit is me te heet! Mag het aub wat koeler?",
		gemiddeld: "Deze temperatuur is perfect voor mij!",
		laag: "Brrr, ik heb het koud! Mag ik naar binnen?"
	}
}
```
Hieronder zie je voor de belangrijkste omstandigheden hoe de functie is opgezet aan de hand van de data uit de weather api. Met behulp van die dat linken wij de tips aan deze omstandigheden/voorwaarden om zo de gebruiker te voorzien van de tips.

### Temperatuur
Mochten de planten toch buiten neergezet zijn, dan is het fijn om te weten of daar nu het geschikte weer voor is. In deze functie wordt gekeken naar de temperatuur waarin de plant zich floreert en deze wordt vergeleken met de buitentemperatuur. Valt deze binnen de ideale temperaturen krijgt de gebruiker de mededeling dat de temperatuur goed is, anders wordt er aangegeven om eventueel de plant naar binnen te halen.
```javascript
function checkTemp(data, plantjesData, plantenTips){
    console.log(plantjesData)
    

    if (data.current.temp_c >= plantjesData.minTemp & data.current.temp_c <= plantjesData.maxTemp){
        
        let temperatuur = plantenTips.temperatuur.gemiddeld;
        return temperatuur; 
    }  
    
    else if (data.current.temp_c <= plantjesData.minTemp){

        let temperatuur = plantenTips.temperatuur.laag;
        return temperatuur; 
    }  

    else if (data.current.temp_c >= plantjesData.maxTemp){

        let temperatuur = plantenTips.temperatuur.hoog;
        return temperatuur; 
    }  
}
```
### Zonlicht & bewolking
Deze functie is geschikt voor zowel buiten als binnenplanten. Sommige planten zijn namelijk gebaat bij zonlicht en andere daarentegen weer totaal niet, ook is er nog een middenweg. Aan de hand van of het zonnig is of bewolkt krijgt de gebruiker tips of dat je plant wel op de ideale plek staat.
```javascript
function checkSunny(data, plantjesData, plantenTips){
    if (data.current.condition.text == "Sunny" || data.current.condition.text == "Partly cloudy" && plantjesData.sunlightAmount == "veel"){
        
        let zonlicht = plantenTips.zonlicht.veel
        return zonlicht;
    } 
    else if (data.current.condition.text == "Sunny" || data.current.condition.text == "Partly cloudy" && plantjesData.sunlightAmount == "gemiddeld"){
        
        let zonlicht = plantenTips.zonlicht.gemiddeld
        return zonlicht;
    } 
    else if (data.current.condition.text == "Sunny" || data.current.condition.text == "Partly cloudy" && plantjesData.sunlightAmount == "weinig"){
        
        let zonlicht = plantenTips.zonlicht.weinig
        return zonlicht;
    } 
    else if (data.current.condition.text == "Cloudy" || data.current.condition.text == "Overcast" && plantjesData.sunlightAmount == "veel"){
        
        let zonlicht = plantenTips.bewolkt.weinig;
        return zonlicht;
    } 
    else if (data.current.condition.text == "Cloudy" || data.current.condition.text == "Overcast" && plantjesData.sunlightAmount == "gemiddeld"){
        
        let zonlicht = plantenTips.bewolkt.gemiddeld;
        return zonlicht;
    } 
    else if (data.current.condition.text == "Cloudy" || data.current.condition.text == "Overcast" && plantjesData.sunlightAmount == "weinig"){
        
        let zonlicht = plantenTips.bewolkt.veel;
        return zonlicht;
    }
}
```
### Voeding
De planten hebben natuurlijk ook voeding nodig. Bijna voor elke plant geldt dat ze vanaf het voorjaar de eerste 6 maanden voeding nodig hebben om zo goed mogelijk te groeien. Door deze functie krijgt de gebruiker gedurende deze 6 maanden de tip om de planten voeding te geven.
```javascript
function checkVoeding(plantenTips){
    const currentDate = new Date();
    const beginspring = new Date(currentDate.getFullYear(), 2, 21);
    const endsummer = new Date(currentDate.getFullYear(), 8, 23);

    if (currentDate >= beginspring && currentDate <= endsummer){
    let voeding = plantenTips.voeding.geven;
    return voeding;
    } 
}
```
### Meer mogelijkheden
Uiteraard zijn er talloze mogelijkheden om tips over te geven wat betreft de plant. Voor ons project hebben wij in ons optiek de belangrijkste opties meegenomen. Dit zouden nog eventueel andere mogelijkheden kunnen zijn:

**Stekjes**
* Wanneer te stekken
* Hoe te stekken
* Water geven/regen

**Zaden planten**
* Wanneer het planten van zaden
* Water geven
* Voeding
* Omgeving

En zo zouden er nog wel meer tips kunnen zijn.

## Harry
Toen we eenmaal wisten dat er een tips functie in de site zou gaan komen hebben we inspiratie gezocht op internet om vervolgens eenzelfde figuur te ontwikkelen. Met behulp van illustrator is Harry gemaakt, met daarbij zijn emoties en andere toevoegingen. Harry en al zijn lagen zijn geëxporteerd als SVG. Al deze lagen moeten tijdens het exporteren zichtbaar zijn. Je krijgt dan een hele gekke SVG, maar met behulp van CSS kan je uitzetten wat je niet wilt laten zien met behulp van opacity. 

```css
.harry {
    .fluit, .sip, .dorst, .blij, .neutraal-2, .gek, .sangry, .neutraal, .bril, .sombrero, .sjaal, .billen{
        opacity: 0;    
    }
```



### Emoties
Als je gebruik maakt van data-attributen kun je vervolgens de juiste paths van de SVG aanzetten, hierdoor kun je bepalen hoe Harry op het scherm getoond wordt. Zie hier enkele voorbeelden van de code om Harry een andere emotie te geven.
```css
.harry[data-mood="neutraal"]{
    .neutraal-2{
        opacity: 1;
    }

    .neutraal{
        opacity: 1;
    }

    .arm_r {
        animation: wave 20s infinite;
    }
}

.harry[data-mood="blij"]{
    .blij{
        opacity: 1;
    }

    .neutraal{
        opacity: 1;
    }

    .arm_r {
        animation: wave 20s infinite;
    }
}
```
Dat komt er dan als volgt uit te zien.

<img width="123" alt="Scherm­afbeelding 2024-05-31 om 16 39 44" src="https://github.com/N13L5A97/BiebinBloei/assets/112852815/80d9fb17-505e-462f-9489-6212a507b197">
<img width="124" alt="Scherm­afbeelding 2024-05-31 om 16 32 16" src="https://github.com/N13L5A97/BiebinBloei/assets/112852815/704c55b3-f102-4b97-b698-cbb8ed7610f3">

### Toevoegingen
Voor de toevoegingen van Harry wordt hetzelfde principe gebruikt, maar omdat deze toevoegingen gepaard kunnen gaan met emoties, is er een extra data-attribute aangemaakt om zo deze twee opties te combineren.

```css
.harry[data-environment="zonnig"]{
    .sombrero{
        opacity: 1;
    }
    .plant{
        opacity: 0;
    }
}

.harry[data-environment="koud"]{
    .sjaal{
        opacity: 1;
    }
    .mond{
        opacity: 0;
    }
}

.harry[data-environment="fel"]{
    .bril{
        opacity: 1;
    }
}
```
<img width="267" alt="Scherm­afbeelding 2024-06-14 om 15 35 16" src="https://github.com/N13L5A97/BiebinBloei/assets/112852815/c1f81bc8-607b-4973-859a-0f97fae81477">

### Animaties
Harry heeft ook verschillende animatie gekregen ook deze worden door middel van data-attributen meegegeven aan de SVG. Zo trilt Harry als hij boos is, snikt hij als die verdrietig is en gaat hij twerken als er een webpagina niet bestaat. 

### Error handling
Zoals hierboven beschreven heeft Harry dus meerdere animaties deze zijn te zien op de error handling pagina's. Hiermee zorgt Harry ook voor hulp wanneer er iets fout is gegaan en verwijst de gebruiker door naar een bruikbare pagina.
<img width="600" alt="Scherm­afbeelding 2024-06-17 om 20 37 07" src="https://github.com/N13L5A97/BiebinBloei/assets/112852815/7e1674d0-15a4-49b7-a7b5-8bf159cb521a">
<img width="600" alt="Scherm­afbeelding 2024-06-17 om 20 36 56" src="https://github.com/N13L5A97/BiebinBloei/assets/112852815/a24d07b1-8d5a-4f3a-8789-3751f373ac80">


