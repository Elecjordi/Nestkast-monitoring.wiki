# Installeren van Owncloud op Raspberry Pi 4B

![Owncloud](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b6/OwnCloud2-Logo.svg/1200px-OwnCloud2-Logo.svg.png)

**Als eerste gaan we kijken of de Raspberry Pi 4B up to date is en gaan we een webserver downloaden (apache2). Deze zal de ownCloud-interface bedienen:**

`sudo apt-get update`

`sudo apt-get upgrade` 

`sudo apt-get install apache2`

**Vervolgens gaan we met volgende commando's een aantal hulpbibliotheken installeren van php7.4:**

`sudo apt install -y apt-transport-https lsb-release ca-certificates wget`

`sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg`

`echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list`

`sudo apt update`

`sudo apt install php7.4`

`sudo apt install php7.4-cli php7.4-fpm php7.4-bcmath php7.4-curl php7.4-gd php7.4-intl php7.4-json php7.4-mbstring php7.4-mysql php7.4-opcache php7.4-sqlite3 php7.4-xml php7.4-zip`

**Als dit is gebeurd gaan we de webserver (apache2) herstarten met volgend commando:**

`sudo service apache2 restart`

**We zien nu volgend voorbeeld dat apache2 webserver werkend is:**

![apache2 werkend](https://i.stack.imgur.com/1NOHl.jpg)

**We gaan nu naar de map "html" waar dat we de "index.html" file verwijderen:**

`cd /var/www/html`

`sudo rm index.html`

**Nu gaan we de software van Owncloud downloaden in een zip bestand. Dit gaan we downloaden en vervolgens uitpakken in de map "html":**

`sudo wget https://download.owncloud.org/community/owncloud-complete-20200731.zip`

`sudo unzip owncloud-complete-20200731.zip`

**Als dit is gebeurd springen we naar de map "onwcloud" waar dat we de map "data" in aanmaken:**

`cd /var/www/html/owncloud`

`sudo mkdir data`

**Voor deze map "data" geven we apache2-machtigingen om deze te gebruiken met het volgend commando:**

`sudo chown -R www-data:www-data /var/www/`

**Als alles goed is geïnstalleerd krijgen we nu volgend login scherm te zien.** 

**Surf naar "ipadres/owncloud":**

![Owncloud login](https://www.howtoforge.com/images/owncloud_debian_jessie/owncloud_install.png)


**Nu gaan we MySQL/MariaDB (database) software downloaden met volgende commando:**

`sudo apt install mariadb-server`

**Als deze database software is gedownload gaan we nu een database aanmaken in MariaDB met deze commando's:**

`sudo mysql -u root -p`

**Nu zal er een passwoord gevraagd worden om in te loggen bij MariaDB. Geef het passwoord in waar dat je mee inlogt op SSH bij Raspberry Pi 4B**

**Als je bent ingelogd gaan we verder met de database aanmaken. Geef bv als newuser "pi" in en het passwoord kies je zelfs wat je gemakkelijk kan onthouden:**

`CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';`

**Dan gaan we de database naam instellen kies je eigen database naam:**

**Kijk voor het juist typen van het commando op deze site bij het gedeelte database aanmaken:** [Klik hier](https://learn.pi-supply.com/make/build-your-own-cloud-storage-file-server-with-a-raspberry-pi/)

`CREATE DATABASE `database_name`;`

**Nu gaan we de nodige rechten toekennen zodat de nieuwe gebruiker deze database kan gebruiken. Geef je eigen database_name en 'newuser' in het onderstaande commando '@'localhost' laten we staan:**

`GRANT ALL PRIVILEGES ON database_name.* TO 'newuser'@'localhost';`

**Sluit nu de MariaDB command line mooi af met dit commando:**

`exit`

**Als de MariaDB database is aangemaakt geven we al de gegevens juist in bij de inlog pagina van Owncloud:** 

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20inlog%20voorbeelden/Inlog%20test%20owlcloud.PNG)
**voor een voorbeeld**

**Als alles juist in ingevuld van inlog gegevens owncloud zal er een account aangemaakt worden. Dit kan even duren vervolgens krijg je het inlog scherm te zien, vul hier je inlog gegevens in en je owncloud account is aangemaakt:**

**Voorbeeld inlog scherm:** 

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20inlog%20voorbeelden/Inlog%20venster%20Owncloud.PNG)

**Voorbeeld als je account is aangemaakt:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20inlog%20voorbeelden/Account.PNG)

**Als je account is toegevoegd moet je de map waar dat je video opnames in komen nog koppelen aan owncloud. Voor dit mogelijk te maken zullen we eerst een lijn code moeten toevoegen in de map "config.php".

**Eerst springen we naar de map:**

`cd /var/www/html/owncloud/config`

**Dan gaan we de file "config.php" bewerken en de lijnen code helemaal beneden plaatsen om lokaal toegankelijk te maken:**

`sudo nano config.php`

**Voorbeeld van de lijnen code die moeten worden toegevoegd:** 

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20files%20die%20bewerkt%20zijn/Lokaal%20toegankelijk%20maken.PNG)

**Als dit is gebeurd gaan we nu de map toevoegen op owncloud. Dat gaan we doen door op instellingen en beheerder opslaglimiet te klikken, dan gaan we de map toevoegen. We geven de naam, externe opslag (op lokaal zetten) en de Configuratie (Het pad naar de map dat je wilt toevoegen):**

**Voor een voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20files%20die%20bewerkt%20zijn/Map%20lokaal%20toevoegen%20owncloud.PNG)


**Nu zal je zien dat de map "Vogelkast" is toegevoegd:**

**Voor een voorbeeld:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20inlog%20voorbeelden/Account.PNG)

**Als je Raspberry Pi 4B een ander netwerk zou krijgen, vergeet dat ook niet het IP adres te veranderen of toe te voegen. Dit doe je in de map "config.php" om owncloud werkend te houden:**

**Spring eerst naar deze map:**

`cd /var/www/html/owncloud/config` 

**Bewerkt dan de file "config.php" voor het ip adres toe te voegen of te veranderen:**

`sudo nano config.php`

**voor en voorbeeld van het ip toevoegen of veranderen in de file van boven:**

[Klik hier](https://github.com/Elecjordi/Nestkast-monitoring/blob/main/Owncloud%20files%20die%20bewerkt%20zijn/Ip%20adres%20veranderen%20of%20toevoegen%20voor%20een%20goede%20werking.PNG)

**Zo nu is owncloud geïnstalleerd en klaar voor gebruik. Speel het python programma "Nestkast.py" af en er zullen video opnames gemaakt worden bij beweging:**

`sudo python Nestkast.py`

**Om de video opnames te kunnen afspelen heb je VLC media player nodig. Je kan deze media player downloaden met onderstaande link:**

[Klik hier](https://www.videolan.org/vlc/index.nl.html)

## Bronnen:

**Installatie owncloud:**

* Tutorial:

[Klik hier](https://learn.pi-supply.com/make/build-your-own-cloud-storage-file-server-with-a-raspberry-pi/)

* Owncloud website zip:

[Klik hier](https://owncloud.com/download-server/)

**Installatie MariaDB:**

[Klik hier](https://pimylifeup.com/raspberry-pi-mysql/)

[Terug naar homepage](https://github.com/Elecjordi/Nestkast-monitoring/wiki)

















