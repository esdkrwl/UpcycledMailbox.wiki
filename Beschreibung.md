Die Elektronik im Briefkasten setzt sich wie in der folgenden Abbildung dargestellt zusammen:

![](https://github.com/esdkrwl/UpcycledMailbox/blob/master/Abbildungen/Komponenten-Mailbox.png)

Da sich die Platine innerhalb des Briefkastens befinden wird, ist eine externe Antenne notwendig, um sich mit einem WiFi-Netzwerk zu verbinden. Aus diesem Grund wurde das Modul [ESP-07S](https://www.watterott.com/de/ESP8266-ESP-07S) von [AI-Thinker](https://www.ai-thinker.com/) verbaut, da dieses über einen U.FL Steckverbinder verfügt. In diesem Modul befindet sich der Mikrocontroller [ESP8266EX](https://www.espressif.com/sites/default/files/documentation/0a-esp8266ex_datasheet_en.pdf) aus dem Hause [Espressif](https://www.espressif.com/). Der 32-Bit Mikrocontroller unterstützt die WiFi Protokolle 802.11 b/g/n, ist kostengünstig und eignet sich daher für eigene Smart-Home Anwendungen.

Die Spannungsversorgung soll durch einen Akku gewährleistet werden. Für den Akku wurden drei verschiedene Schnittstellen vorgesehen. Die erste Schnittstelle verfügt zusätzlich über einen Low-Dropout Spannungsregler, welcher es ermöglicht Akku mit einer Maximalspannung von 6V über einen JST-PH-Connector (2mm Pitch) mit der Platine zu verbinden. Die zweite und dritte Schnittstelle ist direkt mit den Versorgungsleitungen zum Mikrocontroller verbunden. Daher dürfen nur Akkus und Batterien angeschlossen werden, welche in einem Spannungsbereich 2.5V bis 3.6V liegen. Zum Anschließen kann man zwischen einem JST-PH-Connector (2mm Pitch) oder zwei freien Lötstellen wählen.

Um eine möglichst lange Akkulaufzeit gewährleisten zu können, wurden mehrere technische Voraussetzungen geschaffen, Energie im StandBy-Betrieb zu sparen. So ist der Akku beispielsweise nur eine spezielle Schaltung mit dem Mikrocontroller verbunden. Mit Hilfe eines Magnetschalters, welche mit dem Klappe des Briefkastens verbunden ist, öffnet die Schaltung eine Verbindung vom Akku zum Mikrocontroller. Die Verbindung zum Akku kann im Anschluss vom Mikrocontroller selbstständig wieder getrennt werden, sodass der Verbrauch im Leerlauf 0 µA beträgt. Sollte sich die Klappe nicht schließen, weil sich beispielsweise eine Tageszeitung im Briefkasten befindet, kann sich der Mikrocontroller via Software in einen Schlafmodus versetzen und so den Verbrauch auf von etwa 30mA im Normalbetrieb auf 20µA senken. Da sich der Akku trotz dieser Maßnahmen über die Zeit entladen wird, überwacht der Mikrocontroller den Akkustand, um den Nutzer rechtzeitig auf einen Akkuwechsel hinzuweisen.

Die verbaute Status-LED ermöglicht es dem Entwickler bestimmte Systemzustände nachzuvollziehen. So blinkt die LED in der aktuellen Version während des Verbindungsaufbaus zum Netzwerk und leuchtet permanent, sobald eine Verbindung aufgebaut werden konnte. Diese Funktion kann aber in der Firmware abgestellt werden.

Die UART-Schnittstelle erfüllt zwei Rollen. Zum einen ermöglicht sie es Statusmeldungen vom Mikrocontroller zu empfangen. Dies ist für die Entwicklung, der damit verbundenen Fehlersuche und Tests hilfreich. Zum anderen wird der Mikrocontroller über diese Schnittstelle programmiert. Durch das Halten des UART-Schalters und durch das Betätigen des Reset-Schalters wird das System in den Programmiermodus versetzt und kann geflasht werden.

Als künftige Ergänzung ist die Anbindung eines ePaper Displays geplant. Dafür wurde bereits eine entsprechende Schnittstelle, welche pinkompatibel zu den e-Paper Modulen von [Waveshare](https://www.waveshare.com/wiki/7.5inch_e-Paper_HAT) ist.

Die folgende Abbildung zeigt die zuvor erwähnten Komponenten im Briefkasten:
![](https://github.com/esdkrwl/UpcycledMailbox/blob/master/Abbildungen/Platine.png)

