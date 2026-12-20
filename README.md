# Centralina PWM Wi-Fi (Prime Site) – rilasci firmware

Solo file binari per l'aggiornamento online delle centraline (Arduino UNO R4 WiFi).
La centralina legge `manifest.json` (`{"versione", "url"}`) e, se la versione è più nuova, scarica il file `.ota`.
Si pubblica con `tools/pubblica.py` dal progetto (privato).
