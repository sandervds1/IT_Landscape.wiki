#MongoDB

## tutorial
### Creëer een 'docker-compose.yml' bestand
* Open vs studio.
* Maak een bestand aan genaamd '**docker-compose.yml**'.
* Plaats get volgende commando in de file.
`version: '3.1'

services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: examplepassword
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
`
* vervang de username en password naar keuze.

## Start de MongoDB service:

* Open cmd
* Voer het volgende commando uit
`docker-compose up -d
`

## Verbinden met MongoDB

Start MongoDB Compass en stel de verbinding in met de volgende details

* Hostname: localhost

* Port: 27017

* Authentication: Username/Password

* Username: root (De naam die je als username hebt gekozen in de code hierboven.)

* Password: examplepassword (Het wachtwoord dat je hebt gekozen in de code hierboven)

![connection](https://github.com/sandervds1/IT_Landscape/assets/122778059/64e51386-52b5-4295-993c-9ff54c82863c)


![Database](https://github.com/sandervds1/IT_Landscape/assets/122778059/24760750-973b-4ae3-a453-49861391cabd)
![cmd](https://github.com/sandervds1/IT_Landscape/assets/122778059/fdd849dc-fc2c-4d10-ac78-73d5826ffc82)
