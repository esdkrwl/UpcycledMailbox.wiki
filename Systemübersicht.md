Die folgende Abbildung stellt eine Gesamtübersicht des Systems "Upcylced Mailbox" dar:

![](https://github.com/esdkrwl/UpcycledMailbox/blob/master/Abbildungen/Netzwerkdiagram.svg)

Die Elektronik innerhalb des Briefkastens, welche mit Hilfe eines Magnetschalters feststellen kann, ob ein Brief eingeworfen wurde, verbindet sich beim Öffnen des Briefkastenschlitzes mit einem vorher spezifizierten WiFi-Netzwerk und versendet Daten über das Internet via [MQTT](http://mqtt.org/). Diese Daten werden vom MQTT-Broker [Mosquitto](https://mosquitto.org/) empfangen und an einem Server, auf welchem [Node-RED](https://nodered.org/) eingerichtet ist, weitergeleitet.

Innerhalb von Node-RED wird eine Benachrichtigung verfasst und via eMail, [Twitter](https://twitter.com/?lang=de) oder [Telegram](https://telegram.org/) an das Smartphone des Nutzers versendet. Sollte der Akkustand im Briefkasten niedrig sein, so erhält der Nutzer eine zusätzliche Meldung, die die Restspannung des Akkus enthält.

