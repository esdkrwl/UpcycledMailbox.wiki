# Schaltplan
![](https://github.com/esdkrwl/UpcycledMailbox/blob/master/Abbildungen/Schematic_Briefkasten-ESP8266_Sheet-1_20190626033740.png)

Die Hardware auf der Platine sind in funktionale Baugruppen eingestellt. 

Die Baugruppe **Voltage Regulator** enthält einen JST-Connector und den Low-Dropout Voltage Regulator [MCP1700](http://ww1.microchip.com/downloads/en/DeviceDoc/20001826D.pdf), welcher die Spannung die Spannung des angeschlossenen LiPo Akkus auf 3.3V herunterregelt.

Die Baugruppe **ePaper Connector** dient als künftige Schnittstelle für [ePaper](https://www.waveshare.com/wiki/7.5inch_e-Paper_HAT) Displays aus dem Hause Waveshare. Es ist zu beachten, dass neben dem Display noch ein [Interface-Board](https://eckstein-shop.de/Waveshare-Universal-E-Ink-E-Paper-Raw-Panel-Driver-HAT-SPI-Raw-Panels) benötigt wird. Zusätzlich wurde der Stützkondensator C4 platziert. 

Die Baugruppen **IO2 Pull-Up**, **Flash Mode** und **RESET** werden zum Programmieren des Mikrocontrollers benötigt. Mittels der Pull-Up Widerstands R2, wird der Pegel an Pin 2 auf High gezogen. Der Pull-Up Widerstand R1 setzt den Pegel von Pin 0 auf High. In dieser Konstellation wird der Programmspeicher gelesen und die Firmware ausgeführt. Betätigt man jedoch den Taster SW1 und startet das Modul via SW2 neu, so ist der Pegel an Pin 0 Low und der Mikrocontroller befindet sich im Programmiermodus.

Die Baugruppe **LED** ist zur Steuerung der blauen Status-LED verantwortlich.

Die Schaltung **Battery Monitoring**, welche sich aus den Widerständen R4 und R6 als Spannungsteiler zusammensetzt, dient zur Überwachung der Batterie. Da der 10Bit ADC des ESP8266EX nur Spannungen bis 1V verträgt, wird die Versorgungsspannung mittels des Spannungsteilers angepasst. Optional kann man die beiden Widerstände unbestückt lassen und mit Hilfe des Befehls **ESP.getVcc()** den Pegel der Versorgungsspannung direkt auslesen.

Der Stecker P2 der Baugruppe **UART Connector** wird zum Anschließen eines USB2Serial Konverters benötigt.

Eine Besonderheit stellt die Gruppe **Battery Connector** dar. Dort dürfen nur Spannungsquellen angeschlossen werden, die im Spannungsbereich 2.5V bis 3.6V liegen. Die Batteriespannung wird direkt in den Mikrocontroller gespeist. Falls die 3.6V durch beispielsweise einem LiPo Akku überschritten werden, kann dies das Modul irreversibel zerstören.

Die Baugruppe **Sleep Circuit** wird zum automatischen Trennen der Versorgungsspannung zum Modul verwendet. Das Gate vom PMOS Q2 wird mittels des Pull-Ups R7 auf einem High Pegel gehalten, sodass Q2 nicht leitet. Das Gate von Q2 ist wiederum mit dem NPN Q3 verbunden, welcher wegen des Pull-Downs R12 an der Base ebenfalls sperrt. Dies hat zur Folge, dass der Mikrocontroller von der Batterie getrennt ist. Die Schottky Dioden D1 und D2 verhindern jeweils, dass kein Strom von V_bat zum Mikrocontroller-Pin 12 und umgekehrt fließen kann. Sobald SW3 betätigt wird oder der Magnetschalter, welches an H1 angeschlossen ist, geschlossen wird, wird der Pegel von der Base von Q3 auf den High-Pegel V_bat gezogen. Dies hat zur Folge, dass Q3 zu leiten beginnt. Nun gibt es auch einen direkten Pfad vom Gate von Q2 über den Collector und Emitter von Q3 zu Masse. Dies hat wiederum zur Folge, dass Q2 zu leiten beginnt und so der Mikrocontroller von der Batterie mit Spannung versorgt wird. Sofort setzt der Mikrocontroller den Pegel an Pin 12 auf High, damit Q3 auch ohne des geschlossenen Magnetschalters weiterhin leitend bleibt. Sobald der Mikrocontroller die Verbindung zur Batterie trennen soll, muss nur der Pegel von Pin 12 auf Low gesetzt werden. Q3 sperrt dadurch und folglich auch Q2 und dem Mikrocontroller geht kurz darauf, sobald die Restenergie im Stützkondensator C3 verwertet ist, aus.

**ESP-07S** stellt dar, wie das verwendete Modul mit den zuvor erwähnten Baugruppen verbunden ist.
 
<h1>Bauteile</h1>

<table>
  <tr>
    <th>Anzahl</th>
    <th>Bezeichnung im Schaltplan</th>
    <th>Kommentar</th>
    <th>Preis</th>
  </tr>
  <tr>
    <td>Miljöh</td>
    <td>Kiez</td>
    <td>Bierdampf</td>
   </tr>
   <tr>
     <td>Buletten</td>
     <td>Frikadellen</td>
     <td>Fleischpflanzerl</td>
   </tr>
</table>