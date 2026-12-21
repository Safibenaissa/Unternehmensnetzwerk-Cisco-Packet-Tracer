# Unternehmensnetzwerk mit Cisco Packet Tracer

In diesem Projekt habe ich ein Unternehmensnetzwerk für drei
Abteilungen geplant, konfiguriert und abgesichert.
Der Schwerpunkt liegt auf Netzwerksegmentierung, zentralen
Netzwerkdiensten, IT-Sicherheit und systematischer Fehlersuche.

**Technologien:** Cisco Packet Tracer · VLAN · 802.1Q · DHCP · DNS · VoIP · SSH · ACL · NAT/PAT · NTP · Syslog

---
## 📥 Projektdatei

Das vollständige Netzwerkprojekt kann heruntergeladen
und mit Cisco Packet Tracer geöffnet werden.

[📂 Projekt herunterladen](Projekt/Unternehmensnetzwerk.pkt?raw=true)

## ⚙️ Gerätekonfigurationen

Die Konfigurationen der einzelnen Netzwerkgeräte
können direkt eingesehen werden.

| Gerät | Funktion | Konfiguration |
|---|---|---|
| R1 | Unternehmensrouter | [Anzeigen](Konfigurationen/R1.txt) |
| SW1 | Unternehmensswitch | [Anzeigen](Konfigurationen/SW1.txt) |
| ISP | Internetanbieter | [Anzeigen](Konfigurationen/ISP.txt) |

## 1. Netzwerktopologie

Das Netzwerk besteht aus zwei Routern, einem Switch,
sechs Arbeitsplatzrechnern, sechs IP-Telefonen und zwei Servern.

![Netzwerktopologie](bilder/22.PNG)

## 2. Netzwerksegmentierung

Die Abteilungen und Netzwerkdienste wurden durch sechs VLANs
logisch voneinander getrennt. Die Kommunikation zwischen den
VLANs erfolgt über Router-on-a-Stick.

| VLAN | Bereich | Netzwerk | Gateway |
|---|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Personalabteilung | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Vertrieb | 192.168.30.0/24 | 192.168.30.1 |
| 40 | IP-Telefonie | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Server | 192.168.50.0/24 | 192.168.50.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

![VLAN-Konfiguration](bilder/06.PNG)

<details>
<summary>Weitere Konfigurationsnachweise anzeigen</summary>

### Trunk-Konfiguration
![Trunk](bilder/07.PNG)

### Inter-VLAN-Routing
![Subschnittstellen](bilder/08.PNG)

### Routingtabelle
![Routingtabelle](bilder/05.PNG)

</details>

## 3. Netzwerkdienste

| Dienst | Funktion |
|---|---|
| DHCP | Automatische IP-Adressvergabe |
| DNS | Namensauflösung |
| HTTP | Internes Firmenintranet und externe Testseite |
| VoIP | Interne Telefonie über Cisco CME |
| NTP | Zeitsynchronisierung |
| Syslog | Zentrale Protokollierung |

### IP-Telefonie

Jeder Arbeitsplatz verfügt über ein IP-Telefon vom Typ
Cisco 7960. Die Sprachkommunikation erfolgt über ein
separates Voice-VLAN.

| Abteilung | Durchwahlen |
|---|---|
| IT | 1003, 1004 |
| Personalabteilung | 1005, 1006 |
| Vertrieb | 1001, 1002 |

Die folgende Abbildung zeigt den Rufaufbau zwischen
der IT-Abteilung (1004) und der Personalabteilung (1006).


![VoIP-Kommunikation](bilder/11.PNG)

<details>
<summary>DHCP, DNS und IP-Konfiguration anzeigen</summary>

### DHCP-Adressvergabe
![DHCP](bilder/09.PNG)

### IP-Konfiguration eines Arbeitsplatzes
![IP-Konfiguration](bilder/21.PNG)

### DNS-Namensauflösung
![DNS](bilder/04.PNG)
### Internes Firmenintranet

![Firmenintranet](bilder/03.PNG)

</details>

## 4. Netzwerksicherheit

Zum Schutz der Netzwerkinfrastruktur habe ich folgende
Sicherheitsmaßnahmen umgesetzt:

- **SSH:** Verschlüsselte Fernverwaltung
- **ACLs:** Kontrolle des Netzwerkverkehrs
- **Port Security:** Beschränkung der MAC-Adressen
- **BPDU Guard:** Schutz vor unerwarteten BPDUs
- **DHCP Snooping:** Schutz vor nicht autorisierten DHCP-Servern
- **Management-VLAN:** Separates Verwaltungsnetzwerk

### Zugriffsrichtlinien

| Quelle | IT | HR | Vertrieb | Server | Management |
|---|---|---|---|---|---|
| IT | ✅ | ✅ | ✅ | ✅ | ✅ |
| HR | ❌ | ✅ | ❌ | ✅ | ❌ |
| Vertrieb | ❌ | ❌ | ✅ | ✅ | ❌ |

Die Tabelle beschreibt die vorgesehenen Zugriffsrechte
für neu initiierte Verbindungen.

### Sichere Fernverwaltung über SSH

![SSH-Verbindung](bilder/12.PNG)

<details>
<summary>Sicherheitskonfiguration und Zugriffstests anzeigen</summary>

### Verweigerter Management-Zugriff
![Zugriff verweigert](bilder/13.PNG)

### Zugriffskontrolllisten
![ACL](bilder/14.PNG)

### Port Security
![Port Security](bilder/17.PNG)

### BPDU Guard
![BPDU Guard](bilder/18.PNG)

### DHCP Snooping
![DHCP Snooping](bilder/10.PNG)

</details>

## 5. Internetanbindung und NAT/PAT

Für die Simulation eines Internetzugangs habe ich einen
ISP-Router und einen externen Webserver eingerichtet.

Durch NAT Overload (PAT) können die Arbeitsplatzrechner
eine gemeinsame externe IPv4-Adresse verwenden.

| Parameter | Adresse |
|---|---|
| WAN-Schnittstelle R1 | 203.0.113.2/30 |
| ISP-Gateway | 203.0.113.1 |
| Externer Webserver | 198.51.100.10 |

![NAT-Übersetzungen](bilder/01.PNG)

<details>
<summary>Externen Webzugriff anzeigen</summary>

![Externe Webseite](bilder/02.PNG)

</details>

## 6. Netzwerküberwachung

Der Router R1 übermittelt seine Ereignismeldungen an
den zentralen Syslog-Server SRV-01 und synchronisiert
seine Systemzeit über NTP.

![Syslog](bilder/19.PNG)

<details>
<summary>NTP-Synchronisierung anzeigen</summary>

![NTP](bilder/20.PNG)

</details>

## 7. Funktionstests und Fehleranalyse

Zur Überprüfung der Konfiguration habe ich verschiedene
Verbindungs- und Zugriffstests durchgeführt.

<details>
<summary>Ergebnisse der Verbindungstests anzeigen</summary>

### Netzwerksegmentierung

Vom Arbeitsplatz der Vertriebsabteilung habe ich die
Erreichbarkeit der anderen Abteilungen getestet.

Der Zugriff auf die Arbeitsplatzrechner der IT- und
Personalabteilung wird blockiert, während die internen
und externen Webserver erreichbar bleiben.

![Verbindungstest](bilder/15.PNG)

![Weitere Verbindungstests](bilder/15.1.PNG)

</details>

### Praktische Herausforderungen

| Problem | Vorgehensweise |
|---|---|
| Fehlerhafte DNS-Auflösung | DNS-Einträge überprüft und Dienst neu gestartet |
| Management-VLAN nicht erreichbar | SVI, Trunk und Spanning Tree überprüft |
| Fehlende VoIP-Registrierung | DHCP und Port Security untersucht, Telefone neu gestartet |

Für die Fehleranalyse habe ich unter anderem `ping`,
`nslookup`, `show ip route` und `show port-security`
verwendet.

## 8. Fazit

Durch dieses Projekt konnte ich meine Kenntnisse in der
Netzwerktechnik und IT-Sicherheit praktisch vertiefen.
Besonders wertvoll waren für mich die systematische
Fehlersuche und das Zusammenspiel der verschiedenen
Netzwerkdienste.

---

**Projektumgebung:** Cisco Packet Tracer
