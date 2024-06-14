# fpr-security-4
## Introductie
Dit is een simpele CRUD laravel-applicatie waarbij men een account kan maken en kan gebruiken om 'foobars' te maken en te beheren. Binnen deze applicatie zijn verschillende beveiligingsmaatregelen genomen om hackers het zo moeilijk mogelijk te maken:

1. Men wordt aangemoedigd een wachtwoordmanager te gebruiken;
2. Wachtwoorden moeten minstens acht tekens lang zijn en minstens één hoofdletter, kleine letter en getal bevatten;
3. Men kan niet bij de CRUD-module voor 'foobars' indien men niet is ingelogd;
4. Wachtwoorden kunnen op een veilige manier gereset worden door de gebruiker via het emailadres van zijn account een 'reset wachtwoord' mail te sturen, met een link waarmee het nieuwe wachtwoord kan worden ingesteld;
5. Een ingelogde gebruiker heeft geen toegang tot 'foobars' van andere gebruikers;
6. Login throttling kan worden geconfigureerd;
7. Wachtwoorden in de database worden gehasht door middel van Bcrypt, waardoor rainbow table attacks kansloos zijn.

Voordat ik ga uitleggen hoe deze beveiligingsmaatregelen in de applicatie zijn geïmplementeerd, leg ik eerst uit hoe je de applicatie zelf draaiende krijgt.

## Installatie
Voordat je start heb je minimaal PHP versie 8.3 en de nieuwste versie van composer nodig om deze applicatie te draaien.

1. Clone vervolgens de repository: `git clone https://github.com/CaasKop1/fpr-security-4.git`;

2. Voer daarna in de map met het project uit: `composer install`;

3. Verwijder het gedeelte '.example' in de naam van het bestand '.env.example', en stel de bijbehorende database in:

DB_CONNECTION=(jouw type database: bijvoorbeeld mysql of sqlite) 

DB_HOST=(de host waar de database op draait: bijvoorbeeld localhost)  

DB_PORT=(de poort van de host waar je database op draait: meestal 3306)  

DB_DATABASE=(hoe je database op de server heet/waar die staat: bijvoorbeeld C:\Dev\db\mijndatabase.db)  

DB_USERNAME=(je gebruikersnaam: bijvoorbeeld root voor de root gebruiker)  

DB_PASSWORD=(je wachtwoord behorend tot de gebruiker van de database)

4. Genereer een unieke app key voor het laravel project: `php artisan key:generate`;

5. Voer de migrations uit op de database: `php artisan migrate`;

6. Draai een webserver om de laravel-app in de webbrowser te kunnen benaderen (bijvoorbeeld via `cd ./public && php -S localhost:80`).

## Implementatie van de beveiligingsmaatregelen
Ten eerste wordt men op de pagina om te registreren aangemoedigd om een wachtwoordmanager te gebruiken. Een wachtwoordmanager genereert voor je namelijk meestal lange wachtwoorden met alleen maar willekeurige tekens, wat de wachtwoorden erg lastig te kraken maakt. Op de webpagina ziet het er als volgt uit:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/a1b6e5be-729f-4ebd-84b1-bbb90a85ed20)
(hierin linkt de 'here' naar de wikipedia pagina over wachtwoordmanagers).  
In de code ziet dit deel er als volgt uit:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/ea416063-3f4d-4835-b82c-052334a3b3e8)

***
Ten tweede moeten wachtwoorden minstens acht tekens lang zijn en minstens één hoofdletter en één kleine letter bevatten. Dit maakt de kans dat de gebruiker een sterk wachtwoord maakt, die lastiger is te kraken voor een hacker, groter.  
Als een gebruiker registreert met een wachtwoord die niet aan die eisen voldoet, krijgt de gebruiker de volgende foutmelding:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/34ce71b2-db64-4e52-a159-7a66dae21d65)  
Volgend algoritme controleert deze wachtwoorden:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/10f35e9c-b13e-4e43-999f-603d9d741b74)


