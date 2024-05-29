# Introductie

Wat is Docker? Docker is een software ontworpen voor developers dat hen de mogelijkheid geeft om op lage kosten en gemakkelijk applicaties te developen, runnen of te verzenden. De applicatie doet dit door de applicatie en zijn nodige dependencies te isoleren in een lichte, zelfstandige omgeving dat men Docker Containers noemen. Na het maken van zo'n container kan men via deze container de applicatie gebruiken op bijna elk systeem waar Docker op geïnstalleerd is.

### Basis Concepten

In dit gedeelte leggen we enkele basis concepten uit dat nodig zijn voor het fatsoenlijk begrijpen van Docker.

* _Docker Image_ = Een Docker Image is een read-only sjabloon dat instructies bevat voor het maken van een Docker Container. Een image bevat alle libraries, dependencies, configuratiebestanden en files dat nodig zijn voor een container om te werken. Images zijn ook overdraagbaar en kunnen gedeeld worden, zij kunnen in meerdere locaties tegelijk gebruikt worden.

* _Docker Container_ =  Docker Containers zijn uitvoerbare eenheden gemaakt op basis van een Docker Image dat alles bevat om een applicatie te runnen. Docker Containers staan toe een applicatie te runnen in een geïsoleerde omgeving, los van andere containers.

* _Dockerfile_ = Een tekstbestand dat instructies bevat om een Docker Image te maken, net zoals een Docker Image instructies heeft om een Docker Container te maken. Het bevat stappen dat nodig zijn voor het configueren van de omgeving, de applicatie te bouwen en de Docker Image te maken voor het uitvoeren van de applicatie in een container.

* _Docker hub_ = Docker hub is een repository voor containers dat developers en open scource contributors kunnen gebruiken om container images te delen en zoeken. Docker hub kan ook gebruikt worden door teams of bedrijven om hun eigen openbare of privé repositories op te zetten.

* _Docker Compose_ = Docker Compose is een tool voor het Definiëren, beheren en runnen van multi-container applicaties. Het staat toe om verschillende services, netwerkinstellingen, volumes en andere configuratie-opties van je applicatie specifiëren via een YAML file.

## Installatie

## Docker File

Een Docker file is een essentieel deel om met Docker te kunnen werken. De Docker file is een readonly tekstbestand dat stapgewijs instructies bevat voor het maken en configureren van een Docker Image, deze Docker Image kan daarna gebruikt worden om een Docker container te maken. 

## Docker Compose