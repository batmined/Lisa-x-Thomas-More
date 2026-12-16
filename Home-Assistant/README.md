# Home Assistant V2

Dit onderdeel bevat de configuratie van het Home Assistant
V2-dashboard voor het project Slimme klaslokalen.

## Functionaliteiten

- Dynamisch overzicht van klaslokalen
- Klimaatmetingen en aanwezigheidsdetectie
- Gemiddelde meetwaarden per verdieping en gebouw
- Historische grafieken
- Weergave van ontbrekende meetgegevens
- Uitbreidbaarheid naar extra lokalen en verdiepingen

## Benodigde software

- Home Assistant OS
- Zigbee Home Automation (ZHA)
- Lovelace Auto Entities
- Custom Button Card

## Configuratiebestanden

- configuration.yaml: algemene configuratie
- dashboard_v2.yaml: dashboardconfiguratie
- custom_templates/: herbruikbare Jinja-templates
- packages/: template-sensoren en helpers

## Projectstatus

Het dashboard is voorbereid op tien klaslokalen,
verdeeld over twee verdiepingen.

Dit onderdeel bevat uitsluitend de V2-configuratie.
