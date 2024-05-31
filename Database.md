## Inleiding MongoDB
### Wat is MongoDB?
**MongoDB** is een documentgeoriënteerd databaseprogramma dat op meerdere platforms werkt, waarvan de sourcecode beschikbaar is en dat onder de **NoSQL-databases** valt. Het maakt gebruik van JSON-achtige documenten met optionele schema's en het wordt ontwikkeld door MongoDB.
![image](https://github.com/Jorik2004/project/assets/147053955/c9a2a533-4a74-42d5-81f8-8e32b54fbb52)



### Wat is NOSQL?
Naar NoSQL-databases wordt afwisselend verwezen met 'niet-relationeel', 'NoSQL-databases' of 'niet-SQL' om aan te geven dat deze zeer grote volumes met snel veranderende, ongestructureerde gegevens kunnen verwerken op andere manieren dan een relationele database (SQL) met rijen en tabellen doet. De belangrijkste categorieën van NoSQL-databases zijn:
* Document-georiënteerde databases: Slaan gegevens op in documentformaat (bijv. MongoDB).
* Key-Value stores: Slaan gegevens op als sleutel-waarde paren.
* Kolom-georiënteerde databases: Slaan gegevens op in kolommen in plaats van rijen.
* Grafendatabases: Optimaliseren de opslag van en toegang tot gegevens in grafstructuren.

![image](https://github.com/Jorik2004/project/assets/147053955/8178e34c-19e7-448c-ab69-c0b91efbfab7)

### Waarvoor wordt MongoDB gebruikt?
* Web- en mobiele applicaties: Flexibiliteit en schaalbaarheid maken het ideaal voor het opslaan van gegevens die snel veranderen.
* Content Management Systems: Ondersteuning voor gevarieerde en ongestructureerde gegevens.
* IoT en big data: Geschikt voor het opslaan en verwerken van grote hoeveelheden ongestructureerde data.
* Real-time analytics: Mogelijkheid om snel grote hoeveelheden gegevens te verwerken.

### Historie van MongoDB
De MongoDB werd ontwikkeld en uitgegeven door 10gen, dat na een tijdje werd hernoemd  naar MongoDB Inc. Het had voor het eerst uitgebracht in februari 2009, en de naam is afgeleid van “humongous”, dat “gigantisch” of iets gigantisch in grootte of eigenschap betekent. Het geeft aan dat het het databasemanagementsysteem in staat is om grotere hoeveelheden cijfers erin op te slaan. Enkele feiten van MongoDB:
* 2007: 10gen wordt opgericht.
* 2009: Eerste publieke release van MongoDB.
* 2013: MongoDB 2.4 wordt uitgebracht met ondersteuning voor sharding en geavanceerde beveiliging.
* 2014: MongoDB Inc. gaat naar de beurs.
* 2016: MongoDB 3.4 introduceert onder andere faceted search en nieuwe aggregation features.
* 2019: MongoDB 4.2 wordt uitgebracht met transaction support op meerdere documenten.

## Opzetten van een MongoDB 
### Stap 1: Map aanmaken
We gaan een map aanmaken via onze terminal of via Powershell windows met het volgende commando:

       mkdir my-mongo-project
       cd my-mongo-project

Via het cd commando zorgen we ervoor dat we in deze map werken.

### Stap 2: Aanmaken docker-compose.yml
Je zou nu het volgende moeten zien:

![image](https://github.com/Jorik2004/project/assets/147053955/e0b1f003-5373-4248-9f61-57bec1bf0b78)

Nu gaan we onze aangemaakte map openen in visual studio openen en maken een file aan met de naam docker-compose.yml.
In deze file zetten we de volgende code: 

       version: '3.8'

       services:
         mongo:
           image: mongo:latest
           container_name: mongo_container
           ports:
             - "27017:27017"
           volumes:
             - mongo_data:/data/db
           environment:
            MONGO_INITDB_ROOT_USERNAME: root
            MONGO_INITDB_ROOT_PASSWORD: example

       volumes:
         mongo_data:

### Stap 3: MongoDB opstarten
Zorg dat je in de terminal nogsteeds in onze map zit waar we in werken en waar onze file van docker-compose.yml inzit.
We gaan nu de MongoDB opstarten met het volgende commando:

       docker-compose up -d

Dit zal MongoDB starten in een Docker-container.
Je terminal moet het volgende geven:
![image](https://github.com/Jorik2004/project/assets/147053955/7b010e09-15e0-410c-a27a-aed6aaa3d0e6)


### Stap 4: MongoDB afsluiten
Als u de MongoDB zou willen afsluiten gebruiken we simpel weg het volgende commando:

       docker-compose down

De data blijft behouden door het gebruik van volumes die buiten de levensduur van de container bestaan.

Volgende afbeelding toont aan dat we het succesvol hebben afgesloten.

![image](https://github.com/Jorik2004/project/assets/147053955/b7bde10b-61f9-4131-8066-8516d41484e9)


### Stap 5: Toegang tot MongoDB
Je kunt de MongoDB shell gebruiken om toegang te krijgen tot je MongoDB instance:

       docker exec -it my-mongo mongo

Dit opent de MongoDB shell waar je commando's kunt uitvoeren om de database te beheren.

### Stap 6: Een tabel aanmaken
In MongoDB maak je collecties in plaats van tabellen. Met het volgende commando maak je een nieuwe collectie:

       use mydatabase
       db.createCollection("mycollection")

### Stap 7: Backups maken
Gebruik het mongodump commando om een backup van je database te maken:

       docker exec -it my-mongo mongodump --out /data/db/backup

Om de backup buiten de container op te slaan, kopieer je de bestanden naar je host machine:

       docker cp my-mongo:/data/db/backup /path/to/backup/location

### Stap 8: Herstellen van backups
Gebruik het mongorestore commando om een backup terug te zetten:

       docker exec -it my-mongo mongorestore /data/db/backup

