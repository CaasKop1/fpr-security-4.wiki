# fpr-security-4
## Introductie
Dit is een simpele CRUD laravel-applicatie waarbij men een account kan maken en kan gebruiken om 'foobars' te maken en te beheren. Binnen deze applicatie zijn verschillende beveiligingsmaatregelen genomen om hackers het zo moeilijk mogelijk te maken:

1. Men wordt aangemoedigd een wachtwoordmanager te gebruiken;
2. Wachtwoorden moeten minstens acht tekens lang zijn en minstens één hoofdletter, kleine letter en getal bevatten;
3. Men kan niet bij de CRUD-module voor 'foobars' indien men niet is ingelogd;
4. Wachtwoorden kunnen op een veilige manier gereset worden door de gebruiker via het emailadres van zijn account een 'reset wachtwoord' mail te sturen, met een link waarmee het nieuwe wachtwoord kan worden ingesteld;
5. Een ingelogde gebruiker heeft geen toegang tot 'foobars' van andere gebruikers;
6. Login throttling is aanwezig;
7. Wachtwoorden in de database worden gehasht door middel van Bcrypt, waardoor rainbow table attacks kansloos zijn.

Voordat ik ga uitleggen hoe deze beveiligingsmaatregelen in de applicatie zijn geïmplementeerd, leg ik eerst uit hoe je de applicatie zelf draaiende krijgt.

## Installatie
0. Voordat je start heb je minimaal PHP versie 8.3 en (het liefst de nieuwste versie van) composer nodig om deze applicatie te draaien.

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
Ten tweede moeten wachtwoorden minstens acht tekens lang zijn en minstens één hoofdletter, één kleine letter en een getal bevatten. Dit maakt de kans dat de gebruiker een sterk wachtwoord maakt, die lastiger is te kraken voor een hacker, groter.  
Als een gebruiker registreert met een wachtwoord die niet aan die eisen voldoet, krijgt de gebruiker de volgende foutmelding:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/34ce71b2-db64-4e52-a159-7a66dae21d65)  
Volgend algoritme controleert deze wachtwoorden:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/10f35e9c-b13e-4e43-999f-603d9d741b74)  
Bij het onderdeel 'password' in de 'validate' methode, zie je 'min:8' staan, wat aangeeft dat het wachtwoord minimaal 8 tekens lang moet zijn. Ook zie je 'regex' staan die extra eisen stelt aan het wachtwoord, zoals minstens één kleine letter ((?=.*[a-z])), één hoofdletter ((?=.*[A-Z])) en één getal ((?=.*\d)).  
Bron: Taoufik, H. (2022, 6 december). _How Regular expression Works._ Snel.com. https://www.snel.com/support/how-regular-expression-works/

***
Ten derde kan men niet bij de crud module indien men niet is ingelogd. Een poging daartoe zal namelijk resulteren in een doorverbinding naar de inlogpagina. Dit komt door het gebruik van middleware, dat bepaalt welke URL's wel en niet toegankelijk zijn:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/34d84424-914b-4ca6-b294-4da6b367851d)  
Zoals je kunt zien zitten de routes naar de URL's voor de CRUD module van de 'foobars' verwerkt in een methode die aangeeft onder welke middleware deze vallen (AuthMiddleware). Deze middleware ziet er als volgt uit:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/854d3be7-0b31-415a-814a-667330248153)  
Te lezen valt dat indien de gebruiker niet is ingelogd, hij dus niet naar de CRUD-module zal worden doorverwezen, maar in plaats daarvan wordt teruggeleid naar de login pagina. Zo kan het dus niet zo zijn dat de gebruiker technisch uitziende laravel-errors tegen zal komen die zeggen dat $foorbar->user null geeft bij het maken van een foobar. Een foobar wordt namelijk altijd aan een gebruiker gelinkt, zodat ieder account zijn persoonlijke foobars heeft. Eigenlijk is dit dus meer een functie gerelateerd aan 'usability', maar toch kan het ook gezien worden als onderdeel van de beveiliging als je wilt dat bepaalde informatie alleen toegankelijk is voor geauthoriseerde gebruikers, waarvan jij dus de gegevens kan zien vanuit je database (met uitzondering van de wachtwoorden omdat die zullen worden gehasht, later daarover meer.)  
Bron: Laravel - the PHP framework for web artisans. (z.d.). https://laravel.com/docs/11.x/middleware

***
Ten vierde kunnen wachtwoorden veilig gereset worden. Op de inlogpagina heeft men namelijk de keuze om te kiezen voor 'Forgot Password?'. Als daar op geklikt wordt, kom je op de volgende pagina terecht:  

![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/c0017e1b-5f0d-4874-9ab8-a60ebb8de5f1)  
Als je dan daar je email-adres invult, wordt er een link gestuurd waarmee je op een pagina terechtkomt om je wachtwoord te resetten. Deze mail ziet er als volgt uit:  
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/a3843d04-50af-464d-9445-548ebe1194d2)  
En via deze link kan er een nieuw wachtwoord worden gemaakt voor de gebruiker:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/8304b30d-9f76-493e-893d-bef95096b11c)  
De code voor het resetten van het wachtwoord ziet er als volgt uit:  
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/c5e99109-2c32-45e9-8cc3-03e71d621e6c)  
Hier valt te zien dat in de 'reset' methode van de 'Password' class, het wachtwoord van de gebruiker ($user) opnieuw wordt ingesteld met wat de gebruiker heeft ingevoerd (`$request->only(..., 'password', ...)`). Idealiter wil je helemaal geen wachtwoord-reset functie hebben vanwege veiligheidsredenen, maar het gebeurt dusdanig vaak dat mensen hun wachtwoorden vergeten dat het wel handig is om deze functie te hebben en je dit daarom dus op een zo veilig mogelijke manier alsnog wilt regelen (het is relatief veilig als in dat de wachtwoord-reset link alleen gemaild kan worden naar het email-adres waartoe het account behoort, en ook dit email-adres natuurlijk achter slot en grendel zit via een wachtwoord.)

***
Ten vijfde heeft een ingelogde gebruiker geen toegang tot 'foobars' van andere gebruikers. Indien men toch via de URL balk een foobar van een andere gebruiker probeert te bekijken, bewerken of verwijderen, krijgt men een 403 error te zien:  
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/38f429f3-62be-4a50-ae6e-a4b3c9527bda)  
Dit komt doordat bij de methoden in de controller voor de foobar's die van belang zijn voor de beveiliging, eerst wordt gecheckt of de huidige, ingelogde gebruiker ook de gebruiker is die de foobar heeft gemaakt:  
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/4a336619-f162-44ce-afbd-a06de5a036c7) Zie namelijk steeds de regels met: `if (auth()->id() !== $foobar->user_id)`.  
Op deze manier kan een gebruiker niet bij eventueel gevoelige informatie komen van andere gebruikers, indien die in sommige foobars zijn gezet.

***
Ten zesde is er login throttling geïmplementeerd. Als de gebruiker namelijk een x aantal foute inlogpogingen in een x hoeveelheid aan tijd uitvoert (in mijn implementatie 5 per minuut), krijgt de gebruiker een timeout van een minuut om in te loggen, die er voor de gebruiker zo uit ziet:
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/634fcf04-872f-4cec-90a3-85ed40301153)  
In de backend ziet dit er als volgt uit:  
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/16bc9eea-f0df-434d-9965-f2bfda13622a)  
Hier kunnen in de Limit class methoden zoals perMinute, perHour of perSecond gekozen worden om vervolgens daarin met een parameter aan te geven hoeveel verkeerde inlogpogingen er moeten zijn gedaan binnen dat tijdsbestek voordat de gebruiker een time out van een minuut krijgt.

Login throttling helpt vooral bij het verweren tegen brute-force attacks, waarbij hackers met geautomatiseerde software uit een grote database vele wachtwoorden uitproberen om te hopen dat er één werkt. Login throttling maakt dat dus een stuk moeilijker, doordat er bijvoorbeeld bij mijn app maximaal vijf foute inlogpogingen per minuut kunnen worden gedaan en er dan een steeds een timeout komt.

***
Tot slot worden wachtwoorden van accounts in mijn applicatie gehasht. Dit gebeurt bij het maken van de accounts, waarbij voor het wachtwoord steeds de Hash::make functie wordt gebruikt:  
![image](https://github.com/CaasKop1/fpr-security-4/assets/142316634/ad932750-9a6c-4429-af5a-f13367723424)  
Dit verbetert de beveiliging in twee opzichten:
1. Stel dat de database zou worden gehackt, kan de hacker niet de wachtwoorden van de geregistreerde gebruikers bekijken;
2. Doordat Laravel in de 'make' methode van de 'Hash' class gebruik maakt van het BCrypt algoritme, wordt er ook aan salting van de hashes gedaan. Oftewel, er wordt naast het wachtwoord dat de gebruiker heeft ingevoerd, een extra willekeurige factor toegevoegd aan het hashing algoritme, waardoor dezelfde wachtwoorden steeds alsnog een andere hash zouden opleveren. Dit voorkomt zogeheten 'rainbow table attacks', waarbij een set wachtwoorden en hun bijbehorende hashes worden gebruikt om te kijken of er in jouw database een hash voorkomt die matcht met wat de hacker in zijn tabel heeft staan. Indien dat zo is, is natuurlijk je wachtwoord achterhaald. Maar bij mijn laravel-app gaat dat niet op omdat er dus aan salting wordt gedaan en er door de willekeurigheid van die salting geen rekening kan worden gehouden met die salting in hoe de 'rainbow tables' eruit zien (in rainbow tables kan je dus alleen maar uitgaan van niet-gesalte hashes).



