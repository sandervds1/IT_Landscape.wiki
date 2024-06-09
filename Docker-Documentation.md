# Docker
## Inleiding tot Docker

Docker is een platform dat is ontworpen om het maken, implementeren en beheren van applicaties via containerisatie. Docker is handig om het probleem dat een applicatie maar op bepaalde apparaten werkt te voorkomen.

## Docker concepten

### containers
Containers zijn software paketten die alles bevatten om een stuk software te kunnen uitvoeren. Dit zorgt ervoor dat de software consistent werkt, ongeacht de omgeving.

### images
Een Docker-image is een "alleen-lezen" sjabloon die de code van de applicatie bevat, samen met de benodigde bibliotheken, afhankelijkheden en configuratiebestanden om deze te draaien. Images kunnen gebaseerd zijn op andere images, waardoor gelaagde en herbruikbare componenten mogelijk zijn.

### Dockerfiles
Een Dockerfile is een tekstbestand dat een reeks instructies bevat over hoe een Docker-image moet worden gebouwd. Het maakt geautomatiseerde, herhaalbare en versie-gecontroleerde image creatie mogelijk.

### Docker Hub
Docker Hub is een cloud-gebaseerde repository waar Docker-gebruikers containerimages kunnen opslaan en delen. Het bevat officiële images voor populaire software, door de community bijgedragen images, en privé repositories voor persoonlijk gebruik.

## Installatie instrucities
### Windows

* Ga naar de Docker Desktop voor Windows [downloadpagina](https://www.docker.com/products/docker-desktop/)
* Dubbelklik op de installer
* Volg de stappen op de wizzard

### Linux

Voor linux gebruikers is het iets ingewikkelder en werken we met commando's op de terminal en voer de volgende commando's uit

1. update de pakketdatabase

`sudo apt-get update
`

2. Installeer vereiste pakketten

`sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
`

3. Voeg de officiële GPG-sleutel van Docker toe

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
`

4. Stel de Docker-repository in

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
`

5. Werk de pakketdatabase opnieuw bij

`sudo apt-get update
`

6. Installeer Docker

`sudo apt-get install docker-ce
`

7. Start en schakel Docker in

`sudo systemctl start docker
`

8. Installatie verifiëren

`docker --version
`

## MacOs

## Docker Desktop voor Mac downloaden

* Ga naar de Docker Desktop [voor Mac downloadpagina](https://www.docker.com/products/docker-desktop/)
* klik het pijltje naar beneden rechts van download voor windows
* Klik op “Download Docker Desktop for Mac”

## Docker Desktop installeren:
* klik op het gedownloade bestand
* Volg de stappen van de wizzard

## Enkele basis commando's

### Docker run
* Wordt gebruikt voor

Het docker run commando wordt gebruikt om een nieuwe container te starten.

* Hoe hergebruik je het

`Docker run [opties] image [commando] [argumenten]
`
### Docker Build
* Wordt gebruikt voor

Het Docker build commando wordt gebruikt om een nieuwe image te maken op basis van een Dockerfile.

* Hoe hergebruik je het

`Docker build [opties] pad-naar-dockerfile
`

### Docker ps

* Wordt gebruikt voor

Het docker ps commando wordt gebruikt om actieve (lopende) containers weer te geven.

* Hoe hergebruik je het

`docker ps [opties]
`

Docker images

* Wordt gebruikt voor

Het Docker images commando wordt gebruikt om alle lokaal opgeslagen Docker images weer te geven.

* Hoe hergebruik je het

`Docker images [opties]
`
## Wat is een Dockerfile

Een Dockerfile is een tekstbestand met instructies die Docker gebruikt om een image te bouwen. Het definieert de stappen die nodig zijn om een omgeving op te zetten, afhankelijkheden te installeren, configuraties toe te passen en de uiteindelijke applicatie uit te voeren. Door een Dockerfile te gebruiken, kun je de gehele Build-omgeving automatiseren en consistent maken.

## Hoe wordt een Dockerfile gebruikt om Docker-images aan te maken?

1. Schrijf een Dockerfile: Dit bestand bevat de instructies voor het bouwen van de image.
2. Bouw de Docker-image: Gebruik het Docker build commando om de image te bouwen op basis van de Dockerfile.
3. Gebruik de Docker-image: Na het bouwen kun je de image gebruiken om containers te starten.

## Voorbeeld

## Wat is een Docker Compose

Docker Compose is een tool waarmee je meerdere Docker-containers kunt definiëren, configureren en beheren als één enkel applicatiesysteem. Met Docker Compose kun je eenvoudig een omgeving opzetten en verschillende services, zoals databases, webapplicaties, enz., samen laten werken.

## Hoe wordt het gebruikt

1. Definieer services: Creëer een docker-compose.yml bestand waarin je de verschillende services definieert die je wilt draaien. Elke service heeft zijn 
   eigen configuratie, zoals het gebruikte image, netwerkinstellingen, volumes, enz.

2. Start de omgeving: Gebruik het `docker-compose up` commando om de omgeving te starten op basis van de configuratie in het docker-compose.yml bestand. 
   Docker Compose zorgt automatisch voor het opzetten van de containers en het verbinden van de services.

3. Beheer de omgeving: Met Docker Compose kun je eenvoudig de status van de containers controleren, logs bekijken, containers stoppen of verwijderen, 
  enz. Dit maakt het beheer van complexe applicatieomgevingen veel eenvoudiger.

## Voorbeeld