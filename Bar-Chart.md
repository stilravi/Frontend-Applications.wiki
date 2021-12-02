Hieronder beschrijf ik hoe ik de uiteindelijke Bar Chart gemaakt heb en leg ik uit hoe ik dit ongeveer gedaan heb. Ik heb het voor gemak even onderverdeeld in een aantal kopjes zodat dit wat overzichtelijker te lezen valt. 

## Fetch
Om uiteindelijk Data in de Datavisualisatie te laten zien ben ik Data gaan ophalen uit de PunkAPI doormiddel van een Fetch. Deze Fetch heb ik in een ```useEffect()``` gezet zodat deze Fetch op te roepen valt en dit is ook hoe je er in React mee kan werken. Ik had beter een Dataprovider kunnen gebruiken zodat de Data meteen overal te gebruiken is alleen heb ik dat nu even niet gedaan omdat ik dit anders waarschijnlijk niet ging redden qua tijd.

Als eerste importeer ik zoals altijd weer de benodigde onderdelen die ik ga gebruiken:

<br/>

```javascript
import { useEffect, useState } from "react";
```
<br/>

Vervolgens maak ik een useData aan waarin ik een useEffect heb gezet. Daarin staat vervolgens weer de Fetch. Dit heb ik op de volgende manier gedaan:

<br/>

```javascript
export const useData = () => {
  const [data, setData] = useState(null);

  // useEffect with a Fetch inside
  useEffect(() => {
    fetch("https://api.punkapi.com/v2/beers")
      .then((response) => response.json())
      .then((data) => {
        setData(data); // Setting the Data
      });
  }, []);

  // Returning the Data
  return data;
};
```

<br/>

Zoals hierboven te zien is return ik de data met ```return data;``` zodat ik de data vervolgens ergens kan gaan gebruiken als ik deze oproep.

<br/>

## Imports

In het ```BarChart.js``` bestand heb ik alle code gezet die nodig is voor het maken van de uiteindelijke BarChart. Helemaal bovenin importeer ik weer alle benodigde onderdelen:

<br/>

```javascript
import React, { useEffect, useState, useRef } from "react";
import * as d3 from "d3";
import { useData } from "./useData";
import styled from "styled-components";
```

Als eerste importeer ik natuurlijk React en een aantal bijbehorende onderdelen. Vervolgens importeer ik natuurlijk ook D3 omdat ik hiervan gebruik ga maken bij het maken van de Bar Chart. Daarna importeer ik de useData. Dit is de Data die ik eerder met een Fetch heb binnengehaald. Als laatste importeer ik nog de styled-components zodat ik de Bar Chart ook zelf kan gaan stylen.

<br/>

## Styling Bar Chart

Omdat ik zelf de Bar Chart ook nog een beetje wil gaan Stylen heb ik eerst een Styled Component aangemaakt waarin ik wat elementen van de Bar Chart style. Dit heb ik op de volgende manier gedaan:

<br/>

```javascript
// Styling Bar Chart
const StyledBarChart = styled.div`
  text {
    font-family: "Outfit", sans-serif;
    font-size: 12px;
    color: #4e4e4e;
  }

  .x .tick line {
    stroke-width: 1;
    stroke: #d8d8d8;
    fill: none;
  }

  .y .tick line {
    visibility: hidden;
  }

  .axis > path {
    stroke-width: 2;
    stroke: #d8d8d8;
    fill: none;
  }
`;
```

<br/>

Ook heb ik nog een Checkbox die ik wil gaan stylen. Dit heb ik ook nog gedaan:

<br/>

```javascript
// Styling Checkbox label & Input
const StyledCheckbox = styled.label`
  position: absolute;
  top: 65px;
  left: 30px;
  font-family: "Outfit", sans-serif;
  font-size: 16px;
  color: #4e4e4e;
  margin-top: 0px;
  cursor: pointer;

  input {
    margin-right: 10px;
  }
`;
```

<br/>

## Creating Bar Chart

Hierna ben ik de Bar Chart gaan aanmaken met om te beginnen het volgende stuk code:

<br/>

```javascript
// Creating Bar Chart
const Chart = () => {
  const d3Chart = useRef();
  const apiData = useData();
  const [shownData, setShownData] = useState();
  const [d3Tools, setD3Tools] = useState({});
```

<br/>

Met ```useRef()``` refereer ik naar de ```<svg>``` die ik onderaan dit bestand return. Zo weet React dat het om die SVG gaat en wordt die ook uiteindelijk gebruikt voor alles. Vervolgens maak ik een const genaamd ```apiData``` aan. Dit is de Data die komt uit de Fetch (useData()). Vervolgens "set" ik de apiData als "shownData". Dit doe ik omdat ik wil dat de shownData uiteindelijk de data moet zijn die uiteindelijk getoond wordt. Deze data kan veranderen omdat er dus ook gefilterd kan worden. Dan is op dat moment maar een bepaald deel te zien bijvoorbeeld .

Vervolgens definieer ik in een useEffect() alle D3 elementen die nodig zijn. Dit is bijna dezelfde code die ik gebruikt heb bij de D3 visualisatie van het vorige vak. Daarom refereer ik voor verdere uitleg over deze code naar de [Wiki Pagina](https://github.com/stilravi/Frontend-Data/wiki/Final-Bar-Chart) van Frontend Data waar ik dit allemaal uitleg. Deze code ziet er trouwens als volgt uit:

<br/>

```javascript
// Creating Bar Chart
const Chart = () => {
  const d3Chart = useRef();
  const apiData = useData();
  const [shownData, setShownData] = useState();
  const [d3Tools, setD3Tools] = useState({});

  // Creating useEffect for defining everything
  useEffect(() => {
    const margin = { top: 80, bottom: 10, left: 200, right: 20 };
    const width = 850 - margin.left - margin.right;
    const height = 630 - margin.top - margin.bottom;

    // Creates SVG with "heigt" and "width" attribute
    const svg = d3
      .select(d3Chart.current)
      .attr("width", width + margin.left + margin.right)
      .attr("height", height + margin.top + margin.bottom);

    // Creates <g> inside the <svg> with transform attribute
    const g = svg
      .append("g")
      .attr("transform", `translate(${margin.left},${margin.top})`);

    // Scales setup
    const xscale = d3.scaleLinear().range([0, width]);
    const yscale = d3.scaleBand().rangeRound([0, height]).paddingInner(0.4);

    // Axis setup
    const xaxis = d3.axisTop().scale(xscale).tickSizeOuter([0]);
    const g_xaxis = g.append("g").attr("class", "x axis");
    const yaxis = d3.axisLeft().scale(yscale).tickSizeOuter([0]);
    const g_yaxis = g.append("g").attr("class", "y axis");

    // Color Scale
    const colorScale = d3
      .scaleSequential(d3.interpolateRgb("#C6D6FF", "#3A4FCF"))
      .domain([0, 25]);

    // Setting D3Tools so they can be used outside the useEffect (i know the is a better way for doing this :) )
    setD3Tools({
      xscale,
      yscale,
      g_xaxis,
      g_yaxis,
      xaxis,
      yaxis,
      colorScale,
      svg,
    });
  }, []);
```

<br/>

Zoals te zien is aan het eind bij setD3Tools zet ik een aantal variabelen neer. Dit doe ik omdat ik wil dat deze ook buiten de useEffect aangeroepen kunnen worden aangezien D3 deze nodig heeft bij het maken van de SVG. Ik weet dat dit een redelijk omslachtige manier is om te doen maar omdat ik de code gebruikt heb van de vorige visualisatie liep ik tegen wat problemen op waar Jelle en Melvin me mee geholpen hebben om het op deze manier te doen.

Aan het eind voeg ik nog de "Scales" toe en roep ik deze vervolgens aan met een Transition zodat dit er wat mooier uitziet. Dit heb ik zo gedaan: 

<br/>

```javascript
 // Setting scales and color scale
    xscale.domain([0, d3.max(shownData, (d) => d.abv)]);
    yscale.domain(shownData.map((d) => d.name));
    colorScale.domain([0, d3.max(shownData, (d) => d.abv)]);

    // Calling scales with transition
    g_xaxis.transition().call(xaxis);
    g_yaxis.transition().call(yaxis);
```

<br/>

Vervolgens Select ik de "group" in de "svg" en voeg ik daar de data en benodigde attributen toe:

<br/>

```javascript
svg
  .select("g")
  .selectAll("rect")
  .data(shownData, (d) => d.name)
  .join("rect")
  .transition()
  .attr("height", yscale.bandwidth())
  .attr("width", (d) => xscale(d.abv))
  .attr("y", (d) => yscale(d.name))
  .attr("fill", (d, i) => colorScale(d.abv));
```

<br/>

## Filter function

Ook heb ik nog een Filter functie toegevoegd. Deze functie kijkt of de Checkbox ge-checked is en laat vervolgens alleen de biertjes zien die onder de 8% alcohol hebben. Als die checkbox niet ge-checked is laat hij gewoon de normale data zien. Dit is het volgende stukje code:

<br/>

```javascript
// Function for filtering beers under 8% alcohol
const handleInputChange = (event) => {
  console.log(event.currentTarget.checked);
  if (event.currentTarget.checked) {
    setShownData(apiData.filter((d) => d.abv < 8));
  } else {
    setShownData(apiData);
  }
};
```

<br/>

## Returning Bar Chart

Aan het eind moet de Bar Chart natuurlijk ook ge-returned en geëxporteerd worden zodat deze vervolgens in de ```Home.js``` aangeroepen kan worden. Dit doe ik met het volgende stuk code:

<br/>

```javascript
  return (
    <StyledBarChart>
      <StyledCheckbox>
        <input
          type="checkbox"
          name="beers"
          value="1"
          id="filter-beers-only"
          onChange={handleInputChange}
        />
        Only show beers under 8% alcohol
      </StyledCheckbox>
      <svg ref={d3Chart}></svg>
    </StyledBarChart>
  );
};

export default Chart;
```

<br/>

Hierboven is goed te zien dat ik de Styled Components genaamd ```<StyledBarChart>``` en ```<StyledCheckbox>``` toe pas. Hierdoor ziet de Bar Chart er uiteindelijk wat mooier uit. Aan het eind exporteer ik de Chart natuurlijk weer.