# Inrichten ontwikkelomgeving

Om beter te begrijpen wat alles rondom Node, EJS en Express doet heb ik zelf een package.json aangemaakt in de terminal. Eerst heb ik al mijn bestanden die ik mee wilde nemen vanuit de vorige repo [server-side-rendering](https://github.com/tom-2810/server-side-rendering) uitgekozen, zoals de ejs's en style bestanden. Daarna heb ik een `npm init` command uitgevoerd, waarna ik allerlei gegevens heb kunnen doorvoeren, zoals `description`, 'author' en `license`. Vervolgens kon ik met het `npm install` command packages toevoegen: `npm install ejs express`. Deze packages worden dan toegevoegd aan het package.json bestand. 
Nu kon ik aanpassingen maken in het package.json bestand om mijn project op te starten door het start script te declareren `"start": "node app.js"` en de export mogelijk maken van functies `"type": "module"`. Ik had in eerste instantie geen nodemon geinstalleerd, maar later heeft [Luuk](https://github.com/luukbrauckmann) mij laten zien hoe ik in een soort dev omgeving nodemon kon gebruiken. Dit is daarvoor nodig in het package.json bestand. 


```JSON
"devDependencies": {
    "nodemon": "^2.0.22"
  }
```

En met het volgende command run ik deze en dus niet het start script.

```cmd
npm run dev
```

#sorteren

Om de projecten op de overzichtspagina te kunnen sorteren heb ik localeCompare proberen toe te passen. Ik had begrepen dat deze alleen niet werkte op Safari, maar aangezien ik dit server-side doe heeft dat geen invloed. Hierdoor zag ik ineens veel beter de voordelen van server-side JavaScript. Om de projecten ook omgekeerd (DESC) te tonen, kon ik een `.reverse()` functie gebruiken, maar deze draaide telkens opnieuw de JSON met de projecten om. Dus iedere keer wanneer deze functie werd aangeroepen met een form switchte de content van A-Z en Z-A. Dit is natuurlijk niet de bedoeling. [Krijn](https://github.com/krijnhoetmer) kwam met een oplossing om een `structuredClone` aan te maken. Deze zet namelijk de gegevens even apart, zodat de functie geen invloed meer heeft op het originele. Later heb ik dit probleem ook kunnen oplossen door 
```JS
let urls = [...allProjectsData.urls];
```

Ik wilde naast op de partner te filteren van het project, ook de meest recente bovenaan kunnen tonen. Dit heb ik geprobeerd met een JSON object binnen het value attribuut van deze `<option>` elementen. Telkens kon ik wel de waarden ophalen om server-side te loggen, maar deze toe te passen werkte niet. 
Hiermee heeft [Luuk](https://github.com/luukbrauckmann) mij ook geholpen. Door in het [app.js](https://github.com/tom-2810/the-web-is-for-everyone-interactive-functionality/blob/main/app.js) bestand alvast JSON objecten aan te maken binnen een Array, kon ik de actieve sort gebruiken om te sorteren.
Nu heb ik wat ik wilde, namelijk één compare functie die aan de hand van vooraf bepaalde waarden kan sorteren.

```JS
// Route voor projects
/**
 * @author Luuk Brauckmann
 */
app.get('/projects', function (request, response) {
  const sortOptions = [
    { label: 'Recent', field: 'createdAt', direction: 'DESC' },
    { label: 'Partner A-Z', field: 'titel', direction: 'ASC' },
    { label: 'Partner Z-A', field: 'titel', direction: 'DESC' }
  ]

  let { sort } = request.query
  if (sort) sort = JSON.parse(sort)
  else sort = sortOptions[0]

  let urls = [...allProjectsData.urls];
  urls = urls.map((url) => ({ ...url, titel: url.website.titel }))
  urls = urls.sort((a, b) => a[sort.field].localeCompare(b[sort.field]))
  if (sort.direction === 'DESC') urls.reverse()

  response.render('projects', { faviconAPI, sortOptions, currentSort: sort, websitesData: websitesData.websites, allProjectsData: urls, active: '/projects' })
})
```

# API > localStorage

Hiervoor maakte ik gebruik van de localStorage om checks op te slaan. Dit wilde ik dynamisch maken en dus van en naar de API te sturen. Het is gelukt om diverse gegevens op te halen via verschillende endpoints. Zo haal ik alle projecten op en toon deze op een overzichtspagina, kan een gebruiker een nieuw project aanmaken en laad de website de voltooide succescriteria in op het bijbehorende toolboard, voorbeeld: 
https://dull-cyan-seagull-hose.cyclic.app/toolboard?id=clf7zms5va5670bw8rb7gwll2

Om een project te openen met het Toolboard gebruik ik de API met het doorgegeven id van het desbetreffende project.

```ejs
<a href="<%= url.url %>">
   <%= url.url %>
</a>
```
```js
let { id } = request.query

  if (id) {
    fetchJson(`${baseUrl}/url?id=${id}`).then((data) => {
      if (data.url.checks.length != 0) {
        response.render('toolboard', { checkedProjectSuccescriteria: data.url.checks[0].succescriteria, principesData: principesData, active: '/toolboard' })
      }
```

De progressie/checks laad ik op het moment nog client-side in, aangezien ik met server-side alleen kan updaten met een refresh (vermoed ik :))

# User generated content

Ik benoemde het hierboven al even. De gebruiker kan een project aanmaken. Hiervoor wilde ik een keuze maken tussen een `<dialog>` of een eigenhandig gemaakte `<div>`. Uiteindelijk heb ik besloten voor de dialog, aangezien deze een hoop accessibiltiy eigenschappen gratis en voor niets meegeleverd krijgt. Daarnaast kon ik mooi Progressive Enhancement toe passen. Een dialog werkt namelijk alleen in samenwerking met JavaScript en als dit niet werkt, zou het aanmaken van een project dus niet kunnen. Beetje onhandig, terwijl posten wel gewoon zou werken. Dus heb ik in mijn ejs een `<form>` aangemaakt die zonder JavaScript getoond zal worden.

```ejs
<form action="/projects" method="post">
            <label>
                Pagina URL: 
                <input required type="url" name="url" id="url" value="<%= locals.values?.url ?? '' %>" >
            </label>
            <label> 
                Partner: 
                <select required name="websiteId" id="websiteId" value="<%= locals.values?.websiteId ?? '' %>">
                    <% websitesData.forEach(website => { %>
                        <option value="<%= website.id %>">
                            <%= website.titel %>
                        </option>
                    <% }) %>
                </select>
            </label>
    
            <button type="submit">Opslaan</button>
        </form>
```

Ook is er natuurlijk een Enchancement alternatief.

```ejs
<dialog id="new-project-dialog" hidden>

        <form action="/projects" method="post">
            <div class="dialog-heading">
                <h2>Maak nieuw project aan</h2>
        <button type="button" id="close"><img src="/images/svg/cancel.svg" alt=""></button>

            </div>

        <label>
            Pagina URL: 
            <input placeholder="https://gvb-online.nl/flex/" required type="url" name="url" id="url" value="<%= locals.values?.url ?? '' %>" >
        </label>
        <label> 
            Partner: 
            <select required name="websiteId" id="websiteId" value="<%= locals.values?.websiteId ?? '' %>">
                <% websitesData.forEach(website => { %>
                    <option value="<%= website.id %>">
                        <%= website.titel %>
                    </option>
                <% }) %>
            </select>
        </label>

        <button type="submit">Opslaan</button>
    </form>
    </dialog>
```

Om deze Enhancement door te voeren gebruik ik de volgende JavaScript. Hiermee verander wat styling, wat misschien netter kan door alleen de classList te veranderen.

```js
const body = document.body;

const newProjectDialog = document.querySelector("#new-project-dialog");
const showDialogButton = document.querySelector("#new-project-button");
const closeDialog = newProjectDialog.querySelector("#close");

const formHTML = document.querySelector(".filter-section form");

formHTML.hidden = true;
newProjectDialog.hidden = false;
showDialogButton.hidden = false;

showDialogButton.addEventListener("click", () => {
    newProjectDialog.showModal();
});

closeDialog.addEventListener("click", () => {
    newProjectDialog.close();
})
```