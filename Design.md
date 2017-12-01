# Ontwerp
Dit document gaat over de structuur van de applicatie en de keuzes die daarin gemaakt zijn.

<!-- vim-markdown-toc GFM -->

* [Bestaande applicatie](#bestaande-applicatie)
* [BBS v2](#bbs-v2)
  * [Bestaande applicatie verbeteren](#bestaande-applicatie-verbeteren)
  * [Nieuwe applicatie bouwen](#nieuwe-applicatie-bouwen)
    * [Database](#database)
    * [Applicatie](#applicatie)

<!-- vim-markdown-toc -->

## Bestaande applicatie
De huidige applicatie werkt naar behoren, echter crasht deze als de PC waar
het op draait niet netjes wordt afgesloten.  Ook is er nog ruimte voor
verbetering.

De huidige applicatie is geschreven in C# en wordt ontwikkeld op windows.


## BBS v2
Om de wensen van de gebruikers en het barpersoneel te kunnen behartigen is er
een lijst met ideeën opgesteld (Zie [Ideeën](Ideeën)).

### Bestaande applicatie verbeteren
Om de huidige applicatie te verbeteren is kennis van C# vereist, iets wat ik
(@techhazard) momenteel niet heb.  Daarnaast is het huidige systeem niet goed
uitbreidbaar, voor e.g. remote access.


### Nieuwe applicatie bouwen
Dit heeft momenteel mijn voorkeur, omdat het dan makkelijker is om allerlei
verbeteringen uit te voeren.

#### Database
Ik gebruik zelf graag PostgreSQL, omdat het een uitgebreide database is, en
goed ondersteund wordt.  MySQL/MariaDB gebruik ik liever niet, omdat je daar
meer workarounds voor nodig hebt (e.g. voor localizaties en multibyte strings)
SQLite heeft te weinig features MongoDB en andere NoSQL DBs, nee, want dit
gaat om relationele data.

#### Applicatie
Mijn eerst idee was om dit in python te doen, aangezien dat ook werkt op
windows (het huidige OS van de barPC), en ik wel in linux kan ontwikkelen.

Vervolgens had ik het idee om het web-based te doen, namelijk met PostgREST
als backend en Elm als frontend, echter zouden de leuke snufjes (producten
scannen, inloggen met bankpas o.i.d.) dan onmogelijk worden, aangezien je dan
geen toegang hebt tot USB apparaten.

Vervolgens dacht ik om de twee ideeën te combineren en één backend te
schrijven (met PostgREST) en twee frontends; één voor in de bar in python, en de
ander in Elm voor de remote access mogelijkheden. Dit slaat twee vliegen in
twee klappen; omdat het python programma wel bij randapparatuur kan
(pasjeslezers e.d.), maar niet op afstand toegankelijk is, en de Elm versie is
wel op afstand benaderbaar (want het is een webapp), maar het kan niet bij
randapparatuur (alleen een webcam/microfoon)


