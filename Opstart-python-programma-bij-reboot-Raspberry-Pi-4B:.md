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



## Bronnen:

**Opstart bij reboot python programma:**

[Klik hier](https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/)
 
