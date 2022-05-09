Tijdens de bouwfase, heb ik me gefocust op het renderen op de server. Dit heb ik gedaan met behulp van NodeJS, Express en EJS. Verder heb ik de applicatie een PwA (Progressive Web App) ervan gemaakt. 

## 💻 Code Conventions
Verder heb ik een aantal [Code Conventions](https://github.com/JustinLung/performance-matters-companion-app/wiki/%F0%9F%92%BB-Code-conventies) opgesteld. Deze is te zien op de Code Conventions pagina.

## 📱 Progressive Web App
Met behulp van de Service Worker en Workbox, heb ik van de applicatie een pwa gemaakt. Hierbij heb ik een script geschreven om te kijken of service worker wel geschikt is voor je browser. Als dit het geval is, registreer dan een Service Worker.

![PwA](https://github.com/JustinLung/performance-matters-companion-app/blob/main/docs/pwa-mijnhva.png?raw=true)

```js
    if ('serviceWorker' in navigator) {
        window.addEventListener('load', function () {
            navigator.serviceWorker.register('/service-worker.js').then(
                function (registration) {
                    // Registration was successful
                    console.log(
                        'ServiceWorker registration successful with scope: ',
                        registration.scope
                    )
                },
                function (err) {
                    // registration failed :(
                    console.log('ServiceWorker registration failed: ', err)
                }
            )
        })
    }
```

Verder heb ik een caching strategie gebruikt met behulp van [workbox](https://developers.google.com/web/tools/workbox). Hierbij werkt de applicatie nu ook offline.

## 🦈 Compressie & Perfomance
Met behulp van [PostCSS](https://postcss.org/), [CSSNANO](https://cssnano.co/) en [AutoPrefixer](https://github.com/postcss/autoprefixer), heb ik de CSS verkleint. Hierdoor laadt de applicatie sneller. 

```js
// CSS minifier
fs.readFile(cssInput, (err, buffer) => {
  postcss([autoprefixer, cssnano])
    .process(buffer, {
      from: cssInput,
      to: cssOutput,
    })
    .then((result) => {
      fs.writeFile(
        cssOutput,
        result.css,
        () => true
      )
    })
})
```

Verder heb ik ook bronnen zoals [Express Compression](http://expressjs.com/en/resources/middleware/compression.html) en [Cache Headers in Express](https://regbrain.com/article/cache-headers-express-js) gebruikt om de applicatie te optimaliseren.

Na de bouwfase ben ik verder gegaan naar de testfase.


