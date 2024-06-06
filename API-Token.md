# Setup
Zur Verwendung der API wird ein Token benötigt. Bevor Token über die Datenbank bzw. Commandline erstellt werden können, muss ein superuser angelegt werden, der Zugriff auf das Adminbackend der Anwendung hat. Dies kann mit dem Befehl `python manage.py createsuperuser --username user` erfolgen. In der CMD wird nach E-Mail und Passwort gefragt.

# Ausstellung
Ein Token für die API kann über den Befehl `python src/manage.py drf_create_token <user>` in der CMD ausführen oder über das Adminportal http://host:8000/admin. Dort mit dem vorhin erstellten superuser anmelden. Dieses erstellte Token wird in der Datenbank abgelegt und kann ab sofort verwendet werden