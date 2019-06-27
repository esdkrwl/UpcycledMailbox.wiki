Um die WiFi-Zugangsdaten zu ändern, muss im Ordner _src_ die Datei _main.cpp_ angepasst werden.

const char* ssid = "NETZWERKNAME";

const char* password = "WPA2-KEY";

In **Zeile 15** (**_ssid_**) hinterlegt man die SSID des Netzwerks und in **Zeile 16** (**_password_**) den dazugehörigen Schlüssel. In der Firmware wird von einem WPA2-verschlüsselten Netzwerk ausgegangen.

Nach den Anpassungen kompiliert man den Code und überträgt die Firmware, wie im Abschnitt [Firmware flashen](https://github.com/esdkrwl/UpcycledMailbox/wiki/Firmware-flashen) beschrieben, auf das Modul.