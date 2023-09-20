# Bouwen
Voor de website hebben we een verdeling gemaakt wie wat ging bouwen. De verdeling was als volgt:

* Mohammed: Gewerkt aan het schrijven van de Javascript functies
* Kaan: Gewerkt aan het stijlen van de CSS en het formateren van de kaarten
* Yassir: Gewerkt aan stijlen van de CSS.
* Rukiya: Gewerkt aan het toevoegen van de afbeeldingen en het maken van de media queries

## Squad Page
De squad page bestaat maar uit 1 pagina, ons idee is om met hulp van Javascript verschillend kaarten
in te laden door middel van het klikken van een button.
Deze kaarten zullen aanspoelen en zijn klikbaar, wanneer je op een kaart klikt verwijst deze je naar
de visite kaartje van de persoon.

### Kaarten
Wij hebben een lege container gemaakt voor de kaarten, deze container
heeft een padding en een bepaalde hoogte en breedte.

```html
<article class="card-grid cards-animation" id="card-grid">
   <section class="card-row" id="image-container">
   </section>
</article>
```

Door middel van de "image-container" id verkrijgen wij de informatie van de section.
Met Javascript hebben wij een functie geschreven die de kaart afbeeldingen opslaat in een array.
De links van iedere kaart zijn ook opgeslagen in een array.
Vervolgens gebruiken we een for loop die langs elke kaart gaat in de array en voor iedere
kaart een "Div" element aanmaakt en een "id" er aan toevoegd.
In de "Div" wordt een "a" element aangemaakt en daarin wordt de "img" element aangemaakt.
De img elementen worden gelinkt aan de images array en de "a" elementen worden gelinkt aan
de links array.

```javascript
function loadImages(){
    const images = ['assets/kaarten/Kaart_Mohammed.png', 'assets/kaarten/Kaart_Kaan.png', 'assets/kaarten/Kaart_Rukiya.png', 'assets/kaarten/Kaart_Yassir.png'];

    const links = ['https://mossati.github.io/your-tribe-profile-card/', 'https://khdulkadir.github.io/your-tribe-profile-card/','https://rukiyatossou.github.io/your-tribe-profile-card/', 'https://yassirog.github.io/your-tribe-profile-card/'];

    const container = document.getElementById('image-container');
    const sea = document.getElementById('sea');
    const darksea = document.getElementById('dark-sea');
     
    for (let i = 0; i < images.length; i++) {
        const div = document.createElement('div');
        div.setAttribute("id", "card1-" + [i]);
        div.classList.add("card");
        const a = document.createElement('a');
        const img = document.createElement('img');
        a.href = links[i]
        img.src = images[i];
        container.appendChild(div);
        div.appendChild(a);
        a.appendChild(img);
    }

    if (sea.classList.contains('sea-animation')){
        sea.classList.remove("sea-animation");
        darksea.classList.remove("dark-sea-animation");
        sea.offsetWidth
        darksea.offsetWidth
        sea.classList.add("sea-animation");
        darksea.classList.add("dark-sea-animation");
    }else{
        sea.classList.add("sea-animation");
        darksea.classList.add("dark-sea-animation");
    }
}
```
De class .card-grid hebben we position absolute gegeven zodat we door de pagina heen kunnen bewegen.
Met de class .card-row hebben we met behulp van display flex ervoor gezorgd dat de kaarten naast elkaar komen.
De .cards-animation class zorgt ervoor dat de hele container met alle kaarten beweegt zodat we een aanspoel
animatie krijgen.
Met de card:nth-child() pakken we elke kaart apart in de container en geven die vervolgens dan ook een animatie
zodat we verschillend bewegen.

```css
.card-grid{
    position: absolute;
    top: 0;
    left: 0;
    z-index: 3;
    padding: 0.5em;
    width: 100%;
}

.cards-animation {
    animation: card-movement 4s ease forwards;
}

.card-row{
    display: flex;
    align-items: center;
    justify-content: center;
    flex-wrap: wrap;
}

.card:nth-child(1){
    animation: card-1 4s ease forwards;
}
```
Met de keyframe card-movement verander ik de rotatie van de container waardoor hij schommelt.
Met de keyframe card-1, card-2, etc gebruik ik weer rotate om de kaarten een unieke animatie te geven.

```css
@keyframes card-movement {
    0% {top: 0; rotate: 0;}
    20% {rotate: 5deg;}
    40% {rotate: -5deg;}
    60% {rotate: 5deg;}
    80% {rotate: -5deg;}
    100% {top: 30em; rotate: 0;}
}

@keyframes card-1 {
    0% {rotate: 0;}
    20% {rotate: -5deg;}
    40% {rotate: 5deg;}
    60% {rotate: -5deg;}
    80% {rotate: 5deg;}
    100% {rotate: 0;}
}
```
