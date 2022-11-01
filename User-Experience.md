Het is belangrijk dat de applicatie lightweight genoeg is omdat de eindgebruikers mensen uit Nigeria zijn waar de gemiddelde internetsnelheid niet hoog is.

## Performance

Ik heb een Lighthouse check gedaan op de website gebouwd met Sveltekit (links) en die gebouwd met React (rechts). Zoals je hieronder ziet heeft die van Sveltekit een hogere performance score. Dit komt mede door de lage bundle size van Sveltekit en omdat Sveltekit gebruik maakt van `Vite`. Vite is een dev server dat zorgt voor snellere laadtijden van pagina naar pagina. Wanneer je de website voor de eerste keer bezoekt wordt alles ingeladen en vervolgens worden de pagina's met `ssr` geladen. Standaard React heeft dit niet. Als je met met React ssr wilt, kun je het beste Next.js gebruiken. Om de performance nog meer te verbeteren kun je technieken gebruiken zoals minifying, compressie, code splitting etc.

<img src="https://user-images.githubusercontent.com/26089533/199307740-08e6591d-215e-4dc5-a124-4292361f7b10.png" width="400px"/>
<img src="https://user-images.githubusercontent.com/26089533/199308797-d3037b23-a629-49ea-b829-63ee77b6699a.png" width="400px"/>

## Accessibility

De accessibility score van Lighthouse voor beide projecten geeft 100 aan. Je kunt nog meer aandacht besteden aan accessibility door bijvoorbeeld de A11y checklist te doorlopen. 

<img src="https://user-images.githubusercontent.com/26089533/199319625-bd0903fb-02a6-42d8-b6f8-aa334654d259.png" width="350px"/>




## Conclusie

Mijn conclusie is dat voor dit project Sveltekit samen met Prismic.io de beste tech-stack is voor het doelgroep van dit project. React kun je beter gebruiken bij grotere, complexe projecten waar de gebruikers een krachtige laptop hebben en beschikken over een snelle internetverbinding.