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

## Nodige functionaliteit
* Resolven LD URIs (data voor een specifiek programma(onderdeel) opvragen)
* Snel kunnen zoeken 
* Publiceren knappe linked data
* Downloaden van (een subset van) de data
* Updates krijgen van (een subset van) de data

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


| Criterium | OAI-PMH | Backbone  | Opmerking|
|:-------------: |:-------------:| :-------------:| :-------------:|
| Resolven LD URIs | Ja | Ja, met vertaalstap tussen LD en storage API | |
| Stabiele URI's |  |  | |
| Up-to-date zijn |  |  | |
| Zoeken |  |  | |
| Data model |  |  | |
| Alles (down)loaden | Ja, extra script nodig om IDs op te zoeken voor ophalen (via OAI)| Ja||
| Subset (down)loaden (bijvoorbeeld alle Polygoon journaals)| Ja, extra script nodig om IDs op te zoeken voor ophalen (via OAI) |  Ja, extra script nodig om IDs op te zoeken voor ophalen (via flexstore ES index) | Kan IDs binnen een date range ophalen via OAI, voor andere data subsets moet een eigen datastore hebben om te queryen|
| Incremental updates |  Yes, requires additional script to get IDs for retrieval (via OAI)| Yes |  | 
| Upload to triple store | Yes | Yes | Both produce triples, methods for uploading these triples are then the same for either option (either updating the triple store directly or saving resources to turtle files that are then uploaded)|
| Reconciliation of GTAA concepts | Yes | Yes | reconciliation is done as an integral part of the conversion to RDF, and is common to both methods |
| Availability of core fields (see above) | All except link to online | All except link to online | Not sure if this field exists in DAAN | 
| Availability of subtitles | No | Yes | Questionable whether we are interested in subtitles in linked data |
| Availability of rights information | Yes e.g. [this program](http://acc-app-bng-01.beeldengeluid.nl:8103/oai/?verb=GetRecord&MetadataPrefix=fe&identifier=oai:PROGRAM:2102003010265519131)| Yes | I wonder if some or all fields may be removed when the OAI-PMH goes into production, as there are e.g. email addresses and telephone numbers in the rights note. I also wonder if we should even show such fields in the Media Suite |
| Veiligheid | Yes | Yes, but data would have to be filtered | |
| Snelheid | Ad-hoc access is fast enough for easy browsing | Ad-hoc access is fast enough for easy browsing. Processing of backbone messages takes about a second per message (calculated from time for a number of items divided by the number of items processed).  | Loading to triple store is slow, but this is common to both |
| Fit with x-omgeving | Stand-alone | beng-lod-server is stand-alone. Could combine backbone import with backbone import for Elastic Search - but is this desirable? | |
| Ease of maintaining | Adds an additional data source to the x-omgeving. Core code is a single project. Requires additional scripts for retrieving subsets, initial loading and updates | Uses a data source that is already in use in the x-omgeving. Core code is split over two projects. Requires an additional script for retrieving subsets | |
| Dependencies | Dependent on OAI-PMH | Dependent on Storage API and backbone pusher | Do we have any idea of how well these are going to be supported/maintained over coming years? What sort of capacity do they have? Are there any restrictions on the load we are allowed to place on them? | 




[landschap](https://docs.google.com/drawings/d/11WJ3DIM_plGC6oJPMdT7oGdmgD5GvKapKaGSm8vjrYc/edit)