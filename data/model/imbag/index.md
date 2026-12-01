<h2 id="informatiemodel_informatiemodel_funderingen_view_imbag" data-md-element="9d7a768a-2ebc-41ce-a426-35103ccf60d4" data-md-kind="View">View IMBAG</h2>

<figure data-md-diagram="3cfef967-56ec-343b-b38a-4e196caa12c1">
<div data-include="data/model/imbag/package-view.svg" data-include-format="html"><img src="data/model/imbag/package-view.png" alt="View IMBAG" loading="lazy"></div>
<figcaption>View IMBAG</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-element="e053648f-defa-4625-b090-f63609603f40" data-md-kind="Objecttype">
<h4>Pand</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>Pand</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een Pand is de kleinste, bij de totstandkoming functioneel en bouwkundig-constructief zelfstandige eenheid die direct en duurzaam met de aarde is verbonden en betreedbaar en afsluitbaar is.</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht attribuutsoorten</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 18%"></colgroup>
<colgroup style="width: 7%"></colgroup>
<tbody>
<tr>
  <th>Naam</th>
  <th>Definitie</th>
  <th>Type</th>
  <th>Kard</th>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_identificatie" data-md-ref="64ffbd4e-32e0-431d-ab1e-cb862562704f">identificatie</a>
</td>
<td>
De unieke aanduiding van een pand.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_geometrie" data-md-ref="74ef49f9-4e10-41e6-a6d5-9a063eda6a7e">geometrie</a>
</td>
<td>
De minimaal tweedimensionale geometrische representatie van het bovenzicht van de omtrekken van een pand.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/uml-datatypen/#global_class_ISO191072003_GM_Surface"> GM_Surface</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_oorspronkelijk_bouwjaar" data-md-ref="56ff89e0-d87e-4957-835d-933caa5f864a">oorspronkelijk bouwjaar</a>
</td>
<td>
De aanduiding van het jaar waarin een pand oorspronkelijk als bouwkundig gereed is of zal worden opgeleverd.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Year</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_status" data-md-ref="5167cf01-55b4-4c4b-a52b-0077fbc66d46">status</a>
</td>
<td>
De fase van de levenscyclus van een pand, waarin het
betreffende pand zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand" data-md-ref="68e2add5-5683-498d-9967-cc7cda852411">StatusPand</a>
</td>
<td>
1..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten</h5>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_identificatie" data-md-element="64ffbd4e-32e0-431d-ab1e-cb862562704f" data-md-kind="Attribuutsoort">
<h6>identificatie</h6>
<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>identificatie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De unieke aanduiding van een pand.</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Ja</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_geometrie" data-md-element="74ef49f9-4e10-41e6-a6d5-9a063eda6a7e" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>geometrie</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De minimaal tweedimensionale geometrische representatie van het bovenzicht van de omtrekken van een pand.</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_oorspronkelijk_bouwjaar" data-md-element="56ff89e0-d87e-4957-835d-933caa5f864a" data-md-kind="Attribuutsoort">
<h6>oorspronkelijk bouwjaar</h6>
<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>oorspronkelijk bouwjaar</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De aanduiding van het jaar waarin een pand oorspronkelijk als bouwkundig gereed is of zal worden opgeleverd.</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_status" data-md-element="5167cf01-55b4-4c4b-a52b-0077fbc66d46" data-md-kind="Attribuutsoort">
<h6>status</h6>
<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>status</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De fase van de levenscyclus van een pand, waarin het
betreffende pand zich bevindt.</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

### Primitieve datatypen

<h4 id="informatiemodel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-element="2102c5fa-bbbc-4708-913b-3a802d9e644c" data-md-kind="Primitief datatype">AN</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>AN</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Datatype met een eigen naam, analoog aan CharacterString. De minimale lengte is tenminste een teken en de eerste positie mag geen spatie bevatten. Alle 335 tekens uit de gestandaardiseerde deelverzameling MES-1 van Unicode zijn toegestaan</td>
</tr>
<tbody>
</tbody>
</table>

### Enumeraties

<h4 id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand" data-md-element="68e2add5-5683-498d-9967-cc7cda852411" data-md-kind="Enumeratie">StatusPand</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="naam">
<th>Naam</th>
<td>StatusPand</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een codering van de verschillende waarden die de status
van een pand kan aannemen.</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_bouwvergunning_verleend" data-md-element="8b4d9d7d-dccc-4ecc-83e0-39185dcbaaaa" data-md-kind="Enumeratiewaarde">
<td>
Bouwvergunning verleend</td>
<td>
Een nieuw pand dat nog niet is gebouwd maar waarvoor wel een bouwvergunning is verleend.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_niet_gerealiseerd_pand" data-md-element="1a197c43-ed26-4e87-9c30-ca77e26e4346" data-md-kind="Enumeratiewaarde">
<td>
Niet gerealiseerd pand</td>
<td>
Een pand waarvoor een bouwvergunning was verleend, maar waarvan in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat wordt afgezien van de bouw of waarvan de bouwvergunning is ingetrokken.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_bouw_gestart" data-md-element="be19a466-421a-4be2-9afb-cca62c7d810e" data-md-kind="Enumeratiewaarde">
<td>
Bouw gestart</td>
<td>
Een pand waarvan de aanvrager van de bouwvergunning heeft gemeld dat de bouw is gestart of waarvan in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat de feitelijke bouw is aangevangen door minimaal de aanleg van de fundering (waartoe niet het bouwrijp maken van een terrein wordt gerekend).</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_in_gebruik_niet_ingemeten_" data-md-element="cb82ec66-a1cb-4370-a1df-8f7d703dbee9" data-md-kind="Enumeratiewaarde">
<td>
Pand in gebruik (niet ingemeten)</td>
<td>
Een pand waarvan de aanvrager van de bouwvergunning heeft gemeld dat de bouw is voltooid of waarvan in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat het pand feitelijk in gebruik is genomen voor bijvoorbeeld bewoning dan wel bedrijfsuitoefening of dat het weliswaar (nog) niet in gebruik is genomen maar naar het oordeel van de gemeente wel gebruiksgereed is.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_in_gebruik" data-md-element="43baa6f4-b51b-4b44-917d-37c83f8f95bd" data-md-kind="Enumeratiewaarde">
<td>
Pand in gebruik</td>
<td>
Een pand dat feitelijk de status &quot;Pand in gebruik (niet ingemeten)&quot; had en waarvan de definitieve geometrie is ingemeten.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_verbouwing_pand" data-md-element="0cd84e03-236d-475a-bdfd-d7cde2f88723" data-md-kind="Enumeratiewaarde">
<td>
Verbouwing pand</td>
<td>
Een pand dat verbouwd wordt of waarvoor een vergunning tot verbouw is verleend.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_sloopvergunning_verleend" data-md-element="f6cd910c-1044-4543-a8d1-9174943ac425" data-md-kind="Enumeratiewaarde">
<td>
Sloopvergunning verleend</td>
<td>
Een pand waarvoor een sloopvergunning is verleend.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_gesloopt" data-md-element="2c7dbbac-24ed-460d-84e0-13b5d93f5f3a" data-md-kind="Enumeratiewaarde">
<td>
Pand gesloopt</td>
<td>
Een pand waarvan de aanvrager van de sloopvergunning heeft gemeld dat de sloop is voltooid of in een schriftelijke verklaring van een daartoe bevoegd ambtenaar is vastgesteld dat het pand is gesloopt.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_buiten_gebruik" data-md-element="4f756ec8-aa5e-4e69-ace3-73dbf4136ccc" data-md-kind="Enumeratiewaarde">
<td>
Pand buiten gebruik</td>
<td>
Een pand dat in dusdanige bouwkundige staat is dat niet te verwachten is dat het pand zal worden hersteld en weer in gebruik zal worden genomen.</td>
</tr>
<tr id="informatiemodel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand_enumeratiewaarde_pand_ten_onrechte_opgevoerd" data-md-element="e9f40314-6f4a-4257-9f68-b778bf3587d4" data-md-kind="Enumeratiewaarde">
<td>
Pand ten onrechte opgevoerd</td>
<td>
</td>
</tr>
</tbody>
</table>

</section>
