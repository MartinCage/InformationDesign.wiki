# Week 4
## Maandag 23-10-2023 - Workshop Asynchroon (Async) programmeren
Deze les kwam Danny langs om een les te geven over async programmeren. Ik heb geleerd waarvoor async programmeren voor gebruikt wordt en waarom ik dit hoogstwaarschijnlijk ook in mijn project moet gaan gebruiken. Hiernaast kwamen er nog een paar belangrijke begrippen naar voren:
- Callbacks: functies die worden gespecificeerd als argumenten bij het aanroepen van een functie die begint met het uitvoeren van code op de achtergrond. Wanneer de achtergrondcode klaar is met uitvoeren, roept deze de terugroepfunctie aan.
- Promises: Het Promise-object vertegenwoordigt het resultaat (of mislukking) van een asynchrone operatie en de resulterende waarde ervan.
- Async/Await: Code dat wordt uitgevoerd als andere code klaar is met laden.

### Voortgang project
Ook ben ik begonnen met het maken van mijn webapplicatie. Ik heb mijn allereerste api-call ooit gemaakt. Hiernaast heb ik iets nieuws toegepast, namelijk het gebruik van props. Dit ziet er als volgt uit:

```
<section>
    {#each data as item}
        <Bar {item} /> 
    {/each}
</section>
```

```
    export let item;
    onMount(() => {
         const amountCalories = item.calories;
    });
```

Vervolgends heb ik voor ieder product in mijn dataset een kaartje gegenereerd, dit ziet er zo uit:


## Woensdag 25-11-2023 - Javascript bordspel
Deze les was een gastcollege van Rijkswaterstaat. De mensen van rijkswatersstaat

Tools: Hebben niet altijd meteen een zichtbaar resultaat, maar worden vaak gebruikt om de workflow te verbeteren.
Frameworks: Dit is de blauwdruk van je webapplicatie. Het bepaald de manier hoe je te werkt gaat om je applicatie te realiseren.
Functies: Stukken code die vaak 1 functie uitvoeren binnen een applicatie. Deze code kan je vaker hergebruiken om iets voor elkaar te krijgen.
Scoping: Waar in de code heb je toegang tot de variabelen
Classes: Definiëren objecten. Objecten zijn micro-systemen die werken met data en een functionaliteit hebben. Bibliotheken, modules en componenten kunnen helpen bij het opzetten van een gestructureerde code basis
Hiernaast ben ik ervan bewust dat met API calls vaak werken met JSON. Ik kan voor mijn dataset eventueel een online tool gebruiken om mijn dataset om te zetten naar JSON als dit niet al zo is.

## Donderdag 26-11-2023 - Huiswerk opdrachten
## Vrijdag 27-11-2023 - Onderwerp bedenken
Deze les heb ik besteed aan het vinden van een geschikte dataset voor mijn applicatie. Dit koste mij veel tijd omdat ik in eerste instantie geen idee had wat ik eventueel zou willen. Om inspiratie op te doen van bestaande datasets ben ik gaan kijken op [Kaggle](https://www.kaggle.com/datasets). Op deze website zijn veel datasets te vinden.

Mijn gedachtes gingen uit naar een onderwerp die ik zelf leuk zou vinden, namelijk een commercieel bedrijf. Al snel kwam ik de naam Starbucks tegen en vond deze erg interessant. Ik ben vervolgens gaan zoeken naar een publieke Starbucks API, maar helaas bestaat deze niet dus moest ik werken met de [dataSet](https://www.kaggle.com/datasets/starbucks/starbucks-menu) die ik vond op Kaggle. Helaas was de dataset niet heel groot dus besloot ik voor de zekerheid om verder te zoeken naar een volgende dataset. Ik kwam de [dataset over Coronacijfers](https://www.kaggle.com/datasets/sudalairajkumar/novel-corona-virus-2019-dataset) tegen en heb deze bestudeerd om eventueel te kunnen gebruiken. Achteraf vond ik deze toch minder interessant en besloot ik om de dataset van Starbucks te gebruiken.

Deze dataset bestaat uit ingrediënten die in starbucks drankjes zitten. Mijn idee is om alle drankjes als kaartjes weer te geven en de ingrediënten in icoontjes te tonen i.p.v. harde cijfers. Vervolgens kan met op een kaartje drukken en wordt er meer info over het drankje weergegeven.

Hieronder snelle schetsen van mijn idee: