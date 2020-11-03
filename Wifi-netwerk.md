# Wifi netwerk installeren op Raspberry Pi 4B

**Er zijn 2 manieren om een wifi netwerk op je Rapberry Pi 4B te installeren:**

* Installeren van het netwerk bij een stap voor stap installatie
* Installeren van het netwerk van uit een installatie script

## Het eerste dat we doen bij een stap voor stap installatie is: 

**Toegangspunt software installeren met volgend commando:**

`sudo apt install hostapd`

**Nu gaan we de service voor het draadloze toegangspunt instellen dat deze op start wanneer uw
Raspberry Pi 4B wordt opgestart:**

`sudo systemctl unmask hostapd`

`sudo systemctl enable hostapd`

**Om de netwerkbeheerservices te leveren (DNS, DHCP) naar draadloze clients moet het
dnsmasq-softwarepakket op de Raspberry Pi 4B zijn geïnstalleerd:**

`sudo apt install dnsmasq`

**Installeer ten slotte netfilter-persistent en de plugin iptables-persistent. Deze handige functie
helpt u door firewallregels op te slaan en te herstellen wanneer de Raspberry Pi wordt
opgestart:**

`sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent
iptables-persistent`

## Setup van de router

**Om een statische IP-adres te configureren, bewerkt u het configuratiebestand voor dhcpcd met:**

`sudo nano /etc/dhcpcd.conf`

**Voorbeeld van lijnen code die moeten worden toegevoegd helemaal beneden in deze file:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Wifi%20netwerk%20files/Statisch%20ip%20adres%20instellen.PNG)

**Routering en IP-masquerading inschakelen**

**Zet de volgende lijnen code in de file "routed-ap.conf" en bewerk deze:** 

`sudo nano /etc/sysctl.d/routed-ap.conf`

**Voorbeeld van lijnen code die toegevoegd worden aan de file "routed-ap.conf":**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Wifi%20netwerk%20files/Routering%20en%20IP-masquerading%20inschakelen.PNG)

**Stel nu de firewallregels in met volgend commando:**

`sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`

**Sla nu de huidige firewallregels voor IPv4 en IPv6 op, deze regels worden geladen
bij het opstarten van de netfilter-persistente service:**

`sudo netfilter-persistent save`

**Configureer de DHCP- en DNS-services voor het draadloze netwerk**

**Wijzig de naam van het standaardconfiguratiebestand en bewerk een nieuw bestand:**

`sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig`

`sudo nano /etc/dnsmasq.conf`

**Voeg het volgende toe aan het bestand en sla het op hier is een voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Wifi%20netwerk%20files/dnsmasq.conf.PNG)

**Controleer of de draadloze werking is gegarandeerd**

**Om te zorgen dat WiFi-radio niet wordt geblokkeerd op uw Raspberry Pi, voer de volgende opdracht
uit:**

`sudo rfkill unblock wlan`

**Configureren van de access point**

**Bewerk het hostapd-configuratiebestand, dat zich bevindt in /etc/hostapd/hostapd.conf, om
de verschillende parameters voor uw draadloze netwerk toe te voegen:**

`sudo nano /etc/hostapd/hostapd.conf`

**Hier ziet u een voorbeeld van de verschillende parameters die zijn toegevoegd aan de file "hostapd.conf":**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Wifi%20netwerk%20files/hostapd.conf.PNG)

**Na een reboot van de Raspberry Pi 4B zal je wifi netwerk tevoorschijn komen:**

`sudo systemctl reboot`

**Voorbeeld van wifi netwerk Raspberry Pi 4B:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Wifi%20netwerk%20files/123461006_2734546413462312_8698287829363407762_n.jpg)

## Bij het installeren van het netwerk van uit een installatie script gaan we als volgt te werk.

**Eerst gaan we de wifi netwerk software downloaden op de Raspberry Pi 4B in de map waar dat de installatie script in staat:**

`git clone https://github.com/f1linux/pi-ap`

**Als dit is gebeurd springen we naar "pi-ap":**

`cd pi-ap`

**Hier bewerken we de file "install.sh" in, veranderen "eth0" naar "wlan0":**

`sudo nano install.sh`

**Bekijk dit voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/tree/main/Wifi%20netwerk%20files/Install.sh)

**Als dit gebeurd bewerken we ook de file "variables.sh":**

`sudo nano variables.sh`

**Hier bewerken we het volgende in hostname, SSID en APWPASSWD:**

**Bekijk dit voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/tree/main/Wifi%20netwerk%20files/variables.sh)

**Hier ziet u een voorbeeld van de code in het installatie script. Je kan zien dat we een aantal commando's voor het netwerk doen en dat we de folder en files rechten geven:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Wifi%20netwerk%20files/Script%20netwerk%20gedeelte.PNG)

**Na een reboot zal het wifi netwerk tevoorschijn komen:**

**Zo dit waren de 2 manieren om een wifi netwerk te maken.**

## Bronnen:

**Pi-ap:**

* [Klik hier](https://github.com/f1linux/pi-ap)

[Terug naar homepage](https://github.com/Elecjordi/Nestkast-monitoring/wiki)








