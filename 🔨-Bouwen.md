Tijdens de bouwfase, heb ik me gefocust op het renderen op de server. Dit heb ik gedaan met behulp van NodeJS, Express en EJS. Verder heb ik de applicatie een PwA (Progressive Web App) ervan gemaakt. 

## 📱 Progressive Web App
Met behulp van de Service Worker en Workbox, heb ik van de applicatie een pwa gemaakt. Hierbij heb ik een script geschreven om te kijken of service worker wel geschikt is voor je browser. Als dit het geval is, registreer dan een Service Worker.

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



