## Inleiding Docker
### Wat is Docker?
Docker is software die is ontwikkeld voor systeembeheerders en ontwikkelaars. Het maakt gebruik van containertechnologie, waardoor het efficiënter is dan traditionele virtualisatie. In een Docker-container draait een proces met de kernel van het hostsysteem en gebruikt het alleen de middelen die nodig zijn voor dat proces.

### Waarom Docker gebruiken?
Docker biedt verschillende voordelen, waaronder:

*   **Efficiënt gebruik van RAM-geheugen:** Docker containers delen resources en gebruiken alleen wat nodig is, waardoor ze efficiënter zijn dan traditionele virtualisatie.

*   **Isolatie van containers:** Docker-containers beïnvloeden elkaar niet, waardoor verschillende versies van software naast elkaar kunnen draaien zonder conflicten.

*   **Portabiliteit:** Docker-containers kunnen gemakkelijk worden verplaatst tussen verschillende omgevingen, waardoor consistentie wordt gewaarborgd.

*   **Eenvoudig opruimen:** Het verwijderen van Docker-containers resulteert in het volledig verwijderen van alle bijbehorende resources, waardoor opruimen eenvoudig is.

***

## Instalatie instructies van Docker
Hier zijn stapsgewijze instructies voor het installeren van Docker op verschillende besturingssystemen:

### Windows:
1. Ga naar de [Docker Desktop voor Windows-pagina](https://docs.docker.com/desktop/install/windows-install/) en download het installatieprogramma.
2. Dubbelklik op het installatieprogramma om de installatiewizard te starten.
3. Volg de instructies in de installatiewizard om Docker Desktop op uw systeem te installeren.
4. Controleer na de installatie of Docker correct is geïnstalleerd door het Docker-pictogram in het systeemvak te controleren

### macOS:
1. Ga naar de [Docker Desktop voor Mac-pagina](https://docs.docker.com/desktop/install/mac-install/) en download het installatieprogramma.
2. Dubbelklik op het installatieprogramma om het te openen.
3. Sleep het Docker-pictogram naar de toepassingsmap om Docker te installeren.
4. Open Docker door te dubbelklikken op het Docker-pictogram in de toepassingsmap.

### Linux:
1. Om Docker te installeren voor Linux is het stappenplan ingewikkelder. ga naar [Docker-documentatie voor Linux](https://docs.docker.com/desktop/install/linux-install/) en volg de installatie instructies.

***

## Basiscommando's
Zie hier enkele nuttige en belangrijke commando's voor Docker:

* ````Docker run````: Hiermee kun je een nieuwe container maken en starten op basis van een Docker-image.

      docker run


* ````Docker build````: De opdracht docker build bouwt Docker images op van een Dockerfile en een "context". De context van een build is de set bestanden die zich in het opgegeven PATH of de opgegeven URL bevinden. 

      docker build


* ````Docker ps````: Docker ps word gebruikt om te kijken naar een lijst van containers die momenteel actief zijn.

      docker ps


* ````Docker images````: De standaard docker images tonen alle afbeeldingen op het hoogste niveau, hun repository en tags, en hun grootte.
Docker-images hebben tussenlagen die de herbruikbaarheid vergroten, het schijfgebruik verminderen en het bouwen van Docker versnellen doordat elke stap in de cache kan worden opgeslagen. Deze tussenlagen worden standaard niet weergegeven.

      docker images


* ````Docker rm````: Docker rm verwijdert een gestopte container.

      docker rm


* ````Docker stop````: Docker stop gaat ervoor zorgen dat de container stopt.

      docker stop


* ````Docker init````: Docker init is een hulpprogramma dat helpt bij de initialisatie van Docker-bronnen binnen een project. Het genereert automatisch dockerfiles, compose-bestanden en dockerignore-bestanden op basis van de aard van het project, waardoor de installatietijd en complexiteit die gepaard gaan met Docker-configuraties aanzienlijk worden verminderd.

      docker inint

***

## Dockerfile
### Wat is Dockerfile en hoe word het gebruikt voor docker images aan te maken?
**Dockerfile** is een tekstbestand met een set instructies voor het maken van een Docker-image. **Docker-image** is een uitvoerbaar bestand met alles wat je nodig hebt om een bepaalde applicatie uit te voeren. Een Docker-image bevat de applicatiecode, runtime, besturingsbibliotheken, omgevings- en configuratiebestanden.



Hier is een korte beschrijving van hoe **Dockerfile** werkt en hoe het wordt gebruikt om een **Docker-image** te maken: 
1. kies je het basisimage, waarop je applicatie wordt uitgevoerd. Je kiest eenvoudig de container met het besturingssysteem dat je nodig hebt om je applicatie te draaien. Dit kan Ubuntu, Alpine of een andere Linux-distributie zijn, of het kan een speciaal basisimage zijn, het hangt allemaal af van de vereisten van je applicatie. 

2. Voeg instructies toe om de software, bibliotheken en configuratie te installeren

3. Kopieer Applicatiecode: Na het kiezen van een basisimage en het installeren van de benodigde software en bibliotheken, moet u de applicatiecode in de Docker-image kopiëren. Dit gebeurt meestal met het COPY of ADD Dockerfile-commando, waarmee bestanden van uw lokale systeem naar de image kunnen worden gekopieerd.

4. Expose Poorten : Als uw applicatie luistert naar specifieke netwerkpoorten, moet u de poorten mogelijk blootstellen, zodat het van buitenaf toegankelijk is. Dit wordt gedaan met het EXPOSE Dockerfile-commando.

5. Definieer het Startcommando : Ten slotte moet u ook aangeven welk commando moet worden uitgevoerd wanneer een container wordt gestart op basis van de Docker-image. Dit wordt gedaan met het CMD of ENTRYPOINT Dockerfile-commando, afhankelijk van of u parameters wilt doorgeven.

### Het bouwen van de container image van de app
Om de applicatie te bouwen, moeten we een **Dockerfile** gebruiken. Een Dockerfile is eenvoudigweg een op tekst gebaseerd script met instructies dat wordt gebruikt om een ​​containerimage te maken. Als je eerder Dockerfiles hebt gemaakt, zie je mogelijk een paar fouten in het onderstaande Dockerfile. 

1. Maak een bestand aan in Visual Studio Code met de naam Dockerfile in dezelfde map als het bestand package.json met de volgende inhoud:

       FROM node:18-alpine
       WORKDIR /app
       COPY . .
       RUN yarn install --production
       CMD ["node", "src/index.js"]

Controleer of het bestand **Dockerfile** geen bestandsextensie zoals **.txt** heeft. Sommige editors voegen deze bestandsextensie mogelijk automatisch toe en dit zou resulteren in een fout in de volgende stap.

2. Als je dit nog niet hebt gedaan, open dan een terminal en ga naar de app-map met het Dockerbestand. Bouw nu de containerimage met behulp van de opdracht docker build.

       docker build -t getting-started .

Deze opdracht gebruikte het Dockerfile om een ​​nieuwe containerimage te bouwen. Het is je misschien opgevallen dat er veel "lagen" zijn gedownload. Dit komt omdat we de bouwer hebben opgedragen dat we wilden beginnen met de **node:18-alpine-afbeelding**. Maar omdat we dat niet op onze machine hadden, moest die afbeelding worden gedownload.

Nadat de afbeelding was gedownload, hebben we deze in onze applicatie gekopieerd en **yarn** gebruikt om de afhankelijkheden van onze applicatie te installeren. De **CMD-richtlijn** specificeert de standaardopdracht die moet worden uitgevoerd bij het starten van een container vanuit deze afbeelding.

Ten slotte markeert de vlag **-t** onze afbeelding. Beschouw dit eenvoudigweg als een voor mensen leesbare naam voor de uiteindelijke afbeelding. Omdat we de afbeelding **'getting-started'** hebben genoemd, kunnen we naar die afbeelding verwijzen wanneer we een container uitvoeren.

De **.** aan het einde van de opdracht **docker build** vertelt dat Docker naar het **Dockerfile** in de huidige map moet zoeken.

Nu we een afbeelding hebben, laten we de applicatie uitvoeren! Om dit te doen, gebruiken we de opdracht **docker run**

3. Start uw container met behulp van de opdracht docker run en geef de naam op van de afbeelding die we zojuist hebben gemaakt.

       docker run -dp 3000:3000 getting-started

4. Open na een paar seconden uw webbrowser naar http://localhost:3000 en u ziet uw applicaties!
![image](https://github.com/Jorik2004/project/assets/147053955/5125817e-dc38-4a66-ac36-c162dd53ba54)


***

## Docker Compose

In een notendop is **Docker Compose** een tool die het eenvoudig maakt om meerdere Docker-containers te beheren als één enkele applicatie. Het is perfect voor ontwikkelaars en systeembeheerders en stelt hen in staat om complexe applicaties te definiëren, bouwen en draaien met behulp van eenvoudige YAML-bestanden. Samenvattend is Docker Compose een handige component waarmee je snel en eenvoudig complexe applicaties kunt implementeren en beheren.

### Docker Compose File maken

1. Maak in de app-map een bestand met de naam docker-compose.yml (naast de bestanden Dockerfile en package.json).

2. In het opstelbestand beginnen we met het definiëren van een lijst met services (of containers) die we willen uitvoeren als onderdeel van onze applicatie.

       services:

En nu beginnen we met het migreren van een service per keer naar de compose file.

### De app-service definiëren
Ter herinnering: dit was de opdracht die we gebruikten om onze app-container te definiëren.

       docker run -dp 3000:3000 \
        -w /app -v "$(pwd):/app" \
        --network todo-app \
        -e MYSQL_HOST=mysql \
        -e MYSQL_USER=root \
        -e MYSQL_PASSWORD=secret \
        -e MYSQL_DB=todos \
        node:18-alpine \
        sh -c "yarn install && yarn run dev"

1. Laten we eerst de service-invoer en de afbeelding voor de container definiëren. We kunnen elke naam voor de service kiezen. De naam wordt automatisch een netwerkalias, wat handig zal zijn bij het definiëren van onze MySQL-service.

       services:
         app:
          image: node:18-alpine

2. Normaal gesproken ziet u de opdracht dicht bij de afbeeldingsdefinitie, hoewel er geen vereisten zijn voor het bestellen. Dus laten we doorgaan en dat naar ons dossier verplaatsen. 
      
       services:
         app:
          image: node:18-alpine
          command: sh -c "yarn install && yarn run dev"

3. Laten we het -p 3000:3000-gedeelte van de opdracht migreren door de poorten voor de service te definiëren. We zullen hier de korte syntaxis gebruiken, maar er is ook een meer uitgebreide lange syntaxis beschikbaar.

       services:
         app:
          image: node:18-alpine
          command: sh -c "yarn install && yarn run dev"
          ports:
            - 3000:3000

4. Vervolgens migreren we zowel de werkmap **(-w /app)** als de volumetoewijzing **(-v "$(pwd):/app")** met behulp van de **working_dir** en de **volume** definities. Volumes heeft ook een korte en lange syntaxis.

Een voordeel van Docker Compose-volumedefinities is dat we relatieve paden vanuit de huidige map kunnen gebruiken.

       services:
         app:
          image: node:18-alpine
          command: sh -c "yarn install && yarn run dev"
          ports:
            - 3000:3000
          working_dir: /app
          volumes:
            - ./:/app

5. Ten slotte moeten we de definities van environment variabelen migreren met behulp van de **environment** key.

       services:
         app:
          image: node:18-alpine
          command: sh -c "yarn install && yarn run dev"
          ports:
            - 3000:3000
          working_dir: /app
          volumes:
            - ./:/app
          environment:
            MYSQL_HOST: mysql
            MYSQL_USER: root
            MYSQL_PASSWORD: secret
            MYSQL_DB: todos

### De MySQL-service definiëren

Nu is het tijd om de MySQL-service te definiëren. De opdracht die we voor die container gebruikten was de volgende:

       docker run -d \
        --network todo-app --network-alias mysql \
        -v todo-mysql-data:/var/lib/mysql \
        -e MYSQL_ROOT_PASSWORD=secret \
        -e MYSQL_DATABASE=todos \
        mysql:8.0

1. We zullen eerst de nieuwe service definiëren en deze **mysql** noemen, zodat deze automatisch de netwerkalias krijgt. We gaan door en specificeren ook de afbeelding die moet worden gebruikt.

       services:
         app:
         mysql:
           image: mysql:8.0

2. Vervolgens definiëren we de volumetoewijzing. Toen we de container uitvoerden met **docker run**, werd het genoemde volume automatisch gemaakt. Dat gebeurt echter niet als u met Compose werkt. We moeten het volume definiëren in de sectie **volumes** op het hoogste niveau en vervolgens het mountpoint opgeven in de serviceconfiguratie. Door eenvoudigweg alleen de volumenaam op te geven, worden de standaardopties gebruikt. Er zijn echter nog veel meer opties beschikbaar.

       services:
         app:
         mysql:
           image: mysql:8.0
           volumes:
             - todo-mysql-data:/var/lib/mysql

           volumes:
             todo-mysql-data:

3. Ten slotte hoeven we alleen de omgevingsvariabelen te specificeren.

       services:
         app:
         mysql:
           image: mysql:8.0
           volumes:
             - todo-mysql-data:/var/lib/mysql
           environment: 
             MYSQL_ROOT_PASSWORD: secret
             MYSQL_DATABASE: todos

           volumes:
             todo-mysql-data:

Op dit punt zou onze volledige docker-compose.yml er als volgt uit moeten zien:

       services:
         app:
           image: node:18-alpine
           command: sh -c "yarn install && yarn run dev"
           ports:
             - 3000:3000
           working_dir: /app
           volumes:
             - ./:/app
           environment:
             MYSQL_HOST: mysql
             MYSQL_USER: root
             MYSQL_PASSWORD: secret
             MYSQL_DB: todos

          mysql:
            image: mysql:8.0
            volumes:
              - todo-mysql-data:/var/lib/mysql
            environment: 
              MYSQL_ROOT_PASSWORD: secret
             MYSQL_DATABASE: todos

       volumes:
         todo-mysql-data:

### Onze application stack uitvoeren

Nu we ons docker-compose.yml-bestand hebben, kunnen we het opstarten!

1. Zorg ervoor dat er geen andere exemplaren van de app/db eerst worden uitgevoerd (**docker ps** en **docker rm -f <ids>**).
2. Start de application stack met de opdracht docker compose up. We voegen de flag -d toe om alles op de achtergrond uit te voeren.

       docker compose up -d

Wanneer we dit uitvoeren, zouden we de uitvoer als volgt moeten zien:
       
       [+] Running 3/3
       ⠿ Network app_default    Created                                0.0s
       ⠿ Container app-mysql-1  Started                                0.4s
       ⠿ Container app-app-1    Started                                0.4s

Je zult merken dat zowel het volume als het netwerk is gemaakt! Standaard maakt Docker Compose automatisch een netwerk specifiek voor de application stack (daarom hebben we er geen gedefinieerd in het opstelbestand).

3. Laten we de logboeken bekijken met behulp van de opdracht **docker compose logs -f**. U ziet de logboeken van elk van de services in één enkele stream worden weergegeven. Dit is ongelooflijk handig als u op timinggerelateerde problemen wilt letten. De flag **-f** "volgt" het logbestand en geeft u dus live uitvoer terwijl het wordt gegenereerd.

Als u dat nog niet doet, ziet u uitvoer die er als volgt uitziet...

       mysql_1  | 2022-11-23T04:01:20.185015Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.0.31'  socket: 
       '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
       app_1    | Connected to mysql db at host mysql
       app_1    | Listening on port 3000

De servicenaam wordt aan het begin van de regel weergegeven (vaak gekleurd) om berichten beter te kunnen onderscheiden. Als u de logboeken voor een specifieke service wilt bekijken, kunt u de servicenaam toevoegen aan het einde van de logs-opdracht (bijvoorbeeld **docker compose logs -f app**).

4. Op dit punt zou u uw app moeten kunnen openen en zien dat deze actief is.


### Onze app-stack bekijken in Docker Dashboard

Als we naar het Docker Dashboard kijken, zien we dat er een app met de naam groep is. Dit is de "projectnaam" van Docker Compose en wordt gebruikt om de containers te groeperen. Standaard is de projectnaam eenvoudigweg de naam van de map waarin **docker-compose.yml** zich bevond.

![image](https://github.com/Jorik2004/project/assets/147053955/880e87a9-f1b0-47da-b84a-13d02d63b67d)

Als je de app naar beneden draait, zie je de twee containers die we in het opstelbestand hebben gedefinieerd. De namen zijn ook iets beschrijvender, omdat ze het patroon volgen van **<projectnaam>_<servicenaam>_<replicanummer>**. Het is dus heel gemakkelijk om snel te zien welke container onze app is en welke container de mysql-database is

![image](https://github.com/Jorik2004/project/assets/147053955/6a813e3a-ef4b-4c6b-a73d-2340a35bb793)

### Het allemaal afbreken

Als je klaar bent om alles af te breken, voer je eenvoudigweg **docker compose down** uit of klik je op de prullenbak op het Docker Dashboard voor de hele app. De containers stoppen en het netwerk wordt verwijderd.

Eenmaal afgebroken, kun je overschakelen naar een ander project, **docker compose up** uitvoeren en klaar zijn om bij te dragen aan dat project!







