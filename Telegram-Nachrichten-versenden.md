Zunächst muss das Paket [node-red-contrib-chatbot](https://flows.nodered.org/node/node-red-contrib-chatbot) installiert werden. Danach kann das Beispiel aus Abschnitt [Node-RED Flow](https://github.com/esdkrwl/UpcycledMailbox/wiki/Node-Red-Flow) importiert werden.

Durch ein Doppelklick auf **Telegram Sender** und einem einfachen Klick auf den Stift neben dem Textfeld mit dem Inhalt "Briefkasten", öffnet sich das folgende Konfigurationsmenü:

![](https://github.com/esdkrwl/UpcycledMailbox/blob/master/Abbildungen/telegramNode.PNG)

Im Textfeld neben Token, kann man dann den Token, welchen man von **@BotFather** erhalten hat, einfügen. Ein Klick auf **Update** und dann auf **Done**, übernimmt die Einstellungen.

Im nächsten Schritt muss noch die ChatId in den beiden Knoten **Conversation** angepasst werden. Dafür muss jeweils per Doppelklick den **Conversation** -Knoten getätigt werden. In das Textfeld **ChatId** wird im Anschluss die ChatId eingetragen. Nach einem Klick auf **Done** und danach oben rechts auf **Deploy**, ist der Chatbot einsatzbereit.

Optional können auch die Chatnachrichten im Knoten **Mail-Message** verändert oder ergänzt werden. Dafür muss man mittels Doppelklick auf den Knoten **Mail-Message** klicken und kann durch ein Klick auf den Button **Add message version** neue Nachrichten zufügen. Der Bot wählt dann zufällig eine Nachricht aus der Liste aus. Mit einem Klick auf **Done** und dann auf **Deploy**, werden die Änderungen wirksam.
