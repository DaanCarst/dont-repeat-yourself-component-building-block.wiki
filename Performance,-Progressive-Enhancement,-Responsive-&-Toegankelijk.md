## Component

Ik ben begonnen door een component aan te maken en die te importen in mijn page.svelte.
```JS
import Add from '$lib/components/Add.svelte'
```
Vervolgens heb ik deze ook aangeroepen in mijn body om hem te kunnen tonen.
```HTML
<body>
    <Add />
</body>
```
Toen heb ik de onderstaande code geschreven om een formulier te maken waar later mogelijk een website link van een partner mee toegevoegd zou kunnen worden.
```HTML
<section class="content-container">
    <article class="tip-container">
        <p class="tip">Tip</p>
        <p>Voeg een bestaande url toe van de website van een partner!</p>
    </article>

    <section class="form-container">
        <p>Voeg een pagina titel toe</p>
        <input type="text" placeholder="Titel van pagina..."><br>

        <p>Voeg een Partner URL toe</p>
        <input type="text" placeholder="Link naar pagina..."><br>

        <button class="add-button">Project Toevoegen</button>
    </section>
</section>
```

## Performance
![](https://media.discordapp.net/attachments/793090681010257933/1174831000178663484/Screenshot_2023-11-16_225806.png?ex=656905a1&is=655690a1&hm=c86cabbd53b4ba5444900bc3559101f1d4b32c1c132c471699b2c8f44528ffcd&=)

Ik heb een lighthouse test gedaan op mijn pagina om te kijken hoe de performance ervan is. Hier kwam ik op uit dat hij al best goed is, dit is dan ook alleen een formulier dus is er niet heel veel wat het ervan kan aftrekken.

![](https://cdn.discordapp.com/attachments/793090681010257933/1174831000438706216/Screenshot_2023-11-16_225830.png?ex=656905a1&is=655690a1&hm=8c0cfaa39e409620640b448d281a3011983f1c4724ad8760cf54637a246d797b&)

Op mijn localhost is mijn performance natuurlijk wel nog een stuk slechter is, dit komt omdat er veel javascript code is die niet gebruikt word. Sveltekit zorgt er automatisch voor dat deze code word uitgeschakeld waardoor dit op de live versie geen probleem meer is.

## Progressive Enhancement

Ik ben begonnen met het coderen van de HTML van mijn component en heb vervolgens er CSS op toegevoegd zodat het er goed uit ziet, dit doe ik zoals er bijvoorbeeld CSS weg zou kunnen vallen alles nogsteeds in logische volgorde staat vanuit de HTML. Voor de rest heb ik niet veel Progressive Enhancement kunnen toepassen aangezien dit een simpel formulier is en hier niet veel javascript nog in zit.

## Responsive

Ik heb gewerkt om mijn component responsive te maken zodat het makkelijk zichtbaar is op vershillende devices. Hieronder staat een mediaquery die ik hiervoor heb gebruikt, deze code zorgt ervoor dat zodra een scherm kleiner dan 850 pixels word flex wrap aangaat. Dit zorgt ervoor dat de content onder elkaar komt te staan.
```CSS
@media (max-width: 850px) {
        .content-container {
            flex-wrap: wrap;
        }
    } 
```

Ook heb ik gewerkt om beter zichtbaar te zijn op grotere schermen. Daarvoor heb ik dan deze simpele fix gedaan door bijvoorbeeld een max width te geven aan mijn input velden.
```CSS
input[type=text] {
        max-width: 700px;
    }
```


## Toegankelijk

Ik heb gewerkt om mijn component ook toegankelijk te maken, dit heb ik bijvoorbeeld gedaan door ervoor te zorgen dat je gemakkelijk door de website heen kunt tabben en dat je ook gemakkelijk kunt zien waar je bent als je dit doet. Dit heb ik dan dus bijvoorbeeld gedaan door een goeie semantische HTML te maken. Ook heb ik nog andere simpele dingen toegevoegd zoals een title voor screan readers en een beschrijving in het input veld.