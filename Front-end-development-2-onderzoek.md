# Progressive Enhancement
Bij Progressive Enhancement gaat het er vooral om dat er een goede ondergrond staat voor een website, en dat hier steeds verbeteringen aan worden toegevoegd. Je begint met html, voegt dingen toe met CSS en uiteindelijk Javascript. Dit moet zo gebeuren dat de bezoeker de website nog steeds kan gebruiken ook al staat Javascript of CSS bij de persoon zijn/haar browser uit. De focus ligt echt bij de content. 

### Html
Html kan je zien als de eerste laag. Hier wordt vooral gefocust op de tekst. Mensen die bijvoorbeeld een voice over gebruiken kunnen hier makkelijk doorheen. 

### CSS
De CSS zorgt voor het uiterlijk van de website. Hiermee zet je jouw visuele representatie op. 

### Javascript
En als laatste kan je Javascript toevoegen. Dit zorgt alleen voor 'enhanced usability'. Hieronder zal ik een voorbeeld geven met mijn eigen website.


![](https://github.com/MariaS20/Blok-Tech/blob/master/images/Schermafbeelding%202020-06-28%20om%2008.39.23.png)

Hier zie je dat ik de CSS en Javascript niet heb toegepast. Het ziet er erg kaal uit maar het formulier functioneert wel. 

HTML en CSS
![](https://github.com/MariaS20/Blok-Tech/blob/master/images/Schermafbeelding%202020-06-28%20om%2008.38.01.png)

Met de CSS kan ik echt mijn stijl hier aan toepassen, de knoppen wat mooier maken en vooral dingen in het midden zetten etc.

HTML, CSS en Javascript
![](https://github.com/MariaS20/Blok-Tech/blob/master/images/Schermafbeelding%202020-06-28%20om%2008.37.26.png)

Bij de foto hierboven zie je een klein verschil. Ik heb alle vragen niet meer onder elkaar staan maar in tabs. Zo kan de gebruiker goed zien welke vraag hij/zij moet invullen, ook heb ik kleine dingen aangepast zoals het rood worden van een input blokje zodat de gebruiker deze niet vergeet. Hier maak ik dus gebruik van Progressive Enhancement. 

Bron:
Dwyer, S. Progressive Enhancement: What It Is, And How To Use It? (2009). Geraadpleegd op 26 juni 2020, van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/


***


# Scope
Er zijn twee soorten scopes:
* Local Scope
* Global Scope

Variablen die gedeclareerd worden in een functie zijn in de Local scope, variabelen die buiten de functie worden gedeclareerd zijn in de Global scope.  

### Local Scope
Wanneer een variabele in de Local Scope wordt gedeclareerd kan deze niet in andere functies worden aangeroepen. Dit betekent dat er 2 dezelfde variabelen kunnen zijn in verschillende functies.

``` // Global Scope
function someFunction() {
    // Local Scope #1
    function someOtherFunction() {
        // Local Scope #2
    }
}

// Global Scope
function anotherFunction() {
    // Local Scope #3
}
// Global Scope
 ```

### Global Scope
Zodra je begint te typen in jouw javascript document zit je al in de Global Scope. Een variabele is dan ook buiten een functie aangegeven. Er bestaat daarom ook maar een Global Scope. 

Hieronder geef ik de variabele buiten de functie aan. Daarna kan ik de variabele gebruiken in een functie.

```
var eten = 'pizza';

console.log(eten); 

function logEten() {
    console.log(eten); 
}

logEten();
```

Conlusie, waneer een variabele in de functie wordt aangegeven kan deze niet hierbuiten gebruikt worden, dit heet de Local scope. Wanneer een variabele buiten de functie wordt aangegeven kan deze wel hierbuiten gebruikt worden, dit heet de Global scope. 

Bron: 
Ahmed, H. Understanding Scope in JavaScript. (2017). Geraadpleegd op 27 juni 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript#toc-local-scope


***


# Context
Context is de waarde van het `this` keyword die verwijst naar het object die momenteel bezit over de uitgaande code of functie. De werking van context ligt ook vaak aan hoe de functie wordt aangeroepen. 

`this` "de this keyword verwijst naar object waar het toe behoord.

```
var obj = {
    foo: function() {
        return this;   
    }
};

obj.foo() === obj; // true
```

Bron:
Gupta, D. (2019, 6 januari). Understanding Javascript ‘this’ keyword (Context). Geraadpleegd op 26 juni 2020, van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786


***


# Closures
Een closure is een combinatie van een functie die gebundeld is met zijn omgeving. Een closure geeft je toegang tot een outer function's scope vanuit een inner function.

Om een closure te gebruiken moet je een functie declareren in een andere functie en deze vervolgens bloot stellen. Dit kan door de functie te returnen of door de functie door te geven aan een andere functie. 

```
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12
```

In dit voorbeeld zijn add5 en add10 closures. Ze hebben dezelfde 'body definition', maar beiden slaan ze een andere lexical environment op. 

'Lexical environment' is created every time you create a scope using the curly brackets {}. It can be nested: {{…}} 


bron: 
MDN Contributers. Closures. (2020). Geraadpleegd op 29 mei 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

Ram, P. (2019). Geraadpleegd op 27 juni 2020. A simple guide to help you understand closures in JavaScript, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4#:%7E:text=A%20closure%20is%20a%20feature,to%20the%20outer%20function’s%20variables

Javascript Teacher. (2018). Geraadpleegd op 27 juni 2020. JavaScript Tutorial — Lexical Environment, van https://medium.com/@js_tut/javascript-tutorial-lexical-environment-3ee161bb2295


***


# Hoisting
Functies en variabelen zijn hoisted in JavaScript. Hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope verplaatst worden (globale scope of de scope van de huidige functie).

Dit betekent dat men een functie of een variabele kan gebruiken voordat ze gedeclareerd is. Met andere woorden: een functie of een variabele kan gedeclareerd worden nadat ze al is gebruikt.

Hieronder een voorbeeld van het hoisten van variabelen:
```
hoist = 2
var hoist;

```

Hieronder een voorbeeld van het hoisten van een functie:
```
hoistVoorbeeld(); 

function hoistVoorbeeld() {
  console.log("Voorbeeld van hoisting");
}
```

Bij beide voorbeelden is te zien dat eerst een variabele gebruikt wordt voordat ze zijn gedeclareerd. 

bron: 
MDN Contributers. Hoisting.(2019) Geraadpleegd op 25 juni 2020, van https://developer.mozilla.org/nl/docs/Glossary/Hoisting


***


# Prototypes in Javascript
Wanneer er een functie wordt gecreëerd in Javascript, voegt de Javascript engine een prototype property hieraan toe. Deze property is een object en wordt het prototype object genoemd. 

### Eigenschappen 
`Object.prototype.constructor` 

Beschrijft de functie dat het object's prototype aanmaakt.

`Object.prototype._proto_` 

Wijst aan het object welke was bebruikt als prototype wanneer het object was geinstantieerd.

`Object.prototype._noSuchMethod_` 

Laat het toe om een functie te definiëren dat zal worden uitgevoerd wanneer een ongedefinieerd lid van een object word geroepen als een methode. 

bron: Mishra, R. (2017, 4 mei). Prototypes in Javascript. Geraadpleegd op 26 juni 2020, van https://medium.com/better-programming/prototypes-in-javascript-5bba2990e04b

***


# Higher Order Function
Functions that operate on other functions, either by taking them as arguments or by returning them, are called higher-order functions. Since we have already seen that functions are regular values, there is nothing particularly remarkable about the fact that such functions exist. The term comes from mathematics, where the distinction between functions and other values is taken more seriously.

Higher-order functions allow us to abstract over actions, not just values. They come in several forms. For example, we can have functions that create new functions.

```
function greaterThan(n) {
  return m => m > n;
}
let greaterThan10 = greaterThan(10);
console.log(greaterThan10(11));
// → true

```

bron: Haverbeke, M. (2019). Eloquent Javascript. San Fransisco: William Pollock.
