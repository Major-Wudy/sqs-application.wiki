# Allgemein
Als Last Performance Test Tool wird [Locust](https://locust.io/) als [Docker-Container](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#locust-last-performance) verwendet.

# Setup
Die Aufgaben für den Last Performance Tests werden in einem [locustfile.py](https://github.com/Major-Wudy/sqs-application/blob/main/locustfile.py) hinterlegt. 

# Durchführung
Nachdem der [Docker-Container](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#locust-last-performance) gestartet wurde, der Container der [Core Application](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#core-application) gestartet ist und der [Wiremock](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#wiremock) Container läuft. Diese miteinander [vernetzt](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker#network) sind. Kann über die Seite http://host:8089 ein Last Performance Test durchgeführt werden. 

Dort können die User, die Spawnrate und der Host eingegeben werden. Wichtig ist beim Host, da es Docker-Container sind muss hier http://containername:port/ angegeben werden bspw. http://sqs-application-web-1:8000/

# Ergebnisse
## Last Performance mit 100 Usern
![image](https://github.com/Major-Wudy/sqs-application/assets/47253607/374812ee-754c-437b-8639-04deac76abc6)

## Last Performance mit 100 Usern nach DB Anbindung
![image](https://github.com/Major-Wudy/sqs-application/assets/47253607/7b083b1e-d8e5-4139-a390-eb15fcd043c4)

