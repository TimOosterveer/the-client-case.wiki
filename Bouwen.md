# Intro

Tijdens het bouwen ben ik mijn ideeën/schetsen uit gaan werken in code, dit was een uitdaging maar wel een hele leuke uitdaging. Het begin ging moeizaam omdat ik tijdens het coderen erachter kwam dat ik het design een beetje anders wilde. 

Heb de afgelopen 3 weken erg veel nieuwe dingen geleerd, en daar ben ik trots op! 

Ik heb veel content van wcag.nl gebruikt, op deze site staat precies wat je moet om een site toegankelijk te maken voor iedereen die het web gebruikt.


***

## Overflow

Op mijn website staat best veel code wat als content gebruikt wordt, om dit enigszins mooi te laten zien was een uitdaging. Ik heb geleerd hoe ik een lang stuk code mooi kan laten overlopen doormiddel van: overflow-x: scroll, dit zorgt ervoor dat ik horizontaal een scroll bar kan gebruiken. Hierdoor zal de code niet buiten het element komen! 

```css
pre {

  background-color: rgb(235, 230, 230);
  border-radius: 5px;
  text-align: left;
  overflow-x: scroll;

}
```

## Position 

Ook veel bezig geweest met positioneren van elementen, door veel te oefenen hiermee weet ik nu hoe ik dit kan toepassen met relative & absolute. Dit is goed te zien op de home pagina 

```css
.footer {
  position: absolute;
}

body {
  position: relative;
  background-color: #ffe6f3;
}
```

## Transition

Om het kaartje te openen heb ik gebruikt gemaakt van javascript, het div heeft een display none maar als hier op wordt geklikt zal het element zichtbaar worden.

code:

```css
.panel {
  background-color: rgb(255, 255, 255);
  display: none;
  border-radius: 5px;
  text-align: left;
  padding: 2em;
}
```

```js
var acc = document.getElementsByClassName("accordion");
var i;

for (i = 0; i < acc.length; i++) {
  acc[i].addEventListener("click", function () {
    this.classList.toggle("active");

    var panel = this.nextElementSibling;
    if (panel.style.display === "block") {
      panel.style.display = "none";
    } else {
      panel.style.display = "block";
    }
  });
}
```

## HTML pagina's

Voor dit project heb ik veel html pagina's gebruikt, voor het volgende project wil eigenlijk minder html pagina's om op deze manier nog meer uit te proberen met javascript en css.






