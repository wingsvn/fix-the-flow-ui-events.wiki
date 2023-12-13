Voor elk html element heb ik min of meer steeds dezelfde code gebruikt in css en javascript voor het maken van een interactie. Hier leg ik uit welke code ik heb gebruikt en waarvoor deze dienen.

css
* .class - hiermee voeg ik een nieuwe class toe aan het element, de properties onder deze .class zorgen voor de nieuwe interface.
* @keyframes naam animatie - hiermee definïeer ik een eventuele animatie.
* animation-name: property waarmee ik de @keyframe animatie kan koppelen aan een class van een element.

javascript
* let variabele = document.querySelector('a:nth-of-type(123)') - hiermee selecteer ik abc element en bewaar ik deze in een variabele.
* element.addEventListener('event', function xyz() { - hiermee voeg ik een event (klik, dubbelklik, over) toe aan een element, zodat er vervolgens een callback functie (actie) aan gekoppeld kan worden.
* element.classList.toggle('.class') - hiermee koppel ik de actie met de nieuwe .class in css


## animatie 1: change of background-color on click
<img width="493" alt="image" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/13f4ba16-3113-4f0b-bc51-e9fbb8ebb00d">

``` css
.color {
  background-color: rgb(43, 169, 169);
}
```
Ik heb een nieuwe class toegevoegd, hierin een nieuwe background-color aan toegevoegd en deze de naam .color gegeven

``` js
let frontend = document.querySelector('a:nth-of-type(1)')

frontend.addEventListener('click', function clickhandler() {
  frontend.classList.toggle('color')
});
```
Ik heb een click event toegevoegd via de addEventListener en deze gekoppeld met .color. Bij klikken veranderd het element naar de layout van .color



## animatie 2: scale by double-click
<img width="524" alt="image" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/70063a92-8a73-45bc-8195-0dd8788621f6">

```css
.scale {
  animation-name: scale;
  animation-duration: 1s;
  animation-iteration-count: 3;
}

@keyframes scale {
  0% {
    scale: 1;
  }
  50% {
    scale: 1.5;
  }
  100% {
    scale: 1;
  }
}
```
Met @keyframes heb ik een animatie aangemaakt voor het vergroten van het gekoppelde element(2). Met de property animation-name koppel ik de @keyframe animatie aan de nieuwe class: scale. Verder geef ik aan hoelang de animatie moet duren en hoevaak deze moet afgaan.

```js
let design = document.querySelector('a:nth-of-type(2)')

design.addEventListener('dblclick', function scalehandler(){
  design.classList.toggle('scale')
});
```
Ik heb een dblclick event toegevoegd via de addEventListener en deze gekoppeld met .scale. Bij dubbelklikken veranderd het element naar de layout van .scale.



## animatie 3: rotate by hover

<img width="508" alt="image" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/2a65d132-fdf8-4528-a5a0-22168f51f564">

```css
.rotate {
  animation-name: rotate;
  animation-duration: 1s;
  animation-iteration-count: infinite;
}

@keyframes rotate {
  0% {
    rotate: 0deg;
  }
  100% {
    rotate: 360deg;
  }
}
'''

Met @keyframe voeg ik een animatie toe voor het roteren van het 3e element.
Deze koppel ik via animation-name weer aan de nieuw aangemaakte class met de naam rotate. Verder geef ik de duur van de animatie aan en hoe vaak deze opnieuw moet afgaan.

```js
let and = document.querySelector('a:nth-of-type(3)')

and.addEventListener('mouseover', rotatehandler);
function rotatehandler() {
  and.classList.toggle('rotate')
};
```

Ik heb met mouseover een hover event toegevoegd via de addEventListener en deze gekoppeld met .rotate. Bij hoveren veranderd het element naar de layout van class rotate.



## animatie 4: shake by keydown

<img width="534" alt="image" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/aaf8517f-318e-41ca-8371-dbdb263cbad8">

```css
.shake {
  animation-name: shake;
  animation-duration: 0.2s;
  animation-iteration-count: 10;
}

@keyframes shake {
  0% {
     rotate: 0deg;
     translate: 0;
  }
  25% {
    rotate: 5deg;
    translate: 0.2rem;
  }
  50% {
    rotate: 0deg;
    translate: -0.2rem;
  }
  75% {
    rotate: -5deg;
    translate: 0.2rem;
  }
  100% {
    rotate: 0deg;
    translate: 0;
  }
}
```
Met @keyframes voeg ik een animatie toe voor het shaken van het element. Ik gebruik roteren en verplaatsen voor het maken van een shake animatie.
Dit koppel ik weer aan de nieuwe .shake class die ik heb aangemaakt.

```js
let development = document.querySelector('a:nth-of-type(4)')

development.addEventListener('keydown', shakehandler);
function shakehandler(tab) {
  development.classList.toggle('shake')
};
```
Ik heb het keydown event toegevoegd aan addEventListener en deze gekoppeld met .shake. Bij hoveren veranderd het element naar de layout van class shake.



## animatie 5: skew by click

<img width="523" alt="image" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/993c2d19-ea16-4cf2-a11a-f23196f2b2aa">

```css
.skew {
  transform: skew(-25deg, 5deg);
}
```
Ik heb een nieuw class genaamd .skew aangemaakt en met propertie skew geef ik aan hoe scheef het element moet worden getrokken.

```js
let sprint5 = document.querySelector('a:nth-of-type(5)')

sprint5.addEventListener('click', skewhandler);
function skewhandler() {
  sprint5.classList.toggle('skew')
};
```
Ik heb het click event toegevoegd aan addEventListener en deze gekoppeld met de class skew. Bij klikken veranderd het element naar de layout van class shake.



## animatie 6: bounce by double-click

<img width="544" alt="image" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/d7b4f3c5-179f-46b6-b6e2-9a3a378d5910">

```css
.translate {
  animation-name: bounce;
  animation-duration: 0.1s;
  animation-delay: 1s;
  animation-iteration-count: infinite;
  animation-timing-function: ease-out;
  animation-direction: alternate;
}

@keyframes bounce {
  0% {
    translate:0 0;
  }
  100% {
    translate:0 -0.2em;
  }
}
```

Met @keyframes heb ik een animatie gemaakt en geef ik aan hoe hoog de bounce animatie moet worden. Deze animatie koppel ik aan de nieuwe class bounce.
Met animation-direction geef ik aan dat er gealterneerd moet worden voor een meer bounce effect.

```js
let fix = document.querySelector('a:nth-of-type(6)')

fix.addEventListener('dblclick', translatehandler);
function translatehandler() {
  fix.classList.toggle('translate')
};
```
Ik heb het double-click event toegevoegd aan addEventListener en deze gekoppeld met de class bounce. Bij klikken van het element, gaat de animatie in zijn werk.


## animatie 7: jump by click

<img width="537" alt="image" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/feda8c1c-271e-4d86-b56d-b7f452f1fbef">

```css
.jumpjump {
  animation-name:jumpjump;
  animation-duration: 1s;
  animation-iteration-count:5;
}

@keyframes jumpjump {
  0% {
		animation-timing-function:ease-out;
		animation-timing-function:cubic-bezier(0.165, 0.840, 0.440, 1.000);
  }
  50% {
    translate:0em -8rem;
		animation-timing-function:ease-in;
		animation-timing-function:cubic-bezier(0.895, 0.030, 0.685, 0.220);
  }
	100% {
    translate:0em 0em;
  }
}
```
Met @keyframes heb ik de animatie gemaakt voor het springen van het 7e element. Dit heb ik gekoppeld met class jumpjump.

```js
let the = document.querySelector('a:nth-of-type(7)')

the.addEventListener('click', jumpjumphandler);
function jumpjumphandler() {
  the.classList.toggle('jumpjump')
};
```



## animatie 8: change of background-colors by hover

<img width="539" alt="image" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/55df8654-8e70-4e81-ae6f-2dbd8e1b3655">

```css
.background {
  animation-name: background-change;
  animation-duration: 3s;
  animation-iteration-count: infinite;
}

@keyframes background-change {
  0% {
    background-color: rgb(253, 226, 176); 
  }
  25% { 
    background-color: rgb(238, 238, 144); 
  }
  50% { 
    background-color: rgb(160, 242, 160); 
  }
  75% { 
    background-color: rgb(156, 156, 241); 
  }
  100% { 
    background-color: rgb(203, 150, 240); 
  }
}
```
Met @keyframe heb ik een wisseling van verschillende kleuren toegevoegd. Dit heb ik gekoppeld aan de class background.

``` js
let flow = document.querySelector('a:nth-of-type(8)')

flow.addEventListener('mouseover', colorchangehandler);
function colorchangehandler() {
  flow.classList.toggle('background')
};
```



## animatie 9: rectangle by keydown

<img width="501" alt="Scherm­afbeelding 2023-12-13 om 00 18 29" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/ef04b91b-72a7-431d-8b27-348849431b6b">

```css
.borders {
  border-radius: 0.5rem;
}
```
Ik heb  een nieuwe class genaamd borders aangemaakt, hier heb ik de border radius veranderd voor een andere vorm.

```js
let user = document.querySelector('a:nth-of-type(9)')

user.addEventListener('keydown', borderhandler);
function borderhandler() {
  user.classList.toggle('borders')
};
```



## animatie 10: flip by click

<img width="529" alt="image" src="https://github.com/wingsvn/fix-the-flow-ui-events/assets/144009709/cbea46a6-ed22-4b68-b5c7-02449e160b49">

```css

.flip {
  animation-name: flipping;
  animation-duration: 2s;
}

@keyframes flipping {
  0% {
    transform: scaleX(1);
  }
  50% {
    transform: scaleX(-1);
  }
  100% {
    transform: scaleX(1);
  }
}
```

Met @keyframe heb ik een animatie gemaakt voor het flippen: normaal-geflipt-normaal.

```js
let interface = document.querySelector('a:nth-of-type(10)')

interface.addEventListener('click', fliphandler);
function fliphandler() {
  interface.classList.toggle('flip')
};
```
Ik heb een click event toegevoeg aan de .addEventListener en deze heb ik gekoppeld met de class. .flip.



Link: https://wingsvn.github.io/fix-the-flow-ui-events
