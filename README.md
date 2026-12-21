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

![Netzwerktopologie](bilder/22.PNG)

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

#### Überprüfung der VLAN-Konfiguration

Mit dem Befehl `show vlan brief` habe ich die erstellten
VLANs und die Zuordnung der Switch-Ports überprüft.

![VLAN-Konfiguration](bilder/06.PNG)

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

#### Trunk-Konfiguration

Die folgende Abbildung zeigt die aktive Trunk-Verbindung
zwischen SW1 und R1 sowie die zugelassenen VLANs.

![Trunk-Konfiguration](bilder/07.PNG)

#### Überprüfung der Subschnittstellen

Mit dem Befehl `show ip interface brief` habe ich
die IP-Adressen und den Betriebszustand der
Subschnittstellen überprüft.

![Inter-VLAN-Routing](bilder/08.PNG)

### 4.4 Portzuordnung

| Switch-Port | Zuordnung | VLAN |
|---|---|---|
| Fa0/1 - Fa0/2 | IT-Abteilung | 10, 40 |
| Fa0/3 - Fa0/4 | Personalabteilung (HR) | 20, 40 |
| Fa0/5 - Fa0/6 | Vertrieb | 30, 40 |
| Fa0/7 | Interner Server | 50 |
| Fa0/24 | Trunk zum Router | 10, 20, 30, 40, 50, 99 |

<details>
<summary>📷 Routingtabelle anzeigen</summary>

Die Routingtabelle zeigt die direkt verbundenen Netzwerke
und die konfigurierte Standardroute zum Internetanbieter.

![Routingtabelle](bilder/05.PNG)

</details>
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
#### Überprüfung der DHCP-Konfiguration

Die folgende Abbildung zeigt die automatisch vergebenen
IP-Adressen der Arbeitsplatzrechner und IP-Telefone.

![DHCP-Adressvergabe](bilder/09.PNG)

<details>
<summary>IP-Konfiguration eines Arbeitsplatzrechners anzeigen</summary>

Mit dem Befehl `ipconfig /all` habe ich die automatisch
zugewiesenen Netzwerkparameter überprüft.

![IP-Konfiguration](bilder/21.PNG)

</details>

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

 #### Überprüfung der Namensauflösung

Mit dem Befehl `nslookup` habe ich die Namensauflösung
der internen und externen Webseite getestet.

![DNS-Namensauflösung](bilder/04.PNG)

### 5.3 HTTP – Webdienste

Für das Unternehmen habe ich eine einfache Intranetseite
erstellt und auf dem internen Webserver bereitgestellt.

Zusätzlich wurde ein externer Webserver eingerichtet,
um den Internetzugang und die Funktion von NAT/PAT
zu testen.

- Internes Intranet: http://www.firma.test
- Externe Testseite: http://www.internet.test
#### Internes Firmenintranet

Die interne Webseite ist über den Domainnamen
`www.firma.test` erreichbar und stellt den Mitarbeitern
Informationen über die verschiedenen Abteilungen bereit.

![Firmenintranet](bilder/03.PNG)

#### Überprüfung des HTTP-Dienstes

Die folgende Abbildung zeigt den erfolgreichen Aufruf
der externen Webseite über den Browser eines
Arbeitsplatzrechners.

![HTTP-Webdienst](bilder/02.PNG)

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
| Personalabteilung (HR) | HR-Phone1 | 1005 |
| Personalabteilung (HR) | HR-Phone2 | 1006 |
| Vertrieb | Vertrieb-Phone1 | 1002 |
| Vertrieb | Vertrieb-Phone2 | 1001 |

Über die DHCP-Option 150 erhalten die IP-Telefone
die Adresse des TFTP-Servers, von dem sie ihre
Konfigurationsdateien beziehen.

Die Zuordnung der Durchwahlnummern erfolgt anhand
der MAC-Adressen der IP-Telefone.

#### Überprüfung der IP-Telefonie

Zur Überprüfung der internen Kommunikation habe ich
ein Telefongespräch zwischen der IT-Abteilung und
der Personalabteilung durchgeführt.

| Teilnehmer | Abteilung | Durchwahl |
|---|---|---|
| Anrufer | IT | 1004 |
| Empfänger | Personalabteilung (HR) | 1006 |

![VoIP-Telefongespräch](bilder/11.PNG)

## 6. Netzwerksicherheit

Um das Unternehmensnetzwerk vor unbefugten Zugriffen zu
schützen, habe ich verschiedene Sicherheitsmaßnahmen auf
Layer 2 und Layer 3 implementiert.

### 6.1 SSH – Sichere Fernverwaltung

Für die sichere Fernverwaltung des Routers R1 und des
Switches SW1 habe ich SSH Version 2 eingerichtet.

Folgende Sicherheitsmaßnahmen wurden umgesetzt:

- Verschlüsselte Fernverwaltung über SSH
- Deaktivierung des Telnet-Zugriffs
- Lokale Benutzerauthentifizierung
- Beschränkung auf drei Authentifizierungsversuche
- Automatische Abmeldung nach fünf Minuten Inaktivität
- Beschränkung des administrativen Zugriffs auf die IT-Abteilung

Für die Verwaltung der Netzwerkgeräte wurde ein separates
Management-VLAN (VLAN 99) eingerichtet.

| Gerät | Management-IP | Protokoll |
|---|---|---|
| R1 | 192.168.99.1 | SSH |
| SW1 | 192.168.99.2 | SSH |

#### Erfolgreicher SSH-Zugriff aus der IT-Abteilung

![SSH-Zugriff](bilder/12.PNG)

#### Verweigerter Zugriff aus der Personalabteilung

![Zugriff verweigert](bilder/13.PNG)

### 6.2 ACLs – Zugriffskontrolllisten

Zur Kontrolle des Netzwerkverkehrs habe ich Standard-ACLs
und erweiterte ACLs konfiguriert.

Eine Standard-ACL beschränkt den SSH-Zugriff auf Geräte
aus dem IT-Netzwerk.

Erweiterte ACLs regeln die Kommunikation zwischen den
verschiedenen Abteilungen.

#### Zugriffsrichtlinien

| Quelle | IT | HR | Vertrieb | Server | Management |
|---|---|---|---|---|---|
| IT | Erlaubt | Erlaubt | Erlaubt | Erlaubt | Erlaubt |
| HR | Gesperrt | Erlaubt | Gesperrt | Erlaubt | Gesperrt |
| Vertrieb | Gesperrt | Gesperrt | Erlaubt | Erlaubt | Gesperrt |

Die Tabelle beschreibt die vorgesehenen Zugriffsrechte
für neu initiierte Verbindungen.

Die IT-Abteilung kann zur Fehlerdiagnose die Rechner
der anderen Abteilungen erreichen. Entsprechende
ICMP-Antworten und TCP-Rückmeldungen werden zugelassen.

Die Personalabteilung und der Vertrieb haben weiterhin
Zugriff auf die gemeinsamen Netzwerkdienste und das
simulierte Internet.

#### Überprüfung der Zugriffskontrolllisten

Die folgende Abbildung zeigt die konfigurierten ACLs
und die zugehörigen Trefferzähler.

![Zugriffskontrolllisten](bilder/14.PNG)

### 6.3 Port Security

Um den Anschluss nicht autorisierter Geräte einzuschränken,
habe ich Port Security auf den Access-Ports des Switches
aktiviert.

| Switch-Port | Maximale MAC-Einträge | Verletzungsmodus |
|---|---|---|
| Fa0/1 – Fa0/6 | 3 | Restrict |
| Fa0/7 | 1 | Restrict |

Durch die Funktion Sticky MAC lernt der Switch die
MAC-Adressen der angeschlossenen Geräte automatisch.

Für die Arbeitsplätze wurden bis zu drei sichere
MAC-Einträge zugelassen, da sich ein IP-Telefon und
ein Computer denselben Switch-Port teilen und das
Telefon in mehreren VLANs gelernt werden kann.

Im Modus Restrict werden unzulässige Datenframes
verworfen und Sicherheitsverletzungen gezählt,
während der Port aktiv bleibt.

#### Überprüfung der Port Security

![Port Security](bilder/17.PNG)

### 6.4 PortFast und BPDU Guard

Auf den Endgeräteanschlüssen des Switches habe ich
PortFast und BPDU Guard aktiviert.

- PortFast ermöglicht die schnelle Aktivierung der
  Datenweiterleitung an Endgeräteanschlüssen.
- BPDU Guard schützt das Netzwerk vor unerwarteten
  Spanning-Tree-Nachrichten.

Empfängt ein geschützter Port eine BPDU, wird dieser
automatisch in den Zustand Err-Disabled versetzt.

Diese Sicherheitsmaßnahme reduziert das Risiko von
Netzwerkschleifen durch zusätzlich angeschlossene Switches.

#### Überprüfung von PortFast und BPDU Guard

![BPDU Guard](bilder/18.PNG)

### 6.5 DHCP Snooping

Zum Schutz vor nicht autorisierten DHCP-Servern habe ich
DHCP Snooping auf dem Switch SW1 eingerichtet.

DHCP Snooping wurde für die VLANs 10, 20, 30 und 40
aktiviert.

| Schnittstelle | Funktion | Vertrauensstatus |
|---|---|---|
| Fa0/1 – Fa0/6 | Arbeitsplätze und IP-Telefone | Untrusted |
| Fa0/7 | Interner Server | Untrusted |
| Fa0/24 | Verbindung zum DHCP-Router | Trusted |

Da der Router R1 die IP-Adressen vergibt, wurde
ausschließlich der Trunk-Port Fa0/24 als vertrauenswürdig
konfiguriert.

Die DHCP-Snooping-Binding-Tabelle enthält Informationen
über IP-Adressen, MAC-Adressen, VLANs und die zugehörigen
Switch-Ports.

#### Überprüfung der DHCP-Snooping-Binding-Tabelle

![DHCP Snooping](bilder/10.PNG)

## 7. Internetanbindung und NAT/PAT

Zur Simulation eines Internetzugangs habe ich das
Unternehmensnetzwerk um einen ISP-Router und einen
externen Webserver erweitert.

### 7.1 WAN-Konfiguration

Die Verbindung zwischen dem Unternehmensrouter R1 und
dem Internetanbieter erfolgt über ein separates
IPv4-Subnetz mit einer /30-Subnetzmaske.

| Gerät | Schnittstelle | IP-Adresse |
|---|---|---|
| Unternehmensrouter R1 | Fa0/1 | 203.0.113.2/30 |
| ISP-Router | Fa0/0 | 203.0.113.1/30 |
| ISP-Router | Fa0/1 | 198.51.100.1/24 |
| Externer Webserver | Fa0 | 198.51.100.10/24 |

### 7.2 Standardroute

Damit der Unternehmensrouter externe Netzwerke erreichen
kann, habe ich eine statische Standardroute eingerichtet.

    ip route 0.0.0.0 0.0.0.0 203.0.113.1

Datenpakete, für die keine spezifischere Route vorhanden
ist, werden an den ISP-Router weitergeleitet.

### 7.3 NAT Overload (PAT)

Durch die Konfiguration von PAT (Port Address Translation)
können mehrere Arbeitsplatzrechner gleichzeitig eine
gemeinsame externe IPv4-Adresse nutzen.

| Abteilung | Privates Netzwerk | Externe IP-Adresse |
|---|---|---|
| IT | 192.168.10.0/24 | 203.0.113.2 |
| Personalabteilung (HR)| 192.168.20.0/24 | 203.0.113.2 |
| Vertrieb | 192.168.30.0/24 | 203.0.113.2 |

Die Standard-ACL 15 legt fest, welche internen Netzwerke
für die Adressübersetzung berücksichtigt werden.

#### Überprüfung der NAT-Übersetzungen

Mit den Befehlen `show ip nat translations` und
`show ip nat statistics` habe ich die Adressübersetzungen
auf dem Unternehmensrouter überprüft.

![NAT-Übersetzungen](bilder/01.PNG)

### 7.4 Überprüfung der Internetverbindung

Der erfolgreiche Aufruf der externen Webseite
`www.internet.test` bestätigt die Erreichbarkeit des
externen Webservers über die simulierte Internetverbindung.

![Externe Webseite](bilder/02.PNG)

## 8. Netzwerküberwachung

Für die zentrale Überwachung der Netzwerkgeräte habe ich
die Dienste Syslog und NTP auf dem internen Server
SRV-01 eingerichtet.

| Dienst | Server-IP | Protokoll | Port |
|---|---|---|---|
| Syslog | 192.168.50.10 | UDP | 514 |
| NTP | 192.168.50.10 | UDP | 123 |

### 8.1 Syslog – Zentrale Protokollierung

Mithilfe von Syslog werden Ereignismeldungen der
Netzwerkgeräte zentral auf dem Server gesammelt.

Dadurch lassen sich unter anderem folgende Ereignisse
nachvollziehen:

- Änderungen des Schnittstellenstatus
- Verbindungsunterbrechungen
- Konfigurationsänderungen
- Sicherheitsverletzungen

#### Überprüfung der Syslog-Funktion

Zum Testen der Konfiguration habe ich eine temporäre
Loopback-Schnittstelle auf dem Router erstellt und
deren Status geändert.

Die entsprechenden Ereignismeldungen wurden erfolgreich
an den Syslog-Server übertragen.

![Syslog-Protokollierung](bilder/19.PNG)

### 8.2 NTP – Zeitsynchronisierung

Das Network Time Protocol (NTP) ermöglicht die
Synchronisierung der Systemzeit von Netzwerkgeräten.

Als zentralen Zeitserver habe ich SRV-01 mit der
IP-Adresse 192.168.50.10 verwendet.

Eine einheitliche Systemzeit ist besonders wichtig,
um Netzwerkereignisse zeitlich korrekt zuzuordnen
und die Fehlersuche zu erleichtern.

#### Überprüfung der Zeitsynchronisierung

Zur Überprüfung der NTP-Konfiguration habe ich folgende
Befehle verwendet:

- `show clock`
- `show ntp associations`
- `show ntp status`

![NTP-Zeitsynchronisierung](bilder/20.PNG)

## 9. Funktionstests

Nach Abschluss der Konfiguration habe ich verschiedene
Funktionstests durchgeführt, um die Erreichbarkeit der
Netzwerkgeräte und die Wirksamkeit der Sicherheitsmaßnahmen
zu überprüfen.

### 9.1 Überprüfung der Netzwerksegmentierung

Von einem Arbeitsplatz der Personalabteilung habe ich
die Erreichbarkeit der anderen Abteilungen und der
gemeinsamen Netzwerkdienste getestet.

![Netzwerksegmentierung](bilder/15.PNG)

#### Weitere Verbindungstests

![Verbindungstests](bilder/15.1.PNG)

Die Kommunikation mit der IT-Abteilung und dem Vertrieb
wird durch die erweiterten ACLs eingeschränkt.
Der Zugriff auf die internen und externen Webserver
bleibt weiterhin möglich.

### 9.2 Überprüfung der Erreichbarkeit aus dem IT-Netzwerk

Die IT-Abteilung benötigt für die Administration und
Fehlerdiagnose Zugriff auf die verschiedenen Netzwerke.

Mit dem Befehl `ping` habe ich die Erreichbarkeit der
Arbeitsplatzrechner und der Management-Schnittstelle
des Switches überprüft.

![Erreichbarkeit aus dem IT-Netzwerk](bilder/16.PNG)

### 9.3 Übersicht der erwarteten Testergebnisse

| Test | Erwartetes Ergebnis |
|---|---|
| IT → Personalabteilung | ✅ Erlaubt |
| IT → Vertrieb | ✅ Erlaubt |
| IT → Management-VLAN | ✅ Erlaubt |
| Personalabteilung → IT | ❌ Gesperrt |
| Personalabteilung → Vertrieb | ❌ Gesperrt |
| Vertrieb → Personalabteilung | ❌ Gesperrt |
| Personalabteilung → Management-VLAN | ❌ Gesperrt |
| Alle Abteilungen → Interner Server | ✅ Erlaubt |
| Alle Abteilungen → Externer Webserver | ✅ Erlaubt |
| SSH-Zugriff aus dem IT-Netzwerk | ✅ Erlaubt |
| SSH-Zugriff aus anderen Abteilungen | ❌ Gesperrt |
| Interne IP-Telefonie | ✅ Möglich |
| Automatische IP-Adressvergabe | ✅ Möglich |
| DNS-Namensauflösung | ✅ Möglich |

## 10. Fehleranalyse und Problemlösung

Während der Umsetzung des Projekts sind verschiedene
Netzwerkprobleme aufgetreten. Durch eine systematische
Fehlersuche konnte ich die möglichen Ursachen eingrenzen
und die Funktion der betroffenen Dienste wiederherstellen.

### 10.1 Probleme bei der DNS-Namensauflösung

**Problem**

Der interne Webserver war über seine IP-Adresse
192.168.50.10 erreichbar, jedoch nicht über den
Domainnamen www.firma.test.

**Fehleranalyse**

Zur Eingrenzung des Problems habe ich folgende
Befehle verwendet:

- `ipconfig /all`
- `ping 192.168.50.10`
- `nslookup www.firma.test`

Die IP-Konfiguration war korrekt und der DNS-Server
erreichbar. Die Namensauflösung lieferte jedoch die
Fehlermeldung „Non-existent domain“.

**Lösung**

Ich habe die DNS-Einträge überprüft und den DNS-Dienst
neu gestartet. Anschließend konnte der Domainname
erfolgreich aufgelöst werden.

### 10.2 Erreichbarkeit des Management-VLANs

**Problem**

Die Management-IP-Adresse des Switches SW1
(192.168.99.2) war vom IT-Arbeitsplatz aus nicht
erreichbar.

**Fehleranalyse**

Mit folgenden Befehlen habe ich die Konfiguration
und den Betriebszustand überprüft:

- `show vlan brief`
- `show ip interface brief`
- `show interfaces trunk`
- `show spanning-tree vlan 99`

Dabei stellte ich fest, dass die virtuelle
VLAN-Schnittstelle den Zustand „up/down“ aufwies.

**Lösung**

Nach der Überprüfung der VLAN-, Trunk- und
Spanning-Tree-Konfiguration wurde die virtuelle
Schnittstelle erneut überprüft und die Verbindung
erfolgreich hergestellt.

### 10.3 Registrierungsprobleme bei der IP-Telefonie

**Problem**

Zwei IP-Telefone der Personalabteilung erhielten
keine Durchwahlnummern mehr.

**Fehleranalyse**

Ich habe die DHCP-Adressvergabe, die Voice-VLAN-
Konfiguration und die Port-Security-Einstellungen
untersucht.

Dazu habe ich folgende Befehle verwendet:

- `show ip dhcp binding`
- `show cdp neighbors`
- `show port-security`
- `show port-security address`
- `show interfaces switchport`

Beide Telefone wurden vom Switch erkannt, hatten
jedoch keine entsprechenden DHCP-Einträge.

**Lösung**

Zur Eingrenzung der Ursache habe ich Port Security
an den betroffenen Schnittstellen vorübergehend
deaktiviert und die IP-Telefone neu gestartet.

Anschließend erhielten beide Telefone wieder ihre
Durchwahlnummern 1005 und 1006.

Da beide Maßnahmen gemeinsam durchgeführt wurden,
konnte die genaue Ursache nicht eindeutig bestimmt
werden.
