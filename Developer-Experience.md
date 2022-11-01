## React

Ik heb besloten om met React te gaan werken deze sprint. React is al jaren de populairste en meestgebruikte frontend framework. Het werd ontwikkeld door Meta en is uitgebracht in 2013. Ik wilde graag een framework leren waar werkgevers vaak naar ervaring om vragen zoals React. In de vorige sprint heb ik dezelfde user story gebouwd met Sveltekit.

Zowel React als Sveltekit zijn component-based. Een component is een stukje code dat je schrijft voor een button of een navbar die je dan kunt hergebruiken op meerdere pagina's. Dit maakt het bouwen van een user interface gemakkelijk en snel. 

Voordelen van React:
* Maakt gebruik van Virtual DOM
* Testing mogelijkheden
* Veel packages beschikbaar

React maakt gebruik van de VDOM, dit is een lightweight versie van de echte DOM dat zorgt voor betere performance. Debugging in React gaat gemakkelijk. Omdat React een grote community heeft zijn er veel 3rd party packages beschikbaar die je kunt gebruiken.

Voordelen van Sveltekit:
* Kleine bundle size zorgt voor snellere laadtijd
* Code makkelijker te onderhouden
* Duidelijke documentatie
* Animaties

Sveltekit heeft een bundle size van 1.6 kb tegenover de 42.2 kb van react. De kleinere bundelgrootte zorgt voor hogere laadsnelheden, betere responsiviteit en lagere bandbreedtekosten. Code is makkelijk te onderhouden omdat de JS, HTML en CSS van een pagina in één bestand staan. En Sveltekit heeft duidelijke documentatie met handige tutorials. Animaties toevoegen aan je components gaat gemakkelijk met de ingebouwde transitions van Svelte. 

## Conclusie
React maakt gebruik van JSX (JavaScript XML). Dit is HTML-achtige code syntax dat wordt verwerkt naar JavaScript. In Sveltekit heb je je JS, html en je css in één bestand staan wat ik overzichtelijker vindt. In Sveltekit krijgen elementen een unieke class id. In React moet je een aparte module.css bestand hiervoor maken. Ook vind ik de bestandenstructuur in SVeltekit duidelijker dan in React. In React moet je meer regels code schrijven dan Sveltekit om hetzelfde uit te voeren. Door een array loopen met de map functie was voor mij een beetje frustrerend in React.

Mijn conlusie is dat Sveltekit simplistischer is dan React. Voor kleine projecten zoals de Ilojo Bar is het handiger om Sveltekit te gebruiken omdat het sneller is in gebruik en sneller is om te ontwikkelen. Als je een groter project hebt met meer complexiteit zou ik voor React kiezen.