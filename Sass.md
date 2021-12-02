Omdat we in de lessen kort over Sass gehad hebben ben ik hier kort naar gaan kijken. Al gauw kwam ik erachter dat ik Styled Components wil gaan gebruiken maar toch heb ik hieronder even kort wat voorbeelden verzameld van hoe Sass precies werkt.

<br/>

## Installing

Sass kan geinstalleerd worden via NPM doormiddel van ```npm install sass```. 

<br/>

## Usage

Het fijne aan Sass is dat je kunt "Nesten". Dit betekend dat je meerdere CSS selectoren in elkaar kunt stoppen soort van. In het geval van bijvoorbeeld een Button kun je dus de Hover en Disabled state er meteen in plaatsen in plaats van het erbuiten aan te roepen. Hieronder even kort een voorbeeld hiervan:

<br/>

```sass
button {
  display: inline-flex
  position: relative
  height: $button-height
  border: none
  vertical-align: middle

  &:hover
    cursor: pointer

  &:disabled
    color: $mdc-button-disabled-ink-color
    cursor: default
    pointer-events: none
}
```

<br/>

Ook kun je Variabelen gebruiken waardoor je maar één keer bijvoorbeeld en kleur hoeft te definiëren. Natuurlijk zijn er nog veel meer handige functies van Sass maar zoveel onderzoek heb ik er niet naar gedaan.