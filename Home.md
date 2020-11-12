# Welkom bij het project Nestkast-monitoring!
In dit project is het de bedoeling dat we een monitoring gaan doen van een nestkast voor steenuiltjes.
Dit omdat deze uiltjes weinig nestmogelijk-heden hebben. We gaan het project aanpakken door een Raspberry Pi 4B te gebruiken als klein computertje en hier video beelden op te verzamelen. Dit gaan we doen door bij het telkens binnenvliegen van een steenuiltje dit te detecteren. De detectie zal gebeuren met een infrarood pir sensor die beweging detecteert. 

De video opnames zullen gemaakt worden met een camera module die op de Raspberry Pi 4B aangesloten kan worden. Deze opnames zullen zichtbaar worden en downloadbaar van op een cloud. De cloud zal draaien op de Raspberry Pi 4B waarmee verbonden kan worden aan de hand van ook een draaiend netwerk op de Raspberry pi 4B. 

Ook zal het python programma voor heel deze werking automatisch opstarten bij het booten van de Raspberry Pi 4B.

## Onderdelen
- Raspberry Pi 4B
- Pir sensor (infrarood sensor)
- Camera module

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/Onderdelen)

## Opbouw en schema
De installatie is opgebouwd uit een Raspberry Pi 4B, Pir sensor (infrarood) en een Camera module.

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/Opbouw-en-schema)

# Installatie
## Het programma
Het programma is zo gemaakt dat bij beweging een video opnamen wordt gemaakt. Als er beweging blijft zal de video opnamen 5 minuten duren en dan opgesplitst worden naar een volgende opnamen. 

Bij geen beweging stopt de opnamen gewoon en wordt deze opgeslagen. Deze video opnamen zal opgeslagen worden in een map op de Raspberry Pi 4B die de naam vogelkast heeft. Deze map is gekoppeld met een cloud waar dat alle video's met datum en tijd zichtbaar zullen worden en downloadbaar.

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/Het-Programma)

## File sharing
We hebben gekozen voor file sharing via Owncloud.
Dit omdat het handig is voor een gebruiker om alle bestanden op 1 plek te hebben. Je werkt niet meer met harde schijven of een usb stick maar met een cloud die draai op de Raspberry Pi 4B. We kunnen dus alle video opnames van de nestkast monitoring op een plaats terug vinden en downloaden.

Om de installatie van Owncloud op de Raspberry Pi 4B te volgen:

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/File-sharing)

## Opstart python programma bij reboot Raspberry Pi 4B:

Hier leggen we uit op welke manieren je het python programma mee kan laten opstarten bij een reboot van de Raspberry Pi 4B.

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/Opstart-python-programma-bij-reboot-Raspberry-Pi-4B:)

## Wifi netwerk

Om met je cloud te verbinden in je tuin gaan we een netwerk installeren op de Raspberry Pi 4B. Dit netwerk is zo geïnstalleerd dat het geen internet toegang bied, maar je kan er wel mee naar je cloud surfen en je video opnames downloaden.

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/Wifi-netwerk)

## Script

Hier vind u het installatie script van de nestkast monitoring. Dit is gemakkelijk voor degene die alles in 1 klik willen installeren.

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/Script)

## Laatste configuratie stappen

Als laatste configuratie stappen moet je op de Raspberry Pi 4B de camera module en SSH enable om te kunnen communiceren. Als dit is gebeurd zal het gehele systeem werken. 

**Voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Laatste%20configuratie%20stappen/124851166_753864985338765_7080909226060974924_n.jpg)

## Filmpje gehele werking

**Hier vind u de link naar het filmpje van de gehele werking:**

[Klik hier](https://youtu.be/jhbMMHeMQJ0)



