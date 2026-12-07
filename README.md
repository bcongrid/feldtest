# b:con Feldtest

Kleine Web-App fürs Handy:

- **Relay**: prüft ein Nostr-Relay über `wss://` (Verbindungszeit, EOSE, NIP-42, NIP-11), einmal oder alle 60 s.
- **T-Beam**: liest einen Meshtastic-Knoten per Web Bluetooth mit (Position, eigene Messzeilen, Antworten der Gegenstelle mit SNR/RSSI).
- **Protokoll**: alles mit Uhrzeit, zum Kopieren.

Web Bluetooth braucht Chrome auf Android. Die Relay-Adresse wird in der App eingegeben und nur im Browser gespeichert.
