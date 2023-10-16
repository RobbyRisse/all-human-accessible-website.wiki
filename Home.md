# Accessibility 

Bij het werken aan dit project volg ik de principes van de development life-cycle.

## 1. Analyseren
Ik heb de Website van [Patta.nl](https://www.patta.nl/nl/) laten analyseren op accessibility.
Hier kwam het volgende uit:

Goede uitkomsten: 
1. "Background and foreground colors have a sufficient contrast ratio" dit betekent dat het kleur-contrast tussen achtergrond en voorgrond kleuren goed genoeg is om de website toegankelijk en leesbaar te maken voor mensen die bijvoorbeeld slechtziend of kleurenblind zijn. 
2. "Document has a <title> element"  De titel geeft gebruikers een overzicht van de pagina, en zoekmachinegebruikers krijgen daardoor een zoek suggestie van een pagina relevant is voor hun zoekopdracht.

3. "List items < li > are contained within < ul >, < ol > or < menu > parent elements" Om gebruikers goed te laten werken met lijsten, moet je de lijstitems,  plaatsen in een soort 'doos' met een label, zoals een ongeordende lijst < ul >, een geordende lijst < ol > of een lijst met menu-items 
< menu >. Dit helpt gebruikers van schermlezers om te begrijpen dat de items bij elkaar horen.

Slechte uitkomsten: 
1. "button, link, and menuitem elements have accessible names" Als een element geen duidelijke naam heeft voor schermlezers, wordt het door deze lezers aangekondigd met een willekeurige naam, waardoor het onbruikbaar wordt voor mensen die afhankelijk zijn van schermlezers. Dit betekent dat als je bijvoorbeeld een knop op een website hebt zonder een beschrijvende naam, een schermlezer deze knop gewoon "knop" noemt, wat verwarrend kan zijn voor gebruikers met een visuele beperking omdat ze niet weten wat de knop doet. Het is dus belangrijk om elk element op een webpagina een duidelijke, betekenisvolle naam te geven.
2. "All heading elements contain content." Een kop (heading) zonder tekst voorkomt dat schermlezers de structuur van de pagina begrijpen. Schermlezers gebruiken koppen om de inhoud en organisatie van een webpagina te begrijpen. Als een kop leeg is of geen bruikbare tekst bevat, missen gebruikers die bijvoorbeeld blind zijn belangrijke informatie over de pagina.
3. "Links are distinguishable without relying on color." Tekst met weinig contrast is moeilijk of zelfs onmogelijk te lezen voor veel gebruikers. Duidelijke linktekst verbetert de ervaring voor mensen met slecht zicht. dit kan voorkomen worden door bijvoorbeeld de tekst een opvallendere kleur te geven, zodat gebruikers deze gemakkelijker kunnen zien en begrijpen.
4. "Touch targets have sufficient size and spacing." 
"touch targets" met voldoende grootte en ruimte maken het makkelijker voor gebruikers om kleine knoppen te activeren als ze moeite hebben met nauwkeurig selecteren. Dit helpt bij de toegankelijkheid door ervoor te zorgen dat mensen met bijvoorbeeld grotere vingers of beperkte precisie de interactieve elementen op een scherm gemakkelijker kunnen bedienen.
5. "The document does not use < meta http-equiv="refresh" >" Gebruikers verwachten niet dat een pagina automatisch ververst wordt, en als dat gebeurt, gaat de aandacht terug naar het bovenste deel van de pagina. Dit kan een frustrerende of verwarrende ervaring opleveren.