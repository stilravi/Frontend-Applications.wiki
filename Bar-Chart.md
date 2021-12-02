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

## Styling Bar Chart

## Creating Bar Chart

## Filter function

## Rendering Bar Chart
