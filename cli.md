## Command line

Voor mijn project gebruik ik mijn command line voor een hoop dingen. Hieronder een lijst met de dingen waar ik de command line voor gebruik:
* Opstarten van een localhost en die openen in de browser
   * `build : node serverStart.js && nodemon server.js`
* Mijn scss naar css laten veranderen
   * `startSass : sass --no-source-map --watch views/index.scss:static/public/index.css`
* Dingen pushen naar mijn heroku app
   * `git push heroku main`
* de logs van mijn heroku app bekijken
   * `heroku logs --tail`
* Kijken of mijn post in server.js goed werken door dingen naar de console te loggen
   * `console.log()` in de server.js
* packages installeren
   * `npm install`

[Coding standards](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/standards)