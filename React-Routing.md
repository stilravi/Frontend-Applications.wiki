Nadat ik mij iets meer in React Routing heb verdiept ben ik zelf wat gaan proberen. Deze Routing heb ik vervolgens ook in de Definitieve Eindopdracht gebruikt. Deze Routing code ziet er als volgt uit:

<br/>

```javascript
    <Router>
      <div className="App">
        <Nav />
        <Routes>
          {/* <Routes> is new since v.6 of React Router (<Switch> was used before in v.5)*/}
          <Route path="/" exact element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/contact" element={<Contact />} />
        </Routes>
      </div>
    </Router>
```

<br/>

De ```<Route>``` elementen zorgen ervoor dat de gebruiker naar het juiste "path" gaat en dat er het juiste component ingeladen wordt. Ook heb ik in de ```Nav.js``` nog de navigatie links toegevoegd met iconen die ik vanuit een React Library importeer:

<br/>

```javascript
      <NavStyled>
        <ul>
          <li>
            <Link to="/">
              <FiHome />
              Home
            </Link>
          </li>
          <li>
            <Link to="/about">
              <FiInfo />
              About
            </Link>
          </li>
          <li>
            <Link to="/contact">
              <FiAtSign />
              Contact
            </Link>
          </li>
        </ul>
      </NavStyled>
    </header>
```

<br/>

De elementen als ```<FiAtSign />```,```<FiInfo />``` en ```<FiHome />``` zijn de iconen die ik gebruik.