# Inleiding

 

Steeds meer gebouwen in Nederland hebben of krijgen funderingsschade. Dat komt doordat gebouwen ouder worden, de bodem daalt en het klimaat verandert. De verwachting is dat op de korte termijn ongeveer 425.000 gebouwen te maken hebben met funderingsschade. Hiervan hebben ongeveer 25.000 gebouwen ernstige tot zeer ernstige schade. Eigenaren zijn zelf verantwoordelijk voor het herstellen van funderingsschade, maar kunnen dit complexe en kostbare probleem vaak niet alleen oplossen.  

De Nationale Aanpak Funderingen (NAF) is een gezamenlijke aanpak van het Rijk, gemeenten, provincies, waterschappen, kennisinstellingen en marktpartijen. Deze aanpak moet eraan bijdragen dat woningeigenaren veilig en toekomstbestendig kunnen wonen. De Nationale Aanpak Funderingen brengt partijen samen. Door kennis te delen en te zorgen voor duidelijke en betrouwbare informatie bij funderingsproblemen, ondersteunen we eigenaren. Schade wordt hierdoor eerder herkend en kan effectiever worden aangepakt. Woningen moeten veilig en toekomstbestendig zijn en onze buurten leefbaar. 

## Doel van het informatiemodel 

Binnen de NAF is een deelopdracht het opstellen van het informatiemodel Funderingen. Het doel van het informatiemodel is het realiseren van een gemeenschappelijke semantische basis. Dat maakt het mogelijk voor overheden, kennisinstellingen, marktpartijen en andere betrokken organisaties om funderingsgegevens op een consistente en vergelijkbare manier te interpreteren en gebruiken. 

Het model legt vast welke gegevens over funderingen relevant zijn, wat deze gegevens betekenen en hoe zij onderling samenhangen. Binnen een andere deelopdracht wordt een risicomodel ontwikkeld door TNO/Deltares. Daarmee worden de risico’s op funderingsschade bepaald. Het informatiemodel ondersteunt het risicomodel door de benodigde funderingsgegevens te beschrijven en herleidbaar te maken.  

Het informatiemodel ondersteunt het combineren van gegevens uit verschillende bronnen voor risicoanalyses en andere toepassingen binnen de funderingsopgave. We sluiten zoveel mogelijk aan bij bestaande registraties en standaarden, zoals de BAG en de BRO. Dit doen we om te voorkomen dat gegevens opnieuw worden gedefinieerd of vastgelegd. Het informatiemodel Funderingen beschrijft de betekenis en samenhang van de gegevens en staat los van de technische inrichting van een landelijke informatievoorziening.

## Scope 

De scope van het informatiemodel Funderingen is de informatie over funderingen van panden met een woonfunctie. Het bevat zowel kenmerken van de fundering zelf als de relevante context waarin deze informatie betekenis krijgt. Bijvoorbeeld de relatie met panden en funderingseenheden, de typering en groepering van panden en de herkomst en kwaliteit van funderingsgegevens. In het bijbehorende begrippenkader [TO DO: Link maken] zijn de begrippen, definities en de relaties beschreven en vastgelegd. 

De huidige kern van het informatiemodel is gericht op de benodigde informatie voor de risicomodellering. Het model wordt hierna uitgebreid met andere thema’s en domeinen, zoals informatie die voortkomt uit de risicomodellering, onderzoek, monitoring en herstelrapportages.


## Waarom een informatiemodel 

Als je gegevens wilt verzamelen, registreren of uitwisselen, moet je eerst beschrijven wat die informatie inhoudt. Want zonder goede beschrijving weet niemand precies wat er bedoeld wordt. 

Een goede beschrijving geeft antwoord op deze vragen: 

- **Waarover gaat de informatie?** Denk aan een persoon of een gebouw. We noemen dit *objecten* — de onderwerpen van gesprek. 

- **Hoe zijn die objecten gemodelleerd?** Als zogenaamde *informatieobjecten*. 

- **Welke eigenschappen houden we bij?** Zoals de naam van een persoon of het bouwjaar van een gebouw. 

- **Wat betekent die informatie?** Dat noemen we de *semantiek*. 

- **Hoe zit de informatie in elkaar?** Denk aan de structuur, de onderlinge relaties en de interne opbouw van de data. 

Dit alles leg je vast in een informatiemodel. Zo kunnen mensen én machines de informatie begrijpen, beheren en uitwisselen. 

 
![Figuur 1 - Wat beschrijft een informatiemodel](media/waarom_informatiemodel_2.png)

*Figuur 1 – Wat beschrijft een informatiemodel (Geonovum, 2024)* 

 

### Vier beschouwingsniveaus

Bij het modelleren van een domein werk je op verschillende niveaus. Van "wat betekent dit begrip?" tot "hoe sla ik dit op in een database?". Het Metamodel Informatie Modellering onderscheidt 4 niveaus: 

1. **Model van begrippen** — Beschrijft de begrippen binnen een domein en hun onderlinge relaties. 

1. **Conceptueel model** — Beschrijft de informatie die een rol speelt in de werkelijkheid. Onafhankelijk van systemen, en in gewone taal geformuleerd. 

1. **Logisch model** — Beschrijft hoe systemen en gebruikers de informatie gebruiken. Het slaat de brug tussen werkelijkheid en systemen — beschreven in een formele taal. Het logisch model wordt afgeleid van het conceptueel model. 

1. **Technisch model** — Beschrijft de structuur van de technologie waarmee informatie wordt opgeslagen of uitgewisseld. Sterk afhankelijk van de gebruikte opslagtechnologie. 

Niveaus 1 en 2 zijn het belangrijkst voor de *beschrijving* van informatie. Het begrippenkader Funderingen is niveau 1. Dit document is de conceptueel informatiemodel Funderingen op niveau 2. Niveaus 3 en 4 zijn nodig voor de *bouw* van de uiteindelijke voorziening. 

## Het informatiemodel in de keten 

Een informatiemodel staat niet op zichzelf. Het maakt deel uit van een bredere keten: van het inwinnen en registreren van gegevens, tot het analyseren, visualiseren, ontsluiten en gebruiken ervan. Het informatiemodel legt in die keten het **WAT** vast. 

 

 
![Informatiemodel in de keten](media/informatiemodel_keten_2.png)

*Figuur 2 – Informatiemodel in de keten* 

 

**Wat moet het informatiemodel funderingen bevatten?** 

Het rapport *Olifant onder de Kamer* (ABD, 2025) beschrijft op hoofdlijnen welke gegevens het informatiemodel Funderingen moet bevatten. Geonovum heeft een gedetailleerde inventarisatie gedaan van de informatiebehoefte van de betrokken belanghebbenden. Het Adviesrapport Informatiemodellering Funderingen Fase 1 v1.0 (Geonovum 2026) bevat de resultaten en is de basis voor het informatiemodel Funderingen. 

Het informatiemodel gaat 3 soorten informatie bevatten: 

- **Feitelijke informatie** - Afkomstig uit bestaande registraties (BRO, BAG), bouwarchieven en van partijen die monitoring, funderingsonderzoek of -herstel hebben laten uitvoeren. 

- **Risico-inschattingen** - Schattingen van het risico op funderingsproblemen. Meer feitelijke informatie betekent betrouwbaardere inschattingen. 

- **Onderbouwende informatie** - Informatie waarmee de herkomst en totstandkoming van feitelijke gegevens en risico-inschattingen kan worden begrepen. Zoals de gebruikte bron, onderzoeksmethode, analyse, model en interpretatie. Deze informatie maakt resultaten herleidbaar en interpreteerbaar en maakt inzichtelijk waarop een risico-inschatting is gebaseerd.

## Uitgangspunten en ontwerpprincipes

Bij de ontwikkeling van het informatiemodel Funderingen hanteren we de volgende ontwerpprincipes: 

- Modellering volgens MIM en UML.

Het informatiemodel modelleren we volgens het Metamodel Informatie Modellering (MIM). Voor de grafische weergave van het model gebruiken we UML (Unified Modeling Language). 

- Richtlijnen volgen van NEN3610.

Bij de ontwikkeling van het Informatiemodel Funderingen wordt NEN 3610 gebruikt als referentiekader voor het modelleren van geo-informatie. Waar relevant worden de generieke concepten en modelleerprincipes uit NEN 3610 toegepast, zodat het informatiemodel aansluit op andere Nederlandse geo-informatiemodellen. 

- Gebruik maken van Observations, Measurements and Samples (OMS) 

We maken gebruik van een generiek raamwerk voor het vastleggen van waarnemingen en metingen. Daarmee verhogen we de interoperabiliteit van de standaard. 

- Begrippenkader volgens NL-SBB.  

De begrippen en definities vormen de semantische basis van het informatiemodel. Deze beschrijven we volgens NL-SBB (Nederlandse Standaard voor het Beschrijven van Begrippen). Hiermee leggen we begrippen, definities en hun onderlinge relaties zoveel mogelijk onafhankelijk van de gegevensmodellering vast. 

- Onderscheid tussen conceptueel en logisch model.  

Het conceptuele informatiemodel beschrijft de voor het domein relevante concepten, kenmerken en relaties, zoveel mogelijk onafhankelijk van toepassing en techniek. In het logische informatiemodel werken we deze structuur verder uit tot een model dat als basis dient voor gegevensuitwisseling en technische implementaties. 

- Hergebruik boven opnieuw modelleren.  

Gegevens en concepten die al eenduidig zijn beschreven in bestaande registraties en standaarden worden waar mogelijk hergebruikt of via een verwijzing gekoppeld. 

- Techniekonafhankelijk modelleren. 

Het informatiemodel beschrijft de betekenis en samenhang van gegevens en schrijft geen specifieke database-, API- of uitwisselingstechnologie voor. 

## Relatie met informatiemodel BAG 

In het informatiemodel Funderingen staat het objecttype ‘Pand’ centraal. Dit objecttype is overgenomen uit het informatiemodel van de Basisregistratie Adressen en Gebouwen (IMBAG). Het begrip ‘Pand’ heeft in dit informatiemodel dan ook dezelfde betekenis als in het IMBAG. Het informatiemodel Funderingen heeft betrekking op panden met minstens één verblijfsobject met het gebruiksdoel ‘woonfunctie’. Zowel de verblijfsobjecten als de gebruiksdoelen worden geregistreerd in de BAG.

Niet alle BAG-gegevens zijn relevant voor de funderingsaanpak. Daarom is alleen een selectie van gegevensdefinities uit het IMBAG opgenomen. Deze staan beschreven in paragraaf \[TODO\].

Het objecttype ‘Pand’ in dit informatiemodel is uitgebreid met kenmerken en relaties naar andere objecttypen die specifiek zijn voor het domein funderingen. Deze staan beschreven in paragraaf \[TODO\].

Voor de gegevens die geregistreerd staan in de BAG, blijft de BAG de bronregistratie.
