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