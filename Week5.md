# Week 5
## Maandag 20-11-2023 - Workshop Asynchroon (Async) programmeren
Deze les ging vooral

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

Vervolgens heb ik voor ieder product in mijn dataset een kaartje gegenereerd, dit ziet er zo uit:

## Woensdag 22-11-2023 - Werkcollege
Deze les heb ik vooral gebruik om te werken aan mijn applicatie. Vandaag heb ik het volgende gemaakt:

## Vrijdag 24-11-2023 - Deployment & Gastcollege Daniël Staal
Deze les ging vooral over het online zetten van de webapplicatie, oftewel: Deployment
Ik heb een domein gekocht en mijn webapplicatie is nu zichtbaar via [deze](https://martijn-information-design.nl/) link.

Hiernaast kwam Daniël Staal een gastcollege geven waarbij hij liet zien wat hij maakt bij het bedrijf Climate Adaptation Services (CAS). Hij legt de nadruk op het overbrengen van een verhaal d.m.v. krachtige datavisualisaties. Elementen die hierin voorkwamen zijn bijv het exporteren van een Google Maps route. D.m.v. scrollen wordt de route op een kaart uitgelezen. Ook liet hij zien hoe je met geluid een ondersteunende factor kan zijn in een datavisualisatie.




### Voortgang project
Volgende week wil ik de kaartjes klikbaar maken en een grafiek tonen met data. Deze week heb ik wat meer stappen gemaakt in het ontwikkelen van CSS. het resultaat ziet er als volgt uit: 