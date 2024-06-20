# Token
## Setup
Zur Verwendung der API wird ein Token benötigt. Bevor Token über die Datenbank bzw. Commandline erstellt werden können, muss ein superuser angelegt werden, der Zugriff auf das Adminbackend der Anwendung hat. Dies kann mit dem Befehl `python manage.py createsuperuser --username user` erfolgen. In der CMD wird nach E-Mail und Passwort gefragt.

## Ausstellung
Ein Token für die API kann über den Befehl `python src/manage.py drf_create_token <user>` in der CMD ausführen oder über das Adminportal http://host:8000/admin. Dort mit dem vorhin erstellten superuser anmelden. Dieses erstellte Token wird in der Datenbank abgelegt und kann ab sofort verwendet werden

# Verwendung
Über http://host:port/api/v1/schema/swagger-ui kann die grafische Oberfläche zur Verwendung der API aufgerufen werden. Dort bietet sich gleich die Möglichkeit die API mit einem zuvor ausgestelltem Token zu testen.

# Dokumentation
Über http://host:port/api/v1/schema/swagger-ui/ ist die grafische Oberfläche der API abgebildet nach OpenApi Spezifikation 3.0 diese ist im Python Package "drf-spectacular" enthalten, welches bei der Verwendung von Swagger OpenAPI und einer API mit dem Framework Django notwendig ist.

# Framework
Damit mit dem verwendeten [Framework Django](https://github.com/Major-Wudy/sqs-application/wiki/Framework) eine API zur Verfügung gestellt werden kann, wurde das Python Package "django_rest_framework" verwendet. Dieses liefert alle notwendigen Funktionen für das Erstellen einer funktionsfähigen API im Umfeld des Python [Frameworks Django](https://github.com/Major-Wudy/sqs-application/wiki/Framework).  

# Tests
Die API der Anwendung kann mit [hochgefahrenen](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#wiremock) und [vernetzten](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#network) Docker Containern getestet werden. Hierfür wurde extra eine eigene Testdatei programmiert: [api_tests.py](https://github.com/Major-Wudy/sqs-application/blob/dev/src/application/api_tests.py). Weitere Anweisungen können dem [Test Setup - Unittests](https://github.com/Major-Wudy/sqs-application/wiki/Test-Setup#unittests) entnommen werden.

## Auszug aus der Github Action 
Anmerkung: Die Errors in dem Report sind über die Tests bewusst provozierte Errors um das Verhalten im Fehlerfall zu prüfen.

![image](https://github.com/Major-Wudy/sqs-application/assets/47253607/edf56ec8-5a48-491a-8e0f-431c6152d18d)

_Stand 20.06.2024_