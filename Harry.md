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

### Emoties

### Toevoegingen

### Animaties

### Error handling


