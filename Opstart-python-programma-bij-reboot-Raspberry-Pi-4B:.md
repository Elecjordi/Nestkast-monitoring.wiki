## Python programma Nastkast monitoring

**Bij de reboot van de Raspberry Pi 4B een python programma mee laten opstarten zijn er 2 opties:**

* In de "rc-local" file mee laten opstarten (Bij de installatie stap voor stap mogelijk)
* Als bash-script laten opstarten (Mogelijkheid bij het installeren van de volledige installatie script)

### Met de file "rc-local" mee laten opstarten.

**Spring eerst naar de file "rc-local" en bewerk deze:**

`sudo nano /etc/rc.local`

**Voorbeeld van lijnen code die zijn toegevoegd aan "rc-local" beneden in de file:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20files%20die%20bewerkt%20zijn/rc-local.PNG)

### Als bash script laten runnen van uit installatie script:

**Als eerste gaan we een Unit File maken in de map waar dat de installatie script in staat:**

`touch bootstart.service`

**Dan gaan we de volgende lijnen code toevoegen in de file:**

`sudo nano bootstart.service`

**Voorbeeld lijnen code die toegevoegd zijn:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20files%20die%20bewerkt%20zijn/Boot.service.PNG)

**We maken ook nog een file "Nestkast.log" aan in de folder waar dat de installatie script ook in staat:**

`touch Nestkast.log`

**Hier komt telkens elke gebeurtenis in wanneer de Raspberry Pi 4B een video opname heeft gemaakt.**

**Hier ziet u een voorbeeld van de lijnen code in het installatie script. Deze lijnen code zullen het bash.script voor de opstart van het python programma bij reboot installeren:**  

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20files%20die%20bewerkt%20zijn/Bij%20reboot%20start%20python%20programma.PNG)

**Dit waren de manieren voor bij een reboot van de Raspberry Pi 4B het python programma mee te laten opstarten (gehele werking).**

## Bronnen:

**Opstart bij reboot python programma:**

* [Klik hier](https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/)

[Terug naar homepage](https://github.com/Elecjordi/Nestkast-monitoring/wiki)

 
