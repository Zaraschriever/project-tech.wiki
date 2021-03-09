## Progressive Enhancement Findings

Progressive Enhancement, ook wel de PE-strategie is een strategie in de webdesign die de nadruk legt op webcontent. Het doel hiervan is om het web voor iedereen bruikbaar te maken, iedereen moet de belangrijkste content op een pagina kunnen zien. Dit wordt gedaan door de content van de pagina (tekst, foto's, etc) te scheiden van de semantiek. 

Iedereen krijgt dus in ieder geval de content van de pagina te zien, de meer genuanceerde en technische presentatie lagen worden daarna geleidelijk toegevoegd naar mate de browser en internetverbinding dit toelaat.

**Kernprincipes van progressive enhancement**
* Basisinhoud moet toegankelijk zijn voor alle webbrowsers.
* De basisfunctionaliteit moet toegankelijk zijn voor alle webbrowsers.
* Dunne, semantische opmaak bevat alle inhoud.
* Verbeterde lay-out wordt geleverd door extern gekoppelde CSS.
* Verbeterd gedrag wordt geleverd door onopvallend , extern gekoppeld JavaScript.
* De voorkeuren van de webbrowser van de eindgebruiker worden gerespecteerd.

**Bronnen**

freeCodeCamp.org. (2018, 7 november). What is Progressive Enhancement, and why it matters. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/

Wikipedia contributors. (2021, 8 februari). Progressive enhancement. Wikipedia. https://en.wikipedia.org/wiki/Progressive_enhancement

## Codeplan

![](https://github.com/Zaraschriever/project-tech/blob/main/project-tech/images/codeplan.png)

## Feedback

## Scope 
Een scope bepaalt welke variabelen tijdens de uitvoer van het script zichtbaar zijn op de server, ook bepaalt het bij welk object de code hoort. Hierdoor bepaald scope de zichtbaarheid van variabelen en andere bronnen in codes. Dit zorgt onder andere voor beveiliging van je code. Maar het bevorderd ook de efficiëntie van je code en helpt bij het opsporen van bugs.

In JavaScript zijn er twee soorten scope; 
- Local scope: variabelen die binnen een functie zijn gedefinieerd
- global scope: variabelen die buiten een functie zijn gedefinieerd 

**Local scope**

Een local scope kan je alleen gebruiken in de functie waarin die staat, je kan hierdoor variabelen met dezelfde naam in verschillende functies gebruiken. Omdat de variabelen binnen een functie zijn gedefinieerd zijn deze niet zichtbaar en toegankelijk van buiten de functie.

Doordat de variabelen in de functie zijn gedefinieerd, kan je variabelen dezelfde naam geven als ze in verschillende functies gebruikt. De variabelen worden gemaakt op het moment dat de functie start en wordt weer verwijderd wanneer deze voltooid is.

```ruby
 function sayHello () {
  const hello = 'hello'
}
```

**Global scope**

Omdat een global scope buiten een functie staat kan je deze in alle functies gebruiken. Omdat de variabelen buiten de functie staan hebben alle scripts en functies op de webpagina er toegang tot.

Globale variabelen worden pas verwijderd wanneer het browservenster wordt afgesloten in tegenstelling tot bij de local scope. 

```ruby
  const hello = 'hello'

 function sayHello () {
}
```

**Bronnen**

JavaScript Scope. (z.d.). www.w3schools.com. Geraadpleegd op 18 februari 2021, van https://www.w3schools.com/js/js_scope.asp

javascript - Scope. (z.d.). peterned.home.xs4all.nl. Geraadpleegd op 22 februari 2021, van https://peterned.home.xs4all.nl/tutorial/scope.html

## Context
Scope en context lijken op elkaar, maar zijn niet hetzelfde, het verschil is dat scope betrekking heeft op de functie en context verwijst naar het object waar een functie bij hoort. Context wordt bepaald door hoe een functie wordt aangeroepen. Elke functie bevat zowel een scope als een context.

Context is de waarde van het trefwoord `this`, dat is een verwijzing naar het object dat de momenteel uitgevoerde code of functie waarnaar gekeken wordt, "bezit".

De waarde van het `this` trefwoord hangt af van het object waarop de functie wordt uitgevoerd, `this` heeft daarom ook verschillende waardes afhankelijk van waar het gebruikt wordt.

```ruby
var obj = {
    foo: function() {
        return this;   
    }
};

obj.foo() === obj;
``` 

Een functie kan ook aangeroepen worden met `new`, in plaats van `obj`. Hiermee maak je van een object een instantie, dat kan je zien in de volgende code.

```ruby
function foo() {
    alert(this);
}

foo()
new foo() 
``` 

**Bronnen**

Gupta, D. (2021, 22 februari). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Medium. https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786

Witkowski, M. (2021, 22 februari). The many faces of `this` in javascript - Pragmatists. Medium. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e

## Closure
Closure de combinatie van een functieobject en een scope, deze heeft toegang tot de variabele vanuit de scope van een andere functie. Closure geeft vanuit de functie toegang tot de buitenste scope. Door een functie binnen een functie te zetten, kan je hier dus toegang tot krijgen. 

Met behulp van closure is het mogelijk om bijvoorbeeld de privacy van gegevens te bewaren. Wanneer je closure gebruikt zit de `inner function` namelijk in de `outer function`. De `inner function` heeft wel toegang tot de `outer function` waarin deze zich bevindt, maar van buiten de functie heb je hier geen toegang toe.

```ruby
function buildName(name) { 
    var greeting = "Hello, " + name + "!"; 
    var sayName = function() {
        var welcome = greeting + " Welcome!";
        console.log(greeting); 
    };
    return sayName; 
}

var sayMyName = buildName ( "John" );
```
In het voorbeeld hier boven in `sayName` de `inner function` en `buildName` de `outer function`. De innerfunction heeft zoals je kan zien nu toegang tot de variabelen in de outerfunction. De variabelen uit beide functies vormen namelijk samen de return.

**Bronnen**

Closures in Javascript for beginners. (z.d.). CodinGame. Geraadpleegd op 5 maart 2021, van https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners

JavaScript Function Closures. (z.d.). www.w3schools.com. Geraadpleegd op 6 maart 2021, van https://www.w3schools.com/js/js_function_closures.asp

JavaScript Tutorials. (z.d.). JavaScript Closures 101: What is a closure? YouTube. Geraadpleegd op 8 maart 2021, van https://www.youtube.com/watch?v=yiEeiMN2Khs

Web Dev Simplified. (2021, 8 maart). Learn Closures In 7 Minutes. YouTube. https://www.youtube.com/watch?v=3a0I8ICR1Vg

## Hoisting
Hoisting is een JavaScript-mechanisme waarbij variabelen en functie verklaringen naar boven worden geplaatst voordat de code wordt uitgevoerd. Het wordt niet letterlijk bovenaan de code geplaatst, het blijft staan op de plek waar het getypt is. Hoisting zorgt er alleen voor dat deze variabelen en functie verklaringen als eerst uitgevoerd worden.

Kijk maar naar de volgende voorbeelden;

```ruby
function myName(name) {
  console.log("My name is " + name);
}

myName("Zara");
```

```ruby
myName("Zara");

function myName(name) {
  console.log("My name is " + name);
}

```

Beide codes doen precies hetzelfde, ondanks dat bij de ene `myName` boven de functie staat en bij de andere eronder. Dit zou niet het geval zijn als er geen hoisting zou zijn.

**Bronnen**

JavaScript Hoisting. (z.d.). www.w3schools.com. Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_hoisting.asp

Wakio, M. (z.d.). Understanding Hoisting in JavaScript. DigitalOcean. Geraadpleegd op 9 maart 2021, van https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript

## Samenvattingen

### Hoofdstuk 4: Datastructures: Objects and Arrays

Een array is een lijst van values, deze worden tussen square brackets geschreven, je schrijft de waardes met komma’s er tussen om ze te onderscheiden. Daarna kan je met bijvoorbeeld console log deze array oproepen, je schrijft hierin op op welke plek de array staat die je wilt hebben. Hierbij is de eerste erray niet 1 maar 0.

var listOfNumbers = [2, 3, 5, 7, 11]
Console.log (listOfNumbers [2]);
-> 5 ,het derde getal uit de array

Bijna alle waardes van JavaScript hebben een eigenschap, er zijn maar twee uitzonderingen namelijk null en undefined.
Een method of ook wel een functie genoemd is ook een eigenschap van een waarde. Om een method aan te spreken kan je gebruik maken van een punt of de square brackets []. De Haakjes gebruik je als je bijvoorbeeld uit een array een waarde op wilt halen en een punt gebruik je als de property echte naam is.

**Stack:**
Stack is een data structure waar je waardes kan pushen en poppen, dit betekend iets weg halen aan het einde of juist iets toevoegen aan het einde.

**Objects:**
Je kan een object maken door curly braces te gebruiken. Als je een lijst hebt met verschillende properties kan je deze gescheiden houden doormiddel van komma’s. Het verschil tussen properties en objecten is dat je properties met elkaar kan vergelijken met objecten kan dit niet.

### Hoofdstuk 13: Javascript and the browser
In 1950 zijn computer netwerken ontstaan, pas 30 jaar later waren al deze netwerken met elkaar te verbinden. Alle machines die met het internet zijn verbonden hebben een IP-adres, hiermee worden berichten tussen deze machines gestuurd. IP-adressen zijn lang en moeilijk te onthouden, daarom zijn deze te vervangen voor een domeinnaam.

HTTP (Hypertext Transfer Protocol) is een protocol voor het ophalen van stukjes informatie zoals een web pagina en foto’s.
TCP (Transmission Control Protocol) is een protocol waarbij 1 computer wacht en luistert totdat een andere computer contact gaat maken. De luisterende computer is de server, de connecting computer is de client.

Met de URL (Uniform Resource Locator) kan je elke webpagina bezoeken.

Om je javascript met je html bestand te verbinden gebruik je het <script> tag, deze zet je in je html en link je naar je JavaScript bestand. Je kan ook javascript in je html bestand schrijven maar als je veel javascript moet schrijven is dat niet erg overzichtelijk.

Bijvoorbeeld: <script src=”js/index.js”></script>

Sandbox is een geïsoleerde omgeving waar je kan programmeren zonder dat er gevaren worden gelopen. Dit wordt onder andere gebruikt door ontwikkelaars die mogelijk schadelijke software willen testen.

### Hoofdstuk 14: The Document Object Model

In een HTML (Hypertext Markup Language) document staat een verzameling van verschillende tags, hier wordt een structuur aan gebracht door middel van het Document Object Model (DOM). De DOM is te vergelijken met een boom, hij bestaat namelijk uit allerlei vertakkingen. Met JavaScript kan je de structuur van de DOM veranderen. Elke DOM element heeft een nodeType property deze kun je identificeren met een nummer.

In een HTML pagina zit de main deze is verder opgebouwd uit de head en de body, deze bestaan weer allemaal uit verschillende elementen zoals; header, H1, p, img, etc..

Je kan met HTML een attribute plaatsen op een node, hierdoor kan je extra informatie in een document opslaan. De class is een van de bekendste attributen, hiervoor gebruik je className. Dit element kan je dan vanuit je HTML opzoeken doormiddel van document.hetElementByClassName. Dan heb je ook nog document.hetElementById , dit doet in principe het zelfde maar dan met een Id. Met de querySelector method kan je 1 specifiek element aan spreken

### Hoofdstuk 15: Handling events

Bij specifieke evenementen worden functies geregistreerd als handlers, hiermee laat de code weten wanneer er zich een gebeurtenis voordoet. Hierdoor hoeft de computer niet constant de acties van de gebruiker te volgen maar merkt hij het gelijk wanneer die bepaalde actie plaats vindt Een handler ziet er zo uit;

Window.addEventListener ( "click" , () => {
console. Log ("You knocked?");
});

Een handler ‘luistert’ doormiddel van een event listener deze wacht totdat er een actie wordt ondernomen. Wanneer en bijvoorbeeld “click” in de handler staat (zie hierboven) en er op de browser window geklikt wordt komt in de console.log “you knocked?” te staan.
Je kan een _eventlistener_ ook op een specifiek DOM element zetten, dit kan elk element zijn bijvoorbeeld op een button.

let button = document.querySelector("button");
button.addEventListener("click", () => {
console.log("Button clicked.");
});

Met _removeEventListener_ kan je een _handler_ juist verwijderen.

**Event objects**
Een _event object_ bevat informatie over het event dat wordt aangeroepen en wordt meegegeven aan de event _handler_.

Met _stopPropagation_ kan je de actie van een _handler _stoppen, dit kan je bijvoorbeeld gebruiken wanneer je een pop up hebt en niet wil dat de knoppen op de achtergrond gebruikt kunnen worden.

De meeste events hebben een default actie, deze zorgt ervoor dat als je ergens op klikt er ook een bijpassende gebeurtenis plaatst vind. Bijvoorbeeld wanneer je op een link klikt wordt je naar de source van die link gestuurd. Als je dit niet wilt kan je dit stoppen door _preventDefault_ te gebruiken.

**Pointer events**

Mouse clicks:
* mouse up (click)
* mousemove

Touch events:
* touchstart
* touchmove
* touchend

### Hoofdstuk 18: HTTP and Forms

**Het protocool**
Wanneer je een URL opzoekt in de browaer gebeuren er een aantal dingen. Eerst gaat de browser opzoek naar adres van de server die is gekoppeld aan eloquentjavascript.net. Vervolgens probeert die daar een TCP-verbinding mee te maken op poort 80. Poort 80 is de standaard poort voor al het HTTP verkeer.

**Een request** is de informatie die door de klant wordt verzonden, een request ziet er zo uit; GET /18_http.html HTTP/1.1

**Een request bestaat uit;**

* GET , met GET krijgt de browser de data die jij hebt ingevuld
* pad, dit is het middelste gedeelte
* versie, de versie van het HTTP protocol

Een website bevat zo 10 tot 200 bronnen, deze wil je natuurlijk snel allemaal op kunnen halen. Één voor één op antwoorden wachten zou te lang duren, daarom versturen de browsers meerdere GET verzoeken tegelijkertijd.

**Forms**
Wanneer je een formulier op een website hebt ingevuld en verstuurd, maakt de browser een request bij deze URL.

**Fetch**
Fetch is de interface waarmee de JavaScript browser HTTP verzoeken kan doen. Wanneer fetch wordt opgeroepen krijgt de browser een promise terug.

**HTTPS** is een beveiligd protocol, dit zorgt ervoor dat het moeilijker is om de data op de website te vinden en deze te gebruiken. Zo worden gevoelige informatie zoals wachtwoorden en bankgegevens veilig gesteld. Wanneer https:// in de URL van een website staat betekend dit dus dat het een veilige website is.