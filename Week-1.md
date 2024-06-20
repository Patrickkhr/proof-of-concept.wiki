# Analyseren 🕵🏻

## Debriefing ANWB
Datum en tijd: Ma 3 juni 15:30 
 
### Contactgegevens   
Telefoon :  0638530151   
Naam contactpersoon :  Fons Hettema  
E-mail frontender: [fhettema@anwb.nl](mailto:fhettema@anwb.nl)  
E-mail praktische zaken: [btimmerman@anwb.nl](mailto:btimmerman@anwb.nl)  
Plaats : Wassenaarseweg 220, 2596 EC Den Haag  


### Achtergrondinformatie
Wat doet ANWB? 
De Koninklijke Nederlandse Toeristenbond ANWB is een vereniging die met een unieke mix van beïnvloedende en dienstverlenende activiteiten de belangen van haar leden behartigt op het gebied van mobiliteit, vakantie en vrije tijd. Bij dat werk wil de ANWB een bijdrage leveren aan een duurzame ontwikkeling van de samenleving.


### Opdrachtomschrijving
Ontwerp en maak een data driven piket planner voor de opdrachtgever, waarin je makkelijk kan zien wanneer je piket hebt, je vakantie kan invoeren, en verschillende rollen hebt.


### Aanleiding
De werknemers van ANWB hebben omstebeurt piket, zodat er altijd iemand paraat staat om een noodgeval op te lossen. Deze piketten moeten echter gepland worden, en hiervoor wordt nu nog een spreadsheet gebruikt. Dit is onhandig en zorgt soms zelfs voor misverstanden. De ANWB heeft dus een betere tool nodig om hun piket in te plannen. Dit moet een eigen tool zijn, omdat ANWB veel custom rollen heeft en normale planner apps vaak ook geld kosten. 


### Doelstelling 
Het doel van deze opdracht is om een planningsapplicatie te bouwen en ontwerpen. 


### Oplevering
Wat:
Voor de oplevering wordt er van ons verwacht dat we een werkende planner opleveren die gemaakt is met data uit een API. Een werkende login functie is niet nodig, maar het kunnen invoeren van piketten en vakanties is wel een vereiste. De visualisatie van de planner is erg belangrijk, het is nodig om meteen te kunnen zien wanneer de gebruiker piket heeft, maar ook om het overzicht van alle piketten te zien, zodat de gebruiker weet dat het eerlijk is verdeeld. De piketten zijn per week. 

Het is ook fijn als de huisstijl van de ANWB wordt gebruikt, maar dit hoeft pas te worden toegepast nadat de werkende functies af zijn. Op deze manier wordt progressive enhancement gebruikt.


De planner applicatie zal werken in de browser, en mag ontworpen zijn voor een laptop. Het is erg fijn als de applicatie responsive en toegankelijk is, dit zal natuurlijk ook belangrijk zijn voor de school.


Wanneer:
De oplevering van de opdracht zal plaatsvinden op donderdag 20 juni, weer in het ANWB kantoor in Den Haag. De exacte tijd wordt nog besproken.


### Randvoorwaarden
De randvoorwaarden zijn:
Een werkende piketplanner leveren.
De piketplanner heeft een duidelijke visualisatie van de eigen planning van de gebruiker, de totaalplanning, en de vakantieplanning.
De piketplanner heeft meerdere functies: Invoeren van piket, invoeren van vakanties, en heeft verschillende rollen. 
De piketplanner volgt de huisstijl van de ANWB.
De piketplanner is responsive en toegankelijk. 


Qua must have requirements zijn 1,2,4,6 en 8 het meest belangrijk voor ANWB, maar het is mogelijk om met de school af te spreken wat voor hen het meest belangrijk is. De ANWB zal flexibel zijn in het beoordelen van de opdracht, aangezien er vanuit school maar 3 weken voor worden gerekend en er geen libraries mogen worden gebruikt.


### Gebruikers van eindresultaat
De werknemers van ANWB die piketten inplannen zijn de uiteindelijke gebruikers van de piketplanner. Dat zijn de gebruikers van alle leeftijden, dus er moet rekening worden gehouden dat het universeel begrijpelijk is. 

### Waarmee moeten we rekening houden qua toegankelijkheid? 
De ANWB is erg bezig met toegankelijkheid, maar hier kan pas aan worden gewerkt wanneer alle essentiële functies af zijn. 


### Relatie met andere projecten
De relatie tussen dit project en andere ANWB projecten is dat de werknemers van ANWB piketten hebben, en deze moeten ze kunnen inplannen. Het is dus gerelateerd aan projecten van de werknemers van de ANWB.
 
### Afsluiting
Stuur ons gerust een mail als er iets niet klopt of nog mist.  

Met vriendelijke groet,  
HVA Frontend Design en Development.

## Vragen

**Q: Moet er ook een overzicht zijn van hoeveel dagen een werknemer is ingepland?**    
A: Dat vinden we wel een goed idee, het is voor nu nog geen must maar als dat lukt en je daar de tijd voor hebt.

**Q: Hoeveel verschillende rollen zijn er?**  
A: Er zijn vijf verschillende rollen maar de rollen kunnen jullie straks uit de api ophalen.

**Q: Ik denk dat het handig is om de vakantie planner en de piket planner gescheiden van elkaar te houden en dat je met filters de verschillende planningen kunt bekijken.**   
A: Ik denk dat het goed is om de planningen gescheiden te houden maar er moet wel een "error message" komen als je een werknemer indeelt wanneer hij in de planning als afwezig staat.  

# Ontwerpen 🎨

![image](https://github.com/Patrickkhr/proof-of-concept/assets/143999685/3efacdb2-6c22-4703-a20f-f64c267fb084)

![image](https://github.com/Patrickkhr/proof-of-concept/assets/143999685/af6423fc-ba33-47f9-9dd5-c8c09e2de764)

### Sitemap  
![image](https://github.com/Patrickkhr/proof-of-concept/assets/143999685/7f595595-d5d5-42ee-b561-586710cfdbd2)

link: https://www.figma.com/design/8xVbaUnmQVqdRpkH4XHazQ/ANWB-opdracht?node-id=0-1

### High-fi schetsen

![image](https://github.com/Patrickkhr/proof-of-concept/assets/143999685/e6cb4ef6-ab04-42a9-bcf9-4a59e0ae5850)

![image](https://github.com/Patrickkhr/proof-of-concept/assets/143999685/9a03145a-1a7b-4430-9afd-3757db336e7e)

link: https://www.figma.com/design/o0pSibJB5oxjsQr1KqYXRR/anwb-piket-designn?t=nCCAuWrvPaSVRt5J-0

# Bouwen ⚒

Routes en data voor de overzicht pagina en voor de piket planner pagina.

```js

/*** Routes & data ***/
// Maak een GET route voor de index
// Stap 1
app.get('/', function(request, response) {
  response.render('index')
})

// Stap 2
app.get('/overzicht', function(request, response) {
  Promise.all([
  fetchJson('https://fdnd-agency.directus.app/items/anwb_persons'),
  fetchJson('https://fdnd-agency.directus.app/items/anwb_roles')
  ]).then(([personData, roleData]) => {
    response.render('overzicht', {
      person: personData.data,
      role: roleData.data
    })
  });
})

app.get('/piket_planner', function(request, response) {
  Promise.all([
  fetchJson('https://fdnd-agency.directus.app/items/anwb_persons'),
  fetchJson('https://fdnd-agency.directus.app/items/anwb_roles')
  ]).then(([personData, roleData]) => {
    response.render('piket_planner', {
      person: personData.data,
      role: roleData.data
    })
  });
})

```

Kalender en buttons gemaakt voor de overzicht pagina.

```html

<article class="kalender-buttons">
      <div>
        <h2 class="month"></h2>
      </div>
      <div>
        <button class="prev"><</button>
        <button class="today">Today</button>
        <button class="next">></button>
      </div>
      <div>
        <select name="kalender" id="kalender-select">
          <option value="Piket planner">Piket planner</option>
          <option value="Vakantie planner">Vakantie planner</option>
        </select>
      </div>
    </article>
    <article class="kalender">
      <div class="weekdagen">
        <div class="dag">Ma</div>
        <div class="dag">Di</div>
        <div class="dag">Wo</div>
        <div class="dag">Do</div>
        <div class="dag">Vr</div>
        <div class="dag">Za</div>
        <div class="dag">Zo</div>
      </div>
      <template id="day-template">
        <div class="dag">
          <div class="datum"></div>
        </div>
      </template>
      <template id="event-template">
        <div class="event"></div>
      </template>
      <div class="dagen">
      </div>
    </article>

```

### De layout van de blokken gemaakt met grid en mobile first ontworpen voor de verschillende secties op de overzicht pagina 

```css

main.overzicht .container {  
  display: grid;
  grid-template-columns: 1fr;
  grid-template-rows: auto;
  gap: var(--spacing-2);
  grid-auto-flow: row;
  grid-template-areas:
    "welkom"
    "kalender-buttons"
    "kalender"
    "diensten";
  height: auto;
  padding-block: var(--spacing-2);
  max-width: 1440px;
  margin: auto;
}

```

``` css 

@media screen and (min-width: 768px) {

  main.overzicht .container {  
    padding-inline: var(--spacing-1);
    grid-template-columns: 1.2fr 0.8fr;
    grid-template-areas:
      "welkom diensten"
      "kalender-buttons kalender-buttons"
      "kalender kalender";
  }

}

```

# Integreren ✈️

Live zetten
Ik ga mijn website live gezet met behulp van render:

Op de Render website:
* Klik op new +;
* Kies Web Service;
* Build en deploy from vanuit je Git repository;
* Connect je repository;
* Volg de aangegeven stappen;
* Deploy je website en ga live

# Testen ✅ 

<img width="510" alt="image" src="https://github.com/Patrickkhr/proof-of-concept/assets/143999685/596558d5-625a-4e8d-b27d-e1c20cd80c64">

