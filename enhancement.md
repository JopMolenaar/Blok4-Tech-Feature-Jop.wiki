# Progressive enhancements onderzoek
## Wat is het?
Progressive enhancements is het verbeteren van je component doormiddel van css, Javascript en misschien nog wel andere talen waarmee je werkt. Wat belangrijk is, is dat de component altijd moet blijven werken. Het is dus niet zo dat doormiddel van html css en Javascript een component werkt, maar zodra er een taal wordt disabled de hele component bijvoorbeeld niet meer is te zien, en dus niet meer te gebruiken is. 

## Voorbeelden uit bestaande applicaties (lijst + filter)
- Zalando
- Bol.com

## Mijn component
Mijn component is een lijst met calisthenics locaties waar mensen naar toe kunnen gaan om daar te trainen, en daar nieuwe mensen te ontmoeten. Op de lijst kan je filteren waardoor je ook iets beter kunt zoeken naar bijvoorbeeld plekken in de buurt.
Als je Javascript uitzet in de browser moet je de lijst kunnen blijven zien, zou je alsnog naar de pagina kunnen waar je locaties kan toevoegen maar je kan niet meer filteren, kan je niet meer iets posten (waarschijnlijk).
De progressive enhancement op mijn component ziet er zo uit:
* HTML -> De lijst in code (deze laag kan je niet uitzetten)
* CSS -> Maakt de lijst mooier en leesbaarder
* Javascript -> Zorgt ervoor dat je kan filteren op de lijst

## Fallbacks
Voor elke laag heb je een fallback nodig, een fallback is iets wat tevoorschijn komt als je een laag (CSS of Javascirpt) uitzet. Dit kan bijvoorbeeld zijn dat "Je kan niet filteren zonder Javascript" tevoorschijn komt bij de filter functie als je Javascript uitzet.

Als je Javascript uitzet:
* Er komt op de filteropties een tekst te staan "enable Javascript to use the filter function"
* (Andere pagina: De "use my locatie" button disablen als je javascript uit doet bij het invullen van de form.)

Ook is het belangrijk om goed na te denken of je de structuur van de html wilt wijzigen met Javascript bij het laden van de pagina. Dit zorgt ervoor dat de gebruiker voor en verassing komt te staan als hij javascript of css uitzet. Wat soms handiger is om met createElement() bepaalde elementen te maken die nodig zijn als je een functie uitvoert met Javascript, en niet al hard coded in de html te zetten en met .style.display = "none" het element te laten verdwijnen en later weer te laten zien. Maar er zijn natuurlijk uitzonderingen waardoor je dit misschien juist wel wilt doen. Dat is om het bijvoorbeeld alsnog te laten werken zonder Javascript. Dit geld ook voor css.




