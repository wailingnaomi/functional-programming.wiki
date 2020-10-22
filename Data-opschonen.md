Laurens ging live coden tijdens het college, dit was erg fijn omdat ik ook gelijk mee kon doen. Na het college ging ik zelf aan de slag.

## Leukste CMD vak

### Stap 1. Data inladen

Laurens liet via een college zien hoe je data kan inladen zonder een server te gebruiken. Eerst zet je het json bestand om naar een js bestand en zet je de data in een variabele. Die variabele haal je weer op in index.js.

```jsx
const surveyAnswers = data;
console.log("dit is alle data:", surveyAnswers)
```
<br>

### Stap 2. Kolom selecteren

Nu wil ik een kolom selecteren van de data, dit doe ik door de kolom (die ik in een variabele heb gezet) in een lege array te *pushen*. Ik heb gekozen voor de kolom leuksteCMDVak:

```jsx
let kolom = "leuksteCMDVak"
let vakkenData = []

for (answer of surveyAnswers){
    vakkenData.push(answer[kolom])
}
console.log("leukste cmd vak antwoorden:", antwoorden)
```

De code kan korter geschreven worden:

```jsx
let vakkenData = surveyAnswers.map( antwoorden => antwoorden[kolom])
```
<br>

### Stap 3. Antwoorden opschonen

Er worden op verschillende manieren antwoorden gegeven:

- Hoofdletters en kleine letters
- Afkortingen
- Gebruik van - en () en idk en x
- *en* en *of* en */* wordt een komma

<br>

De hoofdletters kan ik converten naar kleine letters door `.toLowerCase()` toe te voegen aan de code. 

```jsx
let classesData = surveyAnswers.map(answers => answers[column].toLowerCase())
```
<br>

Verder zijn er ook antwoorden gegeven als *x* of *idk* en *kan niet kiezen*, zulke antwoorden wil ik weghalen uit de data set en vervolgens invullen met n.v.t.:

```jsx
const deleteTrash = ["x", "kan niet kiezen", "idk"]
deleteTrash.forEach(trash => {
    classesData = classesData.map(answers => answers.replace(trash, "n.v.t."))
})
```
<br>
Nu wil ik alle afkortingen die als antwoord zijn gegeven converten naar hele woorden:

```jsx
const deleteNPD = ["npd"]
deleteNPD.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "new product development"))
})

const deleteHCI = ["hci"]
deleteHCI.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "human computer interaction"))
})

const deleteMI = ["m&i"]
deleteMI.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "maatschappij en interactie"))
})

const deleteVID = ["vid"]
deleteVID.forEach(woord => {
    classesData = classesData.map(answers => answers.replace(woord, "visual interface design"))
})
```
<br>
Volgens Sjors kon ik dit makkelijk coderen:

```jsx
const vervangWoordenLijst = {
  "npd": "new product development",
  "hci": "human computer interaction",
  "m&i": "maatschappij en interactie",
  "vid": "visual interface design",
}
classesData = classesData.map(answers => vervangWoorden(answers))
function vervangWoorden(antwoord) {
  let nieuwAntwoord = antwoord;
  // Loop over alle keys (bijv "npd") in vakCodes
  for (woord of Object.keys(vervangWoordenLijst)) {
    // Replace het woord met de bijbehorende waarde van het woord in het vervangWoordenLijst object
    // Dus bijv "npd" wordt "new product development"
    nieuwAntwoord = nieuwAntwoord.replace(woord, vervangWoordenLijst[woord])
  }
  return nieuwAntwoord;
}
```
<br>

Nu loop ik tegen een probleem aan, namelijk de afkorting *vid**.*** Het vak project indi**vid**ueel heeft de letters vid. Waardoor tussen het woord project individueel, visual interface design komt te staan. Dit probeerde ik toen op te lossen door dit te doen:

```jsx
const vervangWoordenLijst = {
    "npd": "new product development",
    "hci": "human computer interaction",
    "m&i": "maatschappij en interactie",
    "vid": "visual interface design",
    "front-end 1": "frontend development",
    "project (web)": "project web",
    "project: team 2": "project team 2",
    "front-end development": "frontend development",
    "(jaar 1)": "",
    "front-end 2": "frontend development 2",
    "front-end": "frontend development",
    "profileren": "",
    "(visual design)": "project visual",
    "visual": "project visual",
    ". daar waren geen losse vakken": "",
    "front end": "frontend development",
    "frontend": "frontend development"
  }
```
<br>
Het probleem is nog steeds niet opgelost omdat het nu ook bij *visual* en bij *frontend* voorkomt.