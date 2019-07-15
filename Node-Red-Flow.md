Die untere Abbildung stellt den [Node-RED Flow](https://github.com/esdkrwl/UpcycledMailbox/blob/master/Software/Node-RED/node-red.flow) auf dem Server dar:

![](https://github.com/esdkrwl/UpcycledMailbox/blob/master/Abbildungen/node-red_Flow.PNG)

Mittels des mqtt Knotens, wird das Topic aamn/Briefkasten/1 vom Broker mqtt.iot.informatik.uni-oldenburg.de abonniert. Der Mikrocontroller im Briefkasten versendet unter diesem Topic den Akkustand als String. Im Knoten mit der Bezeichnung **Akkustand?** wird geprüft, ob der Inhalt der Nachricht größer/gleich oder kleiner als 2.8V ist. 

Falls der Akkustand größer oder gleich 2.8V ist, wird der untere der beiden Flows verwendet. Im **Conversation** Knoten wird die notwendige ChatId für die Telegram App hinterlegt und im Knoten **Mail-Message** eine zufällige, der zuvor definierten Nachrichten für den Nutzer gewählt. Diese Nachricht wird an den Knoten Telegram Sender weitergeleitet, welcher die Nachricht wiederum an die Telegram App und somit an den Nutzer schickt. Parallel dazu wird die identische Nachricht getweetet.

Falls die Batteriespannung kleiner als 2.8V ist, so ist der Akku fast entladen. In diesem Fall wird zusätzlich ein Hinweis, der den aktuellen Akkustand enthält, eine Sekunde nach Versand der ersten Nachricht an den Nutzer verschickt.