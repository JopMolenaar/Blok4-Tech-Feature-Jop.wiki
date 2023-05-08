# Wat voor concept, idee ga ik gebruiken

## Ideeën:
* Match kinderen uit groep 8 met middelbare scholen
* Match mensen met sportscholen
* Match mensen met mensen om samen calisthenics buddy’s te worden => in de buurt, binnen of buiten trainen, beetje zelfde niveau etc
* Match mensen met mensen (chat)
* Match mensen met honden (chat bot), de bot is ingesteld op de instellingen van de hond. 

## Welke feature kan ik onder andere doen?
* Log in
* Match systeem
* Liken
* Chat 

Ik wil dit blok graag een chat systeem maken. Dit ga ik doen met het calisthenics idee. Het idee is dat 2 personen met elkaar worden gematched en dan kunnen chatten om onder andere leuke plekken te delen, kennis te delen en mogelijk samen te kunnen trainen. Als je gematched bent met een persoon krijg je een popup en komt diegene in je contactenlijst te staan naast de chat (net zoals whatsapp).

Match mensen met mensen:  animatie gematched => knop “chat” => een chat waar 2 mensen kunnen chatten.

## Job stories:
Wanneer ik ben gematched met een persoon die calisthenics doet op hetzelfde niveau als ik en een beetje in de buurt is, wil ik chatten, zodat ik leuke plekken kan uitwisselen en misschien kan afspreken om samen te trainen. 

## Notes (wat ik kan gebruiken voor mijn idee)
- libary socket.io


## data structuur van de data uit mijn website
- User id 
> Geconnect met Naam en allemaal andere data

- Chat id
> user1 id + user2 id = chat id

Je kiest eerst welke gebruiker je bent (een soort fake inlog). Hierdoor krijg je je bijbehorende id die noodzakelijk is voor de chat id.





# Populaire readme's onderzoek
Ik heb gekeken naar andere populaire readme's en kijken wat ze allemaal incommon hebben en wat ik ook kan gebruiken.
- Goede opmaak
- Introductie + informatie over het project
- Inhoudsopgave
- Afbeeldingen/ audio/ code/ linkjes die met het project te maken hebben + uitleg
- Install commands voor de terminal
- Contributors/ing
- License 
- Link naar meer info


# Wat voor template engine wil ik gebruiken voor mijn website?

# Welke license wil ik hebben voor mijn website?
Een license laat zien wat anderen mogen doen met jou code. Je hebt een aantal licenses waaruit je kan kiezen en ik heb de GNU General Public License v3.0 gekozen. Dit komt omdat er meer conditions in zitten dan de MIT license, en meerdere die ik in mijn license wil hebben zoals  same license en state changes.

# Hoe kan ik mijn VS code naar mijn hand zetten?
## Ander font?

## Wat voor soort kleuren zijn er, en valt er een in de smaak?

## Zijn er nog handige extensies die ik kan gebruiken?

## Beautify extensie voor formatting?
In de les werd beautify als voorbeeld gebruikt maar toen ik het opzocht werd die niet meer bijgehouden. Toen heb ik wat research gedaan naar welke extensie populair was voor formatting van je code en dat was "prettier". Deze heb ik gedownload en geprobeerd een beetje aan te passen. Ik wilde bijvoorbeeld dat hij automatisch ging formatten als ik de file save. 

## Linters: kijkt naar wat de code betekent en zoekt voor bugs etc. Hanteert ook regels die je zelf hebt verzonnen. 
Wat is een linter en wat voor linter zou ik gebruiken?

### Eslint in de repository of niet?
Eerst had ik gezegd: nee, het is een file met een punt ervoor en die zet je meestal in je .gitignore zodat het niet in je repo komt. Maar als je in een groep werkt en iedereen gebruikt een andere regels over hoe diegene zijn/haar code schrijft wordt het een zooitje. Het is dan handig om hem wel in de repo te zetten zodat iedereen dezelfde styling regels gebruikt. Wat mijn feature betreft werk ik alleen dus is het niet nodig. In de laatste 3 weken van dit blok werk je wel in een team dus dan zetten we met z'n alle wel een eslint file in de repo wat mij betreft zodat het dan geen zooitje wordt. 

# Non code tools 
postman

# progressive enhancements onderzoek
## Wat is het?

- whatsapp
- snapchat

## Hoe pas ik dit toe op mijn app?
Als je javascript disabled in de browser kan je geen berichten meer sturen. Een fallback die ik hiervoor zou kunnen maken is dat je een melding krijgt of er iets op het scherm verschijnt dat je berichten niet meer a sturen. Ik denk ook niet dat je je berichten kan lezen als je de pagina refreshed als je javascript hebt disabled. Dit zou je misschien kunnen oplossen door de chat steeds op te slaan en op een manier toch blijft laten zien. 


## Wat voor een API kan ik gebruiken voor mijn feature? 
- Websocket => kan zorgen dat er een connectie kan ontstaan tussen 2 schermen volgensmij
- Gif api => kun je leuke dingen mee doen in de chat. Bijvoorbeeld filteren op woorden in de chats die zijn gestuurd en dan op het woord dat is gevonden zoeken naar een gif en die als achtergrond neer zetten. 
- screen kantelen api, handig voor telefoons.