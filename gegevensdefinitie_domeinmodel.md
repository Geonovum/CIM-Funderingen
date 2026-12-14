# Toelichting op gegevensdefinitie en informatiemodel

## Gegevensdefinitie

De gegevensdefinitie vormt de basis van de catalogus en beschrijft alle gegevens van het registratieobject. Eerst wordt het informatiemodel grafisch weergegeven. Daarna volgen de definities van de entiteiten waaruit het informatie is opgebouwd, inclusief hun eigenschappen: de attributen. De volgende aspecten van de gegevens worden vastgelegd:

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
 
* **Doel** het objecttype waarnaar de relatie verwijst.



## Het informatiemodel

Het informatiemodel geeft een overzicht van de gegevens van het registratieobject en laat zien hoe die gegevens samenhangen. Informatie kan vanuit verschillende invalshoeken worden gemodelleerd. In de catalogus is gekozen voor het inhoudelijke perspectief, omdat dit de meeste waarde biedt aan mensen die de informatie moeten begrijpen. Vanuit het informatiemodel wordt een technisch model afgeleid. Daarbij wordt er rekening mee gehouden dat informatiesystemen gegevens efficiënt met elkaar moeten kunnen uitwisselen.

Het informatiemodel is opgesteld in UML-notatie en bevat een aantal vaste elementen. Kennis van deze elementen maakt het informatiemodel en de catalogus beter leesbaar. De elementen zijn: entiteiten, attributen, gegevensgroepen en relaties.

Het informatiemodel kent een aantal vaste elementen. Een begrip van deze elementen vergroot de leesbaarheid van het informatiemodel en de catalogus. De elementen zijn: entiteiten, attributen, gegevensgroepen en relaties. Een entiteit is een onderscheidend geheel van eigenschappen die gezamenlijk betekenis hebben. Een entiteit heeft altijd een naam en een definitie. In het informatiemodel zijn de entiteiten te herkennen aan het begrip Objecttype.

Een entiteit is een onderscheidend geheel van eigenschappen die samen betekenis hebben. Een entiteit heeft altijd een naam en een definitie. In het informatiemodel herken je entiteiten aan de aanduiding ‘Objecttype’.

Bij de attributen staan de namen van de eigenschappen van een entiteit vermeld. Achter elk attribuut staan de naam van de bijbehorende waardeverzameling (het informatie) en de kardinaliteit. De kardinaliteit wordt alleen vermeld als die afwijkt van 1. In het informatiemodel worden attributen aangeduid met het begrip ‘Attribuutsoort’.

Soms zijn meerdere attributen gegroepeerd in een gegevensgroep. De attributen blijven onderdeel van de entiteit, maar de inhoudelijke definitie van de gegevensgroep staat bij de beschrijving van de gegevensgroep. Een gegevensgroep kan bij meerdere entiteiten voorkomen.

Het informatiemodel laat ook zien hoe entiteiten met elkaar verbonden zijn. De relatie wordt beschreven bij de bron-entiteit. Elke relatie heeft een richting en loopt meestal van de bron naar het doel. In de afbeelding heeft de relatie een naam en een kardinaliteit. Voor de leesbaarheid staat de kardinaliteit bij de doelentiteit.


<figure>
    <img src="https://docs.geostandaarden.nl/bro/gen/media/informatiemodel-intro-class-model.png" alt="Voorbeeld class model">
        <figcaption>Voorbeeld class model.</figcaption>
</figure>

Bovenstaand voorbeeld is te lezen als: de entiteit Bepaling bevat één of meer metingen. Een meting bestaat uit een meetwaarde en meetconfiguratie-gegevens. De meetconfiguratie bestaat uit twee parameters.

## Verplichte gegevens

Kardinaliteit (of multipliciteit) geeft aan hoeveel voorkomens (instanties) van een objecttype, attribuut of gegevensgroep mogelijk of vereist zijn. Veelvoorkomende kardinaliteiten zijn:

[1]: precies één (verplicht).

[0..1]: nul of één (optioneel).

[1..*]: één of meer (verplicht met minimaal één).

[0..*]: nul of meer (optioneel, zonder bovengrens).

[*]: onbepaald aantal.

Als er geen kardinaliteit bij een attribuut of gegevensgroep vermeld staat, wordt dit beschouwd als verplicht (1).
