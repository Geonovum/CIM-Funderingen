# Inleiding

Steeds meer gebouwen in Nederland hebben of krijgen funderingsschade. Dat komt doordat gebouwen ouder worden, de bodem daalt en het klimaat verandert. De verwachting is dat op de korte termijn ongeveer 425.000 gebouwen te maken hebben met funderingsschade. Hiervan hebben ongeveer 25.000 gebouwen ernstige tot zeer ernstige schade. Eigenaren zijn zelf verantwoordelijk voor het herstellen van funderingsschade, maar kunnen dit complexe en kostbare probleem vaak niet alleen oplossen.  

De Nationale Aanpak Funderingen (NAF) is een gezamenlijke aanpak van het Rijk, gemeenten, provincies, waterschappen, kennisinstellingen en marktpartijen. Deze aanpak moet eraan bijdragen dat woningeigenaren veilig en toekomstbestendig kunnen wonen. De Nationale Aanpak Funderingen brengt partijen samen. Door kennis te delen en te zorgen voor duidelijke en betrouwbare informatie bij funderingsproblemen, ondersteunen we eigenaren. Schade wordt hierdoor eerder herkend en kan effectiever worden aangepakt. Woningen moeten veilig en toekomstbestendig zijn en onze buurten leefbaar.

## Doel van het Informatiemodel Funderingen

Binnen de NAF wordt gewerkt aan het Informatiemodel Funderingen. Het doel van het informatiemodel is het realiseren van een gemeenschappelijke semantische basis. Dat maakt het mogelijk voor overheden, kennisinstellingen, marktpartijen en andere betrokken organisaties om funderingsgegevens op een consistente en vergelijkbare manier te interpreteren en gebruiken.

Het model legt vast welke gegevens over funderingen relevant zijn, wat deze gegevens betekenen en hoe zij onderling samenhangen. Tegelijkertijd ontwikkelen TNO en Deltares binnen een andere deelopdracht een risicomodel om de risico’s op funderingsschade te bepalen. Het Informatiemodel Funderingen ondersteunt het risicomodel door duidelijk vast te leggen welke funderingsgegevens nodig zijn en waar deze vandaan komen.  

Het informatiemodel ondersteunt het combineren van gegevens uit verschillende bronnen voor risicoanalyses en andere toepassingen binnen de funderingsopgave. We sluiten zoveel mogelijk aan bij bestaande registraties en standaarden, zoals de BAG en de BRO. Dit doen we om te voorkomen dat gegevens opnieuw worden gedefinieerd of vastgelegd. Het informatiemodel beschrijft dus wat de gegevens betekenen en hoe ze samenhangen, maar niet hoe de landelijke informatievoorziening technisch wordt ingericht.

## Scope

De scope van het Informatiemodel Funderingen is de informatie over funderingen van panden met een woonfunctie. Het bevat zowel kenmerken van de fundering zelf als de relevante context waarin deze informatie betekenis krijgt. Bijvoorbeeld de relatie met panden en funderingseenheden, de typering en groepering van panden en de herkomst en kwaliteit van funderingsgegevens. In het bijbehorende begrippenkader [Geonovum: Fundering](https://definities.geostandaarden.nl/fundering/) zijn de begrippen, definities en de relaties beschreven en vastgelegd.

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

<figure>
	<img src="./media/waarom_informatiemodel.png" alt="Wat beschrijft een informatiemodel (Geonovum 2024)."/>
	<figcaption>Wat beschrijft een informatiemodel (Geonovum 2024).</figcaption>
</figure>

### Vier beschouwingsniveaus

Om ervoor te zorgen dat informatiemodellen in Nederland goed op elkaar aansluiten, is het Metamodel Informatie Modellering (MIM) ontwikkeld. Dit biedt een gemeenschappelijke aanpak voor het maken van informatiemodellen.
Bij het maken van een informatiemodel kijk je op verschillende manieren naar informatie. Bijvoorbeeld naar de betekenis van begrippen, maar ook naar hoe je gegevens uiteindelijk opslaat in een database.

Het Metamodel Informatie Modellering (MIM) onderscheidt 4 niveaus:

1. **Model van begrippen** - Beschrijft de begrippen binnen een domein en hun onderlinge relaties.

1. **Conceptueel model** - Beschrijft de informatie die een rol speelt in de werkelijkheid. Onafhankelijk van systemen, en in gewone taal geformuleerd.

1. **Logisch model** - Beschrijft hoe systemen en gebruikers de informatie gebruiken. Het slaat de brug tussen werkelijkheid en systemen — beschreven in een formele taal. Het logisch model wordt afgeleid van het conceptueel model.

1. **Technisch model** - Beschrijft de structuur van de technologie waarmee informatie wordt opgeslagen of uitgewisseld. Sterk afhankelijk van de gebruikte opslagtechnologie.

Niveaus 1 en 2 zijn het belangrijkst voor de *beschrijving* van informatie. Het Begrippenkader Funderingen is niveau 1. Dit document is het conceptueel Informatiemodel Funderingen op niveau 2. Niveaus 3 en 4 zijn nodig voor de *bouw* van de uiteindelijke voorziening.

## Het informatiemodel in de keten

Een informatiemodel staat niet op zichzelf. Het maakt deel uit van een bredere keten: van het inwinnen en registreren van gegevens, tot het analyseren, visualiseren, ontsluiten en gebruiken ervan. Het informatiemodel legt in die keten het **WAT** vast.

<figure>
	<img src="./media/informatiemodel_keten_2.png" alt="Informatiemodel in de keten"/>
	<figcaption>Informatiemodel in de keten.</figcaption>
</figure>

**Wat moet het Informatiemodel Funderingen bevatten?**

Het rapport *Olifant onder de Kamer* (ABD, 2025) beschrijft op hoofdlijnen welke gegevens het Informatiemodel Funderingen moet bevatten. Geonovum heeft een gedetailleerde inventarisatie gedaan van de informatiebehoefte van de betrokken belanghebbenden. Het Adviesrapport Informatiemodellering Funderingen Fase 1 v1.0 (Geonovum 2026) bevat de resultaten en is de basis voor het Informatiemodel Funderingen.

Het informatiemodel gaat 3 soorten informatie bevatten:

- **Feitelijke informatie** - Afkomstig uit bestaande registraties (BRO, BAG), bouwarchieven en van partijen die monitoring, funderingsonderzoek of -herstel hebben laten uitvoeren.

- **Risico-inschattingen** - Schattingen van het risico op funderingsproblemen. Meer feitelijke informatie betekent betrouwbaardere inschattingen.

- **Onderbouwende informatie** - Informatie waarmee de herkomst en totstandkoming van feitelijke gegevens en risico-inschattingen kan worden begrepen. Zoals de gebruikte bron, onderzoeksmethode, analyse, model en interpretatie. Deze informatie maakt resultaten herleidbaar en interpreteerbaar en maakt inzichtelijk waarop een risico-inschatting is gebaseerd.

## Uitgangspunten en ontwerpprincipes

Bij de ontwikkeling van het Informatiemodel Funderingen hanteren we de volgende ontwerpprincipes:

- **Modellering volgens MIM en UML** - Het informatiemodel modelleren we volgens het Metamodel Informatie Modellering (MIM). Voor de grafische weergave van het model gebruiken we UML (Unified Modeling Language).

- **Richtlijnen volgen van NEN 3610** - Bij de ontwikkeling van het Informatiemodel Funderingen wordt NEN 3610 gebruikt als referentiekader voor het modelleren van geo-informatie. Waar relevant worden de generieke concepten en modelleerprincipes uit NEN 3610 toegepast, zodat het informatiemodel aansluit op andere Nederlandse geo-informatiemodellen.

- **Gebruikmaken van Observations, Measurements and Samples (OMS)** - We maken gebruik van een generiek raamwerk voor het vastleggen van waarnemingen en metingen. Daarmee verhogen we de interoperabiliteit van de standaard.

- **Begrippenkader volgens NL-SBB** - De begrippen en definities vormen de semantische basis van het informatiemodel. Deze beschrijven we volgens NL-SBB (Nederlandse Standaard voor het Beschrijven van Begrippen). Hiermee leggen we begrippen, definities en hun onderlinge relaties zoveel mogelijk onafhankelijk van de gegevensmodellering vast.

- **Onderscheid tussen conceptueel en logisch model** - Het conceptueel informatiemodel beschrijft de voor het domein relevante concepten, kenmerken en relaties, zoveel mogelijk onafhankelijk van toepassing en techniek. In het logische informatiemodel werken we deze structuur verder uit tot een model dat als basis dient voor gegevensuitwisseling en technische implementaties.

- **Hergebruik boven opnieuw modelleren** - Gegevens en concepten die al eenduidig zijn beschreven in bestaande registraties en standaarden (BAG, BRO) worden waar mogelijk hergebruikt of via een verwijzing gekoppeld.

- **Techniekonafhankelijk modelleren** - Het informatiemodel beschrijft de betekenis en samenhang van gegevens en schrijft geen specifieke database-, API- of uitwisselingstechnologie voor.
