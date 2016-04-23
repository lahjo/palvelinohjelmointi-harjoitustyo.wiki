# Ohjelmistosuunnittelu

### Yleiskuvaus

Harjoitustyössä on pyritty suunnittelemaan sovellus Esport genreä pelaaville sekä seuraaville henkilöille jotka ovat kiinnostuneita turnauksien/otteluiden statiikoista. Ohjelmaa on myös mahdollista käyttää joukkue suorituksien analysoimiseen vedonlyöntiä silmälläpitäen. Ohjelmassa on tarkoitus näyttää syvällisesti ottelun tilastot mitkä usein jää pois muilta esport statiikka sivustoilta. Data kerätään omaan tietokantaan pelinkehittäjän omalta serveriltä realiajassa.

Ohjelman on tarkoitus helpottaa vedonlyöntiä harrastavien henkilöiden tiedon etsintää sekä sen analysointia kun he haluavat saada selville joukkueiden suorituksia eri otteluissa/turnauksissa. Koska henkilöllä on pääsy helposti ottelutilastoihin voidaan statiikoista tehdä yksinkertaisia todennäköisyys tilastoja joita voidaan hyödyntää vedonlyönnissä.

### Mockup

Ohjelmaan on suuniteltu hyvin yksinkertainen käyttöliittymä jonka tiedot haetaan omasta tietokannasta ja näytetään sivulla PHP:n avulla.

![frontpage](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/frontpage.png)
![Match](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/match.png)
![MatchDetail](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/matchDetail.png)

### User Case
Alla olevassa user case kuvassa on tehty hahmotelma hyödyistä mitä ohjelmalla saavutetaan henkilöiden näkökannalta.

![user case](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/userCase.jpg)

### Tiedon haku
Luokkarakenne hahmotelma kuinka tilasto statiikka tullaan hakemaan pelinkehittäjän rajapinnasta omaan tietokantaan.


***Yleis hahmotelma:***

![classDiagram](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/Class%20Diagram1_1.jpg)

***Syvennetty hahmotelma:***

![Class diagrman full](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/Diagram1.jpg)

### Tietokanta
Tietokanta hahmotelma mitä tullaan käyttämään tilasto statiikan tallennus paikkana.

***Yleis hahmotelma:***

![ERD basic](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/erdBasic.PNG)

***Syvennetty hahmotelma:***

![ERDFull](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/ERDFull.png)

Sekvenssikaavio joka kuvaa olioiden välistä vuorovaikutusta toisiinsa nähden.

![Sequence](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/SequenceDiagram1.jpg)

### Arkkitehtuuri kuvaus
Kokonaisarkkitehtuuri kuvaus

![packageDiagram](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/packageDiagram.jpg)

Yleiskuvaus käytetyistä teknologioista ja arkkitehtuuri ratkaisuista.
![Arkkitehtuuri](https://github.com/lahjo/palvelinohjelmointi-harjoitustyo/blob/master/esportOhjelmanArkkitehtuuri.png)

### Työnjako
Työnjako jakautui Front- ja Backend tyyppiseen jaoetteluun. 

Backend - Joonas Lähteinen : n.90h

Frontend - Toni Pajukanta  : n.50h

Frontend - Joonas Lähteinen

# Toteutus

Toteutuksessa työ voidaan jakaa kahteen osioon Front- ja Backend. Backendissä pelkästään lisätään dataa omaan tietokantaan joka on saatu JSON tiedostojen parseauksista. JSON parseauksessa käytetään viittä eri osoitetta joista tieodstot saadaan haettua. Osa linkesitä tarvitsee parametrejä joita saadaan datatiedostojen parseauksen yhteydessä.

Frontend
Frontendissä ensinmäisenä kysytään käyttäjä tunnusta ja salasanaa. Mikäli annettu tunnus on oikein kirjaudutaan sisään ja käyttäjälle näytetään pelin statiikka tietoja. Statiikka sivujen data rakentuu täysin tietokanta kyselyjen pohjalta.

Backend
Backendissä Käydään alue kohtaisesti turnauksien JSON tiedostot läpi jotka saadaan haettua tiettyjen url kyselyiden perusteella. Kun vaaditut tiedot on saatu kerättyä syötetään ne tietokantaan. Backednin php tiedostojen ajamiseen käytetään crontab ominaisuutta.