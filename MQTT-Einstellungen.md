Um die Broker-Daten zu ändern, muss im Ordner [Software/Firmware/src](https://github.com/esdkrwl/UpcycledMailbox/tree/master/Software/Firmware/src) die Datei _main.cpp_ angepasst werden.


const char* mqtt_server = "DEIN MQTT BROKER";

const char* payload_topic = "DEIN TOPIC";


In **Zeile 17** kann ein anderer MQTT-Broker hinterlegt werden. In **Zeile 18** kann man zudem auch ein eigenes Topic festlegen, unter welchem der Payload versendet wird.