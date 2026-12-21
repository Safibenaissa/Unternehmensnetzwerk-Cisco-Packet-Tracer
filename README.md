# Unternehmensnetzwerk mit Cisco Packet Tracer

## 1. Projektbeschreibung

In diesem Projekt habe ich ein Unternehmensnetzwerk
für drei Abteilungen geplant und mit Cisco Packet
Tracer umgesetzt.

Das Netzwerk besteht aus der IT-Abteilung, der
Personalabteilung und dem Vertrieb.

Ziel des Projekts war es, die Abteilungen logisch
voneinander zu trennen, eine zentrale Verwaltung
der Netzwerkdienste zu ermöglichen und einen
sicheren Zugriff auf gemeinsame Ressourcen
bereitzustellen.

## 2. Projektziele

- Segmentierung des Netzwerks durch VLANs
- Kommunikation zwischen VLANs durch Inter-VLAN-Routing
- Automatische IP-Adressvergabe über DHCP
- Einrichtung der IP-Telefonie (VoIP)
- Bereitstellung zentraler Netzwerkdienste
- Absicherung des Netzwerks durch ACLs
- Sichere Fernverwaltung über SSH
- Simulation eines Internetzugangs mit NAT/PAT

## 3. Netzwerktopologie

Die folgende Abbildung zeigt die gesamte Netzwerkstruktur
des Unternehmens mit den verschiedenen Abteilungen,
den zentralen Netzwerkdiensten und der simulierten
Internetanbindung.

![Netzwerktopologie](bilder/22-Netzwerktopologie.png)

### Verwendete Netzwerkkomponenten

| Gerät | Modell | Anzahl |
|---|---|---:|
| Unternehmensrouter | Cisco 2811 | 1 |
| ISP-Router | Cisco 2811 | 1 |
| Switch | Cisco 2960 | 1 |
| Arbeitsplatzrechner | PC-PT | 6 |
| IP-Telefone | Cisco 7960 | 6 |
| Server | Server-PT | 2 |
## 4. IP-Adressierung und VLAN-Konzept

Um die verschiedenen Abteilungen logisch voneinander zu
trennen, habe ich das Unternehmensnetzwerk in sechs VLANs
unterteilt. Jedem VLAN wurde ein eigenes IPv4-Subnetz
zugewiesen.

### 4.1 VLAN-Übersicht

| VLAN-ID | Bezeichnung | Netzwerkadresse | Standardgateway |
|---|---|---|---|
| 10 | IT-Abteilung | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Personalabteilung | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Vertrieb | 192.168.30.0/24 | 192.168.30.1 |
| 40 | IP-Telefonie | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Servernetzwerk | 192.168.50.0/24 | 192.168.50.1 |
| 99 | Netzwerkverwaltung | 192.168.99.0/24 | 192.168.99.1 |

### 4.2 Statische IP-Adressen

| Gerät | IP-Adresse | Funktion |
|---|---|---|
| SW1 | 192.168.99.2 | Switch-Verwaltung |
| SRV-01 | 192.168.50.10 | DNS, HTTP, NTP, Syslog |
| R1 | 203.0.113.2/30 | WAN-Schnittstelle |
| ISP | 203.0.113.1/30 | Internetanbieter |
| Externer Webserver | 198.51.100.10/24 | Externe Webseite |

### 4.3 Inter-VLAN-Routing

Für die Kommunikation zwischen den VLANs habe ich
Router-on-a-Stick konfiguriert.

Die Verbindung zwischen dem Switch SW1 und dem Router R1
erfolgt über einen IEEE-802.1Q-Trunk. Dadurch können mehrere
VLANs über eine einzige physische Verbindung übertragen werden.

Für jedes VLAN wurde auf dem Router eine eigene
Subschnittstelle mit der entsprechenden Gateway-Adresse
eingerichtet.

### 4.4 Portzuordnung

| Switch-Port | Zuordnung | VLAN |
|---|---|---|
| Fa0/1 - Fa0/2 | IT-Abteilung | 10, 40 |
| Fa0/3 - Fa0/4 | Personalabteilung | 20, 40 |
| Fa0/5 - Fa0/6 | Vertrieb | 30, 40 |
| Fa0/7 | Interner Server | 50 |
| Fa0/24 | Trunk zum Router | 10, 20, 30, 40, 50, 99 |
## 5. Netzwerkdienste

Im Unternehmensnetzwerk habe ich verschiedene Netzwerkdienste
eingerichtet, um die Verwaltung der Endgeräte zu vereinfachen
und die interne Kommunikation zu ermöglichen.

### 5.1 DHCP – Dynamische IP-Adressvergabe

Der Router R1 übernimmt die Funktion des DHCP-Servers.
Für jedes Abteilungsnetz und das Sprach-VLAN wurde ein
eigener DHCP-Pool eingerichtet.

| DHCP-Pool | Netzwerk | Standardgateway |
|---|---|---|
| IT | 192.168.10.0/24 | 192.168.10.1 |
| HR | 192.168.20.0/24 | 192.168.20.1 |
| SALES | 192.168.30.0/24 | 192.168.30.1 |
| VOICE | 192.168.40.0/24 | 192.168.40.1 |

Die ersten zehn IP-Adressen jedes Subnetzes wurden von
der automatischen Vergabe ausgeschlossen und für statische
Zuweisungen reserviert.

Die Arbeitsplatzrechner erhalten automatisch ihre
IP-Adresse, Subnetzmaske, das Standardgateway und die
Adresse des DNS-Servers.

### 5.2 DNS – Namensauflösung

Auf dem internen Server SRV-01 habe ich einen DNS-Dienst
eingerichtet, damit die Mitarbeiter Webseiten über
Domainnamen aufrufen können.

| Domainname | IP-Adresse | Funktion |
|---|---|---|
| www.firma.test | 192.168.50.10 | Internes Firmenintranet |
| www.internet.test | 198.51.100.10 | Simulierte externe Webseite |

Die Namensauflösung wurde mit den Befehlen `nslookup`
und `ping` überprüft.

### 5.3 HTTP – Webdienste

Für das Unternehmen habe ich eine einfache Intranetseite
erstellt und auf dem internen Webserver bereitgestellt.

Zusätzlich wurde ein externer Webserver eingerichtet,
um den Internetzugang und die Funktion von NAT/PAT
zu testen.

- Internes Intranet: http://www.firma.test
- Externe Testseite: http://www.internet.test

### 5.4 VoIP – IP-Telefonie

Für die interne Kommunikation habe ich auf dem Router R1
Cisco CallManager Express (CME) konfiguriert.

Jeder Arbeitsplatz verfügt über ein IP-Telefon vom Typ
Cisco 7960 und einen angeschlossenen Arbeitsplatzrechner.

Die Sprachkommunikation erfolgt über ein separates
Voice-VLAN (VLAN 40).

| Abteilung | IP-Telefon | Durchwahl |
|---|---|---|
| IT | IT-Phone1 | 1004 |
| IT | IT-Phone2 | 1003 |
| Personalabteilung | HR-Phone1 | 1005 |
| Personalabteilung | HR-Phone2 | 1006 |
| Vertrieb | Vertrieb-Phone1 | 1002 |
| Vertrieb | Vertrieb-Phone2 | 1001 |

Über die DHCP-Option 150 erhalten die IP-Telefone
die Adresse des TFTP-Servers, von dem sie ihre
Konfigurationsdateien beziehen.

Die Zuordnung der Durchwahlnummern erfolgt anhand
der MAC-Adressen der IP-Telefone.
