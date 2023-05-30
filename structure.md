# applicatie structuur 
In de backend wordt data meegegeven aan de handlebars template engine. Van deze data wordt een dynamische pagina gemaakt. Dit is een voorbeeld van een lijst waar dynamisch list items worden gemaakt aan de han van hoeveel items er in de "result" zitten
```
     <ul>
        {{#each result}}
            <li class="{{this.country}} {{this.city}} {{this.adressForClass}}  
                    {{#if this.setup.highbar}}
                        {{this.setup.highbar}}
                    {{/if}}
                    {{#if this.setup.highbar}}
                        {{this.setup.mediumbar}}
                    {{/if}}
                    {{#if this.setup.lowbar}}
                        {{this.setup.lowbar}}
                    {{/if}}
                    {{#if this.setup.dipbars}}
                        {{this.setup.dipbars}}
                    {{/if}}
                    {{#if this.setup.ladder}}
                        {{this.setup.ladder}}
                    {{/if}}
                    {{#if this.setup.pole}}
                        {{this.setup.pole}}
                    {{/if}}">
                <div>
                    <img src="/upload/{{this.img}}" alt="Picture of the place" />
                </div>

                <p>{{this.country}}</p>
                <p>{{this.city}}</p>
                <p>{{this.adress}}</p>
                <p>{{this.discription}}</p>

                <p>
                    {{#if this.setup.highbar}}
                        #{{this.setup.highbar}}
                    {{/if}}
                    {{#if this.setup.mediumbar}}
                        #{{this.setup.mediumbar}}
                    {{/if}}
                    {{#if this.setup.lowbar}}
                        #{{this.setup.lowbar}}
                    {{/if}}
                    {{#if this.setup.dipbars}}
                        #{{this.setup.dipbars}}
                    {{/if}}
                    {{#if this.setup.ladder}}
                        #{{this.setup.ladder}}
                    {{/if}}
                    {{#if this.setup.pole}}
                        #{{this.setup.pole}}
                    {{/if}}
                </p>
                {{#if this.coordinates}}
                    <a href="https://www.google.com/maps/place/{{this.coordinates}}" target="”_blank”">Google maps location</a>
                {{/if}}
            </li>
        {{/each}}
    </ul>
```

Zo worden de filter opties ook gevuld zodat er altijd een optie is voor een locatie. In de client side javascript worden dubbele opties eruit gehaald. 


Bij de /locations/add wordt er ook dynamische content meegegeven. Dit keer met of de error bestaat of niet. Als de error bestaat komt er een tekst tevoorschijn met de error message.

```
    {{#if error}}
        <p id="errorMessage">{{error}}</p>
    {{/if}}
```