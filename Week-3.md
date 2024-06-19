# Ontwerpen 🎨

Nieuwe schetsen gemaakt voor de werknemers overzicht pagina in de huisstijl van anwb.
<img width="748" alt="image" src="https://github.com/Patrickkhr/proof-of-concept/assets/143999685/41f401ce-7e6b-4d79-b1c9-efc1f70496a7">

# Bouwen ⚒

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

