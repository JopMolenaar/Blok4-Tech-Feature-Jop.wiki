## Wat zijn api's? 
API staat voor Application Programming Interface. Een API maakt het mogelijk dat twee applicaties of computerprogramma's met elkaar kunnen communiceren. Zo kun je bijvoorbeeld een applicatie die random hondenfilmpjes laat zien connecten doormiddel van een API met jou applicatie en zo ook die hondenfilmpjes laten zien. Zo hoef je die code niet zelf te schrijven. 

Er bestaan verschillende soorten api's zoals open source en private. Open source kan iedereen gebruiken in zijn of haar project, ook kunnen sommige bedrijven een open source api aanbieden maar vragen wel geld voor elke oproep die je doet. Er bestaan ook partner api's dit zie je  bij bijvoorbeeld 2 bedrijven die partners zijn en ze elkaars data willen zien. Dit doen ze ook met een API maar die is natuurlijk niet voor iedereen toegankelijk en is goed beveiligd.
Interne api's zijn api's die alleen binnen een bedrijf worden gebruikt door bijvoorbeeld 2 systemen die ze gebruiken met elkaar te laten verbinden. 
Ook heb je Web api's en externe api's. Web api's zijn api's die al ingebouwd zijn in de browser en externe api's niet en moet je dus doormiddel van een link fetchen in je applicatie. 

## Wat voor een API kan ik gebruiken voor mijn feature? 
Mijn feature is een form waar je locaties kan toevoegen aan een pagina, ook kan je op die pagina filteren.

web api:
- Geolocation API
Bij deze api worden jou coordinaten opgevraagd. Deze is heel specifiek. Deze coordinaten ga ik gebruiken voor het maken van de google maps link. 

externe api:
- ip api waar aan de hand van jou ip, locatie gegevens worden gekoppeld. Deze ip adress is alleen niet heel specifiek en kan nogal afwijkend zijn. Alsnog ga ik hem gebruiken om de form automatisch in te laten vullen. 