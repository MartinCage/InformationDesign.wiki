# Week 4
## Maandag 13-11-2023 - Workshop Asynchroon (Async) programmeren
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

Vervolgens heb ik voor ieder product in mijn dataset een kaartje gegenereerd. De waardes voor caloriën heb ik omgezet naar een suikerklontje. Dit wil ik straks doorvoeren voor vet en proteïne. Dit ziet er zo uit:

![image](https://github.com/MartinCage/InformationDesign/assets/118127943/e39e557c-2ceb-43ba-8536-3c7f68e54ef4)

## Woensdag 15-11-2023 - Gastcollege Rijkswaterstaat
Deze les was een gastcollege van Rijkswaterstaat. Er kwamen 3 mensen die samenwerken in een team bij ons langs om te vertellen over wat zij doen. De mensen van rijkswatersstaat ontwerpen en maken data visualisaties. Het leuke hieraan is dat ze dit vaak ook met D3 maken. Ze lieten zien hoe een opdracht tot stand komt, het proces naar het eindresultaat en tegen welke problemen ze aanlopen. Als voorbeeld dat ze in hun presentatie gebruikte was een animatievideo over stormvloed.

Deze animatievideo was te zien: 
https://www.youtube.com/watch?v=8qKfTTC-920

## Vrijdag 17-11-2023 - Storytelling
Wat is storytelling?
- Een manier om met mensen te verbinden
- Mensen onthouden verhalen
- Het is ambigu

### Voortgang project
Volgende week wil ik de kaartjes klikbaar maken en een grafiek tonen met data. Deze week heb ik wat meer stappen gemaakt in het ontwikkelen van CSS. het resultaat ziet er als volgt uit: 

![image](https://github.com/MartinCage/InformationDesign/assets/118127943/93d92450-f8ac-466a-9c51-5a8897af1e45)
