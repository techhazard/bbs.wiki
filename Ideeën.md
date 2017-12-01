# Ideeën

Dit zijn verschillende ideeën voor het verbeteren van het barsysteem.  
Sommige ideeën zijn een goede verbetering, anderen zijn echt toekomstmuziek
en meer nice-to-haves.
Deze ideeën staan nu nog door elkaar.

<!-- vim-markdown-toc GFM -->

* [Gebruikers](#gebruikers)
  * [Munnies](#munnies)
    * [Koppeling met iDeal om te storten](#koppeling-met-ideal-om-te-storten)
    * [Gedeelde rekening voor feestjes](#gedeelde-rekening-voor-feestjes)
    * [Waarschuwing bij rood staan](#waarschuwing-bij-rood-staan)
    * [Op afstand benaderbaar](#op-afstand-benaderbaar)
  * [Gezamenlijke rekening](#gezamenlijke-rekening)
  * [Aankopen](#aankopen)
  * [Producten scannen met barcode](#producten-scannen-met-barcode)
    * [Random rondjes geven](#random-rondjes-geven)
    * [Alcohol leeftijdsgebonden](#alcohol-leeftijdsgebonden)
    * [Soorten producten in andere kleuren](#soorten-producten-in-andere-kleuren)
    * [Zoeken naar producten](#zoeken-naar-producten)
    * [Producten aanvragen](#producten-aanvragen)
  * [Aanmelden](#aanmelden)
    * [inloggen met patroon en/of wat anders](#inloggen-met-patroon-enof-wat-anders)
    * [OAuth](#oauth)
    * [Profielfoto op achtergrond van knop](#profielfoto-op-achtergrond-van-knop)
    * [Zoeken naar je naam](#zoeken-naar-je-naam)
    * [Tijdelijke accounts (voor gasten)](#tijdelijke-accounts-voor-gasten)
    * [Open rekening voor een feest](#open-rekening-voor-een-feest)
* [Barpersoneel](#barpersoneel)
  * [Voorraad](#voorraad)
    * [Inkoopprijs uitrekenen](#inkoopprijs-uitrekenen)
    * [Verloren producten bijhouden](#verloren-producten-bijhouden)
  * [Administratie](#administratie)
    * [Op afstand benaderbaar](#op-afstand-benaderbaar-1)
    * [Aankoopgeschiedenis](#aankoopgeschiedenis)
    * [Transacties met contanten](#transacties-met-contanten)
    * [Algemeen log](#algemeen-log)
    * [Notities voor barpersoneel](#notities-voor-barpersoneel)
    * [Mailadressen opvragen](#mailadressen-opvragen)
    * [Data exporteren](#data-exporteren)
* [Minimumeisen 1.0](#minimumeisen-10)
  * [Minimumeisen voor aanmelden](#minimumeisen-voor-aanmelden)
  * [Minimumeisen voor aankopen](#minimumeisen-voor-aankopen)
  * [Minimumeisen voor voorraad](#minimumeisen-voor-voorraad)
  * [Minimumeisen voor administratie](#minimumeisen-voor-administratie)

<!-- vim-markdown-toc -->


## Gebruikers
Dit zijn dingen die gaan over het algemene gebruik van het systeem

### Munnies

#### Koppeling met iDeal om te storten

#### Gedeelde rekening voor feestjes 
Als iemand een feest geeft is het misschien handig om een "gedeelde rekening"
te hebben. Extra ideeën:
- rekening automatisch gesplit over saldo van organisatoren
- rekening geldig van tijd/datum X tot tijd/datum Y 
- maximum budget

#### Waarschuwing bij rood staan
Het is wellicht een goed idee om het "in de min staan" iets prominenter
zichtbaar te maken.
- rood zwaailicht bij meer dan €20 rood staan
- automatisch mailen voor mensen bij rood staan (misschien wordt het dan 
  harder genegeerd?)

#### Op afstand benaderbaar
Voor het checken van bijv. saldo

### Gezamenlijke rekening
I.e. een potje waar meer mensen uit kunnen putten


### Aankopen
Deze ideeën gaan over het weergeven en uitkiezen van producten

### Producten scannen met barcode
#### Random rondjes geven
selecteer een lijst met mensen, iemand wordt
willekeurig uitgekozen, diegene moet dan inloggen

#### Alcohol leeftijdsgebonden
Door middel van een waarde die geset wordt door barpersoneel (makkelijker)
of door de geboortedatum in te geven (meer werk)

#### Soorten producten in andere kleuren 
Denk aan alcohol VS non-alcohol, eten, en andere dingen

#### Zoeken naar producten
Alleen nodig als we veel producten hebben

#### Producten aanvragen 
Denk aan nieuwe biersoorten, andere snacks e.d.


### Aanmelden
Deze ideeën gaan over verschillende soorten van een gebruiker aanmelden.

#### inloggen met patroon en/of wat anders 
Inloggen met een wachtwoord zal sowieso gaan, en een patroon systeem is ook te bouwen,
maar het inloggen met een pas net zoals vroegâh is op z'n minst lastig,
en de meeste zijn onmogelijk vanuit de browser en vereisen een native app/component.
Zoals:
  - gezicht
  - magneetpas (bijv. bank)
  - nfc-pas (eigen/bank/ov)
  - vingerafdruk

#### OAuth 
I.e. log in via facebook/google (misschien zelfs sol? Al denk ik niet dat scouting NL 
geassocieerd wil worden met ons alcoholgebruik)


#### Profielfoto op achtergrond van knop
Zoek je eigen foto om in te loggen

#### Zoeken naar je naam
Met een zoekfunctie

#### Tijdelijke accounts (voor gasten)

#### Open rekening voor een feest
Dit zou dan een scherm zijn waar je producten kan kiezen, die je niet kan sluiten
Deze gaat evt. automatisch dicht als het maximum of een tijd bereikt is.


## Barpersoneel
Deze gaan over het beheren van de voorraad en de administratie

### Voorraad
Als het omslachtig is om dit bij te werken dan gebeurt het niet :-)  

#### Inkoopprijs uitrekenen
In het huidige systeem moet het personeel zelf de stukprijs uitrekenen.
Dit kan makkelijker. Bijvoorbeeld:

> De bar koopt 10 kratten limonade van 24 flessen per krat met een prijs van 
> 12,44 per krat.
> Het barpersoneel rekent vervolgens de stukprijs uit: 
> `12,44 / 24 = 0,5183333333333333` en voert deze in.
> Vervolgens rekenen ze het aantal stuks uit (10*24=240) en voert deze in.

Deze handmatige rekensommen kan het programma prima zelf uitrekenen (waar zijn computers anders voor?).

#### Verloren producten bijhouden
Denk aan gebroken flesjes. Dit hoeven we misschien niet aan gebruikers te laten zien,
want die doen dat waarschijnlijk toch niet.


### Administratie
Deze gaan over het bijhouden van de gegevens

#### Op afstand benaderbaar
Om zaken als voorraad en saldi te checken, op afstand wachtwoorden te wijzigen en op afstand mailadressen
opvragen (of zelfs mailen).

#### Aankoopgeschiedenis 
Met filters om te zoeken op persoon,product,datum, etc.

#### Transacties met contanten
Mensen die contant geld storten (of opnemen?) moeten in het systeem komen.

#### Algemeen log 
Voor alle gebeurtenissen (stortingen, aankopen, voorraad, andere datawijzigingen)

#### Notities voor barpersoneel
Om zaken op te slaan als waarom iemand niet heeft betaald.
Dit kan één enkel notietievel zijn, of per gebruiker/item een veld.

#### Mailadressen opvragen
Voor het versturen van e.g. de Wall of Shame.
E.g. selecteer gebruikers (m.b.v. bijv. een filter) -> export adressen
Misschien zelfs een interne mailfuncie met templating.

#### Data exporteren
Voor o.a. kascontrole, maar misschien ook dat een gebruiker een lijst kan opvragen van zijn/haar transacties.
(zie ook [Mailadressen opvragen](#mailadressen-opvragen) hierboven)


## Minimumeisen 1.0
Dit zijn de eisen waar `1.0` aan moet voldoen

### Minimumeisen voor aanmelden
- Gebruikers moeten kunnen inloggen met gebruikersnaam en wachtwoord. 
  Bij voorkeur gebruiker uit een lijst kiezen
- Admin kan wachtwoord wijzigen
- Saldo is zichtbaar wanneer ingelogd

### Minimumeisen voor aankopen
- Product kunnen kiezen uit lijst
- Productprijs zien
- aantal producten zien
- subtotaal
- totaal
- aankoop wordt gelogd

### Minimumeisen voor voorraad
Voorraad bijhouden is naar alle waarschijnlijkheid geen minimumeis

### Minimumeisen voor administratie
- Saldi bijwerken
- Gebruikers aanmaken/verwijderen/wachtwoord wijzigen
- Algemeen log zichtbaar: exporteren kan nog handmatig vanuit de DB, specifiek transactie/aankooplog 
  kan later gemaakt worden
 
