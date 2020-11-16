Welcome to the opendatalab wiki!
## Aim of Open data lab
### Use case 
(gekregen van Maarten): Netwerk Oorlogsbronnen (NOB) is een mooie case. Dat is een thematische aggregator (over de tweede wereldoorlog) waarvan de data manager graag onze relevante records wil harvesten voor hun portal. Hoe ze doorgaans werken is het ophalen van een hele collectie, en vervolgens met hun eigen tools filteren op relevante onderwerpen, trefwoorden en data (data als in datums/periods).Ze bouwen dan zelf een nieuwe index waarin ze allerlei collecties als ‘bronnen’ samenbrengen. En verwijzen vervolgens door naar detailpagina’s van de instituten. Deze casus speelt ook werkelijk. De OAI-PMH die Danny heeft gebouwd was daar het eerste antwoord op, maar die volstaat niet om een paar redenen: 
- Alleen toegankelijk achter en login/VPN
- geen links naar een detailpagina,
- geen links naar afspeelbare media, 
- de set in zijn geheel is niet als open data vrijgegeven.
Dat gat willen we met de acties in het lab gaan opvullen.

Dit had NOB graag al een jaar geleden willen hebben, maar het is niet te laat om alsnog deze kant op te werken. Er is dus geen deadline

NOB - Lizzy Jongma - kunnen we ook voor het toetsen van ons werk inzetten. 

## Functies voor de data
* Downloaden van (een subset van) de data
* Data voor een specifiek programma opvragen
* Data doorzoeken

## Beschikbare databronnen (kraantjes)
* OAI-PMH
* DAAN pusher
* DAAN storage API

We hebben de keuze om bronnen rechtstreeks te gebruiken, en/of onze eigen triplestore en/of ES cluster te vullen met de data, afhankelijk van wat we nodig hebben. Waarschijnlijk gaan we voor functies zoals zoeken echt onze eigen datastore moeten hebben, maar het is goed om in gedachten te houden dat sommige dingen alsnog rechtstreeks kunnen (bijv. opvragen van een individuele programma).
## Keuze van een juiste databron

Criteria
* up-to-date zijn
* snelheid
* veiligheid? (wat wel wat niet)
* zoeken
* stabiele uri's
* data model

https://github.com/beeldengeluid/beng-lod-server/wiki

https://github.com/beeldengeluid/x-omgeving/wiki

https://github.com/beeldengeluid/beng-lod-server/wiki/Comparing-OAI-PMH-and-Backbone-Importer-for-DAAN-RDF-pipeline

## ES Pusher vs OAI-PMH

## Lijst van functionaliteiten

* Resolven LD URIs
* Snel kunnen zoeken 
* Publiceren knappe linked data

[landschap](https://docs.google.com/drawings/d/11WJ3DIM_plGC6oJPMdT7oGdmgD5GvKapKaGSm8vjrYc/edit)