# Připojení k WIFI
Po připojení D1_mini se nám vytvoří automaticky WIFI access point s názvem "Wemos Voicemeeter - FALLBACK" s heslem "HelpMePLS". Po připojení nakonfigurujeme WIFI.
# Propojení s Windows PC 
Na Windows 10 stačí stáhnout [rtpMIDI](https://www.tobias-erichsen.de/software/rtpmidi.html), přidáme novou session a nesmíme zapomenout také přidat directory s nastavením z D1_mini. Defaultní port je 5004, IP zjistíme z nastavení routeru, popřípadě stačí v "nastaveni.h" povolit debug a D1_mini nám vypíše svojí IP adresu do konzole.

### Nastavení rtpMIDI
***

Po spuštění rtpMIDI přidáme novou session kliknutím na "+".

![rtpMidi_main](https://raw.githubusercontent.com/smaartscz/Wemos-Voicemeeter/master/img/rtpmidi_main.png)
<br />
Nesmíme také ji aktivovat:<br />
![rtpMidi_session](https://raw.githubusercontent.com/smaartscz/Wemos-Voicemeeter/master/img/rtpmidi_session.png) <br />
Nakonec přidáme do directory naše D1_mini kliknutím na "+" a v okně co se nám otevře vyplníme název, IP adresu a port (defaultně 5004).<br />
![rtpMidi_remotepeer](https://raw.githubusercontent.com/smaartscz/Wemos-Voicemeeter/master/img/rtpmidi_remotepeer.png)