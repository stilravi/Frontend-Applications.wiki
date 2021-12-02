Na wat onderzoek gedaan te hebben ben ik zelf wat gaan proberen met Styled Components. Dit is niet super veel maar ik heb wat kleine dingen geprobeerd. Om te kijken hoe ik de Styled Components toepas ik de uiteindelijk eindopdracht verwijs ik je graag door naar [deze pagina](https://github.com/stilravi/Frontend-Applications/wiki/Pagina's) in mijn Wiki.

Ik heb de Styled Components manier geprobeerd toe te passen op een Button. Van deze button heb ik eerst een Component (Button.js) gemaakt en heb ik vervolgens de "styled-components" geïmporteerd:

<br/>

```javascript
import styled from "styled-components";
```

<br/>

Vervolgens ben ik de ```<StyledButton>``` gaan Stylen op de volgende manier:

<br/>

```javascript
const StyledButton = styled.button`
  padding: 1.5em 4em;
  margin: 2em;
  background-color: ${(props) => (props.primary ? "#0576FF" : "#CEDDE2")};
  border: none;
  font-weight: 600;
  font-size: 0.9em;
  color: ${(props) => (props.primary ? "white" : "black")};
  border-radius: 12px;
  transition: 0.2s ease;
  &:hover {
    opacity: 0.8;
  }
`;
```

<br/>

Zoals te zien is maak ik ook gebruik van props. Dit zijn dingen die ik mee kan geven als ik de Button ergens aan roep. Dit zou op de volgende manier kunnen namelijk:

<br/>

```javascript
<Button primary>Klik hier</Button>
```

<br/>

Nu geef ik namelijk de prop "primary" mee en kan ik dus aangeven dat deze anders gestyled moet worden bijvoorbeeld. Erg handig!!

Vervolgens maak ik een Button Component aan die de Button returned. Dit doe ik op de volgende manier:

<br/>

```javascript
const Button = ({ primary, children }) => {
  return <StyledButton primary={primary}>{children}</StyledButton>;
};
```

<br/>

Als allerlaatste export ik de Button zodat ik deze (net als ik hier ergens boven liet zien) kan aanroepen op de plek waar ik wil. De styling van de Styled Components wordt nu ook meegenomen natuurlijk.

<br/>

```javascript
export default Button;
```

<br/>