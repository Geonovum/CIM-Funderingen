[h2 is vereist vanwege ReSpec]: #
<h2>Opbouw van de gegevensdefinitie</h2>

# De gegevensdefinitie

De gegevensdefinitie is de basis van de catalogus en geeft een beschrijving van alle gegevens van het registratieobject. Eerst wordt het domeinmodel grafisch weergegeven en vervolgens de definities van de entiteiten waaruit het domein is opgebouwd met de eigenschappen van die entiteiten, de attributen. De volgende aspecten van de gegevens worden vastgelegd.

* **Type gegeven** Of het gegeven een entiteit, een attribuut of een gegevensgroep is, met in de laatste twee gevallen van welke entiteit het een attribuut is.

* **Naam** De Nederlandse naam van het gegeven.

* **Definitie** De definitie van het gegeven.

* **Toelichting** Eventueel een toelichting om aanvullende informatie te geven over de betekenis van het gegeven of de reden waarom het is opgenomen.

* **Begrip** De link naar het begrippenkader.

* **Identificerend** Eventueel de aanduiding dat het attribuut, eventueel in combinatie met andere attributen, uniek identificerend is voor de objecten in de populatie van deze entiteit.

* **Kardinaliteit** De kardinaliteit van een attribuut, wat aangeeft hoe vaak het attribuut moet of mag voorkomen.

* **Indicatie afleidbaar** Aanduiding dat gegeven afleidbaar is uit andere attribuut- en/of relatiesoorten.

* **Indicatie indentificerend** Indicatie dat een attribuutsoort het objecttype waar het bij hoort classificeert in (sub)typen.

* **Supertype** Een algemener objecttype waarvan een of meer subtypen de eigenschappen en relaties erven. Een supertype beschrijft de gemeenschappelijke kenmerken van de onderliggende subtypen.

* **Mixin** Een objecttype dat wordt gebruikt om gemeenschappelijke eigenschappen en relaties aan andere objecttypen toe te kennen via overerving, zonder dat het noodzakelijk een zelfstandige categorie objecten vertegenwoordigt. Een mixin is vooral bedoeld voor het hergebruik van gemeenschappelijke kenmerken bij verschillende objecttypen.

* **Unidirectioneel** een relatie tussen twee objecttypen die slechts in één richting navigeerbaar is. Dit betekent dat vanuit het ene objecttype naar het andere objecttype kan worden genavigeerd, maar niet andersom.

* **Aggregatietype** Aanduiding of het objecttype die de eigenaar is van een relatie het doel van relatie ziet als een samenstellend deel dat bij het objecttype hoort en wat de type van die samenstellingsrelatie is. Toegestane waarden zijn compositie, gedeeld en geen.

* **Bron** het objecttype van waaruit de relatie wordt gelegd.
 
* **Doel** et objecttype waarnaar de relatie verwijst.



# Het domeinmodel

Het domeinmodel geeft een overzicht van de gegevens van het registratieobject en laat de onderlinge samenhang zien. Modellering van informatie kent verschillende invalshoeken. In de catalogus is het inhoudelijke perspectief gekozen omdat dat de meeste waarde heeft voor de mensen die de informatie moeten begrijpen. Uit het domeinmodel wordt een technisch model afgeleid waarin meeweegt dat informatiesystemen efficiÃ«nt met elkaar moeten kunnen spreken. Voor het domeinmodel wordt de UML-notatie gebruikt. Met kennis van de gebruikte symbolen is het gemakkelijk te lezen.

Het domeinmodel kent een aantal vaste elementen. Een begrip van deze elementen vergroot de leesbaarheid van het domeinmodel en de catalogus. De elementen zijn: entiteiten, attributen, gegevensgroepen en relaties. Een entiteit is een onderscheidend geheel van eigenschappen die gezamenlijk betekenis hebben. Een entiteit heeft altijd een naam en een definitie. In het domeinmodel zijn de entiteiten te herkennen aan het begrip Objecttype.

In de entiteiten staan de namen opgesomd van de attributen, de eigenschappen van de entiteiten, met daarachter de naam van de bijbehorende waardeverzameling (domein) en de kardinaliteit. Bij attributen is de kardinaliteit alleen opgenomen wanneer die ongelijk is aan 1. Overigens moet de kardinaliteit altijd in samenhang met de regels die in de definitie van het gegeven zijn opgenomen worden begrepen. De kardinaliteit en de regels bepalen samen of een gegeven al dan niet aanwezig is. In het domeinmodel zijn de attributen te herkennen aan het begrip 'Attribuutsoort'.

Soms is een aantal attributen gegroepeerd in een groep, aangeduid als gegevensgroep. Het blijven attributen van de entiteit, maar de inhoudelijke definiÃ«ring van de gegevensgroep staat elders. Gegevensgroepen kunnen bij meerdere entiteiten terugkomen.

Het domeinmodel laat daarnaast ook zien hoe entiteiten aan elkaar gerelateerd zijn. Een beschrijving van deze relatie is opgenomen bij de bron-entiteit van de relatie. Een relatie heeft altijd een richting en in de meeste gevallen loopt deze van bron naar doel. In het plaatje van een domeinmodel heeft de relatie een naam en een kardinaliteit. Om de leesbaarheid te vergroten staat de kardinaliteit bij de doelentiteit.

<figure>
    <img src="https://docs.geostandaarden.nl/bro/gen/media/domeinmodel-intro-class-model.png" alt="Voorbeeld class model">
        <figcaption>Voorbeeld class model.</figcaption>
</figure>

Bovenstaand voorbeeld is te lezen als: de entiteit Bepaling bevat Ã©Ã©n of meer metingen. Een meting bestaat uit een meetwaarde en meetconfiguratie-gegevens. De meetconfiguratie bestaat uit twee parameters.

# Verplichte gegevens, verplichte waarden

Kardinaliteit (of multipliciteit) geeft aan hoeveel voorkomens (instanties) van een objecttype, attribuut of gegevensgroep mogelijk of vereist zijn. Veelvoorkomende kardinaliteiten zijn:

[1]: precies één (verplicht).

[0..1]: nul of één (optioneel).

[1..*]: één of meer (verplicht met minimaal één).

[0..*]: nul of meer (optioneel, zonder bovengrens).

[*]: onbepaald aantal.

Als er geen kardinaliteit bij een attribuut of gegevensgroep vermeld staat, wordt dit beschouwd als verplicht (1).