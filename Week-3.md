# Ontwerpen 🎨

Nieuwe schetsen gemaakt voor de werknemers overzicht pagina in de huisstijl van anwb.
<img width="748" alt="image" src="https://github.com/Patrickkhr/proof-of-concept/assets/143999685/41f401ce-7e6b-4d79-b1c9-efc1f70496a7">

# Bouwen ⚒

### Enhanced overlay.   

Ook heb ik een overlay gemaakt die wordt weergegeven als je op de kalender klikt en dan kan je je piket inplannen, ik heb dit gemaakt met :target ipv javascript zodat de overlay altijd werkt ook als javascript uit staat.

``` ejs

      <div id="piket-overlay" class="piket-overlay">
        <a href="#" class="close-overlay"></a>
        <form method="post" action="/plan_piket">
          <label for="eventDate">Vul de datum in</label>
          <input type="date" name="eventDate" id="eventDate" required>
          <label for="eventDescription">Selecteer de medewerker</label>
          <select name="eventDescription" id="eventDescription" required>
            <% person.forEach(person => { %>
              <option value="<%= person.name %>"><%= person.name %></option>
            <% }); %>
          </select>
          <label for="roleSelect">Selecteer de rol</label>
          <select name="roleSelect" id="roleSelect" required>
            <% role.forEach(role => { %>
              <option value="<%= role.id %>"><%= role.role %></option>
            <% }); %>
          </select>
          <button type="submit" id="addEventBtn">Plan piket</button>
        </form>
      </div>

```
https://github.com/Patrickkhr/proof-of-concept/blob/cb47ad48f2a344aaa639390dd93a33fee583e6d0/views/overzicht.ejs#L83-L102  

``` css

/* Piket-overlay Start */
#piket-overlay {
  opacity: 0;
  position: absolute;
  top: -1000px; /* Keep it at the top when open */
  right: 0;
  left: 0;
  height: 100vh;
  transition: all 0.5s ease-in-out;
  -webkit-transition: all 0.5s ease-in-out;
  z-index: 999;
}


#piket-overlay:target {
  position: fixed;
  opacity: 1;
  top: 0; /* Keep it at the top when open */
  right: 0;
  left: 0;
  height: 100vh;
  transform: translateY(0);
  transition: all 0.5s ease-in-out;
  -webkit-transition: all 0.5s ease-in-out;
  z-index: 999;
}

```
https://github.com/Patrickkhr/proof-of-concept/blob/cb47ad48f2a344aaa639390dd93a33fee583e6d0/public/styles.css#L431-L455

### content inladen met gebruik van partials

Werknemers overzicht gemaakt en de werknemers worden ingeladen via een partial

https://github.com/Patrickkhr/proof-of-concept/blob/a44ec645994a3c3328b21afdbb2b4adef4ee3043/views/profiel.ejs#L1-L18
``` ejs
<main class="werknemers">
  <section class="container">
    <article>
      <h1>Werknemers overzicht</h1>
      <div>
        <p>Werknemer</p>
        <p>Piket lijn</p>
        <p>Status</p>
      </div>
      <%- include('./partials/persoon') %>
    </article>
  </section>
</main>

```
https://github.com/Patrickkhr/proof-of-concept/blob/a44ec645994a3c3328b21afdbb2b4adef4ee3043/views/partials/persoon.ejs#L1-L10

``` ejs 
<% person.forEach(person => { %>
  <article>
    <div>
      <h3><%= person.name %></h3>
      <p><%= person.name.replace(/\s+/g, '').toLowerCase() %>@anwb.com</p>
    </div>
    <h3>Lijn <%= person.id %></h3>
    <p>actief</p>
  </article>
<% }); %>

```

Ik heb een if statement gemaakt die checkt of er een persoon is toegevoegd, zo niet dan wordt de background rood door de class.

https://github.com/Patrickkhr/proof-of-concept/blob/a44ec645994a3c3328b21afdbb2b4adef4ee3043/public/script.js#L123-L126

``` js

        // Controleren of er een beschrijving is (naam van een persoon)
        if (!event.description) {
          eventElement.classList.add('no-person-assigned'); // Class toevoegen wanneer er geen persoon is geselecteerd
        }

```

### Het inplannen van een piket pleasurable maken door de datum voor de gebruiker in te vullen wanneer er op de dag van de kalender wordt geklikt.

Ik heb een eventListener click gemaakt waarbij de geselecteerde datum toegevoegd wordt aan het input veld. Eerst wordt de tijd naar een string  in de UTC tijd daarna wordt de huidige datum toegevoegd aan het input veld.  
https://github.com/Patrickkhr/proof-of-concept/blob/a44ec645994a3c3328b21afdbb2b4adef4ee3043/public/script.js#L167-L171

``` js 

      // Bij het klikken op een dag, de geselecteerde datum instellen
      nextDayElement.addEventListener('click', () => {
        const selectedDate = new Date(Date.UTC(currentYear, currentMonth + 1, j)).toISOString().split('T')[0]; // Geselecteerde datum omzetten naar ISO
        eventDateInput.value = selectedDate; // Geselecteerde datum toevoegen aan input veld
      });

```


# Integreren ✈️

Live link: https://proof-of-concept-vlca.onrender.com/

Live zetten
Ik heb mijn website live gezet met behulp van render:

Op de Render website:
* Klik op new +;
* Kies Web Service;
* Build en deploy from vanuit je Git repository;
* Connect je repository;
* Volg de aangegeven stappen;
* Deploy je website en ga live

# Testen ✅ 

HTML Validator:

<img width="1361" alt="image" src="https://github.com/Patrickkhr/proof-of-concept/assets/143999685/3e397ec9-5714-49f6-8479-74ebadc8d29f">


Mobile:  
<img width="433" alt="image" src="https://github.com/Patrickkhr/proof-of-concept/assets/143999685/f0f47094-7794-416e-ad4c-1bd11cb3b922">

Desktop:  
<img width="432" alt="image" src="https://github.com/Patrickkhr/proof-of-concept/assets/143999685/d8b10977-6794-4ca5-bbfd-f9c5bd7f4568">

