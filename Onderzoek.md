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
Een template engine is een libary of framework waar je dynamische websites mee kan maken. Dit komt doordat in de templates plaatsen zijn waar content in komt maar nog niet hardcoded erin staat. Wat daarin komt te staan is afhankelijk van de gebruiker. Er zijn meerdere template engines zoals Handlebars, Pug, EJS, Squirrelly en nog veel meer. Ik heb er een aantal van deze bekeken en heb uiteindelijk Handlebars gekozen. Dit komt doordat de markdown simpel is en er is genoeg documentatie. Pug vond ik heel verwarrend, bij die taal zijn alle tekens om de elementen weggehaald dus dat was voor mij sowieso geen optie. Ik heb niet voor EJS gekozen omdat ik die een rare markdown vond hebben. 

# Welke license wil ik hebben voor mijn website?
Een license laat zien wat anderen mogen doen met jou code. Je hebt een aantal licenses waaruit je kan kiezen en ik heb de GNU General Public License v3.0 gekozen. Dit komt omdat er meer conditions in zitten dan de MIT license, en meerdere die ik in mijn license wil hebben zoals "same license" en "state changes".

# Hoe kan ik mijn VS code naar mijn hand zetten?
## Ander font en/of thema?
Ik heb gekeken naar andere thema's maar vindt het standaard thema toch echt het duidelijkst. De kleuren zijn duidelijk, alles is duidelijk aangegeven en op het internet worden vaak voorbeelden gegeven met dit thema dus kan je het makkelijker herkennen en hoef je geen overstap te maken in je hoofd. Het font wat ik nu gebruik is Menlo, Monaco, 'Courier New', monospace. Van die 4 vindt ik Menlo overduidelijk de duidelijkste en ik ben ook niet van plan om die te veranderen. 

## Zijn er nog handige extensies die ik kan gebruiken?

## Format extensie
In de les werd beautify als voorbeeld gebruikt maar toen ik het opzocht werd die niet meer bijgehouden. Toen heb ik wat research gedaan naar welke extensie populair was voor formatting van je code en dat was "prettier". Deze heb ik gedownload en een beetje aangepast door een .prettierrc.json toe te voegen en daar regels in over te schrijven die als default op iets anders staan. Ook wilde ik dat hij automatisch ging formatten als ik de file save, dit is ook gelukt.

## Linters: kijken naar wat de code betekent, checken je code en zoeken voor bugs en errors etc. De linter hanteert regels die je zelf hebt aangegeven. 
## Wat voor linter zou ik gebruiken?
Bekende linters zijn onderandere:
Ik heb voor Eslint gekozen want, 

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