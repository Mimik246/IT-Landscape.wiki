# Commands
In dit gedeelte zullen we enkele basis commando's voor het gebruiken van Docker geven en uitleggen. Deze commando's kunnen bijvoorbeeld uitgevoerd worden in een terminal zoals van bijvoorbeeld Visual Studio Code.

***

* **Docker Run =** 

voorbeeld: docker run -i -t ubuntu /bin/bash

De bovenstaande command ...

***

* **Docker build =** Maakt een nieuwe Docker Image aan op basis van de instructies in een Docker file.

Voorbeeld: docker build -t [Docker image naam] .

Deze command line gebruikt de build command om de **[Docker image naam]** te builden. De -t command wijst een naam toe aan de nieuwe container. Het . teken in de command geeft de directory aan waar de Docker file zich in bevind.

***

* **Docker ps =** Deze command wordt gebruikt om alle containers op een toestel te tonen aan de gebruiker.

* **Docker images =** Toont alle Images op een toestel aan de gebruiker.

Deze commando's kunnen gewoon zo ingegeven worden in een terminal zonder dat extra toevoegingen nodig zijn.

***

* **Docker rm =** Gebruikt om een container te verwijderen.

Voorbeeld: Docker rm [container name]

Deze command verwijderd de [container name] container. Deze docker command kan ook geschreven worden als _docker container remove_ of _docker container rm_

***

* **Docker rmi =** Gebruikt om Docker Image te verwijderen.

Werkt op dezelfde manier als de _Docker rm_ command.

***

* **Docker inspect =** Gebruikt om details van Docker Image te tonen.

voorbeeld: docker inspect [Docker Image ID]