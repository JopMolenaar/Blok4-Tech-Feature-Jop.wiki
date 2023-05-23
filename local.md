# Hoe kan ik VScode naar mijn hand zetten?
## Ander font en/of thema?
Ik heb gekeken naar andere thema's maar vindt het standaard thema toch echt het duidelijkst. De kleuren zijn duidelijk, alles is duidelijk aangegeven en op het internet worden vaak voorbeelden gegeven met dit thema dus kan je het makkelijker herkennen en hoef je geen overstap te maken in je hoofd. Het font wat ik nu gebruik is Menlo, Monaco, 'Courier New', monospace. Van die 4 vindt ik Menlo overduidelijk de duidelijkste en ik ben ook niet van plan om die te veranderen. 

## Zijn er nog handige extensies die ik kan gebruiken?

## Format extensie
In de les werd beautify als voorbeeld gebruikt maar toen ik het opzocht werd die niet meer bijgehouden. Toen heb ik wat research gedaan naar welke extensie populair was voor formatting van je code en dat was "prettier". Deze heb ik gedownload en een beetje aangepast door een ```.prettierrc.json``` toe te voegen en daar regels in op te schrijven die als default op iets anders staan. Ook wilde ik dat hij automatisch ging formatten als ik de file save, dit is ook gelukt.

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

# Non code tools 
postman

# Code quality
Als je code schrijft moet dit van goeie kwaliteit zijn, natuurlijk wordt de kwaliteit van de code steeds beter nadat je steeds meer hebt gecodeerd doordat je steeds meer kennis krijgt en dit kan toepassen. Maar er zijn ook een aantal regels die je kan toepassen waardoor de kwaliteit van je code meteen wordt verhoogt. 
Maar waarom zou je goeie kwaliteit code willen schijven? Je wilt dit doen omdat:
* Als je het later terug leest het minder tijd kost om het weer te begrijpen.
* Mensen die jou code willen gebruiken kunnen dit veel makkelijker lezen en begrijpen.
* Als je in een team werkt kunnen jou teamgenoten hier makkelijker feedback op geven, makkelijker gebruiken, begrijpen en aanpassen.

Wat je kan doe is het gebruiken van coding principles, dat zijn:

* Maak een keuze tussen rem, em, px en wees consistent hiermee (css)
> Mijn voorkeur gaat uit naar em i.p.v px aangezien er veel soorten schermen zijn met verschillende resoluties. Dit maakt het meer compatible met andere schermen. Wel gebruik ik soms voor absolute aantallen die altijd dezelfde breedte of hoogte moeten zijn px. 

* Maak een keuze hoe je je variabelen een naam gaat geven (Geldt voor classes, id's en variabelen in Javascript)
> Ik maak de keuze om het in het engels te doen aangezien het hele bedrijfsleven dat doet en dan is de overstap naar het bedrijfsleven minder groot en heb ik het mezelf al aangeleerd. Ook schrijf ik ze allemaal camelcase, dit houdt in dat je voor een nieuw woord een hoofdletter gebruikt zoals dit WaardoorHetAlsNogLeesBaarIs. Ook geef ik mijn variabele een zinvolle naam waaruit de mening duidelijk is en blijft. Wat ook handig is is dat je nooit zomaar nummers moet gebruiken voor iets. Een voorbeeld hiervan is als je bijvoorbeeld 100 keer een loop wilt laten afspelen omdat je bijvoorbeeld 100 elementen wilt maken. Dat ziet er zo uit: 
```ruby
for (let index = 0; index < 100; index++) {
    const element = document.createElement("div")
    hisPlace.appendChild(element)
}
```
Wat betekent die honderd? Ik heb geen idee. De honderd wordt hier een magic number genoemd. Vermijdt dit door er een variabele voor te maken:
```ruby
const backgroundBlocksNumber = 100
for (let index = 0; index < backgroundBlocksNumber; index++) {
    const element = document.createElement("div")
    hisPlace.appendChild(element)
}
```
* Don"t repeat yourself
> Met de tijd ben ik steeds beter code gaan schrijven en in mijn stage heb ik ook vooral gefocust op het principe "Don't repeat yourself". Hiervoor heb ik onder andere gebruik gemaakt van loops, switch, booleans en nog veel meer. Dit pas ik weer toe in mijn featire van blok tech.

Ook kan je natuurlijk gebruik maken van een linter en formatter zoals hierboven besproken. En kan je browser tools gebruiken om jou code beter te maken door bijvoorbeeld chatGPT jou code te versimpelen. 


es6 vs es5
coding principles = classes vs id's, em vs px, etc
autoprefixer voor css => voor alle browsers
etc