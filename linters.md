# Linters 
Linters zijn extensies en VScode heeft geen javascript linter al ingebouwd. Een linter kijkt naar wat de code betekent, hoe het eruit ziet, checkt je code en zoekt voor bugs en errors etc. Een linter hanteert regels die ingebouwd zijn maar je kan ze zelf ook aanpassen. 

## Wat voor linter zal ik gebruiken?
Bekende linters zijn onder andere: ESLint, JSLint en JSHint
Het zijn allemaal linters maar hebben ieder zijn eigen eigenschappen. ESLint is heel erg aanpasbaar, support JSX, en kan autoformat je javascript als je dat wilt. JSLint komt met veel opties waaruit je kan kiezen maar je kan buiten die opties niet veel aanpassen. JSHint Komt ook met veel opties waaruit je kan kiezen maar kan je maar aanpassen dan JSLint. 

Ik heb voor ESLint gekozen om een aaltal redenen, de eerste reden is omdat heel veel mensen uit mijn klas ESLint hebben gedownload. Dit is handig omdat dit onze eerste keer is met het werken met een Linter, en doordat je dezelfde hebt kan je elkaar makkelijk helpen als het nodig is.
Ook heb ik het gekozen omdat je veel regels kan aanpassen die de linter hanteert. Ik weet niet hoeveel ik ga gebruiken maar de optie is er in ieder geval. Ook support de linter JSX, dit is een soort HTML die net iets anders wordt geschreven en veel wordt gebruikt in de taal React. React ga ik mezelf aanleren in de zomer dus dat is dan handig meegenomen. Ook vind ik de website met de documentatie erg duidelijk en veel duidelijker dan de andere twee. 

## ESLint in de repository of niet?
Als je ESLint download komt er automatisch een file in de root van je project. Dit is een file met een punt ervoor en regels erin. Eerst had ik dus gezegd: nee, het is een file met een punt ervoor en die zet je meestal in je ```.gitignore``` zodat het niet in je repo komt. Maar als je in een groep werkt en iedereen gebruikt een andere regels over hoe diegene zijn/haar code schrijft wordt het een zooitje. Het is dan handig om hem wel in de repo te zetten zodat iedereen dezelfde styling regels gebruikt. Wat mijn feature betreft werk ik alleen dus is het niet nodig. In de laatste 3 weken van dit blok werk je wel in een team dus dan zetten we wel een ESLint file in de repo wat mij betreft, zodat het dan geen zooitje wordt. 

# Formatter
Een formatter is hulp tool die je code automatisch format naar jouw wensen. In de les werd beautify als voorbeeld gebruikt maar toen ik het opzocht werd die niet meer bijgehouden. Toen heb ik wat research gedaan naar welke extensie populair was voor formatting van je code en dat was "prettier". Deze heb ik gedownload en naar mijn hand gezet, ik was namelijk niet enthousiast over de default styling. Ik ben lui en typ daarom geen semicolons, ook hakte prettier opeens op 80 tekens regels af en dit was echt heel lelijk. Ik heb mijn zoom op vs code niet heel hoog en daarom heb ik de regel lengte op 160 gezet want dat past nog makkelijk op mijn scherm. Ook wilde perse een formatter op save. Deze settings kon ik aanpassen in VScode maar daar ontbraken nog wel wat mogelijkheden. Daarom heb ik een ```.prettierrc.json``` aangemaakt om daarin de instellingen te definiëren. 

# Code quality
Als je code schrijft moet dit van goeie kwaliteit zijn, natuurlijk wordt de kwaliteit van de code steeds beter nadat je steeds meer hebt gecodeerd doordat je steeds meer kennis krijgt en dit kan toepassen. Maar er zijn ook een aantal regels die je kan toepassen waardoor de kwaliteit van je code meteen wordt verhoogt. 
Maar waarom zou je goeie kwaliteit code willen schijven? Je wilt dit doen omdat:
* Als je het later terug leest het minder tijd kost om het weer te begrijpen.
* Mensen die jou code willen gebruiken kunnen dit veel makkelijker lezen en begrijpen.
* Als je in een team werkt kunnen jou teamgenoten hier makkelijker feedback op geven, makkelijker gebruiken, begrijpen en aanpassen.

## Wat kan je doen?
Wat je kan doe is het gebruiken van coding principles, dat zijn:

- Maak een keuze tussen rem, em, px en wees consistent hiermee (css). Mijn voorkeur gaat uit naar em i.p.v px aangezien er veel soorten schermen zijn met verschillende resoluties. Dit maakt het meer compatible met andere schermen. Wel gebruik ik soms voor absolute aantallen die altijd dezelfde breedte of hoogte moeten zijn px. 

- Maak een keuze hoe je je variabelen een naam gaat geven (Geldt voor classes, id's en variabelen in Javascript). Ik maak de keuze om het in het engels te doen aangezien het hele bedrijfsleven dat doet en dan is de overstap naar het bedrijfsleven minder groot en heb ik het mezelf al aangeleerd. Ook schrijf ik ze allemaal camelcase, dit houdt in dat je voor een nieuw woord een hoofdletter gebruikt zoals dit WaardoorHetAlsNogLeesBaarIs. Ook geef ik mijn variabele een zinvolle naam waaruit de mening duidelijk is en blijft. Wat ook handig is is dat je nooit zomaar nummers moet gebruiken voor iets. Een voorbeeld hiervan is als je bijvoorbeeld 100 keer een loop wilt laten afspelen omdat je bijvoorbeeld 100 elementen wilt maken. Dat ziet er zo uit: 
```ruby
for (let index = 0; index < 100; index++) {
    const element = document.createElement("div")
    hisPlace.appendChild(element)
}
```
Wat betekent die honderd? Ik heb geen idee. De honderd wordt hier een "magic number" genoemd. Vermijdt dit door er een variabele voor te maken zoals dit:
```ruby
const backgroundBlocksNumber = 100
for (let index = 0; index < backgroundBlocksNumber; index++) {
    const element = document.createElement("div")
    hisPlace.appendChild(element)
}
```
Bij deze code kan je beter begrijpen wat de 100 inhoudt.
Ook moet je nadenken over wanneer je classes gebruikt en waarvoor id's. Id's moet uniek zijn en kan je dus maar een keer gebruiken voor een element op de pagina. Classes hoeven dit niet en kunnen dus op meerdere elementen geplaatst worden. Wat handig is om te doen en wat ik ook heb geleerd en heb toegepast is om classes voor css te gebruiken en id's voor javascript. Zo kun je zien welke elementen worden gemanipulleerd door Javascirpt. Ik gebruik dit echter niet. Ik gebruik id's voornamelijk voor grote elementen waar veel in zit en die echt uniek zijn. 
 
- Don"t repeat yourself
Met de tijd ben ik steeds beter code gaan schrijven en in mijn stage heb ik ook vooral gefocust op het principe "Don't repeat yourself". Dit houdt in dat je niet de veel de zelfde functies moet gaan schrijven want dit is totaal niet nodig, dit kost alleen maar regels en hierdoor wordt de code ook nog eens onoverzichtelijker. Dit kan je oplossen door onder andere gebruik te maken van loops, switch, booleans en nog veel meer + een beetje logica. Dit pas ik weer toe in mijn feauture van blok tech.

- Gebruikt browser tools en extenties
Ook kan je natuurlijk gebruik maken van een linter en formatter zoals hierboven besproken. En kan je browser tools gebruiken om jou code beter te maken door bijvoorbeeld chatGPT jou code te versimpelen of bijvoorbeeld "autoprefixer" om je gebschreven css voor alle browser juist te maken.

# ES6 vs ES5
Bij dit project moeten we ES6 toepassen op onze feature in plaats van ES5 maar wat is het verschil?
Er zijn eigenlijk 2 grote verschillen die impact hebben op onze feature en waar we voornamelijk op worden beoordeeld. In ES5 schreven we voor variabelen ```var``` maar in ES6 heb je 2 anderen, namelijk: ```var let const```. 
```const``` is een variabele die niet kan worden overschreven. Dit is handig voor dingen die altijd hetzelfde blijven zoals wanneer je een element opzoekt uit de DOM. 
```let``` is een variabele die wel kan worden overschreven, net zoals ```var```. Alleen heeft ```let``` iets meer regels dan ```var```. 
Zo kun je bijvoorbeeld niet buiten de scope waar een ```let``` wordt gedefinieerd de ```let``` loggen en bij ```var``` wel. Voorbeeld:
```
function demo() {
  var hoi = "Hoi";
  let hallo = "Hallo";

  console.log(hoi, hallo); // Hoi Hallo

  {
    var hey = "Heyyy"
    let bye = "Byeee";
    console.log(hey, bye); // Heyyy Byeee
  }
  console.log(hey, bye); // Heyyy ReferenceError
}

demo();
```
Ook kun je ```let``` niet 2 of meer keer definieren en var wel. Daarnaast zijn er nog wat andere regels maar de conclusie is dat ```let``` netter is om te gebruiken omdat er minder kans is dat je fouten daarmee maakt dan met ```var```. 

Het 2de verschil zit in de functies. In ES5 schrijf je een functie zo:
```ruby 
function sum() {
    return 1 + 10
}
sum()
```
In ES6 hoef je "function" niet meer te schrijven om een functie aan te geven. Dit geef je nu aan met ```=>``` zoals dit:
```ruby
const sum = () => {
    return 1 + 10
}
sum()
```
Dit zou je zelf ook op een regel kunnen schrijven.
```ruby
const sum = () => 1 + 10
sum()
```
Voor dit soort functies is dat handig want het neemt maar 1 lijn op. Echter als je functie meer inhoud heeft is het veel leesbaarder als je het op de manier daarboven doet. Don't over simplify things!