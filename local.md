# Hoe kan ik VScode naar mijn hand zetten?
## Ander font en/of thema?
Ik heb gekeken naar andere thema's maar vindt het standaard thema toch echt het duidelijkst. De kleuren zijn duidelijk, alles is duidelijk aangegeven en op het internet worden vaak voorbeelden gegeven met dit thema dus kan je het makkelijker herkennen en hoef je geen overstap te maken in je hoofd. Het font wat ik nu gebruik is Menlo, Monaco, 'Courier New', monospace. Van die 4 vindt ik Menlo overduidelijk de duidelijkste en ik ben ook niet van plan om die te veranderen. 

# Populaire readme's onderzoek
Ik heb gekeken naar andere populaire readme's en kijken wat ze allemaal incommon hebben en wat ik ook kan gebruiken voor mijn feature.
- Goede opmaak
- Introductie + informatie over het project
- Inhoudsopgave
- Afbeeldingen/ audio/ code/ linkjes die met het project te maken hebben + uitleg
- Install commands voor de terminal
- Contributors/ing
- License 
- Link naar meer info
Deze punten probeer ik allemaal te verwerken in mijn readme.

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
