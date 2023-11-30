# Week 3
## Maandag 06-11-2023 - Introductie D3
Ik heb vandaag de oefeningen gevolgd die bij dinsdag stonden aangegeven om met D3 te oefenen. Vandaag heb ik mijn eerste grafiekje gemaakt en heb ik de basis van D3 geleerd. Dit wil ik later gaan toevoegen aan mijn eigen grafiek

![image](https://github.com/MartinCage/InformationDesign/assets/118127943/abf265a6-3c50-48b8-b9ce-b905bb1f3138)

```
<style>
  .bar:hover {
    fill: brown;
  }

  svg {
    margin: auto;
  }
</style>
<body>
  <script>
    const dataset = [12, 31, 22, 17, 25, 18, 29, 14, 9];

    const w = 500;
    const h = 120;
    const padding = 60;

    const svg = d3.select("body")
      .append("svg")
      .attr("width", w)
      .attr("height", h);


    svg.selectAll("rect")
       .data(dataset)
       .enter()
       .append("rect")
       .attr("x", (d, i) => i * 30)
       .attr("y", (d, i) => h - d * 3)
       .attr("width", 25)
       .attr("height", (d, i) => d * 3)
       .attr("fill", "navy")
       .attr("class", "bar")
       .append('title')
       .text(d => d)

    svg.selectAll("text")
       .data(dataset)
       .enter()
       .append("text")
       .text((d) => d)
       .attr("x", (d, i) => i * 30 + 4)
       .attr("y", (d, i) => h - (d * 3 - 15))
        .attr("font-size", "11px")
        .attr("font-family", "Verdana")
        .attr("font-weight", "bold")
        .attr("fill", "white");
  </script>
</body>
```


## Woensdag 08-11-2023 - Scales D3
Vandaag heb ik geoefend met het maken van Scales. Ik heb hiervoor oefeningen gedaan die stonden aangegeven voor de dinsdag. Het resultaat is hieronder te zien: 

![image](https://github.com/MartinCage/InformationDesign/assets/118127943/79f3eab4-37da-4ab5-b18a-0b2752ba93db)

```
    const dataset = [[34,78],[109,280],[310,120],[79,411],[420,220],[233,145],[333,96],[222,333],[78,320],[21,123]];
    const w = 500;
    const h = 500;
    const padding = 60;

    const xScale = d3.scaleLinear()
         .domain([0, d3.max(dataset, (d) => d[0])])
         .range([padding, w - padding]);

    const yScale = d3.scaleLinear()
         .domain([0, d3.max(dataset, (d) => d[1])])
         .range([h - padding, padding]);
         
    const svg = d3.select("body")
         .append("svg")
         .attr("width", w)
         .attr("height", h);

    svg.selectAll("circle")
       .data(dataset)
       .enter()
       .append("circle")
       .attr("cx", (d) => xScale(d[0]))
       .attr("cy",(d) => yScale(d[1]))
       .attr("r", (d) => 5)
       .attr("fill", "blue");

    svg.selectAll("text")
       .data(dataset)
       .enter()
       .append("text")
       .text((d) =>  (d[0] + "," + d[1]))
       .attr("x", (d) => xScale(d[0] + 10))
       .attr("y", (d) => yScale(d[1]))
       .attr("font-weight", "bold")
       .attr("font-family", "Verdana")
       .attr("font-size", "12");

    const xAxis = d3.axisBottom(xScale);
    
    const yAxis = d3.axisLeft(yScale);
    
    svg.append("g")
       .attr("transform", "translate(0," + (h - padding) + ")")
       .call(xAxis);

    svg.append("g")
       .attr("transform", "translate(" + padding + ",0)")
       .call(yAxis)
```

## Vrijdag 10-11-2023 - Interactieve D3
Deze les was een gastcollege van Robert Spier. Hij heeft ons een aantal voorbeelden laten zien wat je kunt doen om je grafiek interactiever te maken. Het eerste onderwerp dat hij heeft behandeld zijn de parameters bij functies in D3.

Vervolgens heeft hij laten zien wat je kunt doen met events. Er zijn meerdere events om je grafiek interactiever te maken, zoals:
- MouseOver: Hover met je muis op een element
- MouseOut: Hover met je muis van een element af
- Click: Click event
- .text(): D.m.v. de .text functie kan je de waarde van een element toepassen als een text element
- .transition: Voeg een animatie toe zoals een fade-in op je grafiek
- .append(): Plak elementen aan een ander element vast

Je kunt bijvoorbeeld een mouseOver interactie toevoegen dat als je met je muis over een balkje gaat van een bar chart je de waarde kunt zien van dat specifieke balkje.

Als laatste onderwerp heeft hij een complex onderwerp geïntroduceerd, namelijk de .join() functie. Hiermee kan je de prestatiesnelheid verbeteren en nog leukere animaties maken. De join functie komt met een enter, update en exit methode. Dit vond ik erg lastig om te begrijpen.

- Enter: Maakt HTML elementen aan
- Update: Past bestaande elementen aan
- Exit: Haalt onnodige punten weg
