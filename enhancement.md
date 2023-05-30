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

## Mijn component
Mijn component is een lijst met calisthenics locaties waar mensen naar toe kunnen gaan om daar te trainen, en daar nieuwe mensen te ontmoeten. Op de lijst kan je filteren waardoor je ook iets beter kunt zoeken naar bijvoorbeeld plekken in de buurt.
Als je Javascript uitzet in de browser moet je de lijst kunnen blijven zien, zou je alsnog naar de pagina kunnen waar je locaties kan toevoegen maar je kan niet meer filteren, kan je niet meer iets posten (waarschijnlijk).
De progressive enhancement op mijn component ziet er zo uit:
* HTML -> De lijst in code (deze laag kan je niet uitzetten)
* CSS -> Maakt de lijst mooier en leesbaarder
* Javascript -> Zorgt ervoor dat je kan filteren op de lijst

## Fallbacks
Voor elke laag heb je een fallback nodig, een fallback is iets wat tevoorschijn komt als je een laag (CSS of Javascirpt) uitzet. Dit kan bijvoorbeeld zijn dat "Je kan niet filteren zonder Javascript" tevoorschijn komt bij de filter functie als je Javascript uitzet. Of dat er een tekstje "Vul deze nog ff in" tevoorschijn komt onder de input als je iets niet invult in plaats van de dat de input gaat trillen en een rode border krijgt. 

Als je Javascript uitzet:
* Er komt op de filteropties een tekst te staan "enable Javascript to use the filter function", verder worden de filter opties weggehaald om verwarring te voorkomen. 
*  Als je javascript uit doet bij het invullen van de form op de andere pagina komt er boven de "use my locatie" button een tekst met "enable Javascript to use your location". De button werkt niet meer maar ik laat hem staan zodat mensen weten over welke button het gaat.

Ook is het belangrijk om goed na te denken of je de structuur van de html wilt wijzigen met Javascript bij het laden van de pagina. Dit zorgt ervoor dat de gebruiker niet voor en verassing komt te staan als hij javascript of css uitzet. Wat soms handiger is om met createElement() bepaalde elementen te maken die nodig zijn als je een functie uitvoert met Javascript, en niet al hard coded in de html te zetten en met 
```ruby
element.style.display = "none"
```

het element te laten verdwijnen en later weer te laten zien. Maar er zijn natuurlijk uitzonderingen waardoor je dit misschien juist wel wilt doen. Dat is om het bijvoorbeeld alsnog te laten werken zonder Javascript. Dit geld ook voor css.




