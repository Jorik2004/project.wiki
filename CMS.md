## Inleiding Drupal
### Wat is Drupal en waarom verkies ik Drupal?
Voor deze opdracht heb ik gekozen voor Drupal als Content Management System. Drupal is een open-source CMS waarvan bekend is dat het krachtig en flexibel is. Vanwege zijn vele mogelijkheden en modulair opgezette architectuur, wordt Drupal voornamelijk gebruikt om het meest complexe van websites en applicaties te bouwen. Drupal's modulair ontwerp stelt ontwikkelaars in staat om snel functionaliteit toe te voegen en aan te passen aan de behoeften van de website. Ik ben met Drupal gaan werken vanwege mensen rondom mij die er heel positief over waren en het heeft een uitgebreide keuze aan mogelijkheden bij het bouwen van geavanceerde websites. Tot slotte vond ik het ook leuk en interessant om te gebruiken.


### Belangrijke concepten van Drupal
1. Editor: Drupal maakt gebruik van een WYSIWYG-editor, dit houd in dat het een heel eenvoudige editor is en dat je zonder kennis van HTML makkelijk een site kan opbouwen. Deze editor noemt de CKEditor. 

2. Achterliggende programmeertaal: Drupal is in zeer grote mate geschreven in PHP en maakt gebruik van de Symfony framework-componenten. Zijn templates en thema’s worden gehost op een Twig, een gestandaardiseerde templating engine . Een database abstractie laag stelt Drupal ook in staat gebruik te maken van databases zoals MySQL, MariaDB, PostgreSQL, en SQLite.

3. Populaire websites die Drupal gebruiken: Drupal wordt wereldwijd gebruikt door verschillende groten companies vanwege het zo flexibel is.
Hier zijn enkele grote companies die Drupal gebruiken:
* Tesla: De website van de bekende elektrische autofabrikant.
* The White House: De officiële website van de President van de Verenigde Staten.
* NASA: De Amerikaanse ruimtevaartorganisatie.

***

## Opstart-instructies
### Stap 1: Aanmaken map 
We gaan een nieuwe map maken voor ons Drupal project. Dit gaan we doen in een Terminal of in Powershell van windows met het volgende commando:

       mkdir mijn-drupal-project
       cd mijn-drupal-project

Met het commando **mkdir** hebben we onze map aangemaakt en daarna hebben we de '**cd** mijn-drupal-project' gebruikt, dit zorgt ervoor dat we in deze map zitten en kunnen werken.

### Stap 2: File aanmaken 
We gaan deze map die we net hebben aangemaakt openen in **Visual Studio Code**, eens je het project hebt geopend gaat u een '**New File**' aanmaken en dit noemt u '**docker-compose.yml**'. In dit bestand plakt u de volgende code:

       version: '3.1'

       services:
        drupal:
         image: drupal:latest
         ports:
           - 8080:80
         volumes:
           - drupal-data:/var/www/html
         depends_on:
           - db

       db:
         image: mariadb:latest
         environment:
           MYSQL_ROOT_PASSWORD: root
           MYSQL_DATABASE: drupal
           MYSQL_USER: drupal
           MYSQL_PASSWORD: drupal
         volumes:
           - db-data:/var/lib/mysql

       volumes:
        drupal-data:
        db-data:

### Stap 3: Docker Compose starten
We gaan de Drupal en databasecontainers starten met **Docker Compose**:

       docker-compose up -d

Met dit commando worde de benodigde Docker-images gedownload, het creëert de containers en start ze in de achtergrond.
De '**-d**' zorgt dat de containers in de achtergrond zullen draaien.

### Stap 4: Drupal-installatie voltooien
1. Open een webbrowser en ga naar **http://localhost:8080**
2. Volg de Drupal-installatie:
* Selecteer taal: Kies uw gewenste taal en klik op 'Save and continue'.
* Profiel selecteren: Kies '**Standard**' en klik op 'Save and continue'.

Nu gaan we onze database configureren en zou u dit moeten zien:
![image](https://github.com/Jorik2004/project/assets/147053955/1a2ca076-ab8f-418e-9750-57072c3a0b1a)

Vul de volgende gegevens in deze velden. Deze gegevens staan ook in onze Visual Studio Code in de docker-compose.yml.
* Database type: MySQL, MariaDB, Percona Server, of equivalent
* Database name: drupal
* Database username: drupal
* Database password: drupal

Vergeet niet bij **uitgebreide opties** de Database host te veranderen
* Database host: db

Klik op 'Save and continue' en wacht tot de installatie is voltooid.


3. Website instellen
* Naam van de website: Vul de naam van je website in.
* E-mailadres website: Geef een geldig e-mailadres in.
* Onderhoudsaccount: Maak een gebruikersnaam, wachtwoord en e-mailadres aan voor de beheerder (admin).
* Landinstellingen: Kies je land en tijdzone.
* Update-meldingen: Schakel update meldingen aan of uit (eigen keus).
* Klik op "Opslaan en doorgaan".

### Hulpbronnen
Als je ergens vast zit of niet verder kan zijn dit handige bronnen die je kan uitproberen:

* Drupal Documentatie:
De officiële Drupal documentatie is een uitstekende bron voor goede hulp. Bezoek [Drupal.org](https://www.drupal.org/).

* Docker Documentatie:
De officiële Docker documentatie biedt uitstekende uitleg over alles van Docker en de benodigde Docker Compose die we hier gebruiken. Bezoek [Docker Docs](https://docs.docker.com/guides/).

* YouTube Tutorials:
Op YouTube vind je allerlei goede tutorials die je stapsgewijs goed kan volgen.

## Jouw cv pagina
Als alle bovenstaande stappen succesvol zijn gedaan kan u nu beginnen met uw pagina te maken, ook dit doen we weer stapsgewijs

### Stap 1: Inhoud
Links vanboven in u scherm klapt u '**Beheren**' open en klinkt u op '**Inhoud**'.

![image](https://github.com/Jorik2004/project/assets/147053955/306d8b7d-a971-4a3b-946a-5be5877587f6)

### Stap 2: Inhoud toevoegen
Vervolgens klik u op '**Inhoud toevoegen**'

![image](https://github.com/Jorik2004/project/assets/147053955/ca0eb960-5b43-43ab-bcbe-f9380b6b1de2)

### Stap 3: Artikel of eenvoudige pagina
U kan hier kiezen wat het beste voor u is. Artikel is uitgebreider, maar voor de cv gaan we voor "**Eenvoudige pagina**".

### Stap 4: Inhoud toevoegen
Hier kan u de **titel** en **inhoud** toevoegen van u pagina. Eenmaal dat is gedaan klikt u op '**Opslaan**'

![image](https://github.com/Jorik2004/project/assets/147053955/3c7fe3be-298a-487a-b40d-582bbfc07699)

### Stap 5: Het eindresultaat
Onze pagina is gemaakt met onze titel en inhoud! Zie hier mijn voorbeeld van het eindresultaat van mijn volledige cv. 

![image](https://github.com/Jorik2004/project/assets/147053955/2990726b-cf3f-4491-a678-416031f08da7)
![image](https://github.com/Jorik2004/project/assets/147053955/9186b948-5c98-4b2b-af15-2b161616ef7b)
![image](https://github.com/Jorik2004/project/assets/147053955/7aef1a8b-10ce-4dd5-9b98-a9ea8714b805)





