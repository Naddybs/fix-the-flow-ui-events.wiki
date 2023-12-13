**Tijdens de analysefase ga ik dieper in op de behoeften van de gebruiker en de manieren waarop je hun interactie met de website kunt verbeteren.**

##  UI events

User interface (UI) events verwijzen naar gebeurtenissen die plaatsvinden als reactie op de interacties van de gebruiker met de gebruikersinterface van een website. Dit omvat bijvoorbeeld interacties zoals click events, mouse events, key events etc. Hieronder ga ik dieper in op verschillende UI events

### 1. click event
* **Beschrijving:** Een click event wordt geactiveerd wanneer de gebruiker ergens op klikt, meestal met de muis. Dit is handig voor het activeren van acties zoals het openen van een link of het indienen van een formulier.

### 2. Hover event
**Beschrijving:** Een hover event vindt plaats wanneer de gebruiker met de muis over een element beweegt. Dit gebruik je voor interactieve effecten zoals het tonen van extra informtaie. Als voorbeeld het veranderen van de kleur van een knop als je eroverheen hovert.

### 3. Mouse event
**Beschrijving:** Een mouse event wordt geactiveerd door de bewegingen en acties van de muis. Het wordt gebruikt om muis activiteiten vast te leggen zoals, klikken bewegen en scrollen.

### 4. Key event:
**Beschrijving:** Een key event wordt geactiveerd wanneer de gebruiker een toets op het toetsenbord indrukt. Dit is handig voor het detecteren van specifieke keystrokes.

## Inleiding tot keyboard events
Er zijn 3 belangrijke keyboard events waar ik me op ga richten: `keydown`, `keypress` en `keyup`.
* `Keydown` wordt geactiveerd wanneer je een toets op het toetsenbord indrukt.
* `keyup` wordt geactiveerd wanneer je een eerder ingedrukte toets loslaat.
* `Keypress` lijkt op keydown, maat wordt alleen geactiveerd wanneer je een karaktertoets (letter, nummer etc.) indrukt.

### Gebruik van de events
Om naar deze events te luisteren gebruik je, `addEventlistener` op het element dat de event zal verwerken. Voorbeeld:

```JavaScript
document.addEventlistener('keydown', VbkeyDown, false);
document.addEventListener("keypress", VbKeyPress, false);
document.addEventListener("keyup", VbKeyUp, false);

function VbKeyDown(event) {
// wordt opgeroepen wanneer je een toets indrukt
}
function VbKeyPress(event) {
  // wordt aangeroepen wanneer je een karaktertoets indrukt
}

function VbKeyUp(event) {
  // wordt aangeroepen wanneer je een toets loslaat
}
```
Wanneer een van deze functies wordt aangeroepen, krijg je een speciaal object genaamd `event`. Dit object bevat informatie over wat er is gebeurd. Dit `event` object heeft belangrijke eigenschappen:
* `keyCode:` Het nummer dat elke toets op het toetsenboord vertegenwoordigd
* `charCode:` Het ASCII nummer van het karakter dat wordt weergegeven door de toets (alleen beschikbaar bij `keypress`).
* `crtlKey, altKey, shiftKey:` Ze vertellen je of de Ctrl, Alt, of Shift toetsen zijn ingedrukt.
* `metaKey:` Vertelt je of de Meta-toets is ingedrukt (windows toets)

## Mouse event
Mouse events stellen ons in staat om te reageren op verschillende reacties met de muis, zoals klikken, dubbelklikken en meer. Hier een voorbeeld van hoe je moude events kunts gebruiken met javaScript.

1. Eerst selecteer je het element waarop we de muisinteractie willen toepassen.

```JavaScript
let element = document.querySelector('#element);
```

2. Vervolgens voeg je een eventListener toe voor de mouse event. Je koppelt met de `addEventListener` een specifieke functie aan het 'click' mouse event van het geselecteerde element.

```JavaScript
element.addEventListener('click', ClickEvent);
```

3. Defenieer de functie voor het mouse event. In de functie 'ClickEvent' defenieer je de acties die moeten worden uitgevoerd wanneer het 'click' event plaatsvindt. In dit voorbeeld verandert het achtegrond kleur van het element naar roze.

```JavaScript
function ClickEvent(event) {
  element.style.backgroundColor = 'pink';
}
```

Er zijn andere mouse events zoals;
* `mousedown:` Geactiveerd wanneer de muisknop wordt ingedrukt.
*  `mouseup:` Geactiveerd wanneer de muisknop wordt losgelaten.
*  `mousemove:` Geactiveerd wanneer de muis beweegt.

### Event objects in a nutshell
Bij het werken met events in JS, is het event object als het ware een soort container met informatie over de gebeurtenis (event) die plaatsvindt, zoals een muisklik of keystroke.

In het geval van mouse events (zoals een klik), zou het event object bijvoorbeeld informatie bevatten over waar op de pagina de klik plaatsvond (coördinaten), welke muisknop werd gebruikt, en meer.

In het geval van toetsenbord events, zou het event object informatie bevatten over welke toets werd ingedrukt.

Het is dus een handige manier voor JS om je te vertellen wat er precies gebeurd tijdens een interactie, zodat je je code makkelijker kunt beheren en aanpassen.


_Aandachtspunten_
> Dit gaat allemaal terug naar de gebruiksbehoeftes. Het is super belangrijk om tijdens het bouwen van je applicatie rekening te houden met de uiteindelijke behoeftes van de gebruiker. Je analyseert hoe gebruikers waarschijnlijk met de website zullen interacteren. Ook richt je je op het creëren van een gebruiksvriendelijke ervaring. Dit kan betekenen dat je de meest voorkomende taken vereenvoudigt of snelkoppelingen toevoegt om de navigatie te versnellen. Daarbij is de toegankelijkheid van je website van cruciaal belang. De interacties moeten toegankelijk zijn voor alle gebruikers, rekeninghoudend met de mensen die het web anders ervaren. Dit legt een goede basis voor het ontwerpen en bouwen van effectieve gebruiksinteracties op je website.


