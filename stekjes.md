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

 