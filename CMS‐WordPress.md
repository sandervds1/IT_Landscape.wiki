# Wordpress
### Waarom Wordpress
WordPress is bekend om zijn gebruiksvriendelijkheid en flexibiliteit. 

### editors
* Classic editor

Dit is de traditionele "What You See Is What You Get" editor de tekstwerking werkt een beetje zoals word.

* Gutenberg Block editor

Dit is een moderne editor, deze werkt met een blok structuur waar gebruikers content mee kunnen bouwen zoals tekst, afbeeldingen, video's, etc.

### achterliggende programmeer taal

WordPress is voornamelijk geschreven in PHP en gebruikt een MySQL of MariaDB database voor de opslag van gegevens. Het maakt ook gebruik van HTML, CSS en JavaScript voor de front-end presentatie.

### Populaire websites die WordPress gebruiken

* The New Yorker: Een toonaangevend Amerikaans tijdschrift.
* BBC America: De Amerikaanse tak van de BBC.
* The Official Star Wars Blog: Het officiële blog van de Star Wars franchise.
* TechCrunch: Een prominente technologie-nieuwswebsite.

## Instructies

In deze tutorial ga ik ervan uit dat docker geïnstalleerd is.
Indien dit niet zo is vindt u de tutorial [hier](https://github.com/sandervds1/IT_Landscape/wiki/Docker-Documentation)

### Maak een docker compose
* open vs code.
* maak een nieuw bestand en noem deze '**docker-compose.yml**'.

```yaml
version: "3.8"

services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8000:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html
    depends_on:
      - db

  db:
    image: mysql:5.7
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: root_password
    volumes:
      - db_data:/var/lib/mysql

volumes:
  wordpress_data:
  db_data:
```
![Schermafbeelding 2024-05-29 201042](https://github.com/sandervds1/IT_Landscape/assets/122778059/dfef696a-3f8d-486a-883c-1f8651129db5)

### Start de containers

* open cmd.
* navigeer naar de directory waar je de '**docker-compose.yml**' hebt opgeslagen
* type het volgende commando

`docker-compose up -d
`
![cmd](https://github.com/sandervds1/IT_Landscape/assets/122778059/c47d004f-6db5-44fe-878a-3f89a9f467e2)

### Wordpress openen

* Zorg dat in de docker applicatie de juiste containers en images runnen
* Open een webbrowser en ga naar 'http://localhost:8000'.
* Volg de installatie-instructies om WordPress te configureren.

![dashboard](https://github.com/sandervds1/IT_Landscape/assets/122778059/fa49b99b-08ad-49b5-8408-bda591144b60)

## problemen

bij problemen kan je altijd terecht bij de volgende sites
* [Wordpress codex](https://codex.wordpress.org/)
* [Wordpress support forum](https://wordpress.org/support/forums/)

## CV voorbeekd

Als voorbeeld ga ik uitleggen hoe je een cv pagina maakt in wordpress

* Log in op je WordPress dashboard.

### Thema

Je kan gepaste thema's toevoegen.

* Ga naar '**Appearance > Themes**'.
* Klik op '**Add New**' en zoek naar een geschikt thema
* Installeer en activeer het thema.

### Nieuwe pagina

* Ga naar '**Pages > Add New**'.
* Geef de pagina een titel, bijvoorbeeld "CV".
* Gebruik de Gutenberg Block Editor om secties toe te voegen zoals werkervaring, opleiding, vaardigheden, enz.

### publiceer de pg

* Als je tevreden bent met het resultaat, klik op '**Publish**'.