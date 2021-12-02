Zoals al eerder benoemd heb ik dus een soort van twee pagina's in mijn Applicatie. Dit zijn geen echte pagina's maar Componenten die doormiddel van de Routing ingeladen worden. Hieronder laat ik even kort zien hoe de opzet van deze twee pagina's (Componenten dus) er uiteindelijk uitzien.

Als eerste importeer ik zoals altijd weer de benodigde onderdelen die ik ga gebruiken op deze manier:

<br/>

```javascript
import styled from "styled-components";
import Chart from "../BarChart/BarChart";
import Title from "../Text/Title";
```

<br/>

Vervolgens Style ik de Home (wat in dit geval het <main> element is) op deze manier:

<br/>

```javascript
// Styling Home
const StyledHome = styled.main`
  background-color: white;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
`;
```

<br/>

Daarna maak ik het Home Component aan die doormiddel van ```<StyledHome``` de styling toepast die ik hierboven aangegeven heb:

<br/>

```javascript
// Creating Home component and returning it with the styles
const Home = () => {
  return (
    <StyledHome>
      <Title>Alchohol percentage of Brewdog beers</Title>
      <Chart />
    </StyledHome>
  );
};
```

<br/>

Als laatste exporteer ik het Home Component zodat ik deze weer ergens anders kan importeren en inladen in de applicatie:

<br/>

```javscript
export default Home;
```

<br/>