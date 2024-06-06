# Allgemein
Zur Abbildung der eigentlich verwendeten API von [Carboninterface](https://www.carboninterface.com/) wird [Wiremock](https://github.com/wiremock/wiremock-docker) als Docker verwendet.

# Setup
Damit die API von Carboninterface simuliert werden kann, werden mappings als JSON benötigt. Diese sind [hier](https://github.com/Major-Wudy/sqs-application/tree/dev/wiremock/stubs/mappings) im Projekt hinterlegt. Als Antwort werden die in [__files](https://github.com/Major-Wudy/sqs-application/tree/dev/wiremock/stubs/__files) hinterlegten .json ausgegeben. 

# Einschränkung
Es wurden nicht alle Abfragen der Carboninterface API nachgebaut, dies hat einen zeitlichen Aspekt und ich wollte nur die wahrscheinlich am häufigsten verwendeten Endpoints abbilden. Die Vehicle Abfrage habe ich absichtlich vernachlässigt. (Stand 06.06. Edit: sollte ich noch Zeit finden, bastel ich die Abfrage noch bis 23.06. ein)

# Verwendung
Zuerst müssen die Docker Container wie [hier](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker) beschrieben hochgefahren werden. Es reicht aus die Core Application und den Wiremock Container hochzufahren und zu vernetzen. Danach ist der Container verfügbar und die Abfragen können über die Core Application gestartet werden. 