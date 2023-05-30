# Progressive enhancements onderzoek
## Wat is het?
Progressive enhancements is het verbeteren van je component doormiddel van css, Javascript en misschien nog wel andere talen waarmee je werkt. Wat belangrijk is, is dat de component altijd moet blijven werken. Het is dus niet zo dat doormiddel van html css en Javascript een component werkt, maar zodra er een taal wordt disabled de hele component bijvoorbeeld niet meer is te zien, en dus niet meer te gebruiken is. 

## Voorbeelden uit bestaande applicaties (lijst + filter)
### Zalando
- Zonder Javascript

<img width="500" alt="Screenshot 2023-05-30 at 19 13 13" src="https://github.com/JopMolenaar/Blok4-Tech-Feature-Jop/assets/112875494/6f8665c8-30cc-44c7-aab0-bbe6090feb19">

Zonder Javascript kan je de filter optie niet gebruiken, dit staat echter niet ergens aangegeven en moet dus door trial and error ontdekt worden. Ook kan je niet eens op de items klikken om naar het product te gaan. Dit is natuurlijk niet heel gebruiksvriendelijk en kan natuurlijk beter. 

- Zonder css

<img width="500" alt="Screenshot 2023-05-30 at 19 15 59" src="https://github.com/JopMolenaar/Blok4-Tech-Feature-Jop/assets/112875494/0fc020c7-828b-4491-aee2-e2f24723c23e">

Als je css uitschakelt kan je alles zien, maar dan in een minder mooie vorm. Er is niks wat ik niet zie en wat wel te zien is met css. Alleen de html is niet semantisch en alles is met divjes gedaan. Dit zorgt er onder andere voor dat als je een select opent (een span in dit geval die tot select is omgevormd), dat er dynamische opties over alle elementen worden aangemaakt en die select kan je ook niet meer inklappen. 

Conclusie: Zalando heeft een waardeloze progressive enhancement en geen semantische html in hun website. Totaal niet toegankelijk voor mensen met een handicap, zonder javascript of css. Dit kan ik beter. 

### Bol.com
- Zonder Javascript

Zonder javascript ziet het er al anders uit dan met. Zo ziet het er namelijk normaal uit:

<img width="500" alt="Screenshot 2023-05-30 at 19 33 42" src="https://github.com/JopMolenaar/Blok4-Tech-Feature-Jop/assets/112875494/52130d82-ebd0-47ea-9656-3065450d00e9">

En zo zonder:

<img width="500" alt="Screenshot 2023-05-30 at 19 34 03" src="https://github.com/JopMolenaar/Blok4-Tech-Feature-Jop/assets/112875494/7d22cc88-92bb-4669-a77f-9b2f9bef5a69">

Je ziet dat er hele filter catagorien weg zijn in de filter functie. Maar later toen ik op een product had geklikt kreeg ik wel weer de originele filter functies maar nog steeds in een vorm van een link. Deze linkjes werken wel, als je er namelijk op een klikt kom je op een pagina waar die gefilterde producten staan. In de url komt "filter_N=4283229566" te staan dus de filter filtert niet op de pagina maar leidt je naar een pagina met die producten. Dit werkt anders als je de javascript weer aanzet. Dit is een goeie fallback voor het filteren, ik kan dit proberen te maken als ik er tijd voor heb.

- Zonder css

Als je de css uitzet zie je dit. 

<img width="500" alt="Screenshot 2023-05-30 at 19 38 21" src="https://github.com/JopMolenaar/Blok4-Tech-Feature-Jop/assets/112875494/77889904-2d90-4517-ab7d-2ba48de3e377">

Bol.com com is wel echt een waardeloze site als je de css uit zet. Dit komt door de immens grote plaatjes en de vele white space. Dit is absoluut geen goeie fallback. Dit doen ze natuurlijk om zo goed mogelijke kwaliteit plaatjes te hebben maar dat gaat dus wel ten koste van de toegankelijkheid van de site zonder css. Dit zou je kunnen oplossen door kleine plaatjes in de html te definieren en in css er een beter plaatje eroverheen te plakken of met een url het plaatje te zoeken. 






