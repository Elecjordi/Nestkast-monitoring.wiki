## Hier vind u het installatie script

**Om het installatie script in 1 klik te installeren met alle nodige files. Type dan dit commando in de command line van de Raspberry Pi 4B en enter:** 

`git clone https://github.com/Elecjordi/Nestkast-monitoring.git`

**Je zal nu zien dat de map "Nestkast-monitoring" is verschenen in de map "/home/pi":**

**Voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Script%20files/Nestkast-monitoring.JPG)

**Spring nu in deze map:**

`cd Nestkast-monitoring`

**Daar zien we de zip file "Nestkast-monitoring.zip" in staan deze unzipe we nu met het commando:**

**Voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Script%20files/Nestkast-monitoring-zip.JPG)


`sudo unzip Nestkast-monitoring.zip`


**Als deze file nu unzipt is komt de map "Nestkast-monitoring" tevoorschijn:**

**Voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Script%20files/Unzipte%20file.JPG)

**Spring nu in deze map en je ziet al de installatie files staan:**

`cd Nestkast-monitoring`

**Voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Script%20files/Files%20script.JPG)

**Je ziet nu in deze map de installatie script file staan "Nestkast-monitoring.sh". Geeft deze file de rechten om alles te kunnen installeren:**

`sudo chmod 777 Nestkast-monitoring.sh`

**Voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Script%20files/File%20rechten%20geven.JPG)

**Als deze file nu de rechten heeft om alles te kunnen installeren voer deze dan uit met het commando:**

`./Nestkast-monitoring.sh`

**Als het installatie script nu vraagt om iets te installeren of te overschrijven. Antwoord dan op alles "yes".**

**Nu het installatie script is geïnstalleerd check dan eerst de file "config.php" of dat het ip adres van de Raspberry Pi 4B hier instaat.

**Check je ip adres met het commando:**

`ifconfig`

**Spring dan naar de file "config.php":**

`cd /var/www/html/owncloud`

**Bewerk dan de file "config.php" en check of je ip adres van je pi er in staat of verander deze.**

**Voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20files%20die%20bewerkt%20zijn/Ip%20adres%20veranderen%20of%20toevoegen%20voor%20een%20goede%20werking.PNG)

**Als dit gebeurd is surf dan naar "ipadres/owncloud" en je zal het inlog scherm van owncloud zien. Vul hier je inlog gegevens in en je owncloud account zal gemaakt worden.**

**Voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20inlog%20voorbeelden/Inlog%20venster%20Owncloud.PNG)

**Volledige installatie script voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/tree/main/Installatie%20script%20nestkast%20monitoring)

