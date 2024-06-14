# Ontwerpen 🎨

Nieuwe schetsen gemaakt na de feedback die ik heb gekregen van mijn medestudenten op mijn vorige schetsen. Ik heb nieuwe schetsen gemaakt van de piketplanner, login pagina en de huisstijl van anwb hierop toegepast.

![image](https://github.com/Patrickkhr/proof-of-concept/assets/143999685/286a4f25-8557-43a8-9427-2928dad9a73f)

![image](https://github.com/Patrickkhr/proof-of-concept/assets/143999685/d0451dcc-cb99-4685-ac90-1edef2508687)


# Bouwen ⚒

Piket planner gemaakt en de rollen opgehaald vanuit de api en toegepast in de dropdown zodat je je rol kan selecteren van het piket.

```ejs

<article>
      <h1>Plan uw piket.</h1>
      <div>
        <input type="date" id="eventDate">
        <input type="text" id="eventDescription" placeholder="Event beschrijving">
        <select id="roleSelect">
          <option value="">Selecteer een rol</option>
          <% role.forEach(role => { %>
            <option value="<%= role.id %>"><%= role.role %></option>
          <% }); %>
        </select>
        <button id="addEventBtn">Plan piket</button>
      </div>
    </article>

```
Het maken van de calender om de dagen van de maand op te halen + van de vorige maand zodat de weken van de kalender overzichtelijk en volledig zichtbaar zijn. 

```js

const renderCalendar = () => {
    date.setDate(1);
    const firstDayIndex = (new Date(currentYear, currentMonth, 1).getDay() + 6) % 7; // Bereken de index van de eerste dag van de maand
    const lastDay = new Date(currentYear, currentMonth + 1, 0); // Laatste dag van de huidige maand
    const lastDayIndex = (lastDay.getDay() + 6) % 7; // Bereken de index van de laatste dag van de maand
    const lastDayDate = lastDay.getDate(); // Datum van de laatste dag van de maand
    const prevLastDay = new Date(currentYear, currentMonth, 0); // Laatste dag van de vorige maand
    const prevLastDayDate = prevLastDay.getDate(); // Datum van de laatste dag van de vorige maand
    const nextDays = 6 - lastDayIndex; // Aantal dagen van de volgende maand om de rij compleet te maken

```

Een functie om de vandaag knop te disabelen als je in de huidige maand en jaar bent, hierdoor kan de gebruiker makkelijk terug naar de datum van vandaag en is het voor de gebruiker duidelijk te zien wanneer je wel of niet op de knop kan klikken.

```js 

// Verberg de 'Vandaag' knop als we in de huidige maand en jaar zijn
  function hideTodayBtn() {
    if (
      currentMonth === new Date().getMonth() &&
      currentYear === new Date().getFullYear()
    ) {
      todayBtn.disabled = true;
    } else {
      todayBtn.disabled = false;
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

 ## Usertest
 ### 1. Taken om te testen
 * Je wilt je volgende dienst/piket inplannen
 * Je wilt de vakantie planning bekijken
 * Je wilt de diensten van de volgende maand alvast bekijken.


 ### 2. Taken in scenario’s : 
 Je wilt je volgende dienst inplannen.  
 Je bent benieuwd welke datums nog vrij zijn in de vakantie planning.    
 Je bent benieuwd welke diensten al zijn ingepland voor de volgende maand
 

 ### 3. Proef testen van de scenario’s.
 Ik heb mijn scenario’s laten lezen door medestudenten en kreeg als feedback dat de scenario’s duidelijk waren.

 ### 4. Testen met gebruikers.
Tijdens het testen was het voor de gebruiker duidelijk dat hij zijn volgende dienst kon inplannen door de tekst en door het plusje op de pagina. Op de piket planner pagina was de datum input iets te groot maar de velden waren duidelijk voor wat je er moest invullen, in de kalender was het duidelijk welk event en rol er waren toegevoegd alleen als er teveel events in de kalender staan wordt het minder goed zichtbaar voor de rest was het wel duidelijk.

## Performance test

<img width="510" alt="image" src="https://github.com/Patrickkhr/proof-of-concept/assets/143999685/1bac073c-a596-432b-b2e4-7cc773b3b1ca">
