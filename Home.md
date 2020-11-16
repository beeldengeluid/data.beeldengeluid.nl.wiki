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
* Updates krijgen van (een subset van) de data (waarom?)

## Beschikbare databronnen (kraantjes)
* OAI-PMH
* DAAN pusher
* DAAN storage API

Een overzicht staat in dit plaatje van het [landschap](https://docs.google.com/drawings/d/11WJ3DIM_plGC6oJPMdT7oGdmgD5GvKapKaGSm8vjrYc/edit).
We hebben de keuze om bronnen rechtstreeks te gebruiken, en/of onze eigen triplestore en/of ES cluster te vullen met de data, afhankelijk van wat we nodig hebben. Waarschijnlijk gaan we voor functies zoals zoeken echt onze eigen datastore moeten hebben, maar het is goed om in gedachten te houden dat sommige dingen alsnog rechtstreeks kunnen (bijv. opvragen van een individuele programma).

Voor alle databronnen hebben we al code gemaakt die de data kan ophalen uit die bron, in 2 smaken, RDF wegschrijven (voor latere opladen in een triplestore) of ES cluster updaten. De ES versies schrijven alleen data weg, de linked data versies kunnen het ook serven. De ES versies aggregeren de losse series, seizoen, programma en scene description informatie in 1 programma item, de linked data versies laten de data ongeaggregeerd.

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
| Resolven LD URIs | Ja | Ja, moet vertaalstap tussen LD en storage API en code om te serven nog bouwen| |
| Stabiele URI's |  |  | |
| Up-to-date zijn | Bij laden van de data komt er een vertraging door het ophalen | Bij laden van de data komt er een vertraging door onze pusher | Allebei afhankelijk van update Flexstore, deze loopt altijd wat achter op DAAN zelf|
| Zoeken | Alleen als we een eigen datastore vullen | Ja via flexstore ES of een eigen datastore | Zoeken via flexstore ES beperkt omdat de index niet is geaggregeerd, voor bijv. op halen van alle programma's met een bepaale persoon in een scene description zou je een script moeten  maken die meerdere calls doet naar verschillende indices|
| Data model |  |  | |
| Alles (down)loaden | Ja, extra script nodig om IDs op te zoeken voor ophalen (via OAI)| Ja||
| Subset (down)loaden (bijvoorbeeld alle Polygoon journaals)| Ja, extra script nodig om IDs op te zoeken voor ophalen (via OAI of een eigen datastore) |  Ja, extra script nodig om IDs op te zoeken voor ophalen (via flexstore ES index) | Kan IDs binnen een date range ophalen via OAI, voor andere data subsets moet een eigen datastore hebben om te queryen|
| Updates |  Ja, extra script nodig om IDs op te zoeken voor ophalen (via OAI)| Ja|  | 
| Reconciliation van GTAA concepten | Ja voor LD versie | Ja voor LD versie | reconciliation is onderdeel van de conversie naar RDF in beide methodes |
| Beschikbaarheid kern metadatavelden | Alles behalve link naar GPP | Alles behalve link naar GPP | Bestaat die veld in DAAN? (Joh: is dat niet het showbrowse veld en/of pid veld)| 
| Beschikbaarheid ondertitels | Nee | Ja | Mogen we ondertitels vrijgeven? Willen we dat? Hoe zit dat met rechten? WM: Mag niet. Is herpublicatie van auteursrechtelijk beschermd werk. Wordt wel uitgeleverd bij bestelling. |
| Beschikbaarheid rechteninformatie | Ja bijvoorbeeld [dit programma](http://acc-app-bng-01.beeldengeluid.nl:8103/oai/?verb=GetRecord&MetadataPrefix=fe&identifier=oai:PROGRAM:2102003010265519131)| Ja| Bij testen zag ik sommige rechtenvelden met email en telefoonnummers erin, moeten checken dat deze er niet in zijn voordat we de data publiceren |
| Veiligheid | Ja | Moet data zelf filteren | |
| Snelheid | @willem hoe lang duurt ophalen van een set? Resolven van de URI van een programma is snel genoeg voor browsen | @johannes hoe lang duurt ophalen van een set? Ophalen van een programma via de storage api is snel genoeg voor browsen  | Laden van opgehaalde data naar een triplestore is traag voor allebei |
| Onderhoudbaarheid | Voegt een extra data-bron toe aan de x-omgeving. Core code is in 1 project. Extra scripts nodig voor IDs ophalen voor laden, subsets laden en updates | Data-bron is al in gebruik in de x-omgeving. Core code is gedeeld over 2 projecten. Extra script nodig om subsets te laden | |
| Dependencies | Afhankelijk van OAI-PMH | Afhankelijk van Storage API en backbone pusher | Hebben we zicht op hoe deze in de toekomst worden onderhouden/ontwikkeld? Welke capaciteit hebben ze? Hoe veel mogen we ze belasten? | 




