Övningar: SCSS Mixins – Basics
Fokus: grunder, parametrar & standardvärden samt @content. Inga lösningar ingår.
Mixins – Basic Övningar

1. Grundmixin: ”card”
   Mål: Skapa en enkel, återanvändbar kort-stil.
   Krav:
   • Skapa @mixin card som sätter padding, border-radius och en lätt box-shadow.
   • Använd mixinen på två olika element (t.ex. .profile och .product).
   Check: Båda elementen får samma grundutseende utan duplicerad CSS.

2. Grundmixin med selektivt innehåll
   Mål: Återanvändbart ramverk för en sektion.
   Krav:
   • Skapa @mixin section-base som sätter max-width, margin: 0 auto och padding.
   • Använd den i minst två sektioner (t.ex. .about, .contact).
   Check: Sektioner ser enhetliga ut och koden är DRY.
   Mixins – Parametrar & Standardvärden

3. Knapp-mixin med parametrar
   Mål: Göra en knapp flexibel.
   Krav:
   • Skapa @mixin button($bg, $color: #fff) med bas-stilar för knapp.
   • Skapa .btn-primary och .btn-secondary med olika färger.
   Check: Sekundärknappen använder egen textfärg via det valfria argumentet.

4. Kort-mixin med fler standardvärden
   Mål: Bygga ut ”card” för fler varianter.
   Krav:
   • Utöka @mixin card($radius: .5rem, $pad: 1rem, $shadow: 0 4px 12px rgba(0,0,0,.1)).
   • Skapa tre varianter: .card-compact, .card-default, .card-emphasis genom att överskrida valda
   parametrar (använd keyword-args).
   Check: Olika spacing/skugga utan extra CSS-duplicering.
   Mixins – @content

5. Hover-innehåll med @content
   Mål: Kunna skicka in valfria hoverregler.
   Krav:
   • Skapa @mixin on-hover { &:hover { @content; } }.
   • Använd den på en länk som får understrykning på hover och en knapp som får mörkare
   bakgrund på hover.
   Check: Samma mixin återanvänds, men med olika innehåll per komponent.

6. Media-query wrapper med @content (enkel)
   Mål: Enkelt responsivt mönster.
   Krav:
   • Skapa ett $breakpoints-map med minst sm och md.
• Skapa @mixin respond($bp) { @media (min-width: …) { @content; } }.
   • Gör en box som är 100% bredd normalt, 90% vid sm och 75% vid md via @include
   respond(...).
   Check: Bredden uppdateras vid definierade brytpunkter utan duplicerad mediaquery-kod.
   Bonus (fortfarande lätt)
   • Fokusring med extra innehåll: @mixin focus-ring($color: #60a5fa) { &:focus-visible { outline:
   3px solid $color; outline-offset: 3px; @content; } } – Använd på en knapp och lägg till rundade
   hörn i content-blocket.
   Tips: Använd keyword-argument när du bara vill överskrida vissa parametrar, håll mixins generiska
   och sätt rimliga standardvärden.
