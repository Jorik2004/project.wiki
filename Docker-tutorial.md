## Inleiding Docker
### Wat is Docker?
Docker is software die gemaakt is voor systeembeheerders en ontwikkelaars. Het kan vooral nuttig zijn voor toepassingen zoals serverdiensten en voor commandline-tools. In theorie krijg je ook grafische applicaties aan de praat met Docker, maar het is niet de eerste keuze voor desktopsoftware.

Docker gebruikt containertechnologie: dat wordt vaak op één hoop gegooid met [virtualisatie](https://www.ct.nl/reviews/virtuele-machine-voor-windows/), maar verschilt daar fundamenteel in. Een container is geen virtuele ma­chine, maar een normaal proces dat wordt wijsgemaakt dat het zich in een optimale nepwereld bevindt.

Binnen Docker kun je dus geen compleet besturingssysteem installeren, zoals in een virtuele machine. In een Docker-container kan bijvoorbeeld serversoftware draaien zoals de Nginx webserver, [Pi-hole](https://www.ct.nl/workshops/malware-en-reclame-filteren-met-de-raspberry-pi-en-pi-hole/) adblocker of MariaDB database

### Waarom Docker gebruiken?
Docker heeft verschillende voordelen en sterke kanten.

* **Docker gaat zuinig om met RAM-geheugen.** Het proces in de container draait met de kernel van het hostsysteem en gebruikt daarom slechts zoveel werkgeheugen als het proces ook zonder container nodig zou hebben. Omdat geen werkgeheugen aan virtualisatie wordt verspild, draaien allerlei containers probleemloos naast elkaar op bijvoorbeeld een laptop die niet aan waanzinnige hardware-eisen hoeft te voldoen.

* **Docker-containers beïnvloeden elkaar of de host waarop ze draaien niet.** Je kunt bijvoorbeeld een WordPress-installatie draaien met PHP 7, een andere met PHP 8, een database op basis van Maria­DB en een op basis van MySQL. Het proces in een container krijgt een virtueel bestandssysteem te zien waar alleen dat in staat wat het proces nodig heeft. Dat wil zeggen, de applicatie zelf en alle afhankelijkheden – in precies de juiste versie.

* **Docker-containers kun je goed verplaatsen.** Eerst test je een set containers op een lokale machine, pas daarna start je ze op een server. Op enkele uitzonderingen na gedraagt een en dezelfde container zich overal hetzelfde.

* **Docker opruimen is makkelijk.** Test bijvoorbeeld Java-applicaties in een container met Java en de applicatie. Je hoeft je niet bezig te houden met hoe de Java-runtime op de machine komt – of wat een Java-runtime überhaupt is. Als je een container stopt en verwijdert, blijft er niets achter op de Docker-host omdat Docker het bestandssysteem dat voor de container werd aangemaakt volledig verwijdert.


