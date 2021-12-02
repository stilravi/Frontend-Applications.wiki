In mijn React App maak ik gebruik van meerdere pagina's om het zo maar even te noemen. Eigenlijk zijn dit helemaal geen aparte pagina's maar zijn dit verschillende componenten die worden ingeladen als je naar een bepaalde url (route) gaat. In mijn Applicatie heb ik dus een ```Nav.js``` voor de navigatie, een ```Home.js``` voor de Home pagina en een ```About.js``` voor de About pagina.

Als eerste ben ik de Navigatie en Routing in de ```Nav.js``` gaan opzetten. Aan het begin van dit bestand importeer ik de benodigde onderdelen via de ```import``` manier:

```javascript
import styled from "styled-components";
import { NavLink } from "react-router-dom";
import { FiBarChart2, FiInfo } from "react-icons/fi"; // React Icons
```

Hierboven importeer ik dus eerst de ```styled-components``` zodat ik deze kan gaan gebruiken. Vervolgens de ```NavLink``` van react-router-dom (geïnstalleerde package) om gebruik te kunnen maken van de navigatie. Als laatste importeer ik nog wat iconen van react-icons. Dit is een Library die veel iconen heeft wat erg handig is als je even snel wat iconen wilt gebruiken in React.

Vervolgens ben ik de Navigatie (<nav>) gaan stylen met daarbij ook de elementen die in de <nav> zitten. Dit heb ik op de volgende manier gedaan:

```javascript
// Styling Nav
const NavStyled = styled.nav`
  background-color: #1a1c1f;
  height: 100vh;
  padding: 4em 2.2em 4em 2em;

  ul {
    padding: 0;
  }

  li {
    list-style-type: none;
    margin-bottom: 1em;
  }

  a {
    color: white;
    padding: 1em;
    text-decoration: none;
    display: flex;
    align-items: center;
    border-radius: 5px;
    transition: 0.2s ease;
    color: #b6b8bf;
  }

  a:hover svg {
    margin-right: 15px;
  }

  svg {
    margin-right: 10px;
    transition: 0.2s ease;
  }

  .active {
    background-color: #3761ed;
    color: white;
  }
`;
```