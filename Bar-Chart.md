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

## Creating Bar Chart

## Filter function

## Rendering Bar Chart
