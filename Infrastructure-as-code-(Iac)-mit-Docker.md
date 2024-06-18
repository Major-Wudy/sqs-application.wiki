# Core Application
Die Anwendung ist virtualisiert in einem Docker-Container und kann darüber getestet und verwendet werden. Dazu wurde ein [docker-compose.yaml](https://github.com/Major-Wudy/sqs-application/blob/dev/docker-compose.yaml) File erzeugt, welches dieses [Dockerfile](https://github.com/Major-Wudy/sqs-application/blob/dev/src/Dockerfile) verwendet. Im [Dockerfile](https://github.com/Major-Wudy/sqs-application/blob/dev/src/Dockerfile) werden bereits Packages installiert, die für die Verwendung eines MySQL Docker-Containers notwendig sind.

## Start Befehl
- `docker-compose up --build` wenn das Image neu erzeugt werden soll
- `docker-compose up` zum hochfahren des Containers

## Terminate Befehl
- `docker-compose down` wenn die Container beendet und gelöscht werden sollen
- `docker-compose down -v` wenn ebenfalls die Volumes (Datenbank) gelöscht werden soll

# MySQL 
Die Anwendung verwendet einen MySQL-Docker-Container als Datenbank. Dieser ist als Abhängigkeit in der [docker-compose.yaml](https://github.com/Major-Wudy/sqs-application/blob/dev/docker-compose.yaml) genannt und wird darüber erzeugt. Die notwendigen Packages werden im Basis-Image im [Dockerfile](https://github.com/Major-Wudy/sqs-application/blob/dev/src/Dockerfile) installiert. Ist in der docker-compose.yaml eingebettet und starten mit der Coreanwendung

## Start Befehl
siehe Core Application

## Terminate Befehl
siehe Core Application

# Wiremock
Im Test Setup der Anwendung wird [Wiremock-Docker](https://github.com/wiremock/wiremock-docker) verwendet um die 3rd Party API abzubilden. Näheres zu Wiremock im Projekt [hier](https://github.com/Major-Wudy/sqs-application/wiki/Wiremock). Ist in der docker-compose.yaml eingebettet und starten mit der Coreanwendung

## Start Befehl (Wenn nicht über docker-compose gestartet)
Wechsle in das Root-Verzeichnis der Anwendung
`docker run -it -p 8080:8080 -v $PWD/wiremock/stubs:/home/wiremock --name wiremock wiremock/wiremock:latest`

# Locust Last Performance
Im Test Setup der Anwendung wird [locust](https://docs.locust.io/en/stable/running-in-docker.html) als Docker-Container verwendet, um Last Performance Tests durchzuführen. Näheres zu Locust [hier](https://github.com/Major-Wudy/sqs-application/wiki/Locust). Ist in der docker-compose.yaml eingebettet und starten mit der Coreanwendung

## Start Befehl (Wenn nicht über docker-compose gestartet)
Wechsle in das Root-Verzeichnis der Anwendung
`docker run -p 8089:8089 -v $PWD:/mnt/locust locustio/locust -f /mnt/locust/locustfile.py`


# SonarQube 
Zur Statischen Code Analyse wird [SonarQube](https://hub.docker.com/_/sonarqube/) als Docker-Container betrieben samt Scanner. Näheres zu [SonarQube](https://hub.docker.com/_/sonarqube/) im Projekt [hier](https://github.com/Major-Wudy/sqs-application/wiki/Statische-Analysen#sonarqube)

## Start Befehl
`docker run -d --name sonarqube -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true -p 9000:9000 sonarqube:latest`

# ATDD - Karate
Für Akzeptanztest driven development wird das Framework Karate verwendet. Näheres auf der [Wiki Seite](https://github.com/Major-Wudy/sqs-application/wiki/ATDD). Dieses Framework wird ebenfalls als Docker verwendet und ist in der docker-compose.yaml angelegt. Tests werden über die Pipeline ausgeführt.

# Network (Nur notwendig, wenn die Container separat und nicht über docker-compose gestartet werden)
Damit die Container untereinander kommunizieren können, müssen diese noch in ein und dasselbe Netzwerk. Hierfür kann das Docker network verwendet werden. 
1. Netzwerk erstellen `docker network create YourNetwork`
2. Core Application hinzufügen `docker network connect YourNetwork Core-Application-Container-Name`
3. Wiremock hinzufügen `docker network connect YourNetwork Wiremock-Container-Name`
4. Locust hinzufügen `docker network connect YourNetwork Locust-Container-Name`

Aufruf der Container ist nun untereinander über http://containername:port/ möglich bspw. http://wiremock:8080, http://sqs-application-web-1:8000


