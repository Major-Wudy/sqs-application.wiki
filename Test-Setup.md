# Unittests 
Die Anwendung verwendet für die Unittests nicht die im Framework mitgelieferte Funktion zum Testen, sondern wandelt diese ab und verwendet das Python Package "unittest-xml-reporting" dadurch können XML-Reports für die Tests erstellt werden. Diese sind [hier](https://github.com/Major-Wudy/sqs-application/tree/dev/src/test-reports). 

Sowohl [tests.py](https://github.com/Major-Wudy/sqs-application/blob/dev/src/application/tests.py) und [api_tests.py](https://github.com/Major-Wudy/sqs-application/blob/dev/src/application/api_tests.py) verwenden das Package unittest. Wobei [tests.py](https://github.com/Major-Wudy/sqs-application/blob/dev/src/application/tests.py) über den Befehl `coverage src/manage.py test` getestet werden kann und [api_tests.py](https://github.com/Major-Wudy/sqs-application/blob/dev/src/application/api_tests.py) mit `python -m unittest src/application/api_tests.py` getestet werden kann. 

Der Unterschied liegt darin, dass für [api_tests.py](https://github.com/Major-Wudy/sqs-application/blob/dev/src/application/api_tests.py) der [Wiremock](https://github.com/Major-Wudy/sqs-application/wiki/Wiremock) Container hochgefahren werden muss, damit die Tests erfolgreich sind. Beschreibung hierfür siehe [Wiremock](https://github.com/Major-Wudy/sqs-application/wiki/Wiremock)

## Auszug aus der Github Action 
![image](https://github.com/Major-Wudy/sqs-application/assets/47253607/f3ef610f-927e-4875-80d8-54e0019f8456)

_Stand 20.06.2024_

# Coverage
Die Anwendung verwendet für die Coverage Berichte das Python Package "coverage". Damit Coverage Berichte erstellen werden können, müssen die Befehle der Tests mit

`coverage run manage.py test` ausgeführt werden. Um den Bericht als XML-Datei zur Verfügung zu stellen muss `coverage xml -o coverage-reports/coverage.xml` ausgeführt werden. Dies erstellt den Bericht im angegebene Verzeichnis "[coverage-reports](https://github.com/Major-Wudy/sqs-application/tree/main/src/coverage-reports)/[coverage.xml](https://github.com/Major-Wudy/sqs-application/blob/main/src/coverage-reports/coverage.xml)" (Wichtig für die spätere Analyse mit [SonarQube](https://github.com/Major-Wudy/sqs-application/wiki/Statische-Analysen#sonarqube))

## Anpassungen des Coverage-Berichts in der CI
- Damit bei der statischen Analyse SonarQube Zugriff auf den Bericht hat, werden die Berichte im Verzeichnis "[src/coverage-reports](https://github.com/Major-Wudy/sqs-application/tree/main/src/coverage-reports)" als "[coverage.xml](https://github.com/Major-Wudy/sqs-application/blob/main/src/coverage-reports/coverage.xml)" abgelegt. 
- Die Tests mit dem Package Coverage werden im Ordner "src" und der von dem Framework Django mitgelieferten Testmöglichkeiten "manage.py test" ausgeführt
- Der Bericht wird in der CI so angepasst, dass dieser von [SonarQube](https://github.com/Major-Wudy/sqs-application/wiki/Statische-Analysen#sonarqube) (Docker Version) erfasst werden kann. Da [SonarQube](https://github.com/Major-Wudy/sqs-application/wiki/Statische-Analysen#sonarqube) in einem eigenständigen Container läuft, muss der Bericht auf den Mount des Containers angepasst werden. Von `<source>/home/runner/work/sqs-application/sqs-application/src</source>` zu `<source>/usr/src/</source>`.
- Der Bericht wird danach von der CI in das Repository gepushed.

# ArchUnit
Die Anwendung verwendet das Python Package "import-linter" für die Überprüfung der Architekturregeln. In der Datei [.importlinter](https://github.com/Major-Wudy/sqs-application/blob/main/src/.importlinter) sind alle Architekturregeln hinterlegt.
1. Die Models dürfen keine externen Bibliotheken wie Django, rest_framework etc importieren
2. Die Models dürfen keine Services und Migrations implementieren
3. Die Domain Services dürfen Models importieren aber keine Infrastruktur Services
4. Das Domain Service Interface darf Domain Services implementieren aber keine Infrastruktur Services
5. Die Infrastruktur Services darf nur das Domain Service Interface
6. Die Infrastruktur Services dürfen keine Models direkt importieren. Diese dürfen nur indirekt über die Domain Services als Importkette erreichbar sein.
7. Das Database Service Interface darf keine Domain Services implementieren

Damit wird geprüft, dass die Abhängigkeiten linear zwischen den Schichten bis zum Kern der Anwendung verlaufen und eingehalten werden. Es sollen keine Schichten umgangen werden.  

## Auszug aus der Github Action
![image](https://github.com/Major-Wudy/sqs-application/assets/47253607/9ebcbd57-896b-4345-b5e7-2be672c7341a)

_Stand 20.06.2024_

# Testen während der Entwicklung
Wird gerade entwickelt und es sollen Tests ausgeführt werden, kann bei laufendem [Core Application Container](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#core-application) dieser Befehl `docker exec -it sqs-application-web-1 bash` ausgeführt werden. Danach in den Ordner `cd src` und `python manage.py test` oder `python -m unittest application/api_tests.py` ausführen. Für die API Tests muss der [Wiremock Container](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#wiremock) gestartet und mit dem Core Application Container [vernetzt](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#network) sein.

# Github Actions
tbd