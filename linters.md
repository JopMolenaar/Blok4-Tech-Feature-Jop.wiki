# Linters 
Linters kijken naar wat de code betekent, hoe het eruit ziet, checken je code en zoeken voor bugs en errors etc. De linter hanteert regels die je zelf hebt aangegeven. 
## Wat voor linter zou ik gebruiken?
Bekende linters zijn onderandere:
Ik heb voor Eslint gekozen want, 

## Eslint in de repository of niet?
Eerst had ik gezegd: nee, het is een file met een punt ervoor en die zet je meestal in je .gitignore zodat het niet in je repo komt. Maar als je in een groep werkt en iedereen gebruikt een andere regels over hoe diegene zijn/haar code schrijft wordt het een zooitje. Het is dan handig om hem wel in de repo te zetten zodat iedereen dezelfde styling regels gebruikt. Wat mijn feature betreft werk ik alleen dus is het niet nodig. In de laatste 3 weken van dit blok werk je wel in een team dus dan zetten we met z'n alle wel een eslint file in de repo wat mij betreft zodat het dan geen zooitje wordt. 

# Formatter
Een formatter is hulp tool die je code automatisch format naar jouw wensen. In de les werd beautify als voorbeeld gebruikt maar toen ik het opzocht werd die niet meer bijgehouden. Toen heb ik wat research gedaan naar welke extensie populair was voor formatting van je code en dat was "prettier". Deze heb ik gedownload en naar mijn hand gezet, ik was namelijk niet enthousiast over de default styling. Ik ben lui en typ daarom geen semicolons, ook hakte prettier opeens op 80 tekens regels af en dit was echt heel lelijk. Ik heb mijn zoom op vs code niet heel hoog en daarom heb ik de regel lengte op 160 gezet want dat past nog makkelijk op mijn scherm. Ook wilde perse een formatter op save. Deze settings kon ik aanpassen in VScode maar daar ontbraken nog wel wat mogelijkheden. Daarom heb ik een ```.prettierrc.json``` aangemaakt om daarin de instellingen te definiëren. 