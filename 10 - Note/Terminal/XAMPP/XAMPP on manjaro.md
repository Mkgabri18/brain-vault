---
title: "XAMPP su Manjaro (Installazione e Systemd)"
aliases: ["XAMPP Manjaro", "LAMPP Manjaro"]
tags: ["backend", "database", "devops", "documentation"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

 1. Install xampp sudo su $sudo chmod +x xampp- $./xampp- 
 2. Install net-tools $sudo pacman -S net-tools 
 3. Start-stop xampp 
	 $sudo /opt/lampp/lampp start or 
	 $sudo /opt/lampp/lampp startapache 
	 $sudo /opt/lampp/lampp startmysql 
	 $sudo /opt/lampp/lampp stopapache 
	 $sudo /opt/lampp/lampp stopmysql 
 4.  Autostart on boot 
	4.1.  Make file 
			$sudo nano /etc/systemd/system/xampp.service 
			######## 
			[Unit] 
			Description=XAMPP 
			[Service] 
			ExecStart=/opt/lampp/lampp start 
			ExecStop=/opt/lampp/lampp stop 
			Type=forking 
			[Install] 
			WantedBy=multi-user.target 
			########## 
	4.2 Enable . 
		   $systemctl enable xampp

## Note Correlate

- [[Lamp install]] — Configurazione manuale stack LAMP su Ubuntu/Debian