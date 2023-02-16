
## ### Spreker: Killian Valkhof  

***

### HTML,CSS EN JS 



### Stappen
* Html 
* css 
* Js 

### Quotes 
 1. **Choose the least powerful language suitable for a given purpose**

1. **Browser makers are listening are implementing the stuff we built in the hand.**

1. **Once you learn something you don't learn it again.**

### Custom toggles 
Toen hadden ze checboxes . Honderd duizend js libraries

<label>
<input type="checkbox"/>
</label>
 
:checked: een background kleur geven 

outline: 
focus:visible : alleen als je een toetsenbord gebruikt 

### Datalist

`<input/>`

`<datalist>`

`<option></option>`

`<option></option>`

`<option></option>`

`<option></option>`

`</datalist>`

### Soort  type color picker 

Color picker inbouwen zodat mensen kan zelf hun kleuren kunnen kiezen 

`<input type ="color">`

**Hoe je moet stylen**

`color-scheme :dark `

Ook kun je een darkmode maken met color scheme 

### Complex page transitions : Pagina transitions 

Vroeger maakten ze gebruik van Jquery maar nu kun je ook gebruik maken van css. 

De scroll-behavior property vertelt de browser om smoothly door te scrollen
firefox doet lang. slaat sommige texten over terwijl je scrolt 

h`tml {`
 `scroll-behavior :smooth`
`}`

`in Js `
`window scroll To({`


`toegangelijkheid `
`@media`
`(`
`prefers-reduced-motion:no preference`
`)`

`scroll margin-tp`
`scroll padding : padding binnen in de element`


Target pseudo : een element die de target is 

### postion :sticky

 Is een nieuwe variant van position . Werkt als een normale element tot dat die een beapaald grens wordt verwijst.


### Carousels - Scroll snap 

Scroll-snap vertelt de browser waar bepaalde element moet stoppen

`scroll snap type :x  mandatory;`

`scroll-snap-align  :start; center;`

scroll snap center veranderen met scroll snap align 

Bron : oh snap : Adam Argyle


### Lazy loading 

`<img src ="" loading ="lazy"/>`

### Downloaden 

`<a href = ".pdf" download </a>`

### Accordians & Modals

* Open attribute

`<details open>`

  `<summary> </summary>`

  `<p></p>`

`details `

* marker attribute 

`summary:: marker {`

`content:""`

`}`

Summary 

summary heeft geen indicatied at het klikbaar is. Met het hover element kun je dit laten zien 


### Dialog : <dialog>

Maakt een modal dialog daarbij zorgt het voor dat de focus in de element blijft.
Kan deze functie gebruiken zonder dat iets in je browser stopt

`<dialog>`
  `<form method = "dialog">`
 `<h1>`

Backdrop 

* Wordt automatisch door de browser de hoogte en breedtje van de viewpoint wordt gemaakt 
* Blury maken 


### Masonry layout 

Maakt van een grid een masonry layout 

`grid-template=rows: masonry`

### Selectmenu
Ieder apart stijlbaar 
`<selectmenu>`
   `<option><option>`
   `<option><option>`
`</selectmenu>`

### Container queries 
Kijken naar afmetingen van elementen

`container-type :inlinze size `

@ container (-min-width: 400px) {
  
.card{
flex-direction:row; 
}

### The Parent Selector :has()

Een parent element stylen op basis van de inhoud 

Bron : polypane.app/where-is-has/

### Scroll linked animations 

Is bepaalde animaties linken aan de scroll posities van de oude speciefiek in de nieuwe element specificatie 






