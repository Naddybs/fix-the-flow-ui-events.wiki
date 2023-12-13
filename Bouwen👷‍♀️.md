

### Button 1

```CSS
/* button 1 */
a:nth-of-type(1){
  color: var(--primary);
}
.color{
  background-color: pink;
}
```


```JavaScript
// stap 1: selecteer de button
 let frontend = document.querySelector('a:nth-of-type(1)')
//stap 2: voeg een eventListenet toe voor zowel de click- als keydown event
 frontend.addEventListener('click', colorchange)
 document.addEventListener('keydown', checkKeyPress);
// stap 3: definieer de functie (colorchange)
 function colorchange(){
  console.log("Button geklikt :)");
  //  stap 4: toggle de 'color' class op en af
 frontend.classList.toggle('color');
}
// stap 5: definieer de functie (checkkeypress)
function checkKeyPress(event) {
  // stap 6: controleert of de spatiebalk (keycode 32) is ingedrukt
  if (event.keyCode === 32) {
    // stap 7: roep de colorchange functie op als je op de spatiebalk drukt
    colorchange();
  }
}
```
**Uitwerking:**
* Css: De eerste knop heeft 2 stijlen. De initiele stijl stelt de tekstkleur in op een custom property. En de tweede stijl met de class 'color' wijzigt de achtergrond kleur in roze.
* JavaScript: De JS code selecteert de knop en voegt vervolgens eventlisteners toe voor zowel de klik als de keyboard event. De 'colorchange' functie wordt geactiveerd bij een klik en voegt de 'color' class aan de knop toe. De 'checkKeyPress' functie controleert of de spatiebalk is ingedrukt en roept verviolgens de 'colorchange' functie op.
```

```CSS
/* button 2 */
.resize{
  transition: 1s .5s ease;
  width: 10em;
  height: 10em;
  text-align: center;
  padding: 3em;
  background-color: magenta;
}
```
```JavaScript
// button 2
let design = document.querySelector('a:nth-of-type(2)')

// Event listener toevoegen voor klikgebeurtenis
design.addEventListener('click', resizebutton)

// Functie om de 'resize' class aan/uit te schakelen
function resizebutton(){
  design.classList.toggle('resize');
}
```
* CSS: De tweede knop (resize) heeft een initiële grootte en achtergrondkleur. De transition eigenschap zorgt voor een soepele overgang van de grootte van de knop.

* JavaScript: De JS code selecteert de knop en voegt een event listener toe voor de klikgebeurtenis. De 'resizebutton' functie wordt geactiveerd bij een klik en togglet de 'resize' class aan de knop, wat de grootte van de knop verandert.

```CSS
/* button 3 */
a:nth-of-type(3){
  transition: 1s .1s ease;
}

.border{
  border-style: solid;
  border-color: #ff7a91; 
  border-radius: 50%;
  border-width: 5em;
  rotate: 1turn;
}

.border:hover {
  color: #ff7a91;
  border-color: #ff7a91;
}
```
```JavaScript
// button 3
let en = document.querySelector('a:nth-of-type(3)')

// Event listener toevoegen voor klikgebeurtenis
en.addEventListener('click', borderchange)

// Functie om de 'border' class aan/uit te schakelen
function borderchange(){
  en.classList.toggle('border');
}
```
* CSS: De derde knop (border) heeft een initiële stijl met een transition eigenschap en een stijl met de class 'border'. De 'border' class voegt een draaieffect toe en wijzigt de border stijl en kleur wanneer eroverheen wordt gehoverd.

* JavaScript: De JS code selecteert de knop en voegt een event listener toe voor de klik gebeurtenis. De 'borderchange' functie wordt geactiveerd bij een klik en togglet de 'border' class aan de knop, waardoor het uiterlijk van de knop verandert.


```CSS
/* button 4 */
.gradient{
  background: rgb(238,174,202);
  background: radial-gradient(circle, rgba(238,174,202,1) 0%, #9b77ef 100%);
  transition: .8s .2s ease;
  width: 10em;
  height: 5em;
  border-style: dotted;
  border-width: .5em;
  border-radius: 50%;
  padding: 1em;
}
```
```JavaScript
// button 4
let development = document.querySelector('a:nth-of-type(4)')

// Event listener toevoegen voor klikgebeurtenis
development.addEventListener('click', gradientshow)

// Functie om de 'gradient' class aan/uit te schakelen
function gradientshow(){
  development.classList.toggle('gradient');
}
```
CSS: De vierde knop (gradient) heeft een initiële stijl met een achtergrondgradiënt, transition eigenschappen en een stijl met de class 'gradient'. De 'gradient' class past een dotted border en een veranderde achtergrond toe.

JavaScript: De JS code selecteert de knop en voegt een event listener toe voor de klikgebeurtenis. De 'gradientshow' functie wordt geactiveerd bij een klik en togglet de 'gradient' class aan de knop, waardoor het uiterlijk van de knop verandert.

```CSS
/* button 5 */
@keyframes shake {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}
.shake {
  animation: roll 2s infinite;
  transform: rotate(360deg);
  display: inline-block;
  opacity: .7;
  background-color: #720013;
  transition: 1s .1s ease-in-out;
}
```
```JavaScript
// button 5
let sprint = document.querySelector('a:nth-of-type(5)');

// Event listener toevoegen voor klikgebeurtenis
sprint.addEventListener('click', shakeButton);

// Functie om de 'shake' class aan/uit te schakelen
function shakeButton() {
  // Stap 1: Toggle de 'shake'-klasse
  sprint.classList.toggle('shake');
}
```
hoi

```CSS
/* button 6 */
.flip {
  transform: rotateX(360deg);
  animation:  1s infinite;
  animation-direction: alternate;
  background-color: hwb(330 13% 10%);
  transition: 1s .1s ease-in-out;
}
```
```JavaScript
// button 6
let fix = document.querySelector('a:nth-of-type(6)');

// Event listener toevoegen voor muishover-gebeurtenis
fix.addEventListener('mouseover', flipButton);

// Functie om de 'flip' class aan/uit te schakelen
function flipButton() {
  // Stap 1: Toggle de 'flip'-klasse
  fix.classList.toggle('flip');
}
```
```CSS

```
```JavaScript

``````CSS

```
```JavaScript

``````CSS

```
```JavaScript

``````CSS

```
```JavaScript

``````CSS

```
```JavaScript

``````CSS

```
```JavaScript

```