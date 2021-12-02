Tijdens een van de eerste lessen werd gezegd dat er meerdere manieren zijn om React Componenten te Stylen. Zo kan er standaard CSS gebruikt worden of SASS maar is het ook mogelijk om een Library genaamd "Styled Components" te gebruiken. Hierbij werd verteld dat je dat alle CSS, JavaScript en HTML op één locatie in het component hebt. Dit vond ik erg interessant en hier ben ik mij vervolgens in gaan verdiepen. Hieronder is kort wat onderzoek en voorbeelden te zien die mij verder kunnen helpen tijdens deze opdracht. Om te kunnen zien hoe ik de Styled Components uiteindelijk heb toegepast verwijs ik je graag door naar de [Styled Components pagina](https://github.com/stilravi/Frontend-Applications/wiki/Styled-Components) in mijn Wiki. In deze pagina is te zien hoe ik dit zelf toe pas en gebruik.

Het voorbeeld wat Styled Components op hun website heeft is als volgt:

<br/>

```javascript
const Button = styled.a`
  /* This renders the buttons above... Edit me! */
  display: inline-block;
  border-radius: 3px;
  padding: 0.5rem 0;
  margin: 0.5rem 1rem;
  width: 11rem;
  background: transparent;
  color: white;
  border: 2px solid white;

  /* The GitHub button is a primary button
   * edit this to target it specifically! */
  ${props => props.primary && css`
    background: white;
    color: black;
  `}
`
```
```javascript
render(
  <div>
    <Button
      href="https://github.com/styled-components/styled-components"
      target="_blank"
      rel="noopener"
      primary
    >
      GitHub
    </Button>

    <Button as={Link} href="/docs">
      Documentation
    </Button>
  </div>
)
```

<br/>

Dit is zeker een manier om het te gebruiken maar al snel kwam ik er wel achter dat Styled Components op veel verschillende manieren te gebruiken is. Uiteindelijk komt het natuurlijk op hetzelfde neer maar in veel verschillende Tutorials zag ik dat iedereen het weer een beetje anders gebruikt had.

Het handige van Styled Components is dat je in het JavaScript Component weer CSS kan typen wat ervoor zorgt dat je geen aparte Stylesheet hoeft te gebruiken. Vervolgens kun je in die CSS (Wat dus eigenlijk JavaScript is) ook weer JavaScript gebruiken wat je Styling heel erg dynamisch kan maken etc.

Hieronder is een voorbeeld te vinden die ik online gevonden heb waarin dat goed te zien is. Vervolgens ben ik de opzet van dit voorbeeld uiteindelijk gaan gebruiken in mijn eigen oefeningen en uiteindelijke eindopdracht.

```javascript
import styled from "styled-components";

const StyledButton = styled.button`
  min-width: 200px;
  border: none;
  font-size: 18px;
  padding: 7px 10px;
  /* The resulting background color will be based on the bg props. */
  background-color: ${props => props.bg === "black" ? "black" : "blue";
`;

function Profile() {
  return (
    <div>
      <StyledButton bg="black">Button A</StyledButton>
      <StyledButton bg="blue">Button B</StyledButton>
    </div>
  )
}
```