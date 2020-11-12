Functional Programming gaat om functies coderen die niet complex is en herbruikbaar is. Het gaat niet om hoe het oplost maar **wat het oplost**. Het maakt code leesbaarder voor mensen die geen code begrijpen. 

**Voor elke stap maak je een functie aan** en het is ook maar 1 functie. Zo is het overzichtelijker voor jezelf maar kan je ook snel bugs oplossen. Wat je input is komt ook uit je output en is ook belangrijk dat dat zo blijft. Op deze pagina kun je vinden welke functies ik heb geschreven: https://github.com/wailingnaomi/frontend-data/wiki/Functional-patterns

Bij functional programming kan er ook higher order functions worden gebruikt om data te manipuleren. Je kunt dan denken aan `.filter` of `.map`. Je code is korter want in plaats van dat je een for loop helemaal uit codeert, kun je gebruik maken van `.forEach` of `.map`. Een aantal voorbeelden wat ik heb gebruikt:

### .filter()
Ik heb `.filter` gebruikt om 'Personenauto' te filteren van de key voertuigsoort, zo kreeg ik een array waarin alleen data instaat van personenauto:
```jsx
function autos(dataArr, specificValue) {
    return dataArr.filter((item) => item["voertuigsoort"] == specificValue)
}
```

### .map()
`.map` heb ik gebruikt om te loopen over de keys in de dataset om alleen kleur en merk terug te geven. Zo filter/transformeer ik de dataset naar een dataset die ik makkelijk kan gebruiken en verder kan gaan filteren/transformeren.
```jsx
function transformData(dataArr) {
    const leanData = dataArr.map(item => {
        return {
            kleur: item.eerste_kleur.toLowerCase(),
            merk: item.merk.toLowerCase()
        }
    })
    return leanData
}
```


#### Bronnen:

- [https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0#:~:text=Functional programming](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0#:~:text=Functional%20programming%20)
- [https://www.geeksforgeeks.org/functional-programming-paradigm/](https://www.geeksforgeeks.org/functional-programming-paradigm/)
- [https://dev.to/damcosset/higher-order-functions-in-javascript-4j8b](https://dev.to/damcosset/higher-order-functions-in-javascript-4j8b)