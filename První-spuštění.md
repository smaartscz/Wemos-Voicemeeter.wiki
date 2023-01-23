# Propojení s Windows PC
### Připojení k WIFI
Po připojení D1_mini se nám vytvoří automaticky WIFI access point s názvem "Wemos Voicemeeter - FALLBACK" s heslem "HelpMePLS". Po připojení nakonfigurujeme WIFI.
### Propojení s PC
Na Windows 10 stačí stáhnout [rtpMIDI](https://www.tobias-erichsen.de/software/rtpmidi.html), přidáme novou session a nesmíme zapomenout také přidat directory s nastavením z D1_mini. Defaultní port je 5004, IP zjistíme z nastavení routeru, popřípadě stačí v "nastaveni.h" povolit debug a D1_mini nám vypíše svojí IP adresu do konzole.