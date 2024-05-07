## Performance images

Tijdens de presentatie vandaag (24-4-2024) hebben we een les gekregen over performance met images, dit ben ik zelf gaan uittesten. Dit zijn mijn bevindingen.

### Zonder andere formats
Hier blijven de images in de standaard JPEG lopen:

<img src="https://github.com/Seijno/the-web-is-for-everyone-interactive-functionality/assets/104066080/48e5e215-c827-4d2a-88e1-b88ea6c1bb91" width=1000 height=250>

``` HTML 
<img src="https://fdnd-agency.directus.app/assets/<%= sdg.icon %>" height="112" width="112" alt="<%= sdg.id %>. <%= sdg.title %>">

```

Hier zijn 809kb voor gebruikt, laten we nu zien hoe we het efficiënter kunnen doen.

### Met andere formats
Hier gebruiken we `sources` dus als je beschikt met de nieuwe formaten gebruikt het die, anders nog steeds JPEG:

<img src="https://github.com/Seijno/the-web-is-for-everyone-interactive-functionality/assets/104066080/9614d92e-376a-4605-b058-9321d1d56f9b" width=1000 height=250>


``` HTML 
<picture>
   <source srcset="https://fdnd-agency.directus.app/assets/<%= sdg.icon %>?format=avig" type="image/avig">
   <source srcset="https://fdnd-agency.directus.app/assets/<%= sdg.icon %>?format=webp" type="image/webp">
   <img src="https://fdnd-agency.directus.app/assets/<%= sdg.icon %>" height="112" width="112" alt="<%= sdg.id %>. <%= sdg.title %>">
</picture>
```

Nu gebruikt het maar 529kb dit is een flinke vermindering, zeker als er grootere of meer foto's worden gebruikt.

## LayoutShift
Layout shift is een irritant fenomeen, stel je voor, je wilt drukken op een knop maar zodra je wilt klikken laad de foto's en verspringt de knop naar beneden waardoor je nu op de verkeerde knop drukt. Gelukkig is hier een oplossing voor (in ieder geval voor images).

### html img height/width

Met een vaste height en width maat in de <img> tag zorgt ervoor dat voordat de pagina laad het de afmeting al heeft zodat de structuur van de pagina kan laden.

Alle images ingeladen: 

<img src="https://github.com/Seijno/the-web-is-for-everyone-interactive-functionality/assets/104066080/94bc105b-0542-4bbc-a358-cea8c18112c8" width=600 height=400>

Wanneer images niet/laat inladen:

<img src="https://github.com/Seijno/the-web-is-for-everyone-interactive-functionality/assets/104066080/09af0e83-f328-45cc-8756-72f80138c781" width=600 height=400>

Nu blijven de fotos op hun plek en verschuift niks.

### Responsive loading 
Een stapje boven de html vaste vorm is responsive. Hiermee wordt de image vanaf een minimaal meeting aangepast naar de juiste grootte als je je scherm vergroot. Hier heb ik het helaas niet kunnen uitvoeren door de foto's die zijn gegeven in de server.
 

