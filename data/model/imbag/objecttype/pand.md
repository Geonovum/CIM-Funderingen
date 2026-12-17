<section id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-element="e053648f-defa-4625-b090-f63609603f40" data-md-kind="Objecttype">
<h2>Pand</h2>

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
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Zie paragraaf 10.6 Catalogus BAG 2018 voor de interpretatie van de definitie van het objecttype Pand.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Pand">http://bag.basisregistraties.overheid.nl/id/concept/Pand</a></td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Pand</h5>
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
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_identificatie" data-md-ref="64ffbd4e-32e0-431d-ab1e-cb862562704f">identificatie</a>
</td>
<td>
De unieke aanduiding van een pand.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_geometrie" data-md-ref="74ef49f9-4e10-41e6-a6d5-9a063eda6a7e">geometrie</a>
</td>
<td>
De minimaal tweedimensionale geometrische representatie van het bovenzicht van de omtrekken van een pand.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
<td>
1..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_oorspronkelijk_bouwjaar" data-md-ref="56ff89e0-d87e-4957-835d-933caa5f864a">oorspronkelijk bouwjaar</a>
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
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_status" data-md-ref="5167cf01-55b4-4c4b-a52b-0077fbc66d46">status</a>
</td>
<td>
De fase van de levenscyclus van een pand, waarin het
betreffende pand zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand" data-md-ref="68e2add5-5683-498d-9967-cc7cda852411">StatusPand</a>
</td>
<td>
1..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Pand</h5>
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_identificatie" data-md-element="64ffbd4e-32e0-431d-ab1e-cb862562704f" data-md-kind="Attribuutsoort">
<h6>identificatie</h6>
<p><strong>Attribuutsoort identificatie van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a></strong></p><table style="width: 100%">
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
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Identificatie">http://bag.basisregistraties.overheid.nl/id/concept/Identificatie</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_primitief_datatype_an" data-md-ref="2102c5fa-bbbc-4708-913b-3a802d9e644c">AN</a>
</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_geometrie" data-md-element="74ef49f9-4e10-41e6-a6d5-9a063eda6a7e" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a></strong></p><table style="width: 100%">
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
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Geometrie">http://bag.basisregistraties.overheid.nl/id/concept/Geometrie</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_oorspronkelijk_bouwjaar" data-md-element="56ff89e0-d87e-4957-835d-933caa5f864a" data-md-kind="Attribuutsoort">
<h6>oorspronkelijk bouwjaar</h6>
<p><strong>Attribuutsoort oorspronkelijk bouwjaar van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a></strong></p><table style="width: 100%">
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
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Bij het initieel opvoeren van een PAND wordt door de gemeente een reële inschatting gemaakt van het waarschijnlijke bouwjaar van het PAND. Bij het bouwkundig gereed opleveren van het PAND wordt deze waarde in voorkomende gevallen aangepast. Indien in latere jaren wijzigingen aan een pand worden aangebracht, leidt dit niet tot wijziging van het bouwjaar.

Funderingspecifieke informatie:

Ten aanzien van de nauwkeurigheid van bouwjaren worden tolerantiegrenzen gehanteerd. Zie hiervoor de Catalogus Basisregistratie Adressen en Gebouwen. Vooral bij zeer oude panden kan het onmogelijk zijn om het bouwjaar binnen die tolerantiegrenzen te bepalen. In die gevallen wordt het bouwjaar zo goed mogelijk geschat.

In de meeste gevallen weerspiegelt het bouwjaar van het pand de leeftijd van de funderingsconstructie(s) ervan. Het kan echter voorkomen dat een pand wordt gesloopt en dat op de funderingsconstructie(s) ervan een nieuw pand wordt gerealiseerd. In zo&#39;n geval zegt het bouwjaar bij het pand niets over de leeftijd van de funderingsconstructie(s).</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/OorspronkelijkBouwjaar">http://bag.basisregistraties.overheid.nl/id/concept/OorspronkelijkBouwjaar</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Year</a>
</td>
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
<section class="notoc" id="informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand_attribuutsoort_status" data-md-element="5167cf01-55b4-4c4b-a52b-0077fbc66d46" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_objecttype_pand" data-md-ref="e053648f-defa-4625-b090-f63609603f40">Pand</a></strong></p><table style="width: 100%">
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
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De basisregistratie adressen en gebouwen bevat gegevens over zowel daadwerkelijk aanwezige panden, als nog tot stand te brengen en verdwenen panden. Om het onderscheid tussen de stadia in de levenscyclus van het pand te kunnen maken, wordt gebruik gemaakt van dit statusgegeven.

Funderingspecifieke informatie:

De status van een pand is mede bepalend of een pand relevant is in het kader van bijvoorbeeld risicomodellering of funderingsonderzoek. Onder andere panden in de status &#39;Bouwvergunning verleend&#39; en &#39;Pand gesloopt&#39; vallen buiten scope. Zie de Catalogus Basisregistratie Adressen en Gebouwen voor de lijst met pandstatussen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://bag.basisregistraties.overheid.nl/id/concept/Status">http://bag.basisregistraties.overheid.nl/id/concept/Status</a></td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="link" href="#informatiemodel_conceptueel_informatiemodel_funderingen_view_imbag_enumeratie_status_pand" data-md-ref="68e2add5-5683-498d-9967-cc7cda852411">StatusPand</a>
</td>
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
