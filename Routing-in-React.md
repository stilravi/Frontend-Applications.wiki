Ik ben van plan om meerdere pagina's te gaan toevoegen in mijn React Applicatie. Inmiddels heb ik wel al door dat dit heel anders gaat dan een standaard html pagina aanmaken met een bepaalde naam. In React maak je namelijk een Component aan die vervolgens op de desbetreffende pagina ingeladen wordt. Doormiddel van Routing kun je bij dat Component komen soort van en wordt dat Component als pagina soort van ingeladen.

React Routing is iets wat niet standaard bij React zit maar het is een package die je los moet installeren via npm bijvoorbeeld. Dit kan op de volgende manier:

```npm install react-router-dom```

Een voorbeeld wat ik online heb gevonden waar ik wat inspiratie uit kan halen ziet er als volgt uit:

<br/>

```javascript
<Router>
      <div>
        <nav>
          <ul>
            <li>
              <Link to="/">Home</Link>
            </li>
            <li>
              <Link to="/about">About</Link>
            </li>
            <li>
              <Link to="/users">Users</Link>
            </li>
          </ul>
        </nav>

        {/* A <Switch> looks through its children <Route>s and
            renders the first one that matches the current URL. */}
        <Switch>
          <Route path="/about">
            <About />
          </Route>
          <Route path="/users">
            <Users />
          </Route>
          <Route path="/">
            <Home />
          </Route>
        </Switch>
      </div>
    </Router>
```

<br/>

Toen ik dit zelf ben gaan toepassen kwam ik erachter dat ```<Switch>``` niet meer in de nieuwe versie (v6) gebruikt wordt. Dit is namelijk nu ```<Routes>``` geworden. Alleen een kwestie van even de naam veranderen dus.