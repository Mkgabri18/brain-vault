---
title: "Installare LAMP (Apache, MySQL, PHP, WordPress) su Linux"
aliases: ["LAMP Install", "Apache MySQL PHP Linux"]
tags: ["backend", "database", "devops", "documentation"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Install Lampp on Linux

Per installare [[Wordpress|wordpress]] su linux utilizzo lo stack LAMP

### Installo il server cliente Apache
Da terminale:
```bash
sudo apt install apache2 -y
```
Per ottenere il server in locale che regge wordpress, se voglio verificare lo stato del servizio apache :
```bash
sudo systemctl status apache2.service
```
o
```bash
sudo service apache2 status
```

Nella cartella */etc/apache2/*  ci sono sottocartelle per configurazioni, mods e siti; avviabili e abilitati.
Primo passo, avilitare il modulo **ssl** `sudo a2enmod ssl` , vedrò che nella cartella enabled si aggiunge il modulo SSL.
Poi nella cartella *sites-available* creo un file **'sito1.conf'** copiato da **'000-default.conf'**
per modificarlo:

	ServerName sito1
	ServerAlias local.sito1
	
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html/sito1/public

	ErrorLog /var/www/html/sito1/error.log
	CustomLog /var/www/html/sito1/access.log combined

Lo abilito con `sudo a2ensite sito1.conf`

Nella cartella */var/ww/html* creo la rispettiva cartella ***sito1/public/index.html***
 reload `sudo systemctl restart apache2.service` per far partire tutti i cambi.
 
Per vedere la pagina nel browser, devo andare a configurare in */etc/hosts* ed aggiungere  *127.0.0.1  local.sito1* in modo che l'alias punti al mio localhost

### Installo MySql
```bash
sudo apt install mysql-server
```
Mi serve per creare e gestire i diversi databases 

#### Config secure mysql
```bash
sudo mysql_secure_installation
```
Per settare la password del DB in, in fatti di seguito mi chiede una password root: "ACCOUNT_LINUX"

In seguito richiede una serie diconfigurazioni che per default risponderà con Y.

Creo un nuovo utente con pass **sha2** per mysql:
CREATE USER 'gabriel'@'localhost'  IDENTIFIED BY 'mkgabri18';
questo utente con questo tipo di password potrebbe creare problemi con certe versioni di php.

Creo un utente con pass **native** per mysql:
CREATE USER 'gabrielC'@'localhost' IDENTIFIED WITH mysql_native_password BY 'mkgabri18';

 Garantire i permessi agli utenti:
 GRANT ALL PRIVILEGES ON *.* TO 'gabriel'@'localhost' WITH GRANT OPTION;

ripulisco la memoria dai comandi precedenti con:
FLUSH PRIVILEGES

per dare permessi specifici:
 GRANT SELECT, INSERT, UPDATE ON *.* TO 'gabrielC'@'localhost';

Entrare in mysql con uno specifico user:
sudo -u gabriel -p

#### Installo PHP
```bash
sudo apt install php -y
```
di solito installa l'ultima versione di php nei repository ( attuale 7.4)

Però se voglio installare la verione 8
```bash
sudo apt install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt install php8.0
```

Fino a qui abbiamo l'integrazione di php come moduo di Apache, ora vado a integrare il modulo di mysql
```bash
sudo apt install php8.0-mysql
sudo systemctl restart apache2.service
```

Per verificare se i dati nel DB siano trasmessi modifico il file test.php creato precedentemente in */var/www/html/* con il seguente codice:

	$dsn = 'mysql:host=localhost:dbname=bd1;charset=utf8';
	$PDO = new PDO($dsn, 'gabriel', 'mkgabri18');
	$ris = $PDO->query('SELECT * FROM clienti');

	foreach($ris as $cliente) {
	        echo $cliente['nome'];
	}

### Permessi 
Per Ggarantire al apache di poter creare file e cartelle gli dobbiamo dare i permessi.

```bash
sudo chown -R linuxlite:www-data /var/www/html
```
così sto dicendo che l'utente linuxlite ha i permessi per tale cartella.

```bash
sudo chmod -R 775 /var/www/html
```
e così gli do i permessi di scrittura e lettura

### Config .htaccess
Conviene una volta creato un sito configurare anche il virtualhost attraverso il fiel .htaccess che ltro non è che un contenitore di regole e comportamentio per certe occasioni ( reindirizzaenti...)

N.B. se voglio creare un altro virtualhost vado in */etc/apache2/sites-available* e crep un altro file di configurazione; in questo caso ho creato **app1.conf**

#### Download wordpress
Per avere la gestione di scarica e unzip direttamente da terminale utilizzo **wget** che installeo attraverso in comando:
```bash
sudo apt install wget -y
```

Di seguito scarico il zip di wordpress
```bash
wget 'PATH_LINK_PRESO_DAL_SITO'
```
Scompatto l'archivio zip con **unzip**
```bash
sudo apt install unzip -y
unzip 'ARCHIVIO_SCARICATO'
```

Mi muovo dentro la cartella wordpress appena scompattata per copiare i file dentro il sistema
```bash
sudo cp -rf  * /var/www/html
```
Poi vado nella cartella in cui ho copiato i file di wordpress '/var/www/html' e elimino **index.html**

```bash
sudo rm -rf index.html
```

#### Installa php modules
```bash
sudo apt install php-mysql php-cgi php-cli php-gd
```
In seguito faccio ripartire i server di apache
```bash
sudo systemctl restart apache2`
```
Abilito i permessi dai file
```bash
sudo chown -R www-data:www-data /var/html/
```

#### Entrare sul sito wordpress
Guardo l'indirizzo da terminale `ip a`

#### Config wordpress
```bash
sudo mysql -u root -p
```
per settare la password di mysql e DB
- create database wordpress;
- show databases; //per vedere i database esistenti.
- select User, Host, plugin from mysql.user;  // per mostrare tutti gli utenti creati
- create user "wordpress"@"%" identified by "password";
- grant all privileges on \*.\* to "wordpress"@"%" with grant option;
- flush privileges

Sulla pagina locale  setto:
Database name: wordpress
username: wordpress
password: password
Database host: localhost
Table Prefix: wp_

N.B. dal sito di configurazione ufficiale creo il nome del sito, username e password, email

Se voglio plugin o temi devo abilitare il redirezzionamento alla cartella **wp-content** in modo che wordpress non mi chieda le credenziali ftp.

Cioè nel file **wp-config.php** devo inserire `define('FS_METHOD', redirect);`

### Start/Stop Apache
`sudo service apache2 start` per avviare apache 
`sudo service apache2 stop` per fermare apache

## Note Correlate

- [[XAMPP on manjaro]] — Installazione e gestione XAMPP su Manjaro
- [[Wordpress]] — Guida rapida a WordPress Playground nel browser




