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
