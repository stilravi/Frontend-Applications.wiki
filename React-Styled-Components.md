Tijdens een van de eerste lessen werd gezegd dat er meerdere manieren zijn om React Componenten te Stylen. Zo kan er standaard CSS gebruikt worden of SASS maar is het ook mogelijk om een Library genaamd "Styled Components" te gebruiken. Hierbij werd verteld dat je dat alle CSS, JavaScript en HTML op één locatie in het component hebt. Dit vond ik erg interessant en hier ben ik mij vervolgens in gaan verdiepen. Hieronder is kort wat onderzoek en voorbeelden te zien die mij verder kunnen helpen tijdens deze opdracht. Om te kunnen zien hoe ik de Styled Components uiteindelijk heb toegepast verwijs ik je graag door naar de [Styled Components pagina](https://github.com/stilravi/Frontend-Applications/wiki/Styled-Components) in mijn Wiki. In deze pagina is te zien hoe ik dit zelf toe pas en gebruik.

Het voorbeeld wat Styled Components op hun website heeft is als volgt:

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