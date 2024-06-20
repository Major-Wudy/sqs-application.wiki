# SonarQube
Die Anwendung wird mit SonarQube einer statische Code Analyse unterzogen. Verwendet wird die Docker Version der Community-Edition von SonarQube ([Docs](https://docs.sonarsource.com/sonarqube/latest/try-out-sonarqube/))

## SonarQube Projekt aufsetzen
Zur Verwendung dem Setup von SonarQube zur Erstellung eines lokalen Projekts folgen. Dabei den vergebenen Projektnamen (Projektkey) und das generierte Token notieren. Diese werden im späteren Verlauf für den Scanner benötigt.

### Exkludierte Verzeichnisse
Nicht alle Ordner sind für die Analyse Relevant und müssen gescannt werden, da einige direkt vom Framework Django sind und dort keine Änderungen vorgenommen werden können. Diese werden daher exkludiert. 
1. Im Projekt unter "General Settings" den Menüpunkt "Analysis Scope" auswählen
2. Source File Exclusions ["/staticfiles/*", "/staticfiles/**", "/application/tests.py", "/application/api_tests.py"] eintragen --> Statische Files und die Test Files, die nicht analysiert werden sollen.
3. Duplication Exclusions ["/application/api.py"] --> In dieser Datei sind die OpenAPI Notationen und deshalb steigt die Duplikationsrate auf über den erlaubten Wert an. Diese müssen allerdings dupliziert sein, weil jeder Api Call eine OpenAPI Notation besitzen soll und diese ähnlich aufgebaut sind.

### Coverage Reports & Languages
1. Im Projekt unter "General Settings" den Menüpunkt "Languages" auswählen
2. Im erscheinenden Menü Python als Sprache auswählen
3. File Suffixes "py" eintragen
4. Path to coverage report(s) "coverage-reports/coverage.xml" eintragen
5. Path to xunit reports(s) "test-reports/xunit-result.xml" eintragen

## SonarQube Scanner
Zur Verwendung des Scanners wird ebenfalls die Docker Version genutzt. Mit dem Befehl (Für Linux/ WSL on Windows)
`docker run -rm --network=host -e SONAR_HOST_URL="http://localhost:9000" -e SONAR_SCANNER_OPTS="-Dsonar.projectKey=YOUR_PROJECT_NAME_KEY" -e SONAR_TOKEN="YOUR_PROJECT_TOKEN" -v "$PWD:/usr/src" sonarsource/sonar-scanner-cli`

### Vorbereitungen
1. YOUR_PROJECT_NAME_KEY gegen den erstellen Projektnamen austauschen
2. YOUR_PROJECT_TOKEN gegen das erstelle Token austauschen
3. in den Ordner src der Anwendung wechseln
4. Sicherstellen, dass SonarQube läuft
5. Scanner Command in Ordner src der Anwendung ausführen


# Aktueller Screenshot Übersicht SonarQube 
## Übersicht
![image](https://github.com/Major-Wudy/sqs-application/assets/47253607/346ede1f-1bc5-43f2-bb80-50674b5f2c81)

_Stand 20.06.2024_
## Dashboard
![image](https://github.com/Major-Wudy/sqs-application/assets/47253607/682a1c0a-ff73-4014-9c45-3b932dc83702)

_Stand 20.06.2024_

## Historie
![image](https://github.com/Major-Wudy/sqs-application/assets/47253607/93c32bf6-d4bf-4762-8e7b-506f52a2e88a)

_Stand 15.06.2024_
![image](https://github.com/Major-Wudy/sqs-application/assets/47253607/cc4c5d13-abbe-46f4-b129-b05d8a149946)

_Stand 05.06.2024_