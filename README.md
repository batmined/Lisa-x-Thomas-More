# SILA x Thomas More – Slimme klaslokalen

## Projectomschrijving

Dit project werd ontwikkeld binnen het opleidingsonderdeel
IoT Project Advanced van Thomas More, in samenwerking met
SILA Westerlo.

Het doel is een budgetvriendelijk, decentraal en uitbreidbaar
IoT-systeem te ontwikkelen voor het monitoren van het
binnenklimaat en de aanwezigheid in klaslokalen.

## Functionaliteiten

- CO2-concentratie meten (ppm)
- Temperatuur meten (°C)
- Relatieve luchtvochtigheid meten (%)
- Aanwezigheidsdetectie
- Draadloze communicatie via Zigbee
- Centrale visualisatie in Home Assistant
- Historische meetgegevens en grafieken
- Gemiddelde meetwaarden per verdieping en gebouw
- Uitbreiding naar bijkomende klaslokalen en verdiepingen

## Hardware

- ESP32-C6-DevKitC-1
- Sensirion SCD30
- DFRobot C4001 (SEN0609)
- SONOFF Zigbee 3.0 USB Dongle Plus
- Voeding en PCB

## Software

- ESPHome
- Home Assistant OS
- Zigbee Home Automation (ZHA)
- VMware Workstation
- Lovelace Auto Entities
- Custom Button Card
- YAML en Jinja

## Systeemarchitectuur

Sensoren → ESP32-C6 → Zigbee → Zigbee Coordinator
→ Home Assistant → Dashboard

## Dashboard V2

Het dashboard bestaat uit:

- Algemeen overzicht
- Gebouwanalyse
- Dynamische verdiepingspagina
- Dynamische detailpagina per klaslokaal

Het dashboard is momenteel voorbereid op tien klaslokalen
verdeeld over twee verdiepingen.

## Team

- Jim: Home Assistant en documentatie
- Michael: Firmware en ESPHome
- Bjorn: Hardware, sensoren en node-opbouw

## Documentatie

Deze repository is bedoeld voor het verzamelen van de
broncode, technische documentatie, elektrische schema's
en gebruikershandleidingen.

## Status

Het systeem werd ontwikkeld als prototype.
Verdere praktijktesten zijn nodig voor een volledige
uitrol binnen de school.
