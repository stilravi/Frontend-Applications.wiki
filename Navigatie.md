## Navigatie (Nav.js)
In mijn React App maak ik gebruik van meerdere pagina's om het zo maar even te noemen. Eigenlijk zijn dit helemaal geen aparte pagina's maar zijn dit verschillende componenten die worden ingeladen als je naar een bepaalde url (route) gaat. In mijn Applicatie heb ik dus een ```Nav.js``` voor de navigatie, een ```Home.js``` voor de Home pagina en een ```About.js``` voor de About pagina.

Als eerste ben ik de Navigatie en Routing in de ```Nav.js``` gaan opzetten. Aan het begin van dit bestand importeer ik de benodigde onderdelen via de ```import``` manier:

<br/>

```javascript
import styled from "styled-components";
import { NavLink } from "react-router-dom";
import { FiBarChart2, FiInfo } from "react-icons/fi"; // React Icons
```

<br/>

Hierboven importeer ik dus eerst de ```styled-components``` zodat ik deze kan gaan gebruiken. Vervolgens de ```NavLink``` van react-router-dom (geïnstalleerde package) om gebruik te kunnen maken van de navigatie. Als laatste importeer ik nog wat iconen van react-icons. Dit is een Library die veel iconen heeft wat erg handig is als je even snel wat iconen wilt gebruiken in React.

Vervolgens ben ik de Navigatie (<nav>) gaan stylen met daarbij ook de elementen die in de <nav> zitten. Dit heb ik op de volgende manier gedaan:

<br/>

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

<br/>

Nu ik de Styling gedaan heb moet er natuurlijk een Component gemaakt worden waarin deze Styling uiteindelijk komt te zitten natuurlijk. Het stuk code waarmee ik het Nav Component aanmaak is als volgt:


<br/>

```javascript
// Creating Nav component
const Nav = () => {
  return (
    <header>
      <NavStyled>
        <ul>
          <li>
            <NavLink activeclassname="active" to="/">
              <FiBarChart2 />
              Data visualisation
            </NavLink>
          </li>
          <li>
            <NavLink activeclassname="active" to="/about">
              <FiInfo />
              About
            </NavLink>
          </li>
        </ul>
      </NavStyled>
    </header>
  );
};
```

<br/>

Zoals hierboven te zien is maak ik eigenlijk geen gebruik van ```<nav>``` maar van ```<NavStyled>```. Dit komt omdat ik bovenaan dit document (wat ik net liet zien) de ```<nav>``` aangemaakt heb door ```const NavStyled = styled.nav```. De NavStyled is dus eigenlijk het ```<nav>``` element met de bijbehorende styling. Deze kan ik vervolgens in het Component aanroepen zodat de styling toegepast wordt. 

Ook maak ik gebruik van ```<NavLink>```. Dit is een standaard React Component wat aangeeft dat het om een Navigatie link gaat (een <a> dus). Doormiddel van ```to="/about"``` geef ik aan naar welke pagina (eigenlijk naar welke route / component) het moet gaan.

Met ```activeclassname="active"``` geef ik de class ```active``` mee als de bepaalde link op dat moment actief is. In de CSS (Styled Component dus) heb ik vervolgens deze class weer gestyled.

Verder is er nog te zien dat ik onder andere ```<FiInfo />``` gebruik. Dit zijn simpelweg iconen die ik bovenaan geïmporteerd heb en hier dus laat zien.

<br/>

Als aller laatste exporteer ik het Nav Component zodat dit gebruikt kan worden op andere plekken in de applicatie. Dit doe ik op de volgende manier:

<br/>

```javascript
export default Nav;
```

## Routing (App.js)

Nadat ik in de Nav.js de Navigatie links en Styling heb aangemaakt moet er vervolgens nog in de App.js de Routing aangegeven worden. Als eerste importeer ik weer in dit bestand de benodigde onderdelen:

<br/>

```javascript
import Home from "./Components/Pages/Home";
import About from "./Components/Pages/About";
import Nav from "./Components/Navigation/Nav";
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
```

<br/>

De BrowserRouter, Routes en Route van react-router-dom heb ik nodig om de navigatie uiteindelijk werkend te krijgen in mijn applicatie. Verder importeer ik natuurlijk de Home, About en Nav omdat deze ook gebruikt moeten worden.

Vervolgens heeft React al een functie genaamd App aangemaakt waarin ik de Routing kan gaan zetten. Dit heb ik op de volgende manier gedaan:

<br/>

```javascript
function App() {
  return (
    // Using Router for navigation inside the App
    <Router>
      <div className="App">
        <Nav />
        <Routes>
          <Route path="/" exact element={<Home />} />
          <Route path="/about" element={<About />} />
        </Routes>
      </div>
    </Router>
  );
}
```

<br/>

Het overkoepelende ```<Router>``` element is nodig om de ```<Routes>``` en ```<Route>``` te laten werken. Met het ```<Route>``` element geef ik aan naar welk Component de Route moet gaan als hij die Route aanklikt. In dit geval: ```javascript<Route path="/about" element={<About />} />``` gaat de route "/about" dus naar het About Component wat precies is wat ik wil.

Verder laat ik boven de ```<Routes>``` nog het ```<Nav />``` component in zodat de Navigatie met bijbehorende links hier uiteindelijk komen te staan. Als laatste exporteer ik natuurlijk de App zodat deze uiteindelijk in de index.js ingeladen kan worden:

<br/>

```javascript
export default App;
```

<br/>