## 🗼 Lighthouse Performance Audit
![Mockup Image](https://github.com/JustinLung/performance-matters-companion-app/raw/main/docs/mockup.png?raw=true)

## 🍕 Content Audit
Op 9 mei 2022, heb ik een Content Audit gehouden met behulp van Lighthouse voor de MijnHvA Companion App website. Op deze site wordt er uitgelegd hoe de MijnHvA App werkt.

![Lighthouse Score](https://github.com/JustinLung/performance-matters-companion-app/blob/main/docs/lighthouse-performance.png?raw=true)
## 🍕 Content Audit
### 🍝 First Contentful Paint (FCP)
'Eerste tekenbewerking met content' (FCP) geeft het tijdstip aan waarop de eerste tekst of afbeelding wordt getoond. Tussen de 0-1.8s wordt er een colorcoding van groen aangegeven. Dit betekent dat de FCP erg snel is.

Als de FCP langzaam is, dan ligt het waarschijnlijk aan de font load time. Probeer hierbij dus van een font-display.

Hierbij wordt de site een tijd van 0,4s gegeven.

### 🥑 Time to Interactive (TTI)
'Time to Interactive (TTI)' is de hoeveelheid tijd die nodig is voordat een pagina volledig interactief is. Tussen de 0-3.8s wordt er een colorcoding van groen aangegeven. Dit betekent dat de TTI erg snel is.

Als de TTI score matig is, probeer dan onnodige Javascript te verminderen. Het optimaliseren van je Javascript is erg belangrijk voor dit punt.

Hierbij wordt de site een tijd van 0,9 s gegeven.

### 🍊 Speed Index
**_Speed Index laat zien hoe snel de content van een pagina zichtbaar is. Tussen de 0-3.4s wordt er een colorcoding van groen aangegeven. Dit betekent dat de Speed Index snel is._**

Als de Speed Index een matige score heeft, kan je deze verbeteren, door ook je TTI te verbeteren. Denk hierbij aan onnodige Javascript te verwijderen of "visible text" in te laden. 

```css
@font-face {
  font-family: 'Pacifico';
  font-style: normal;
  font-weight: 400;
  src: local('Pacifico Regular'), local('Pacifico-Regular'), url(https://fonts.gstatic.com/s/pacifico/v12/FwZY7-Qmy14u9lezJ-6H6MmBp0u-.woff2) format('woff2');
  font-display: swap;
}
```

Hierbij wordt de site een tijd van 0,7 s gegeven.

### 🍙 Total Blocking Time (TBT)

**_Som van alle perioden tussen 'Eerste tekenbewerking met content' (FCP) en 'Tijd tot interactief', wanneer de taaklengte langer duurt dan 50 ms, aangegeven in milliseconden. Tussen de 0-200s wordt er een colorcoding van groen aangegeven. Dit betekent dat de TBT snel is._**

Als de TBT een matige score heeft, kan je deze verbeteren, door onnodige Javascript eruit te halen en third party Javascript efficiënter in te laten laden.

Hierbij wordt de site een tijd van 60 ms gegeven.

### 🥮 Largest Contentful Paint (LCP)
**_Grootste weergave met content (LCP) geeft het tijdstip aan waarop de grootste tekst of afbeelding is. Tussen de 0-2.5s wordt er een colorcoding van groen aangegeven. Dit betekent dat de LCP snel is._**

Als de LCP een matige score heeft, kan je deze verbeteren, door dat tekst zichtbaar blijft tijdens het laden van weblettertypen. Vermijd enorme netwerkpayloads (totale 6.125kbs).

Hierbij wordt de site een tijd van 0,7 s gegeven.

### 🍿 Cumulative Layout Shift (CLS)
**_Cumulatieve indelingsverschuiving (CLS) meet de beweging van zichtbare elementen binnen het kijkvenster. Een goeie CLS is tussen de 0 en 0,1,_**

Als de CLS een matige score heeft, kan je deze verbeteren, door afbeeldingen een width en een height te geven. (Vooral de de hero-image en de project thumbnails moet dit gedaan worden)

Hierbij wordt de CLS een score van  0,008 gegeven.

## 🐼 Performance & TinyPNG
Met behulp van [TinyPNG](https://tinypng.com/), heb ik de images die verkleind kunnen worden, verkleind, zodat de applicatie nog sneller kan laden. Hieronder zie je een before & after van de geheugen die er wordt ingeladen (Dit is een test zonder caching).
**Before** 
![Network Before](https://github.com/JustinLung/performance-matters-companion-app/blob/main/docs/before.png?raw=true)

**After** 
![Network After](https://github.com/JustinLung/performance-matters-companion-app/blob/main/docs/after.png?raw=true)

## 🔨 Bouwfase
Om meer te weten te komen, hoe ik de performance van de applicatie heb verbeterd, kun je lezen in de [bouwpagina](https://github.com/JustinLung/performance-matters-companion-app/wiki/%F0%9F%94%A8-Bouwen).