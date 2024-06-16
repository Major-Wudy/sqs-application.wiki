# ATDD Testing mit Karate
Die Funktionen der API werden mit dem [Framework Karate](https://github.com/karatelabs/karate) getestet. Das Framework wird in der Docker Variante verwendet.

# Allgemeines
Notwendige Dokumente zur Verwendung des Karate Frameworks in dieser Applikation sind [hier](https://github.com/Major-Wudy/sqs-application/tree/main/karate)

# Test Ausführung
Die Tests zur ATDD werden automatisiert in der Github Action ausgeführt. Diese können aber auch manuell mit dem Docker Befehl `docker exec $CONTAINER_ID sh -c "java -jar karate.jar tests"` bei laufender Anwendung ausgeführt werden.

# Verwendung
Der Karate Docker Container ist mit in der docker-compose.yaml angelegt und fährt bei Start der gesamten Anwendung hoch. Weiteres zur Docker Verwendung in der Anwendung [hier](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker)