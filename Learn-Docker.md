# Introductie

Wat is Docker?
Docker is een software ontworpen voor developers dat hen de mogelijkheid geeft om op lage kosten en gemakkelijk applicaties te developen, runnen of te verzenden. De applicatie doet dit door de applicatie en zijn nodige dependencies te isoleren in een lichte, zelfstandige omgeving dat men Docker Containers noemen. Na het maken van zo'n container kan men via deze container de applicatie gebruiken op bijna elk systeem waar Docker op geïnstalleerd is, terwijl dat als men dit in een nieuwe omgeving zet het mogelijks niet werkt of de set-up veel complexer en moeilijker is.

Het concept van containerisatie en process isolatie is al enkele decennia oud. het was echter pas door de opkomst en groei van Docker in 2013 dat dit pas echt populair was omdat Docker een zeer gebruiksvriendelijke manier bied om applicaties te isoleren en runnen.

Welk probleem voorkomen met Docker?
Het voornamelijkste probleem dat men voorkomt door Docker te gebruiken is dat men makkelijk applicaties kan runnen op verschillende systemen. Als een developer bijvoorbeeld code overzet van een Linux systeem naar een Windows systeem dan kan dit wel eens voor problemen zorgen. Door Docker kunnen we dit dus voorkomen door de applicatie te runnen in een geïsoleerde omgeving.
Het isoleren van containers voorkomt ook bijvoorbeeld dat kwaadaardige software in een container de andere containers beïnvloed.

Docker voorkomt ook wat ze in de development wereld noemen 'dependency hell', wat een uitdrukking is voor de frustratie dat software developers kunnen hebben bij het opzetten, downloaden en correct laten werken van de dependencies dat applicaties kunnen hebben.

### Basis Concepten

In dit gedeelte leggen we enkele basis concepten uit dat nodig zijn voor het fatsoenlijk begrijpen van Docker.

* _Docker Image_ = Een Docker Image is een read-only sjabloon dat instructies bevat voor het maken van een Docker Container. Een image bevat alle libraries, dependencies, configuratiebestanden en files dat nodig zijn voor een container om te werken. Images zijn ook overdraagbaar en kunnen gedeeld worden, zij kunnen in meerdere locaties tegelijk gebruikt worden.

* _Docker Container_ =  Docker Containers zijn uitvoerbare eenheden gemaakt op basis van een Docker Image dat alles bevat om een applicatie te runnen. Docker Containers staan toe een applicatie te runnen in een geïsoleerde omgeving, los van andere containers.

* _Dockerfile_ = Een tekstbestand dat instructies bevat om een Docker Image te maken, net zoals een Docker Image instructies heeft om een Docker Container te maken. Het bevat stappen dat nodig zijn voor het configueren van de omgeving, de applicatie te bouwen en de Docker Image te maken voor het uitvoeren van de applicatie in een container.

* _Docker hub_ = Docker hub is een repository voor containers dat developers en open scource contributors kunnen gebruiken om container images te delen en zoeken. Docker hub kan ook gebruikt worden door teams of bedrijven om hun eigen openbare of privé repositories op te zetten.

## Installatie

## Docker File

Een Docker file is een essentieel deel om met Docker te kunnen werken. De Docker file is een readonly tekstbestand dat stapgewijs instructies bevat voor het maken en configureren van een Docker Image, deze Docker Image kan daarna gebruikt worden om een Docker container te maken.

## Docker Compose

Docker Compose is een tool voor het definiëren, beheren en runnen van multi-container applicaties. Het staat toe om verschillende services, netwerkinstellingen, volumes en andere configuratie-opties van je applicatie te specifiëren via een yml file. Deze yml file bevat instructies voor welke images nodig zijn, welke poorten gebruikt moeten worden, welke commando's gerunned moeten worden bij het opstarten enzovoort...

Om Docker command te gebruiken worden _Docker Compose_ commands gebruikt. De belangrijkste zijn als volgt:

* _Docker compose up_ = Gebruikt om je Docker Compose te builden, (her)maken en te starten. Deze command start ook verbonden services tenzij de build al aan het runnen is.

* _Docker compose down_ = Stopt de container, netwerken, volumes en images gemaakt door de up command.

***

Om een Docker Compose op te starten moet de yml file in de nodige directory zitten. Men heeft ook een Dockerfile nodig om de nodige image te builden. Nadat beide files in de directory geplaatst zijn kan men simpel weg een compose opstarten door de _Docker compose up --build_ command te gebruiken (De --build is enkel nodig indien de images nog niet aangemaakt zijn, als dit wel het geval is kan dit deel weggelaten worden).

Na dat de compose aangemaakt is kan men ook de _Docker Compose up_ command gebruiken om de build te updaten indien er aanpassingen gemaakt zijn. Om de compose terug te verwijderen kan de _Docker Compose down_ command gerunned worden wanneer de build niet aan het runnen is.
