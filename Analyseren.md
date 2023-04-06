Ik probeer een keuze te maken hoe en wat ik wil tonen met de tool. Welke functie moet het dienen? Zo kan het een alles omvattende tool zijn, waarmee door middel van vakjargon en officiële richtlijnen een website beoordeeld kan worden. Daar tegenover staat een versimpelde uitwerking welke Jip-en-Janneke vragen stelt en dit probeert te koppelen aan succescriteria. Ik neig naar de alles omvattende tool, aangezien door zowel technici als leken ingezet kan worden als leidraad omtrent toegankelijkheid. De uitdaging is nu echter om al deze informatie in een handige, overzichtelijke en het liefst versimpelde manier te verwerken. Met de feedback en positieve commentaar van de opdrachtgever vorige sprint review, denk ik op het goede pad te zitten. Hier moet ik niet te veel van afwijken, want een compleet ander concept kan verwarrend voor de opdrachtgever en ook voor mij zijn. 
De opdrachtgever had een bestand opgeleverd waarin "versimpelde" eisen in staan beschreven met toelichtingen. Ik zie geen samenhang met de succescriteria waar ik me voor nu aan vasthoud, wat het lastig maakt.

2 totaal verschillende concepten:

1. Kaartjes die de versimpelde vragen bevatten, die als voltooid of ontbrekend kunnen worden beoordeeld.

2. Checklist die van [ principe -> richtlijn -> succescriteria ] gaat. Ieder succescriteria heeft een checkbox, zodat de progressie van het bovenliggende richtlijn en daarbij principe kan worden aangepast.

# API

Om gegevens op te halen uit de API ga ik GET Request's gebruiken. Met een baseUrl en een benodigde endpoint, zoals `/principes` in mijn geval, kan ik de principes, richtlijnen en succescriteria in JSON formaat vinden.
Deze sprint ga ik ook user generated content op de API plaatsen. Dit werkt door middel van een POST Request. Hiermee ga ik het mogelijk maken om een nieuw project aan te maken die gekoppeld is aan een url. Ook zou ik zo afgevinkte checkboxes kunnen opslaan per project.

# Progressive Enchancement

Voor deze leertaak staat de werkwijze Progressive Enchancement centraal. Dit houd in dat de website voor zoveel mogelijk mensen toegankelijk is, door rekening te houden met de verschillende apparaten en andere factoren. Met Progressive Enchanement zorg ik er voor dat de website ook zonder JavaScript werkt, en met JavaScript beter/fijner werkt en mooier is.