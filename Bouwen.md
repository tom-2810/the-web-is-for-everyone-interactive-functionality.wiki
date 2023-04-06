# Inrichten ontwikkelomgeving

Om beter te begrijpen wat alles rondom Node, EJS en Express doet heb ik zelf een package.json aangemaakt in de terminal. Eerst heb ik al mijn bestanden die ik mee wilde nemen vanuit de vorige repo [server-side-rendering](https://github.com/tom-2810/server-side-rendering) uitgekozen, zoals de ejs's en style bestanden. Daarna heb ik een `npm init` command uitgevoerd, waarna ik allerlei gegevens heb kunnen doorvoeren, zoals `description`, 'author' en 'license`. Vervolgens kon ik met het `npm install` command packages toevoegen: `npm install ejs express`. Deze packages worden dan toegevoegd aan het package.json bestand. 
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