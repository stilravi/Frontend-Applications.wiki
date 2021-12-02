Omdat ik React ga gebruiken heb ik hieronder even kort en bondig onderzoek gedaan naar wat precies React is. Hieronder laat ik voornamelijk voorbeelden zien die mij op weg kunnen helpen de komende twee weken.

## Component Based

Op de Website van React is veel te lezen over Componenten. React is Component Based en dat houd in je in React veel verschillende Componenten kan aanmaken die je ook weer overal in je applicatie kan aanroepen. Hieronder is een voorbeeld te zien van hoe React zelf "A Simple Component" gebruikt:

<br/>

```javascript
class HelloMessage extends React.Component {
  render() {
    return (
      <div>
        Hello {this.props.name}
      </div>
    );
  }
}

ReactDOM.render(
  <HelloMessage name="Taylor" />,
  document.getElementById('hello-example')
);
```

<br/>

In zo'n Component kan vervolgens allerlei data meegestuurd worden. Dit kan gedaan worden doormiddel van bijvoorbeeld props. Het voorbeeld hiervan wat React op hun website heeft staan is als volgt:

<br/>

```javascript
class Timer extends React.Component {
  constructor(props) {
    super(props);
    this.state = { seconds: 0 };
  }

  tick() {
    this.setState(state => ({
      seconds: state.seconds + 1
    }));
  }

  componentDidMount() {
    this.interval = setInterval(() => this.tick(), 1000);
  }

  componentWillUnmount() {
    clearInterval(this.interval);
  }

  render() {
    return (
      <div>
        Seconds: {this.state.seconds}
      </div>
    );
  }
}

ReactDOM.render(
  <Timer />,
  document.getElementById('timer-example')
);
```

<br/>

Op dit moment (eerste paar dagen) snap ik nog niet heel veel van wat hier precies staat maar daarom hebben we nog twee weken om dit te gaan leren.

<br/>

## Folder Structure

Verder heb ik gekeken hoe React zelf zegt dat je het beste je componenten en bestanden kan structureren. Zelf zeggen zij op hun website dat dit op twee manieren kan:

<br/>

### Grouping by features or routes

```
common/
  Avatar.js
  Avatar.css
  APIUtils.js
  APIUtils.test.js
feed/
  index.js
  Feed.js
  Feed.css
  FeedStory.js
  FeedStory.test.js
  FeedAPI.js
profile/
  index.js
  Profile.js
  ProfileHeader.js
  ProfileHeader.css
  ProfileAPI.js
```

<br/>

### Grouping by file type

```
api/
  APIUtils.js
  APIUtils.test.js
  ProfileAPI.js
  UserAPI.js
components/
  Avatar.js
  Avatar.css
  Feed.js
  Feed.css
  FeedStory.js
  FeedStory.test.js
  Profile.js
  ProfileHeader.js
  ProfileHeader.css
```

<br/>

Ik ga zelf even kijken de komende dagen / week hoe ik het ongeveer ga structureren maar ik wil wel een duidelijke structuur toepassen waardoor het erg overzichtelijk blijft.