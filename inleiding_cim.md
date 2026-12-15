# Inleiding op informatiemodel funderingen

Dit hoofdstuk beschrijft de belangrijkste concepten en uitgangspunten van het Informatiemodel Funderingen en de onderlinge samenhang daartussen. Onderdelen zijn de typering van panden, het onderscheid tussen een fundering en een funderingsconstructie en het groeperen van panden in funderingseenheden. Aan de hand van voorbeelden wordt verduidelijkt hoe deze concepten worden toegepast bij het vastleggen en uitwisselen van funderingsinformatie.

## Pand

### Gebouwtypologie

Voor het modelleren van funderingsrisico’s worden panden geclassificeerd op bouwvorm en constructie. Hierbij zijn de volgende eigenschappen van belang:

- het type van een pand;
- de aan- of afwezigheid van ondergrondse ruimten;
- het aantal bouwlagen;
- overige relevante bouwkundige kenmerken.

Op basis van deze eigenschappen worden panden ingedeeld in een klasse. Deze klassen zijn van belang om het verwachte gedrag van funderingen te voorspellen. De klasse wordt de gebouwtypologie van het pand genoemd.

### Pandtypen

Pandtype is gedefinieerd als: de classificatie van een pand op basis van de bouwkundige verschijningsvorm en de constructieve samenhang met omliggende panden. De definitie van het pandtype staat in de context van funderingsinformatie. Panden worden ook op andere manieren getypeerd, zoals bijvoorbeeld met de gebruiksfunctie in de Basisregistratie Adressen en Gebouwen (BAG). De pandtypen in het Informatiemodel Funderingen zijn gebaseerd op het rapport 'Gebouwtypologieën voor bodemdalings- en funderingsrisico’s‘ (TNO, Delft 2026).

De gehanteerde pandtypen zijn:

- alleenstaand pand;
- seriematig rijtjespand;
- niet-seriematig rijtjespand.

Ieder pand wordt geclassificeerd in één pandtype. De classificatie van een pand als seriematig of niet-seriematig rijtjespand geeft een indicatie van de mogelijke onderlinge beïnvloeding van funderingen. Uit deze classificatie kan niet worden afgeleid of en in welke mate panden daadwerkelijk elkaars fundering beïnvloeden.

Van constructieve verbondenheid in de context van funderingsaanpak is in ieder geval sprake wanneer:

- panden gebouwd zijn op dezelfde funderingsconstructie(s);
- panden door inbalking met elkaar verbonden zijn, ongeacht welk pand gebruikmaakt van de funderingsconstructie en/of de draagconstructie van het andere pand.

Een **alleenstaand pand** is een pand dat niet constructief is verbonden met een ander pand. Hiervoor wordt ook de term ‘vrijstaand’ gebruikt. Risico's en funderingsproblemen zijn beperkt tot het betreffende pand zelf. Ze zijn niet afhankelijk van aangrenzende constructies. Voorbeelden van alleenstaande panden zijn vrijstaande eengezinswoningen, vrijstaande appartementsgebouwen en flatgebouwen.

Een **seriematig rijtjespand** is een pand dat deel uitmaakt van een gehele reeks van twee of meer aan elkaar verbonden panden die in één project zijn gerealiseerd. Hiervoor wordt ook de term ‘repeterend’ gebruikt. Veelvoorkomende kenmerken van seriematige rijtjespanden zijn:

- gelijktijdige bouw;
- gedeelde dragende wanden met naastgelegen panden;
- een of meer gezamenlijke funderingsconstructies;
- grotendeels uniforme bouwkundige kenmerken.

Om deze redenen worden dergelijke panden vaak gezamenlijk beschouwd in funderingsonderzoeken en risicomodellen. Voorbeelden van seriematige rijtjespanden zijn rijtjes met twee eindwoningen en één of meerdere tussenwoningen en al dan niet geschakelde twee-onder-één-kapwoningen.

Een **niet-seriematig rijtjespand** is een pand dat deel uitmaakt van een gehele reeks van twee of meer aan elkaar verbonden panden die niet in één project zijn gerealiseerd. Hiervoor wordt ook de term ‘heterogeen’ gebruikt. De panden in de rij zijn bouwkundig niet uniform. Kenmerkende verschillen zijn:

- breedte en hoogte;
- bouwjaar;
- draagconstructie;
- funderingsconstructie.

De constructieve verbondenheid tussen de panden kan ertoe leiden dat zij elkaars fundering beïnvloeden. Voorbeelden van niet-seriematige rijtjespanden zijn historische binnenstedelijke pandenrijen, zoals grachtenpanden. In veel gevallen zijn er mandelige muren aanwezig.

In het geval dat een aaneengesloten rij panden een aantal panden omvat die seriematig zijn gerealiseerd, worden ook die betreffende panden geclassificeerd als niet-seriematig rijtjespand. Deze situatie kan voorkomen als er een aantal panden seriematig wordt gerealiseerd en er in de jaren erna andere panden tegen het rijtje worden gebouwd en constructief worden verbonden. In zo’n geval wordt een reeks panden niet ‘opgeknipt’ in een aantal seriematige rijtjespanden en een aantal niet-seriematige rijtjespanden.

### Voorbeeld pandtypen

In onderstaande afbeelding zijn de verschillende pandtypen gevisualiseerd rondom een denkbeeldige straat. De toelichting staat onder de afbeelding.

<figure>
	<img src="./media/pandtypen_plattegrond.png" alt="Plattegrond voor uitleg van toekennen pandtypen"/>
	<figcaption>Classificeren van panden naar pandtype.</figcaption>
</figure>

- De panden p1 en p2 zijn vrijstaande eengezinswoningen. Het pandtype van deze panden is **alleenstaand pand**.
- De panden p3 t/m p6 zijn geschakelde twee-onder-één-kapwoningen. Het pandtype van deze panden is **seriematig rijtjespand**.
- Pand p11 is een vrijstaand appartementsgebouw. Het pandtype van dit pand is **alleenstaand pand**.
- De panden p12 t/m p19 vormen visueel een rij. In detail geldt het volgende:
  - Het pand p12 is een appartementsgebouw, constructief verbonden met pand p13.
  - De panden p13 en p14 zijn afzonderlijk van elkaar gerealiseerd, maar zijn constructief met elkaar verbonden.
  - Het pand p13 is constructief met pand p12 verbonden
  - Het pand p14 is constructief met pand p15 verbonden.
  - De panden p15 t/m p17 zijn gelijktijdig gebouwd, delen dragende wanden en rusten op een gezamenlijke funderingsconstructie.
  - Het pand p18 staat visueel tegen de panden p17 en p19 aan, maar heeft aan beide kanten een dilatatie; er is geen mandelige muur.
  - Het pand p19 staat visueel tegen pand p18 aan, maar ertussen is een dilatatie aanwezig; er is geen mandelige muur.
  - Als pandtypen gelden:
    - p12 t/m p17 zijn **niet-seriematige rijtjespanden**;
    - p18 en p19 zijn **alleenstaande panden**.
  - Opmerkingen bij deze classificatie:
    - Als pand p12 eerder was gerealiseerd dan p13, dan was het eerst geclassificeerd als alleenstaand pand. Met het constructief verbinden van pand p13 aan pand p12 wijzigt de classificatie van pand p12 naar niet-seriematig rijtjespand.
    - Als de panden p15 t/m p17 eerder waren gerealiseerd dan pand p14, dan waren ze eerst geclassificeerd als seriematig rijtjespanden. Met het constructief verbinden van pand p14 aan pand p15 wijzigt de classificatie van de panden p15 t/m p17 naar niet-seriematig rijtjespand.

## Funderingsconstructie

Dit informatiemodel maakt onderscheid tussen een funderingsconstructie en een fundering. Deze paragraaf beschrijft funderingsconstructie, de volgende paragraaf gaat in op fundering.

Een funderingsconstructie is een constructie die de belastingen van één of meer panden of delen ervan overdraagt aan de ondergrond, van één funderingstype is en als één samenhangend geheel is gerealiseerd.

Een funderingsconstructie wordt als één geheel beschouwd op basis van de wijze waarop deze is gerealiseerd. Bepalend is dat de constructie als één samenhangend geheel tot stand is gebracht. Dit hoeft niet op één tijdstip te zijn gebeurd.

Een funderingsconstructie heeft één funderingstype. Een funderingstype is nooit een hybride oftewel gemengd type. Als een pand op verschillende manieren is gefundeerd, is er sprake van meerdere funderingsconstructies, elk van een homogeen type. Een paar voorbeelden:

- het hoofdgebouw is op palen gefundeerd en de aangebouwde garage heeft een strokenfundering;
- het pand is op palen gefundeerd maar onder de kelder ligt een plaatfundering;
- een dijkhuis heeft aan de dijkzijde een getrapte fundering en is verder op palen gefundeerd.

Een funderingsconstructie draagt de belastingen over aan de ondergrond van:

- (a) één pand;
- (b) een deel van een pand (bijvoorbeeld bij een latere aanbouw met een eigen funderingsconstructie, of bij toepassing van verschillende funderingstypen in de fundering van een pand);
- (c) (delen van) meerdere panden (bijvoorbeeld een rij aaneengebouwde panden die rusten op één of meer gemeenschappelijke funderingsconstructies);

In de onderstaande afbeelding zijn verschillende situaties gevisualiseerd.

<figure>
	<img src="./media/funderingsconstructie_1.png" alt="Visualisatie panden met één of meerdere funderingsconstructies"/>
	<figcaption>Panden met één of meerdere funderingsconstructies.</figcaption>
</figure>

Een funderingsconstructie kan na de oorspronkelijke realisatie geheel of gedeeltelijk worden aangepast, bijvoorbeeld door funderingsherstel. Een dergelijke aanpassing doet niet af aan de funderingsconstructie als één samenhangend geheel. De aangepaste onderdelen blijven deel uitmaken van diezelfde funderingsconstructie. Voorwaarde is wel dat de gehele funderingsconstructie nog steeds van één funderingstype is.

Als bijvoorbeeld een aantal houten palen van een houten paalfunderingsconstructie wordt vervangen door betonnen palen, is het resultaat twee funderingsconstructies: een houten paalfunderingsconstructie en een betonnen paalfunderingsconstructie.

Funderingsconstructies kunnen constructief aan elkaar gerelateerd zijn, bijvoorbeeld via inbalking. In de onderstaande afbeelding is één voorbeeld van een relatie tussen funderingsconstructies weergegeven. De toelichting staat onder de afbeelding.

<figure>
	<img src="./media/funderingsconstructie_2.png" alt="Visualisatie relatie tussen funderingsconstructies op basis van inbalking"/>
	<figcaption>Gerelateerde funderingsconstructies op basis van inbalking.</figcaption>
</figure>

De funderingsconstructie fc5 van pand p5 is (via inbalking) verbonden aan de funderingsconstructie fc1 van pand p1 en aan de funderingsconstructie fc2-4 van de panden p2 t/m p4.

## Fundering

Een fundering is het geheel van funderingsconstructies en delen van funderingsconstructies dat bij een pand hoort. Voor de afbakening van de fundering wordt uitgegaan van de horizontale begrenzing van het pand op maaiveldniveau.

Het verschil tussen een fundering en een funderingsconstructie is dat een fundering per definitie bij één pand hoort en een funderingsconstructie bij meerdere panden kan horen.

De afbakening van een fundering wordt niet strikt geometrisch bepaald op basis van het grondvlak van het pand. Onderdelen van een funderingsconstructie die constructief bij een pand horen, kunnen buiten de horizontale begrenzing van het pand op maaiveldniveau uitsteken. Dit is bijvoorbeeld het geval als een funderingsvoet of ander onderdeel breed uitloopt.

**Pand met aanbouw**

Als een pand een aanbouw heeft met een eigen funderingsconstructie, dan omvat de fundering van het pand:

- de funderingsconstructie die onder het hoofdgedeelte van het pand ligt;
- de funderingsconstructie van die aanbouw.

**Pand op gemeenschappelijke funderingsconstructie**

Als een pand samen met andere panden op een gemeenschappelijke funderingsconstructie is gebouwd, dan hoort alleen het deel van die constructie dat onder dat pand ligt tot de fundering van dat pand. De belastingen van dat pand worden desondanks ook via het overige deel van die funderingsconstructie aan de ondergrond overgedragen.

In de onderstaande afbeelding zijn verschillende situaties gevisualiseerd. De toelichting staat onder de afbeelding.

<figure>
	<img src="./media/fundering.png" alt="Visualisatie fundering bij panden met gemeenschappelijke funderingsconstructies"/>
	<figcaption>Fundering bij panden met gemeenschappelijke funderingsconstructies.</figcaption>
</figure>

Als fundering per gevisualiseerd pand geldt:

- Pand p1: de funderingsconstructies fc1a + fc1;
- Pand p5: de funderingsconstructie fc5;
- Panden p2 en p3: het deel van de funderingsconstructie fc2-4 dat onder p2 respectievelijk p3 ligt;
- Pand p4: het deel van de funderingsconstructie fc2-4 dat onder p4 ligt + fc4a.

Voor pandtypen geld het volgende:

- De fundering van een alleenstaand pand bestaat uit de funderingsconstructie waarop het hoofdgedeelte van het pand rust, in combinatie met de funderingsconstructies van eventuele aanbouwen die bij het pand horen.
- De fundering van een seriematig rijtjespand bestaat uit een gedeelte van de funderingsconstructie(s) die het pand gemeenschappelijk heeft met de andere panden in de rij, in combinatie met de funderingsconstructies van eventuele aanbouwen die bij het pand horen. Bij een twee-onder-een-kappand bestaat de fundering uit een gedeelte (meestal de helft) van de funderingsconstructie waarop de hoofdgedeelten van de twee panden rusten, in combinatie met de funderingsconstructies van eventuele aanbouwen die bij het pand horen.
- De fundering van een niet-seriematig rijtjespand bestaat uit de gedeelten van de (één of meer) funderingsconstructies waarop het hoofdgedeelte van het pand rust, in combinatie met de funderingsconstructies van eventuele aanbouwen die bij het pand horen.

## Funderingseenheid

### Clustering panden

Een funderingseenheid is een cluster van één of meer panden die als één samenhangend geheel belastingen afdragen. Als het cluster uit meerdere panden bestaat, worden belastingen van panden in het cluster via andere panden in het cluster afgedragen. Het clusteren van panden is relevant voor funderingsonderzoek, funderingsherstel en de communicatie daarover.

Een funderingseenheid bestaat in een eenvoudige situatie uit één pand. In dat geval worden de belastingen van het pand niet via de fundering van een ander pand aan de ondergrond overgedragen. In de volgende afbeelding vormen de drie panden elk op zich een funderingseenheid.

<figure>
	<img src="./media/funderingseenheid_1.png" alt="Visualisatie drie panden drie funderingseenheden"/>
	<figcaption>Panden als afzonderlijke funderingseenheid.</figcaption>
</figure>

Daarnaast worden de volgende meer complexe situaties onderscheiden, die achtereenvolgens worden toegelicht:

- gezamenlijke funderingsconstructie;
- gezamenlijke draagconstructies in de bovenbouw;
- aan elkaar gebouwd zonder dilatatie;
- aanbouwen.

### Gezamenlijke funderingsconstructie

Bij een funderingseenheid van meerdere panden kan er samenhang bestaan doordat funderingsconstructies die bij verschillende panden horen, aan elkaar zijn verbonden. In onderstaande afbeelding vormen de panden p1, p2 en p3 samen een funderingseenheid omdat de funderingsconstructie van pand p2 zowel aan die van pand p1 als aan die van pand p3 middels inbalking is verbonden.

<figure>
	<img src="./media/funderingseenheid_gezamenlijke_funderingsconstructie.png" alt="Visualisatie funderingseenheid op basis van gezamenlijke funderingsconstructie"/>
	<figcaption>Funderingseenheid op basis van gezamenlijke funderingsconstructie.</figcaption>
</figure>

### Gezamenlijke draagconstructies in bovenbouw

Samenhang kan bestaan doordat een pand gebruikmaakt van de (bovenbouw van de) draagconstructie van een ander pand. Een draagconstructie bestaat uit dragende onderdelen die belastingen van een pand afvoeren naar de fundering. Als een pand gebruikmaakt van de draagconstructie van een ander pand, kunnen belastingen daardoor gedeeltelijk via de fundering van dat andere pand aan de ondergrond worden overgedragen.

Wanneer een pand is ingebalkt in de draagconstructie van een ander pand, is het in veel gevallen ook ingebalkt in de funderingsconstructie.

In onderstaande afbeelding vormen de panden p1 en p2 samen een funderingseenheid omdat balken van de draagconstructie van pand p2 ingebalkt zijn in de draagconstructie van pand p1, waardoor pand p2 gedeeltelijk rust op de fundering van pand p1.

<figure>
	<img src="./media/funderingseenheid_gezamenlijke_draagconstructies_bovenbouw.png" alt="Visualisatie funderingseenheid op basis van gezamenlijke draagconstructies in bovenbouw"/>
	<figcaption>Funderingseenheid op basis van gezamenlijke draagconstructies in bovenbouw.</figcaption>
</figure>

### Aaneengebouwd zonder dilatatie

Samenhang kan bestaan doordat panden zonder dilatatie tegen elkaar zijn aangebouwd. Ook als de funderingsconstructies of draagconstructies niet met elkaar zijn verbonden, kunnen door wrijvingscontact belastingen van het ene pand op het andere pand worden overgedragen. In hoeverre dit bijdraagt aan verzakkingen van naastgelegen panden, is in de praktijk onvoldoende aangetoond. Wrijvingscontact kan desondanks worden beschouwd als een indicatie van mogelijke onderlinge beïnvloeding en daarmee aanleiding zijn om panden tot dezelfde funderingseenheid te rekenen.

In onderstaande afbeelding vormen de panden p1, p2 en p3 samen een funderingseenheid omdat ze zonder dilatatie tegen elkaar aan zijn gebouwd. Pand p4 vormt op zichzelf een funderingseenheid vanwege de dilatatie tussen pand p4 en pand p3.

<figure>
	<img src="./media/funderingseenheid_aaneengebouwd_zonder_dilatatie.png" alt="Visualisatie funderingseenheid op basis van aaneengebouwd zonder dilatatie"/>
	<figcaption>Funderingseenheid op basis van aaneengebouwde panden zonder dilatatie.</figcaption>
</figure>

### Aanbouwen

Als een funderingseenheid uit meerdere panden bestaat en bij één van deze panden wordt een aanbouw gerealiseerd, dan heeft dat geen invloed op de funderingseenheid. Een aanbouw is namelijk onderdeel van een pand en een pand is als geheel onderdeel van een funderingseenheid. Dit sluit ook aan op de praktijk, waarin het niet uitgesloten kan worden dat de aanbouw van een pand invloed heeft op fundering van een ander pand.

Voor de indeling van meerdere panden in één funderingseenheid is geen 100% zekerheid vereist dat belastingen tussen de panden worden overgedragen. Een vermoeden van belastingoverdracht is voldoende. De indeling van panden in funderingseenheden kan voorlopig zijn bepaald op basis van beschikbare informatie. Nader onderzoek kan meer inzicht geven in de daadwerkelijke samenhang en aanleiding geven om een funderingseenheid aan te passen.

Voor pandtypen geldt het volgende:

- Een alleenstaand pand vormt altijd en alleen op zichzelf een funderingseenheid.
- Een seriematig rijtjespand vormt altijd een funderingseenheid met daarin minimaal één ander seriematig rijtjespand.
- Een niet-seriematig rijtjespand vormt altijd een funderingseenheid met andere niet-seriematige rijtjespanden.

## Relatie met informatiemodel BAG

In het informatiemodel Funderingen staat het objecttype ‘Pand’ centraal. Dit objecttype is overgenomen uit het informatiemodel van de Basisregistratie Adressen en Gebouwen (IMBAG). Het begrip ‘Pand’ heeft in dit informatiemodel dan ook dezelfde betekenis als in het IMBAG. Het informatiemodel Funderingen heeft betrekking op panden met minstens één verblijfsobject met het gebruiksdoel ‘woonfunctie’. Zowel de verblijfsobjecten als de gebruiksdoelen worden geregistreerd in de BAG.

Niet alle BAG-gegevens zijn relevant voor de funderingsaanpak. Daarom is alleen een selectie van gegevensdefinities uit het IMBAG opgenomen. Deze staan beschreven in paragraaf [View IMBAG](#informatiemodel_informatiemodel_funderingen_view_imbag).

Het objecttype ‘Pand’ in dit informatiemodel is uitgebreid met kenmerken en relaties naar andere objecttypen die specifiek zijn voor het domein funderingen. Deze staan beschreven in paragraaf [Pand](#informatiemodel_informatiemodel_funderingen_domein_fundering_objecttype_pand).

Voor de gegevens die geregistreerd staan in de BAG, blijft de BAG de bronregistratie.
