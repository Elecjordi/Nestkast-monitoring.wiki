# Welkom bij het project Nestkast-monitoring!
In dit project is het de bedoeling dat we een monitoring gaan doen van een nestkast voor steenuiltjes.
Dit omdat deze uiltjes weinig nestmogelijk-heden hebben. We gaan het project aanpakken door een Raspberry Pi 4B te gebruiken als klein computertje en hier video beelden op te verzamelen. Dit gaan we doen door bij het telkens binnenvliegen van een steenuiltje dit te detecteren. De detectie zal gebeuren met een infrarood pir sensor die beweging detecteert. 

De video opnames zullen gemaakt worden met een camera module die op de Raspberry Pi 4B aangesloten kan worden. Deze opnames zullen zichtbaar worden en downloadbaar van op een cloud. De cloud zal draaien op de Raspberry Pi 4B waarmee verbonden kan worden aan de hand van ook een draaiend netwerk op de Raspberry pi 4B.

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
[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/File-sharing)

## Wifi netwerk
[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/Wifi-netwerk)

## Script
[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/wiki/Script)