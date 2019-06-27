Zu Demonstrationszwecken ist die Status-LED aktiviert. Um weiter Energie zu sparen können die **Zeilen 9** (**_MAX_RETRIES_**: Anzahl der Fehlversuche, bevor sich das Modul ausschaltet), **11** (**_LOW_POWER_**: Status-LED deaktivieren) und **13** (**_IDLE_TIME_**: Leerlaufzeit in Sekunden, bevor sich das Modul ausschaltet) angepasst werden, um den Energieverbrauch weiter zu senken.

//maximale Anzahl der Fehlversuche, bevor das Modul aufgibt
#define MAX_RETRIES 5
//Low Power Modus true deaktiviert die Statusled auf der Platine um Energie zu sparen
#define LOW_POWER false
//Leerlaufzeit in Sekunden vor HW Shutdown
#define IDLE_TIME 10