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