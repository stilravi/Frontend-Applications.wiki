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

```javascript
export default Home;
```

<br/>

Bij de About.js doe ik eigenlijk bijna hetzelfde als hierboven alleen dan natuurlijk weer met iets andere componenten en styling. Dit doe ik op de volgende manier:

<br/>

```javascript
import styled from "styled-components";
import Paragraph from "../Text/Paragraph";
import Title from "../Text/Title";

// Styling About
const StyledAbout = styled.main`
  background-color: white;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
`;

// Creating About Component
const About = () => {
  return (
    //Rendering the StyledAbout (a Styled Component)
    <StyledAbout>
      <Title>About this Data visualisation</Title>
      <Paragraph>
        {" "}
        This Data visualisation uses 25 different kind of beers from the Brewdog
        Brewery. These 25 beers are comming from the Punk API. You can get
        things like "Alcohol percentage", "Name", "Brewery" and much more from
        this API.
        <br />
        <br />
        This Data visualisation was made by Ravi Stil. You can find the
        documentation on Github by clicking the following link:
        <br />
        <br />
        <a
          href="https://github.com/stilravi/Frontend-Applications"
          target="_blank"
          rel="noreferrer"
        >
          Github documentation
        </a>
      </Paragraph>
    </StyledAbout>
  );
};

export default About;

```

<br/>

## Title en Paragraph

Zoals te zien is maak ik gebruik van de ```<Title />``` en ```<Paragraph />``` Componenten. Dit zijn Componenten die ik eigenlijk op precies dezelfde manier als hierboven gemaakt heb. Hieronder laat ik even kort zien hoe ik bijvoorbeeld het ```<Title />``` Component gemaakt heb:

<br/>

```javascript
import React from "react";
import styled from "styled-components";

// Styling Title
const StyledTitle = styled.h1`
  color: red;
  font-family: "Outfit", sans-serif;
  font-weight: 600;
  font-size: 1.5em;
  color: #1b1b1b;
  position: absolute;
  top: 10px;
  left: 30px;
`;

// Creating Title component
const Title = ({ children }) => {
  return <StyledTitle>{children}</StyledTitle>;
};

export default Title;

```

<br/>
