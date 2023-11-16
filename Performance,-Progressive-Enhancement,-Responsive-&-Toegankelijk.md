## Performance

## Progressive Enhancement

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